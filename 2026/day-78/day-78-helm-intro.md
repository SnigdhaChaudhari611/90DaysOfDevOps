# Day 78 — Introduction to Helm and Chart Basics

**Date:** 2026-12-20
**Repo:** `AI-BankApp-DevOps`
**Cluster:** `tws-cluster` (Kind, from `setup-k8s/kind-config.yml`)
**Goal:** Install Helm, deploy MySQL from a community chart, and learn values, releases, upgrades and rollbacks.

> Note: the Kind cluster was removed during the Day 80 cleanup. The command output shown below was captured while the cluster was running.

---

## 1. Helm concepts in my own words

| Concept | What it really is | AI-BankApp example |
|---|---|---|
| **Chart** | A versioned folder of templates plus defaults. It is the *package*, like a `.deb` or Docker image. | `helm-chart/bankapp/` (built on Day 79) or the downloaded `mysql-14.0.3` chart. |
| **Release** | One running instance of a chart in a cluster. Same chart, many releases, each with its own name and history. | `bankapp-mysql` in `default`, `my-bankapp` in `bankapp`, `bankapp-dev` in `dev`. |
| **Repository** | An index of downloadable charts — chart hosting, like Docker Hub for images. | `bitnami` → `https://charts.bitnami.com/bitnami`. |
| **Values** | The input layer. Defaults live in `values.yaml`; `--set` or `-f file.yaml` overrides them. | `primary.persistence.size: 5Gi`, `auth.database: bankappdb`. |
| **Revision** | Helm's version counter for a release. Every install/upgrade/rollback creates one. | `bankapp-mysql` reached revision 6. |

**Why Helm instead of the 12 raw files in `k8s/`?**

Raw manifests are static: changing the image tag means editing `k8s/bankapp-deployment.yml`, changing DB credentials means editing `k8s/secrets.yml`, and "deploy to staging" means copying the whole directory and editing it. Helm gives us:

- **Templating**: one chart, three environment value files (`values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`).
- **Versioning**: `helm history` + `helm rollback`, which `kubectl apply` does not provide.
- **Dependencies**: a chart can declare subcharts (`charts/` directory).
- **Packaging**: `helm package` produces a single `.tgz` artifact for CI/CD.
- **Community**: thousands of production-grade charts (MySQL, Redis, Prometheus, ArgoCD).

---

## 2. Install Helm and create the cluster

```bash
helm version
# v3.x

helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

kind create cluster --config setup-k8s/kind-config.yml
kubectl get nodes -w
```

### Gotcha: Docker socket permissions

The first `kind create cluster` failed before kind did any work:

```
ERROR: failed to create cluster: failed to get docker info:
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

`getent group docker` showed `docker:x:986:ubuntu`, but the active shell session did not have that group yet. Fix:

```bash
newgrp docker                  # or log out and back in
kind create cluster --config setup-k8s/kind-config.yml
```

Without re-login:

```bash
sg docker -c 'kind create cluster --config setup-k8s/kind-config.yml'
```

The nodes briefly show `NotReady` with `cni plugin not initialized` while kindnet starts; that resolves in ~30–60 seconds.

`setup-k8s/kind-config.yml` itself is valid: `kindest/node:v1.35.0`, one control plane and two workers. It also maps host `8080 → 30080`, which only matters if a NodePort Service exists — our Services stay `ClusterIP`, so that mapping is unused (by design, to keep the app private).

---

## 3. Deploy MySQL with the Bitnami chart

```bash
helm search repo bitnami/mysql --versions | head

helm install bankapp-mysql bitnami/mysql \
  --version 14.0.3 \
  -n default \
  --set auth.rootPassword=Test@123 \
  --set auth.database=bankappdb \
  --set primary.resources.requests.memory=256Mi \
  --set primary.resources.requests.cpu=250m \
  --set primary.resources.limits.memory=512Mi \
  --set primary.resources.limits.cpu=500m \
  --set primary.persistence.size=5Gi
```

That one command replaces `k8s/mysql-deployment.yml`, `k8s/secrets.yml`, `k8s/pvc.yml`, `k8s/pv.yml` and the MySQL part of `k8s/service.yml`.

### Problem: `Init:ImagePullBackOff`

```
$ kubectl get pods -n default
bankapp-mysql-0   0/1   Init:ImagePullBackOff

$ kubectl describe pod bankapp-mysql-0 -n default
Init Containers:
  preserve-logs-symlinks:
    Image:  docker.io/bitnami/mysql:9.4.0-debian-12-r1
```

Docker Hub checks:

| Image | Result |
|---|---|
| `docker.io/bitnami/mysql:9.4.0-debian-12-r1` | **404** |
| `docker.io/bitnamilegacy/mysql:9.4.0-debian-12-r1` | 200 |
| `docker.io/bitnami/os-shell:12-debian-12-r50` | **404** |
| `docker.io/bitnamilegacy/os-shell:12-debian-12-r50` | 200 |
| `docker.io/bitnami/mysqld-exporter:0.17.2-debian-12-r16` | **404** |
| `docker.io/bitnamilegacy/mysqld-exporter:0.17.2-debian-12-r16` | 200 |

Since 2025-08-28 Bitnami moved free images out of `docker.io/bitnami/*` into `docker.io/bitnamilegacy/*`, but chart `mysql-14.0.3` still defaults to the old names. The chart even prints a warning about this at install time.

The pod shows `Init:ImagePullBackOff` because the `preserve-logs-symlinks` init container uses the same MySQL image and fails first.

**Fix:** override the three image repositories (see values file below). After upgrading, the stuck pod had to be deleted because a StatefulSet does not restart a pending pod just because its template changed:

```bash
kubectl delete pod bankapp-mysql-0 -n default
```

Verify:

```bash
PW=$(kubectl get secret bankapp-mysql -n default -o jsonpath='{.data.mysql-root-password}' | base64 -d)
kubectl exec -n default bankapp-mysql-0 -- mysql -uroot -p"$PW" -e "SHOW DATABASES;"
```

```
Database
bankappdb
information_schema
mysql
performance_schema
sys
```

---

## 4. My `mysql-values.yaml` (single source of truth)

Saved as `setup-k8s/mysql-values.yaml`:

```yaml
auth:
  rootPassword: Test@123
  database: bankappdb

# Bitnami moved free images out of docker.io/bitnami in Aug 2025;
# the chart's default tags now 404. Use the legacy registry until the
# chart/image source is migrated.
image:
  registry: docker.io
  repository: bitnamilegacy/mysql
  tag: 9.4.0-debian-12-r1

volumePermissions:
  image:
    registry: docker.io
    repository: bitnamilegacy/os-shell

primary:
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi
  persistence:
    size: 5Gi
    storageClass: ""

metrics:
  enabled: true
  image:
    registry: docker.io
    repository: bitnamilegacy/mysqld-exporter
  serviceMonitor:
    enabled: false
```

| Field | Why it is there |
|---|---|
| `auth.rootPassword`, `auth.database` | Matches what the Spring Boot app reads from `k8s/secrets.yml` / `k8s/configmap.yml`. |
| `image.repository: bitnamilegacy/mysql` | The chart default 404s. Also used by init containers. |
| `volumePermissions.image.repository` | `os-shell` image for the log-symlink init container; also 404 under `bitnami`. |
| `primary.resources.*` | Keeps MySQL small enough for the 3-node Kind cluster. |
| `primary.persistence.size: 5Gi` | Matches the original raw manifest. **Do not let upgrades revert this to the chart default 8Gi.** |
| `primary.persistence.storageClass: ""` | Use the cluster default (`standard` in Kind, `gp3` on EKS). |
| `metrics.enabled: true` | Adds the `mysqld-exporter` sidecar and the `bankapp-mysql-metrics` Service on 9104. |
| `metrics.image.repository` | Exporter image also only exists under `bitnamilegacy`. |
| `metrics.serviceMonitor.enabled: false` | No Prometheus Operator / CRDs in this Kind cluster. |

Deploy with:

```bash
helm upgrade --install bankapp-mysql bitnami/mysql \
  --version 14.0.3 -n default \
  -f setup-k8s/mysql-values.yaml
```

`helm upgrade --install` is idempotent and avoids the `--reuse-values` trap.

---

## 5. Release management — the upgrade that failed

The task's suggested upgrade was:

```bash
helm upgrade bankapp-mysql bitnami/mysql \
  --set auth.rootPassword=Test@123 \
  --set auth.database=bankappdb \
  --set metrics.enabled=true
```

It failed with:

```
Upgrade "bankapp-mysql" failed: cannot patch "bankapp-mysql" with kind StatefulSet:
StatefulSet.apps "bankapp-mysql" is invalid: spec: Forbidden: updates to statefulset spec
for fields other than 'replicas', 'ordinals', 'template', 'updateStrategy',
'revisionHistoryLimit', 'persistentVolumeClaimRetentionPolicy' and 'minReadySeconds'
are forbidden
```

Three reasons:

1. **No `--reuse-values` / no values file.** Helm discarded the previously set `primary.persistence.size=5Gi` and fell back to the chart default `8Gi`. That changes `spec.volumeClaimTemplates` on the StatefulSet, which Kubernetes does not allow to be patched.
2. It dropped the `bitnamilegacy` image overrides → back to the 404 image.
3. `metrics.enabled=true` added `docker.io/bitnami/mysqld-exporter:...` → also 404.

Recovery:

```bash
helm rollback bankapp-mysql 2 -n default
kubectl delete pvc data-bankapp-mysql-v2-0 -n default   # orphan from the failed revision
helm upgrade bankapp-mysql bitnami/mysql --version 14.0.3 -n default \
  -f setup-k8s/mysql-values.yaml
```

**Rule of thumb:** for an existing release, always pass the complete values (`-f`) or `--reuse-values`. A StatefulSet's `volumeClaimTemplates` is immutable; resizing a claim must be done deliberately (or requires recreating the StatefulSet/PVC).

---

## 6. Chart structure — what is inside a chart

```bash
helm pull bitnami/mysql --untar
ls mysql/
```

```
mysql/
  Chart.yaml              # metadata: name, version, appVersion, maintainers
  values.yaml             # default configuration (the knobs)
  charts/                 # packaged subchart dependencies
  templates/              # Go templates -> rendered Kubernetes manifests
    primary/
      statefulset.yaml    # {{ .Values.primary.replicaCount }}
      svc.yaml
    _helpers.tpl          # reusable named templates
    NOTES.txt             # post-install message
    secrets.yaml
```

Inside a template:

```yaml
replicas: {{ .Values.primary.replicaCount }}
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

Passing `--set primary.replicaCount=3` replaces the value from `values.yaml` at render time.

### `version` vs `appVersion` in `Chart.yaml`

- **`version`** — the version of the *chart itself* (templates, values structure). Bump it when you change the chart. Used to identify `bankapp-0.1.0.tgz` vs `bankapp-0.2.0.tgz`.
- **`appVersion`** — the version of the *application being deployed* (e.g. MySQL `9.4.0`, BankApp `1.1.0`). It is informational; Helm does not use it to choose an image — the image tag comes from `values.yaml`.

---

## 7. Raw YAML vs Helm — MySQL comparison

| Aspect | `k8s/mysql-deployment.yml` + friends | Bitnami MySQL chart |
|---|---|---|
| Secrets | Base64 hardcoded in `k8s/secrets.yml` | Generated/managed by Helm |
| Storage | Manual `pv.yml` + `pvc.yml` | `persistence.size`, `persistence.storageClass` |
| Replicas | Hardcoded in YAML | `primary.replicaCount` |
| Metrics | Not available | `metrics.enabled: true` |
| Rollback | Manual `git revert` / re-apply | `helm rollback` |
| Image changes | Edit a YAML line, re-apply | Change a value, `helm upgrade` |

---

## 8. Terminal evidence (screenshot equivalent)

No image files were captured; the terminal output below is the evidence for the required screenshots.

**`helm list -A` while the work was in progress:**

```
NAME          NAMESPACE  REVISION  UPDATED                   STATUS    CHART         APP VERSION
my-bankapp    bankapp    1         2026-12-20 14:44:33Z      failed    bankapp-0.2.0 1.1.0
bankapp-dev   dev        1         2026-12-20 14:37:25Z      deployed  bankapp-0.1.0 1.16.0
```

**`helm history bankapp-mysql -n default` (captured after the fix):**

```
REV  UPDATED                  STATUS      DESCRIPTION
1    Dec 20 13:07:22 2026     superseded  Install complete
2    Dec 20 13:09:37 2026     superseded  Upgrade complete
3    Dec 20 13:??:?? 2026     failed      Upgrade "bankapp-mysql" failed: ... Forbidden ...
4    Dec 20 13:21:42 2026     superseded  Rollback to 2
5    Dec 20 13:21:55 2026     superseded  Upgrade complete
6    Dec 20 13:25:48 2026     deployed    Upgrade complete
```

**Final MySQL pod state:**

```
bankapp-mysql-0   2/2   Running   0   41s
```

---

## 9. What I learned / would do differently

1. Check Docker group membership with `id` before blaming the Kind config.
2. Always pin `--version` and `-n` in Helm commands.
3. Never upgrade an existing release with only a few `--set` flags — use a values file.
4. `bitnamilegacy` images are frozen and receive no security updates. For production, migrate to a maintained image source and pin a digest.
5. The root password is a dev-only value; use a secret manager in real environments.
6. `helm template` / `--dry-run=server` before every upgrade avoids immutable-field surprises.

**Cleanup:** the Kind cluster and Helm releases were removed as part of the Day 80 task cleanup.
