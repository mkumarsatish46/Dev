# CI/CD: Build → Push Image → Deploy to Kubernetes

This repo is configured to build Docker images for frontend and backend, push to a container registry (Docker Hub or GHCR), and deploy to a Kubernetes cluster via `kubectl apply`, all from GitHub Actions.

## Repo Structure
- `backend/` Node.js Express API (port 5000)
- `frontend/` React app built and served by Nginx, proxies `/api` → `backend:5000` in-cluster
- `k8s/` Kubernetes manifests (Deployments, Services)
- `.github/workflows/cicd.yaml` GitHub Actions workflow

## Prerequisites
- Container registry account: Docker Hub or GHCR.
- A Kubernetes cluster reachable from GitHub Actions.
- A kubeconfig content (base64 not required) that works with `kubectl`.

## Required Repository Secrets
Create these repository secrets in GitHub → Settings → Secrets and variables → Actions → New repository secret.

- `REGISTRY`
  - Example (Docker Hub): `docker.io`
  - Example (GHCR): `ghcr.io`
- `REPO_NAMESPACE`
  - Docker Hub example: `your-dockerhub-username`
  - GHCR example: `ghcr.io/your-org-or-username`
- `REGISTRY_USERNAME`
  - Your registry username (Docker Hub username or GitHub username if GHCR)
- `REGISTRY_PASSWORD`
  - Your registry password or a PAT with `packages:write` scope (for GHCR)
- `KUBECONFIG`
  - The full kubeconfig file contents. The workflow writes this to `$HOME/.kube/config`.

## How it Works
1. On push to `main` (or manual dispatch), the workflow:
   - Logs into your registry.
   - Builds and pushes images:
     - Backend: `${REGISTRY}/${REPO_NAMESPACE}/fullstack-backend:{sha,latest}`
     - Frontend: `${REGISTRY}/${REPO_NAMESPACE}/fullstack-frontend:{sha,latest}`
   - Applies Kubernetes manifests in `k8s/`.
   - Sets Deployment images to the new `${sha}` tags.
   - Waits for rollout completion.

Note: Images in `k8s/*.yaml` use placeholder names, but the workflow overrides Deployments with `kubectl set image`.

## Local Development
- Backend: `npm start` in `backend/`
- Frontend: `npm start` in `frontend/`
  - CRA proxy is set to `http://localhost:5000` in `frontend/package.json` so `/api` works locally.

## Kubernetes Access
- Service types:
  - Backend: `ClusterIP` on port 5000 (internal only)
  - Frontend: `NodePort` on port 30080 (adjust as needed)
- Access the app from any cluster node: `http://<node-ip>:30080`
  - For managed clusters, consider using an Ingress and `type: ClusterIP` for frontend.

## Customization
- Namespace: If you deploy to a specific namespace, add `metadata.namespace` to all manifests and run
  `kubectl config set-context --current --namespace=<ns>` in the workflow before `kubectl apply`.
- Ingress: Replace `frontend` `Service` with an `Ingress` resource and `Service type: ClusterIP` for production.
- Image names: If you want stable names in manifests, update `k8s/*.yaml` and optionally remove the `set image` step.

## Troubleshooting
- Pods not pulling images: Ensure `REGISTRY`, `REPO_NAMESPACE`, and credentials are correct. For private registries, configure imagePullSecrets if your cluster requires it.
- Frontend cannot reach API: Confirm that `frontend` container can resolve `backend` service in the same namespace and that `/api` is proxied by Nginx. See `frontend/nginx.conf`.
- Rollout timeout: Inspect with `kubectl describe pod <pod>` and `kubectl logs`.
