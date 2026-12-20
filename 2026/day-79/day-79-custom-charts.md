# Day 79 — Creating a Custom Helm Chart for AI-BankApp

**Date:** 2026-12-20
**Chart:** `helm-chart/bankapp/` — currently `version: 0.2.0`, `appVersion: "1.1.0"`
**Goal:** Convert the 12 raw `k8s/*.yml` manifests into one templated, configurable chart.

> Note: the Kind cluster was removed during the Day 80 cleanup. Outputs below were captured while it was running.

---

## 1. Raw manifests → templates mapping

| Raw file | Chart template | What became a value |
|---|---|---|
| `namespace.yml` | *(none — `.Release.Namespace` is used)* | Namespace supplied by `-n` |
| `configmap.yml` | `templates/configmap.yaml` | `config.mysqlDatabase`, `config.ollamaUrl` |
| `secrets.yml` | `templates/secrets.yaml` | `secrets.mysqlRootPassword`, `mysqlUser`, `mysqlPassword` + `b64enc` |
| `pv.yml` | `templates/storage.yaml` (StorageClass) | `storageClass.create/name/provisioner` |
| `pvc.yml` | `templates/storage.yaml` (PVCs) | `mysql.persistence.*`, `ollama.persistence.*` |
| `bankapp-deployment.yml` | `templates/bankapp-deployment.yaml` | replicas, image, resources, HPA toggle |
| `mysql-deployment.yml` | `templates/mysql-deployment.yaml` | `mysql.enabled`, image, resources |
| `ollama-deployment.yml` | `templates/ollama-deployment.yaml` | `ollama.enabled`, `ollama.model`, resources |
| `service.yml` | `templates/services.yaml` | `bankapp.service.type/port` |
| `hpa.yml` | `templates/hpa.yaml` | `bankapp.autoscaling.*` |
| `gateway.yml` | *(not templated — cluster-level infra)* | `gateway.*` placeholders only |
| `cert-manager.yml` | *(not templated — cluster-level infra)* | — |

Scaffolding command from the task:

```bash
mkdir helm-chart && cd helm-chart
helm create bankapp
rm -rf bankapp/templates/*.yaml bankapp/templates/tests/
```

`_helpers.tpl` and `NOTES.txt` were kept and rewritten for this chart.

---

## 2. `Chart.yaml`

```yaml
apiVersion: v2
name: bankapp
description: AI-BankApp -- Spring Boot banking application with MySQL and Ollama AI chatbot
type: application
version: 0.2.0
appVersion: "1.1.0"
maintainers:
  - name: TrainWithShubham
    url: https://github.com/TrainWithShubham
keywords: [bankapp, spring-boot, mysql, ollama, ai]
```

`version: 0.2.0` was bumped after adding the hooks (Day 80) and fixing `NOTES.txt`. `appVersion: 1.1.0` reflects the application release, not the chart structure.

---

## 3. `values.yaml` — every hardcoded value pulled out

```yaml
bankapp:
  replicaCount: 4
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "latest"
    pullPolicy: Always
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  service:
    type: ClusterIP
    port: 8080
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    targetCPUUtilization: 70

mysql:
  enabled: true
  image: { repository: mysql, tag: "8.0" }
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  persistence:
    size: 5Gi
    storageClass: gp3

ollama:
  enabled: true
  image: { repository: ollama/ollama, tag: "latest" }
  model: tinyllama
  resources:
    requests: { memory: "2Gi", cpu: "900m" }
    limits:   { memory: "2.5Gi", cpu: "1500m" }
  persistence:
    size: 10Gi
    storageClass: gp3

config:
  mysqlDatabase: bankappdb
  ollamaUrl: ""        # auto-generated from the service name when empty

secrets:
  mysqlRootPassword: Test@123
  mysqlUser: root
  mysqlPassword: Test@123

storageClass:
  create: true
  name: gp3
  provisioner: ebs.csi.aws.com

gateway:
  enabled: false
  hostname: ""
  tls:
    enabled: false
```

Key idea: the raw `k8s/secrets.yml` had base64 text committed to Git. Here the template encodes at render time:

```yaml
data:
  MYSQL_ROOT_PASSWORD: {{ .Values.secrets.mysqlRootPassword | b64enc | quote }}
```

---

## 4. Core templates (actual implementation)

### `configmap.yaml`

```yaml
data:
  MYSQL_HOST: {{ include "bankapp.fullname" . }}-mysql
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: {{ .Values.config.mysqlDatabase | quote }}
  OLLAMA_URL: {{ default (printf "http://%s-ollama:11434" (include "bankapp.fullname" .)) .Values.config.ollamaUrl | quote }}
  SERVER_FORWARD_HEADERS_STRATEGY: "native"
```

### `secrets.yaml`

```yaml
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: {{ .Values.secrets.mysqlRootPassword | b64enc | quote }}
  MYSQL_USER: {{ .Values.secrets.mysqlUser | b64enc | quote }}
  MYSQL_PASSWORD: {{ .Values.secrets.mysqlPassword | b64enc | quote }}
```

### `storage.yaml`

```yaml
{{- if .Values.storageClass.create }}
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: {{ .Values.storageClass.name }}
provisioner: {{ .Values.storageClass.provisioner }}
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
{{- end }}
---
{{- if .Values.mysql.enabled }}
# PVC {{ include "bankapp.fullname" . }}-mysql-pvc, size {{ .Values.mysql.persistence.size }}
{{- end }}
---
{{- if .Values.ollama.enabled }}
# PVC {{ include "bankapp.fullname" . }}-ollama-pvc, size {{ .Values.ollama.persistence.size }}
{{- end }}
```

On Kind, `storageClass.create=false` is required — the EBS CSI provisioner `ebs.csi.aws.com` does not exist there. Use `standard` for both PVCs instead.

### `bankapp-deployment.yaml`

The important templating decisions:

```yaml
spec:
  {{- if not .Values.bankapp.autoscaling.enabled }}
  replicas: {{ .Values.bankapp.replicaCount }}
  {{- end }}
  ...
  initContainers:
    - name: wait-for-mysql
      image: busybox:1.36
      command: ["/bin/sh", "-c", "until nc -z {{ include "bankapp.fullname" . }}-mysql 3306; do sleep 2; done"]
    {{- if .Values.ollama.enabled }}
    - name: wait-for-ollama
      command: ["/bin/sh", "-c", "until nc -z {{ include "bankapp.fullname" . }}-ollama 11434; do sleep 2; done"]
    {{- end }}
  containers:
    - name: bankapp
      image: "{{ .Values.bankapp.image.repository }}:{{ .Values.bankapp.image.tag }}"
      imagePullPolicy: {{ .Values.bankapp.image.pullPolicy }}
      readinessProbe:
        httpGet:
          path: /actuator/health
          port: 8080
```

- `replicas` is **omitted** when the HPA is enabled, so the HPA owns the count.
- Service names are derived from `include "bankapp.fullname"`, so renaming the release also renames every dependency.
- `ollama.enabled: false` removes the Ollama init container too.

### `mysql-deployment.yaml` / `ollama-deployment.yaml`

Both are wrapped in `{{- if .Values.<component>.enabled }}`. Ollama keeps the original `postStart` model pull and the readiness probe that checks the pulled model:

```yaml
lifecycle:
  postStart:
    exec:
      command: ["/bin/sh", "-c", "until ollama list >/dev/null 2>&1; do sleep 2; done; ollama pull {{ .Values.ollama.model }}"]
readinessProbe:
  exec:
    command: ["/bin/sh", "-c", "ollama list | grep -q {{ .Values.ollama.model }}"]
```

### `services.yaml` / `hpa.yaml`

Three ClusterIP Services (`-mysql:3306`, `-ollama:11434`, `-service:8080`). The app Service type comes from `.Values.bankapp.service.type` and stays `ClusterIP` — no direct exposure.

The HPA uses `autoscaling/v2`, CPU 70% by default, 2–4 replicas, with scale-up/stabilization behavior from the raw manifest.

---

## 5. Go template cheat sheet

| Syntax | Meaning | Used here for |
|---|---|---|
| `{{ .Values.foo }}` | Read a value | Image tags, sizes, ports |
| `{{- if ... }}` / `{{- end }}` | Conditional block | `mysql.enabled`, `ollama.enabled`, HPA on/off |
| `{{- with .Values.x }}` | Set `.` to a value, skip if empty | `resources` blocks |
| `{{- range ... }}` | Loop | Would be used for multiple hosts/ports |
| `{{ include "name" . }}` | Call a named template, returns a string | `bankapp.fullname`, `bankapp.labels` |
| `{{ toYaml . \| nindent 12 }}` | Serialize a value at the right indent | Resources |
| `{{ .Values.secret \| b64enc }}` | Base64 encode | Secret data |
| `{{ default a b }}` | Fallback when `b` is empty | Auto-generated `OLLAMA_URL` |
| `{{-` / `-}}` | Trim whitespace | Keeping rendered YAML valid |

`include` is pipeable; the older `template` action streams output directly and cannot be piped.

---

## 6. Validation and a bug I fixed

### `helm lint`

The first lint failed even though all resource templates were fine:

```
==> Linting helm-chart/bankapp
[ERROR] templates/: template: bankapp/templates/NOTES.txt:2:14:
executing "bankapp/templates/NOTES.txt" at <.Values.httpRoute.enabled>:
nil pointer evaluating interface {}.enabled
```

`NOTES.txt` had been copied from Helm's default scaffold and referenced `.Values.httpRoute.*`, `.Values.ingress.*` and `.Values.service.type` — none of which this chart defines. I rewrote it to use `gateway`, `bankapp.service` and the real Service name `<fullname>-service`.

After the fix:

```
$ helm lint helm-chart/bankapp
==> Linting helm-chart/bankapp
[INFO] Chart.yaml: icon is recommended
1 chart(s) linted, 0 chart(s) failed
```

`[INFO] Chart.yaml: icon is recommended` is informational only.

### `helm template`

```
$ helm template my-bankapp helm-chart/bankapp > /tmp/rendered.yaml
$ grep -c '^kind:' /tmp/rendered.yaml
12
```

Rendered kinds:

| Kind | Count |
|---|---|
| ConfigMap | 1 |
| Deployment | 3 |
| HorizontalPodAutoscaler | 1 |
| PersistentVolumeClaim | 2 |
| Secret | 1 |
| Service | 3 |
| StorageClass | 1 |

With overrides:

```bash
helm template my-bankapp helm-chart/bankapp \
  --set bankapp.image.tag=abc1234 \
  --set bankapp.replicaCount=2 \
  --set ollama.enabled=false
```

`ollama.enabled=false` removes the Ollama Deployment, Service, PVC, `postStart` model pull and the `wait-for-ollama` init container — one boolean controls the whole component.

### Dry run

```bash
helm install my-bankapp helm-chart/bankapp \
  --dry-run=server --debug -n bankapp --create-namespace
```

---

## 7. Deploy on Kind

```bash
helm install my-bankapp helm-chart/bankapp \
  -n bankapp --create-namespace \
  --set storageClass.create=false \
  --set mysql.persistence.storageClass=standard \
  --set ollama.persistence.storageClass=standard
```

Or, using the environment file (what was actually used):

```bash
helm install my-bankapp bankapp-0.2.0.tgz \
  -f bankapp/values-dev.yaml \
  -n bankapp --create-namespace
```

Verify:

```bash
helm list -n bankapp
kubectl get all,pvc,configmap,secret -n bankapp
```

Observed immediately after install:

```
NAME                         TYPE        CLUSTER-IP      PORT(S)
service/my-bankapp-mysql     ClusterIP   10.96.138.121   3306/TCP
service/my-bankapp-ollama    ClusterIP   10.96.225.46    11434/TCP
service/my-bankapp-service   ClusterIP   10.96.101.51    8080/TCP
```

The app pod sat at `Init:0/2` and MySQL/Ollama were briefly `Pending`; this is expected on a fresh 3-node Kind cluster — MySQL must initialize its data directory and Ollama must pull `tinyllama` in `postStart` before its readiness probe passes. The HPA also needs `metrics-server`; the dev values file disables it to avoid `FailedGetResourceMetric` noise.

### Accessing the app privately

The Service intentionally stays `ClusterIP`. The `8080 → 30080` mapping in `setup-k8s/kind-config.yml` is unused because there is no NodePort Service — that is deliberate, not a mistake.

On the cluster host (use a port not already taken by Kind's port mapping):

```bash
kubectl port-forward svc/my-bankapp-service -n bankapp 18080:8080
```

From the workstation, tunnel in over SSH and browse `http://localhost:8080`:

```bash
ssh -L 8080:127.0.0.1:18080 ubuntu@<ec2-public-ip>
```

This keeps the app off the public interface; no security-group rule for 8080 is needed.

---

## 8. Raw YAML (12 files) vs one chart

| Before (`k8s/`) | After (`helm-chart/bankapp/`) |
|---|---|
| Edit 12 files for 3 environments | 3 values files, one chart |
| Base64 credentials committed | `b64enc` at render time |
| Hardcoded `gp3` breaks Kind | `storageClass.create=false` + `standard` |
| No history / rollback | `helm history`, `helm rollback` |
| Manual `kubectl apply -f` order | Helm installs in dependency order with hooks/tests |
| Image tag changed by `sed` in CI | `yq` on `values-prod.yaml` (Day 80) |

---

## 9. What was missing / fixed in this chart

1. **`NOTES.txt` referenced non-existent values** — fixed to use this chart's actual keys.
2. **`pre-install-job.yaml` deadlocked installs** (added on Day 80, removed) — see Day 80 doc for the reason and a corrected hook.
3. **`gateway.yml` / `cert-manager.yml` are not templated.** `values.yaml` has a `gateway` block, but there is no Gateway/HTTPRoute template; those remain cluster-level infrastructure managed separately.
4. **`_helpers.tpl` still defines `bankapp.serviceAccountName`** using `.Values.serviceAccount`, which is not in `values.yaml`. It is unused today, so lint passes; it must be removed or backed by values before anyone uses it.
5. **No NetworkPolicy / ResourceQuota template** — listed as a production best practice on Day 80.

**Cleanup:** `helm uninstall my-bankapp -n bankapp` and `kind delete cluster --name tws-cluster` were run as part of the Day 80 cleanup.
