# Contoso Air Manifests

Kubernetes deployment manifests for [Contoso Air](https://github.com/pauldotyu/contoso-air), managed with [Kustomize](https://kustomize.io/).

## Repository Structure

```
base/                     # Shared resources across all environments
  kustomization.yaml
  deployment.yaml
  service.yaml
  configmap.yaml
overlays/                 # Environment-specific overrides
  dev/
    kustomization.yaml
  staging/
    kustomization.yaml
  production/
    kustomization.yaml
```

## Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/) v1.20+
- A Kubernetes cluster with access configured via `kubeconfig`

## Usage

Preview the rendered manifests for an environment:

```bash
kubectl kustomize overlays/dev
```

Apply to your cluster:

```bash
kubectl apply -k overlays/dev
```

## Customizing Overlays

Each overlay can include patches, replica overrides, image tags, and config changes specific to that environment. For example, to override replicas in staging, add a patch file to `overlays/staging/`:

```yaml
# overlays/staging/replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
```

Then reference it in the overlay's `kustomization.yaml`:

```yaml
patches:
  - path: replica-patch.yaml
```

## Contributing

1. Create a feature branch
2. Make your changes
3. Verify with `kubectl kustomize overlays/<env>`
4. Open a pull request
