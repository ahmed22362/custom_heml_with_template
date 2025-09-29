# MyApp Helm Chart

A simple Helm chart for deploying an nginx application to Kubernetes.

## Chart Information

- **Name**: myapp
- **Version**: 0.1.0
- **Type**: application
- **Description**: A Helm chart for Kubernetes

## Files Structure

```
myapp/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default configuration values
├── templates/
│   └── deployment.yaml # Kubernetes Deployment template
└── charts/            # Chart dependencies (empty)
```

## Configuration

The chart uses the following default values from `values.yaml`:

- **Replica Count**: 1
- **Resource Limits**:
  - CPU: 100m
  - Memory: 128Mi

## Template Output

When you run `helm template .`, the chart generates the following Kubernetes manifest:

```bash
$ helm template .
```

**Result:**

```yaml
---
# Source: myapp/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
          resources:
            limits:
              cpu: 100m
              memory: 128Mi
```

## Deployment Features

The generated deployment includes:

- ✅ **nginx:latest** container image
- ✅ **Port 80** exposed for HTTP traffic
- ✅ **Resource limits** for CPU and memory
- ✅ **Proper label matching** between selector and pod template
- ✅ **Configurable replica count** via values.yaml

## Usage

1. **Template the chart** (dry-run):

   ```bash
   helm template .
   ```

2. **Install the chart**:

   ```bash
   helm install myapp .
   ```

3. **Upgrade the chart**:

   ```bash
   helm upgrade myapp .
   ```

4. **Uninstall the chart**:
   ```bash
   helm uninstall myapp
   ```

## Customization

You can override default values by modifying `values.yaml` or using `--set` flags:

```bash
# Change replica count
helm install myapp . --set replicaCount=3

# Modify resource limits
helm install myapp . --set resources.limits.cpu=200m
```

---

# Lab 6 – Using Named Templates in Helm (`_helpers.tpl`)

This lab shows how to create and reuse a named template for Kubernetes resource settings (`resources:` block).

---

## **Step 1 – Setup**

```bash
cd myapp
touch templates/_helpers.tpl
```

---

## **Step 2 – Define Default Values**

Edit `values.yaml` and add default resources:

```yaml
replicaCount: 1

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 128Mi
```

## **Step 3 – Create Named Template**

Edit `templates/_helpers.tpl`:

```yaml
{{- define "myapp.containerResources" -}}
resources:
  {{- if .Values.resources.limits }}
  limits:
    {{- if .Values.resources.limits.cpu }}
    cpu: {{ .Values.resources.limits.cpu }}
    {{- end }}
    {{- if .Values.resources.limits.memory }}
    memory: {{ .Values.resources.limits.memory }}
    {{- end }}
  {{- end }}

  {{- if .Values.resources.requests }}
  requests:
    {{- if .Values.resources.requests.cpu }}
    cpu: {{ .Values.resources.requests.cpu }}
    {{- end }}
    {{- if .Values.resources.requests.memory }}
    memory: {{ .Values.resources.requests.memory }}
    {{- end }}
  {{- end }}
{{- end }}
```

## **Step 4 – Use Template in Deployment**

Edit `templates/deployment.yaml`. Inside your container spec, remove any old `resources:` line and include the helper:

```yaml
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
{{ include "myapp.containerResources" . | nindent 10 }}
```

---

## **Step 5 – Render and Verify (Default)**

Run Helm template with default values:

```bash
helm template myapp .
```

✅ Verify in the output:

- `resources:` is under your container.
- CPU/Memory values match `values.yaml`.
- Indentation is correct.

Example expected output snippet:

```yaml
resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 128Mi
```

---

## **Step 6 – Override Resources**

Create `override-resources.yaml`:

```yaml
resources:
  limits:
    memory: 256Mi # Override only memory limit
  requests:
    cpu: 75m # Override CPU request
```

Run with overrides:

```bash
helm template myapp . -f override-resources.yaml
```

✅ Verify output:

- Memory limit = `256Mi`
- CPU request = `75m`
- Default CPU limit (`100m`) still there
- Default memory request (`128Mi`) still there
