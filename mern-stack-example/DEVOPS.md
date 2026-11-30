# MERN app: Docker, Kubernetes and Helm

I took MongoDB's MERN employee-records example (React + Vite frontend, Express API, MongoDB Atlas) and containerised it, ran it with Docker Compose, then deployed it to a local **Minikube** cluster with plain manifests and a Helm chart. The application code is MongoDB's (see [README.md](README.md) and [LICENSE](LICENSE)). The files below are my work.

## What I added

| Path | What it is |
|---|---|
| `mern/server/Dockerfile` | Node 22 image for the Express API on port 5050 |
| `mern/client/Dockerfile` | Node 22 image running the Vite server on port 5173 |
| `mern/Docker-compose.yaml` | Builds and runs both containers; frontend starts after the backend |
| `mern/client/vite.config.js` | Proxies `/record` API calls to the backend's Kubernetes Service (`mern-backend-service:5050`) |
| `mern/k8s/` | Raw Kubernetes manifests (below) |
| `mern/mern-chart/` | Helm chart for the app (below) |

## Architecture on Kubernetes

```mermaid
flowchart LR
    B[Browser] --> I[NGINX Ingress]
    I -->|/| FS[frontend Service<br/>NodePort 5173]
    I -->|/backend/...| BS[backend Service<br/>ClusterIP 5050]
    FS --> FP[frontend Pod<br/>Vite]
    FP -->|/record proxy| BS
    BS --> BP[backend Pods<br/>2–5 replicas, HPA on CPU]
    BP --> DB[(MongoDB Atlas)]
```

## Kubernetes manifests (`mern/k8s/`)

**Application**
- `backend-deployment.yaml`: 3 replicas with CPU and memory requests and limits, plus startup, readiness and liveness probes on `/record/`.
- `backend-hpa.yaml`: HorizontalPodAutoscaler (`autoscaling/v2`) that scales the backend between 2 and 5 pods at 50% average CPU.
- `backend-service.yaml` (ClusterIP) and `frontend-service.yaml` (NodePort).
- `ingress.yaml`: NGINX Ingress. `/` goes to the frontend; `/backend/...` is rewritten to the API.
- `namespaces.yaml`: `development` and `production` namespaces.

**Practice objects for core Kubernetes concepts**
- RBAC: a `pod-reader` Role and ClusterRole (get/list pods), bound to a `test-app` ServiceAccount.
- Workloads: a Job, a Job that fails on purpose (`backoffLimit: 3`) to watch retries, a CronJob (every minute, `concurrencyPolicy: Forbid`), and a DaemonSet.
- Storage: a `hostPath` PersistentVolume with a matching PVC, and StatefulSets, one of them using `volumeClaimTemplates` for per-pod storage.

## Helm chart (`mern/mern-chart/`)

Templates for the backend Deployment, Service and HPA, the frontend Deployment and Service, and the Ingress. Everything is driven by `values.yaml`: replicas, image repository and tag, pull policy, service type and ports, resources, HPA on/off and limits, and the ingress class.

```bash
helm lint mern/mern-chart
helm install mern mern/mern-chart
helm upgrade mern mern/mern-chart --set backend.replicas=2
```

## Running it

**Docker Compose**

```bash
cd mern
cp server/config.env.example server/config.env   # add your Atlas connection string
docker compose -f Docker-compose.yaml up --build
```

**Minikube**

```bash
minikube start
minikube addons enable ingress
minikube addons enable metrics-server            # needed for the HPA
eval $(minikube docker-env)                      # build images inside Minikube
docker build -t mern-backend:latest mern/server
docker build -t mern-frontend:v2 mern/client
kubectl apply -f mern/k8s/                       # or: helm install mern mern/mern-chart
kubectl get pods,svc,ingress,hpa
```

The images are built locally, so the manifests use `imagePullPolicy: Never`.

## Known limitations and next steps

These are the honest gaps, in priority order:

1. **The Atlas connection string ends up inside the backend image.** There is no `.dockerignore`, so `COPY . .` copies `server/config.env` (and `node_modules`) into the image. It's harmless while images stay local to Minikube, but the image must never be pushed to a registry in this state. Fix: add `.dockerignore` files and pass `ATLAS_URI` from a Kubernetes Secret as an environment variable.
2. **The frontend container runs the Vite dev server.** A production image would `npm run build` and serve the static files from NGINX in a multi-stage build.
3. **The Compose setup can't reach the API through the Vite proxy.** The proxy targets the Kubernetes Service name `mern-backend-service`, which doesn't exist in Compose (that service is called `backend`). Making the proxy target configurable would fix both setups.
4. **Images use the `latest` / `v2` tags and `node:22`.** Pinned versions and a smaller base image (`node:22-alpine`) would make builds reproducible and smaller.
5. **No CI for the images or manifests.** Next step: a GitHub Actions workflow that builds the images and runs `helm lint` on every push.
