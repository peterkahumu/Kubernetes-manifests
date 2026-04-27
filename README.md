# Kubernetes Learning Workspace

This repository is a hands-on Kubernetes learning workspace. It contains:

- Small, focused Kubernetes manifest examples (pods, deployments, services, and stateful workloads)
- A simple containerized static site example

## Repository layout

| Path | Purpose |
| --- | --- |
| `kubernetes-objects/` | Practice manifests for core Kubernetes objects (Pod, Deployment, Service). Many files are iterative attempts created during learning. |
| `stateful-applications/` | Stateful workload examples for MySQL using PersistentVolume, PersistentVolumeClaim, Service, and Deployment. |
| `container-orchestration/` | Basic Docker + NGINX example that serves `index.html`. |

## Prerequisites

- Docker (for `container-orchestration/`)
- Kubernetes cluster (for example: Minikube, Kind, k3d, or a cloud cluster)
- `kubectl`

Optional (for specific subprojects):

- `terraform` for local IaC experimentation if needed

## Quick start

### 1. Run the container example

```bash
cd container-orchestration
docker build -t portfolio-nginx:local .
docker run --rm -p 8080:80 portfolio-nginx:local
```

Open http://localhost:8080.

### 2. Apply sample Kubernetes manifests

From the repository root:

```bash
kubectl apply -f kubernetes-objects/deployment.yaml
kubectl get pods,svc
```

Try another example:

```bash
kubectl apply -f kubernetes-objects/deployment-echo-server.yaml
kubectl get deployments,svc
```

Clean up:

```bash
kubectl delete -f kubernetes-objects/deployment-echo-server.yaml
kubectl delete -f kubernetes-objects/deployment.yaml
```

### 3. Apply stateful MySQL example

```bash
kubectl apply -f stateful-applications/mysql-deployment.yaml
kubectl get pv,pvc,pods,svc
```

Clean up:

```bash
kubectl delete -f stateful-applications/mysql-deployment.yaml
```

## Notes on manifest quality

- Files in `kubernetes-objects/` are learning artifacts and may include typo-level issues or non-production defaults.
- Before using a manifest in a real environment, validate it first:

```bash
kubectl apply --dry-run=client -f <manifest.yaml>
```

## License

This repository includes a top-level [License](LICENSE) file.
