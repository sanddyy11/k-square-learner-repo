# Day 1 – ClaimDesk Docker Optimization and Kubernetes Deployment

## 1. Objective

The objective of this practical was to optimize the ClaimDesk Docker image, push it to AWS ECR, deploy it on AWS EKS, test the application, and understand Kubernetes self-healing and database storage behavior.

## 2. Environment

| Component | Configuration |
|---|---|
| Cloud provider | AWS |
| Region | ap-south-1 |
| AWS account | ************ |
| EKS cluster | vilas-cluster |
| EKS node group | vilas-nodegroup |
| ECR repository | dev/claimdesk |
| Application | ClaimDesk |
| Database | PostgreSQL 16 |
| Application replicas | 2 |

## 3. Docker Image Optimization

The original Docker image was approximately 1.75 GB. I optimized it using a multi-stage Docker build with Python 3.12 slim.

### Dockerfile

```dockerfile
# Stage 1: Build dependencies
FROM python:3.12-slim AS build

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# Stage 2: Production image
FROM python:3.12-slim

WORKDIR /app

COPY --from=build /install /usr/local

COPY app ./app
COPY scripts ./scripts

RUN useradd --create-home appuser

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Image size comparison

| Image | Size |
|---|---:|
| Original (`claimdesk:before`) | 1.75 GB |
| Optimized (`claimdesk:day1`) | 252 MB |
| Approximate reduction | 85.6% |

I verified the container user:

```bash
docker run --rm claimdesk:day1 whoami
```

Output:

```text
appuser
```

This confirmed that the application runs as a non-root user.

## 4. Docker Ignore Configuration

I created `.dockerignore` to exclude unnecessary files from the Docker build context.

```text
.git
tests/
k8s/
__pycache__/
*.pyc
```

## 5. Design Decisions

| Decision | Reason |
|---|---|
| Python slim instead of Alpine | Slim provides a Debian-based environment with generally better compatibility for Python packages and their dependencies. |
| Multi-stage Docker build | Keeps the final image focused on runtime dependencies and application files. |
| Copy requirements first | Allows Docker to reuse the dependency installation layer when application source code changes but requirements remain the same. |
| Non-root user | Reduces the security risk of running the application with root privileges. |
| Health check | Provides a way to check whether the application health endpoint is responding. |
| ClusterIP Service | Keeps the application Service internal to the Kubernetes cluster. |
| Port-forward | Allows local testing of the internal Service without exposing it publicly. |

## 6. Push Image to AWS ECR

I used Amazon Elastic Container Registry (ECR) to store the optimized Docker image.

Repository:

```text
************.dkr.ecr.ap-south-1.amazonaws.com/dev/claimdesk
```

Image tag:

```text
************.dkr.ecr.ap-south-1.amazonaws.com/dev/claimdesk:day1
```

The optimized image was successfully pushed to ECR with the `day1` tag.

## 7. Kubernetes Deployment on AWS EKS

I worked with these Kubernetes manifest files:

- `config.yaml` – Application and database configuration.
- `postgres.yaml` – PostgreSQL Deployment and Service.
- `app.yaml` – ClaimDesk application Deployment and Service.

I configured two application replicas and one PostgreSQL replica.

### Deployment commands

```bash
kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml

kubectl apply -f k8s/app.yaml
```

I verified the deployments and services:

```bash
kubectl get deployments
kubectl get services
kubectl get pods
```

### Pending Pod troubleshooting

Initially, some Pods remained Pending because of insufficient available Pod capacity on the EKS worker nodes.

I investigated the scheduling issue and increased the EKS node group from three to four nodes. After the additional node became available, the Pods were scheduled successfully.

Command used to inspect a Pending Pod:

```bash
kubectl describe pod <pending-pod-name>
```

**Evidence note:** The exact historical `kubectl describe pod` output was not saved in the available session records. Add the actual output or a screenshot if available. Do not present an estimated event message as captured output.

## 8. Application Testing

I accessed the internal ClaimDesk Service using port-forwarding:

```bash
kubectl port-forward svc/claimdesk 8080:80
```

I kept this command running in one terminal and used another terminal for testing.

### Health endpoint

```bash
curl http://localhost:8080/health
```

Output:

```json
{"status":"ok"}
```

### Seed sample data

I created and activated a Python virtual environment and installed `httpx`.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install httpx
```

I executed the seed script:

```bash
python scripts/seed.py http://localhost:8080
```

Four sample claims were successfully created:

1. Priya Nair – Motor
2. Arjun Mehta – Health
3. Fatima Shaikh – Property
4. Rahul Verma – Travel

I verified the records:

```bash
curl http://localhost:8080/claims
```

The API returned all four claims.

## 9. Kubernetes Self-Healing Experiments

### Experiment 1: Delete a ClaimDesk Pod

I checked the Pods:

```bash
kubectl get pods -o wide
```

I deleted one application Pod:

```bash
kubectl delete pod claimdesk-657b49fbbc-r475g
```

Kubernetes automatically created a replacement Pod.

**Observation:** The Deployment maintained the desired number of two ClaimDesk replicas. This demonstrated Kubernetes self-healing.

### Experiment 2: Delete the PostgreSQL Pod

Before deletion, the `/claims` endpoint returned four records.

I checked the original PostgreSQL Pod:

```text
postgres-5b8785d7fd-l4xrh
```

I deleted it:

```bash
kubectl delete pod postgres-5b8785d7fd-l4xrh
```

Kubernetes automatically created a replacement:

```text
postgres-5b8785d7fd-d4dng
```

The replacement Pod reached `1/1 Running` status.

I checked the claims again:

```bash
curl http://localhost:8080/claims
```

Output:

```json
[]
```

**Observation:** The four claims were lost after PostgreSQL was recreated.

The PostgreSQL Deployment used `emptyDir` storage. This storage is temporary and is associated with the lifetime of the Pod. When the original Pod was deleted, its temporary data was lost. The replacement Pod started with fresh storage.

**Learning:** Kubernetes can recreate a deleted Pod, but it does not automatically restore data stored in temporary `emptyDir` storage. PersistentVolumes and PersistentVolumeClaims are needed for durable database storage.

## 10. Final Verification

I checked the final Pod status:

```bash
kubectl get pods -o wide
```

Final observed Pods:

| Pod | Ready | Status |
|---|---|---|
| claimdesk-657b49fbbc-wz8mh | 1/1 | Running |
| claimdesk-657b49fbbc-xlbgh | 1/1 | Running |
| postgres-5b8785d7fd-d4dng | 1/1 | Running |

I checked application health again:

```bash
curl http://localhost:8080/health
```

Output:

```json
{"status":"ok"}
```

All three Pods were running, and the application health endpoint was responding successfully.

## 11. Issues and Fixes

| Issue | Fix |
|---|---|
| Original Docker image was large | Used a multi-stage build and Python slim image |
| Python command unavailable | Used `python3` |
| pip unavailable | Installed Python pip |
| System Python package installation restrictions | Created a virtual environment |
| `httpx` missing | Installed it in the virtual environment |
| Kubernetes Pods Pending | Increased EKS node group size from 3 to 4 |

## 12. Future Improvements

1. Use Kubernetes Secrets for database credentials.
2. Use PersistentVolumes and PersistentVolumeClaims for PostgreSQL data.
3. Configure readiness and liveness probes.
4. Add application and database monitoring and logging.

## 13. Cleanup

After completing testing:

- Scale the EKS node group back from four nodes to the original three-node configuration, if three was the original desired size.
- Stop the local port-forward process using `Ctrl+C`.
- Deactivate the Python virtual environment using `deactivate`.
- Keep the EKS cluster and EC2 management host unless instructed to delete them.
- Do not commit `k8s/config.yaml` or expose database credentials in GitHub.

## 14. Conclusion

I successfully optimized the ClaimDesk Docker image from 1.75 GB to 252 MB, an approximate reduction of 85.6%. I pushed the optimized image to AWS ECR and deployed the application on AWS EKS with two ClaimDesk replicas and one PostgreSQL Pod.

I tested the application health endpoint and inserted four sample claims. I then deleted an application Pod and observed Kubernetes automatically recreate it. I also deleted the PostgreSQL Pod and observed its replacement. The claims disappeared because PostgreSQL used temporary `emptyDir` storage.

This practical helped me understand Docker image optimization, AWS container deployment, Kubernetes Deployments and Services, Pod self-healing, and the importance of persistent database storage.

