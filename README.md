# E-Store Management System — Kubernetes Submission Bundle

## What this bundle contains
- `frontend/Dockerfile` — Dockerfile for frontend (React example)
- `backend/Dockerfile` — Dockerfile for backend (Node.js/Express example)
- `k8s/frontend-deployment.yaml` — Deployment + LoadBalancer Service for frontend
- `k8s/backend-deployment.yaml` — Deployment + ClusterIP Service for backend
- This `README.md` (this report) with step-by-step instructions and sample outputs

---
## Steps to build, push, and deploy

1. Build Docker images (from repository root):

   ```bash
   docker build -t <your_dockerhub_username>/estore-frontend:v1 ./frontend
   docker build -t <your_dockerhub_username>/estore-backend:v1 ./backend
   ```

2. Push images to Docker Hub (or another registry):

   ```bash
   docker push <your_dockerhub_username>/estore-frontend:v1
   docker push <your_dockerhub_username>/estore-backend:v1
   ```

3. Update image names in `k8s/*.yaml` if you used a different tag/registry.

4. Deploy to your Kubernetes cluster (ensure `kubectl` context is set):

   ```bash
   kubectl apply -f k8s/backend-deployment.yaml
   kubectl apply -f k8s/frontend-deployment.yaml
   ```

5. Verify pods and services:

   ```bash
   kubectl get pods -l app=estore-frontend
   kubectl get pods -l app=estore-backend
   kubectl get svc estore-frontend-service
   kubectl get svc estore-backend-service
   ```

---
## Example (sample) `kubectl get pods` output
(Below is a sample -- your actual pod names and READY status will differ)

```
NAME                                    READY   STATUS    RESTARTS   AGE
estore-frontend-56f7d5b8f4-abcde        1/1     Running   0          2m
estore-frontend-56f7d5b8f4-fghij        1/1     Running   0          2m
estore-frontend-56f7d5b8f4-klmno        1/1     Running   0          2m
estore-backend-6c8d7f9b7c-pqrst         1/1     Running   0          2m
estore-backend-6c8d7f9b7c-uvwxy         1/1     Running   0          2m
estore-backend-6c8d7f9b7c-z1234         1/1     Running   0          2m
```

## Example `kubectl get svc` output (sample)

```
NAME                      TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
estore-frontend-service   LoadBalancer   10.96.182.200   34.125.67.89    80:31543/TCP    3m
estore-backend-service    ClusterIP      10.96.190.101   <none>          5000/TCP        3m
```

---
## Short explanation to include in an answer sheet / report

- **Containerization:** Built frontend and backend images using Docker.
- **Scalability:** Each Deployment uses `replicas: 3` to allow horizontal scaling.
- **High availability:** Multiple replicas + Kubernetes scheduling provide HA across nodes.
- **Automation:** Kubernetes manifests let you declare desired state; you can further automate with CI/CD (GitHub Actions / GitLab CI) to build and push images and run `kubectl apply` on merge.
- **Health checks:** Readiness and liveness probes added to reduce impact of unhealthy pods.
- **Resource requests/limits:** Basic requests/limits included to help scheduler place pods.

---
## Notes / next steps (optional enhancements)
- Add Ingress + TLS instead of LoadBalancer for production readiness (centralized hostname & cert management).
- Use Kubernetes Secrets for any credentials & ConfigMaps for configuration.
- Add HorizontalPodAutoscaler to scale based on CPU/memory or custom metrics.
- Add a proper CI/CD pipeline to automate builds & deployments.

"# IN-SEM-LAB-2" 
