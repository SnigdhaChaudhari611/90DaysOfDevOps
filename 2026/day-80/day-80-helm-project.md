# Day 80 — Helm Project: Multi-Environment Deployment and CI/CD

**Date:** 2026-12-20
**Chart:** `helm-chart/bankapp/` (`version: 0.2.0`, `appVersion: "1.1.0"`)
**Goal:** One chart, three environments, hooks, packaging, and a Helm-based GitOps pipeline.

> The Kind cluster and releases were deleted as part of this task's cleanup. Terminal output below was captured during the work.

---

## 1. Environment values files

All three files live next to `values.yaml` in `helm-chart/bankapp/`.

### `values-dev.yaml`

```yaml
bankapp:
  replicaCount: 1
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "latest"
    pullPolicy: Always
  resources:
    requests: { memory: "256Mi", cpu: "100m" }
    limits:   { memory: "512Mi", cpu: "250m" }
  autoscaling:
    enabled: false

mysql:
  enabled: true
  resources:
    requests: { memory: "128Mi", cpu: "100m" }
    limits:   { memory: "256Mi", cpu: "250m" }
  persistence:
    size: 2Gi
    storageClass: standard

ollama:
  enabled: true
  model: tinyllama
  resources:
    requests: { memory: "1Gi", cpu: "500m" }
    limits:   { memory: "1.5Gi", cpu: "1000m" }
  persistence:
    size: 5Gi
    storageClass: standard

storageClass:
  create: false
```

### `values-staging.yaml`

```yaml
bankapp:
  replicaCount: 2
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "v1.2.0"
    pullPolicy: IfNotPresent
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 3
    targetCPUUtilization: 75

mysql:
  enabled: true
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  persistence:
    size: 5Gi
    storageClass: gp3

ollama:
  enabled: true
  model: tinyllama
  persistence:
    size: 10Gi
    storageClass: gp3

secrets:
  mysqlRootPassword: StagingPass@456
  mysqlUser: root
  mysqlPassword: StagingPass@456

storageClass:
  create: true
```

### `values-prod.yaml`

```yaml
bankapp:
  replicaCount: 4
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "v1.2.0"
    pullPolicy: IfNotPresent
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    targetCPUUtilization: 70

mysql:
  enabled: true
  resources:
    requests: { memory: "512Mi", cpu: "500m" }
    limits:   { memory: "1Gi", cpu: "1000m" }
  persistence:
    size: 20Gi
    storageClass: gp3

ollama:
  enabled: true
  model: tinyllama
  resources:
    requests: { memory: "2Gi", cpu: "900m" }
    limits:   { memory: "2.5Gi", cpu: "1500m" }
  persistence:
    size: 10Gi
    storageClass: gp3

secrets:
  mysqlRootPassword: ProdSecure@789
  mysqlUser: root
  mysqlPassword: ProdSecure@789

storageClass:
  create: true

gateway:
  enabled: true
```

### Comparison

| Setting | Dev | Staging | Prod |
|---|---|---|---|
| BankApp replicas | 1 (fixed) | 2–3 (HPA) | 2–4 (HPA) |
| Image tag / pull policy | `latest` / Always | `v1.2.0` / IfNotPresent | `v1.2.0` / IfNotPresent |
| BankApp CPU limit | 250m | 500m | 500m |
| MySQL storage | 2Gi | 5Gi | 20Gi |
| MySQL requests | 128Mi / 100m | 256Mi / 250m | 512Mi / 500m |
| Ollama memory limit | 1.5Gi | 2.5Gi (inherited default) | 2.5Gi |
| StorageClass | `standard` (Kind) | `gp3` (EKS) | `gp3` (EKS) |
| `storageClass.create` | false | true | true |
| Gateway | disabled | disabled | enabled |

Deploy / render:

```bash
helm install bankapp-dev bankapp/ -f bankapp/values-dev.yaml -n dev --create-namespace
helm template bankapp-staging bankapp/ -f bankapp/values-staging.yaml | grep "replicas:"
helm template bankapp-prod bankapp/ -f bankapp/values-prod.yaml | grep "replicas:"
```

Multiple `-f` files stack, later ones winning:

```bash
helm install my-bankapp bankapp/ -f bankapp/values.yaml -f bankapp/values-prod.yaml
```

---

## 2. Helm hooks

### The hook that was added — and why it was removed

The task's `pre-install-job.yaml` was added to the chart and immediately broke installation:

```
Error: INSTALLATION FAILED: failed pre-install: 1 error occurred:
	* timed out waiting for the condition
```

The Job log made the cause obvious:

```
nc: bad address 'my-bankapp-mysql'
MySQL not ready, retrying in 3s...
... (repeated forever)
```

Helm runs `pre-install` hooks **before** it installs any normal chart resource. `my-bankapp-mysql` is created by `templates/services.yaml` / `templates/mysql-deployment.yaml`, so at hook time that Service does not exist. The `until nc -z ...` loop had no exit condition, so the Job never completed and Helm hit its 5-minute hook timeout. The orphaned Job kept running afterwards and had to be deleted manually.

The app deployment already has `wait-for-mysql` and `wait-for-ollama` init containers, so the hook was redundant. It was removed from the chart before packaging `bankapp-0.2.0.tgz`.

### Corrected hook (reference only — not enabled in the chart)

If a Helm-managed readiness gate is genuinely wanted, it must be a **post** hook (services exist by then) and must have a bounded wait and a delete policy:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "bankapp.fullname" . }}-db-ready
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-install,post-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      containers:
        - name: db-check
          image: busybox:1.36
          command: ["/bin/sh", "-c"]
          args:
            - |
              attempt=0
              until nc -z {{ include "bankapp.fullname" . }}-mysql 3306; do
                attempt=$((attempt+1))
                [ "$attempt" -ge 30 ] && { echo "MySQL unreachable after 90s"; exit 1; }
                echo "MySQL not ready, retrying in 3s..."
                sleep 3
              done
              echo "MySQL is ready!"
      restartPolicy: Never
  backoffLimit: 3
  activeDeadlineSeconds: 120
```

| Annotation / field | Meaning |
|---|---|
| `helm.sh/hook: post-install,post-upgrade` | Run after resources are installed, on install and upgrade — not before. |
| `helm.sh/hook-weight: "0"` | Ordering among hooks with the same phase. |
| `helm.sh/hook-delete-policy: before-hook-creation,hook-succeeded` | Remove the previous Job on re-run and clean up successful Jobs. |
| `activeDeadlineSeconds: 120` / counter | Guarantees the hook fails instead of looping forever. |

Other useful hook phases: `post-install` for migrations, `pre-delete` for database backups, `test` for `helm test`.

### Helm test — present in the chart

`helm-chart/bankapp/templates/tests/test-connection.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "bankapp.fullname" . }}-test
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: test
      image: busybox:1.36
      command: ['sh', '-c', 'wget -qO- http://{{ include "bankapp.fullname" . }}-service:8080/actuator/health']
  restartPolicy: Never
```

It is a hook, so `helm template` does not include it and normal installs do not create it. Run it with:

```bash
helm test my-bankapp -n bankapp --logs
```

Expected result (illustrative — the cluster was cleaned up before the final run):

```
Pod my-bankapp-test pending
Pod my-bankapp-test succeeded
PASS: my-bankapp-test
```

The endpoint is reachable unauthenticated: `SecurityConfig.java` permits `/actuator/**`, and `spring-boot-starter-actuator` is in `pom.xml`.

---

## 3. Package and version

```bash
helm lint helm-chart/bankapp
helm package helm-chart/bankapp --destination helm-chart
```

Produced:

```
helm-chart/bankapp-0.1.0.tgz
helm-chart/bankapp-0.2.0.tgz   # repackaged after removing the broken hook
```

`version: 0.2.0` was bumped from `0.1.0` when the hooks and `NOTES.txt` fix were added; `appVersion: "1.1.0"` tracks the application.

Install from the package:

```bash
helm install my-bankapp helm-chart/bankapp-0.2.0.tgz \
  -f helm-chart/bankapp/values-dev.yaml \
  -n bankapp --create-namespace
```

Optional chart repository (not created — no GitHub Pages host configured):

```bash
mkdir chart-repo
cp helm-chart/bankapp-*.tgz chart-repo/
helm repo index chart-repo/ --url https://<user>.github.io/helm-charts
```

---

## 4. Helm in the AI-BankApp GitOps pipeline

### Current pipeline (`.github/workflows/gitops-ci.yml`)

```
push to feat/gitops (src/, pom.xml, Dockerfile)
  → Maven build + tests
  → build & push trainwithshubham/ai-bankapp-eks:<short-sha> and :latest
  → sed -i image: ... k8s/bankapp-deployment.yml
  → commit the updated manifest back to the repo
  → ArgoCD (argocd/application.yml, path: k8s) syncs to EKS
```

### With Helm

```
push → build image → yq updates helm-chart/bankapp/values-prod.yaml image.tag
     → commit → ArgoCD renders the chart with values-prod.yaml and syncs
```

CI step to add:

```yaml
- name: Update Helm values with new image tag
  run: |
    TAG=${{ steps.tag.outputs.sha_short }}
    yq -i '.bankapp.image.tag = "'"$TAG"'"' helm-chart/bankapp/values-prod.yaml

- name: Commit updated Helm values
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add helm-chart/bankapp/values-prod.yaml
    git diff --staged --quiet || git commit -m "ci: update bankapp image to $TAG [skip ci]"
    git push
```

ArgoCD Application change:

```yaml
source:
  repoURL: https://github.com/TrainWithShubham/AI-BankApp-DevOps.git
  targetRevision: feat/gitops
  path: helm-chart/bankapp        # was: k8s
  helm:
    valueFiles:
      - values-prod.yaml
```

**Why ArgoCD + Helm beats raw manifests here:** ArgoCD renders the chart server-side, so the desired state is computed from `values-prod.yaml` rather than 12 hand-maintained files. Drift detection uses the rendered output, per-environment values are explicit, and `helm` history is available through the release metadata. The workflow does not need a separate `helm template` step — ArgoCD has native Helm support.

> Status: this pipeline change is **documented, not applied**. The current workflow and ArgoCD Application still use the raw `k8s/` path.

---

## 5. Production best practices

```bash
helm upgrade --install bankapp bankapp/ \
  -f bankapp/values-prod.yaml \
  --set bankapp.image.tag=$GIT_SHA \
  -n bankapp --create-namespace \
  --wait --timeout 300s \
  --atomic
```

- `--install` — idempotent install-or-upgrade.
- `--set bankapp.image.tag=$GIT_SHA` — pin the exact commit, never `:latest` in prod.
- `--wait` — wait for Deployments/PVCs to be ready.
- `--atomic` — automatic rollback on failure (and cleans up the failed revision).

Before upgrading:

```bash
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade bankapp bankapp/ -f bankapp/values-prod.yaml
```

Optional `templates/resourcequota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: {{ include "bankapp.fullname" . }}-quota
  namespace: {{ .Release.Namespace }}
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
```

**Secrets:** the current `values.yaml`, `values-staging.yaml` and `values-prod.yaml` contain plaintext passwords. That is acceptable only for a local learning repo. Production should use External Secrets Operator (AWS Secrets Manager), Sealed Secrets, or Vault, with the chart taking a secret name instead of a password value.

---

## 6. Terminal evidence (screenshot equivalent)

**`helm list -A` captured during the three days:**

```
NAME           NAMESPACE  REVISION  UPDATED                  STATUS    CHART         APP VERSION
bankapp-mysql  default    6         2026-12-20 13:25:48Z     deployed  mysql-14.0.3  9.4.0
my-bankapp     bankapp    1         2026-12-20 14:55:23Z     deployed  bankapp-0.2.0 1.1.0
bankapp-dev    dev        1         2026-12-20 14:37:25Z     deployed  bankapp-0.1.0 1.16.0
```

(Bitnami MySQL was installed in `default`, the custom chart in `bankapp` and `dev`.)

**`helm history bankapp-mysql -n default`:**

```
REV  STATUS      DESCRIPTION
1    superseded  Install complete
2    superseded  Upgrade complete
3    failed      Upgrade "bankapp-mysql" failed: ... StatefulSet ... Forbidden ...
4    superseded  Rollback to 2
5    superseded  Upgrade complete
6    deployed    Upgrade complete
```

**`helm test` output is not shown as an actual run** — the Kind cluster was removed as part of this task's cleanup before a final test could be executed. The hook is present and lint/template verified.

---

## 7. Helm vs raw manifests vs Kustomize

| Approach | Best for | AI-BankApp use |
|---|---|---|
| Raw manifests | Simple, single-environment, small apps | The original 12 files in `k8s/` — fine for a one-off EKS demo, painful across env |
| Helm | Multi-environment, dependencies, release history and rollback | `helm-chart/bankapp/` — 3 services, HPA, hooks, tests, 3 values files |
| Kustomize | Patching existing manifests without templating language | Overlays on `k8s/` if you want env diffs without rewriting the manifests |

Helm wins here because the app has a real dependency chain (MySQL → app, Ollama → app), an HPA toggle, conditional components and a CI pipeline that must change one value, not one YAML file.

---

## 8. Missing items / additions made

| Item | Status |
|---|---|
| Three environment values files | ✅ Present in `helm-chart/bankapp/` |
| `test-connection.yaml` hook | ✅ Present |
| `pre-install-job.yaml` | ⚠️ Removed from the chart — deadlocked installs. Corrected `post-install` version documented above. |
| Packaged `bankapp-0.1.0.tgz`, `bankapp-0.2.0.tgz` | ✅ Present in `helm-chart/`; `0.2.0` repackaged after hook removal |
| `chart-repo/index.yaml` | ❌ Not created — no chart repository host configured |
| `helm diff` plugin | ❌ Not installed — documented as a recommended next step |
| `templates/resourcequota.yaml` | ❌ Not created — documented as a production enhancement |
| `gateway.yml` / `cert-manager.yml` templates | ❌ Not templated — kept as separate cluster-level infrastructure |
| CI step using `yq` + ArgoCD Helm source | ❌ Documented, not applied to the workflow/Application |
| Screenshots as image files | ❌ Not captured; terminal transcripts included instead |
| `day-78-helm-intro.md`, `day-79-custom-charts.md`, `day-80-helm-project.md` | ✅ Added under `2026/day-{78,79,80}/` |

---

## 9. Three-day recap

| Day | Concept | AI-BankApp connection |
|---|---|---|
| 78 | Install Helm, repos, values, upgrade/rollback | Deployed MySQL from Bitnami; fixed the `bitnamilegacy` image 404s and the immutable-PVC upgrade failure |
| 79 | Custom chart from scratch, Go templates | Converted the 12 raw manifests into `helm-chart/bankapp/`; fixed the `NOTES.txt` nil-pointer lint error |
| 80 | Multi-env values, hooks, packaging, GitOps | Dev/staging/prod values, chart `.tgz`, hook postmortem, Helm + ArgoCD pipeline design |

**Cleanup performed:** `helm uninstall my-bankapp -n bankapp`, `helm uninstall bankapp-dev -n dev`, and `kind delete cluster --name tws-cluster`.
