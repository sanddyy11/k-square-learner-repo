# Day 1 – ClaimDesk Docker Optimization and Kubernetes Deployment

## 1. Objective

The objective of Day 1 was to optimize the ClaimDesk Docker image, push it to AWS ECR, deploy the application on AWS EKS, and understand Kubernetes self-healing and temporary database storage.

## 2. Environment

| Component | Details |
|---|---|
| Cloud Provider | AWS |
| Region | ap-south-1 |
| EKS Cluster | vilas-cluster |
| Node Group | vilas-nodegroup |
| ECR Repository | dev/claimdesk |
| Application | ClaimDesk |
| Database | PostgreSQL 16 |

## 3. Docker Image Optimization

I created a multi-stage Dockerfile using Python 3.12 slim.

The Dockerfile includes:
- Multi-stage build to reduce image size.
- Non-root user (`appuser`) for security.
- Health check for application monitoring.
- Production application startup using Uvicorn.

### Image size comparison

| Image | Size |
|---|---:|
| Original image (`claimdesk:before`) | 1.75 GB |
| Optimized image (`claimdesk:day1`) | 252 MB |
| Approximate reduction | 85.6% |

I verified the non-root user using:

`docker run --rm claimdesk:day1 whoami`

Output: `appuser`

## 4. AWS ECR Push

I tagged and pushed the optimized image to AWS ECR.

Image:

`218558211483.dkr.ecr.ap-south-1.amazonaws.com/dev/claimdesk:day1`

The image was successfully pushed to the ECR repository.

## 5. Kubernetes Deployment

I configured the Kubernetes manifests:
- `config.yaml`
- `postgres.yaml`
- `app.yaml`

The ClaimDesk Deployment was configured with two replicas.

I deployed the application and PostgreSQL using:

`kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml`

`kubectl apply -f k8s/app.yaml`

### Final Pod status

| Pod | Ready | Status |
|---|---|---|
| claimdesk-657b49fbbc-wz8mh | 1/1 | Running |
| claimdesk-657b49fbbc-xlbgh | 1/1 | Running |
| postgres-5b8785d7fd-d4dng | 1/1 | Running |

All three Pods were running successfully.

## 6. Application Testing

I used Kubernetes port-forwarding to access the application:

`kubectl port-forward svc/claimdesk 8080:80`

### Health endpoint

Command:

`curl http://localhost:8080/health`

Output:

`{"status":"ok"}`

### Claims endpoint

I executed the seed script and successfully inserted four sample claims.

Before deleting PostgreSQL, `/claims` returned four records:
1. Priya Nair – Motor
2. Arjun Mehta – Health
3. Fatima Shaikh – Property
4. Rahul Verma – Travel

## 7. Kubernetes Self-Healing Experiment

I deleted one ClaimDesk Pod using:

`kubectl delete pod claimdesk-657b49fbbc-r475g`

Kubernetes automatically created a replacement Pod.

This demonstrated that a Deployment maintains the required number of application replicas.

The `kubectl get pods -o wide` command also showed the worker node on which each Pod was running.

### PostgreSQL Pod Deletion Experiment

Before deletion:
- PostgreSQL Pod was running.
- `/claims` returned four records.

I deleted the PostgreSQL Pod:

`kubectl delete pod postgres-5b8785d7fd-l4xrh`

Kubernetes automatically created a replacement:

`postgres-5b8785d7fd-d4dng`

The replacement Pod reached `1/1 Running` status.

After recreation, I executed:

`curl http://localhost:8080/claims`

Output:

`[]`

### Observation

The claims disappeared because PostgreSQL was configured with `emptyDir` storage.

When the original PostgreSQL Pod was deleted, its temporary storage was lost. The replacement Pod started with a fresh, empty storage directory.

**Conclusion:** Kubernetes can recreate deleted Pods automatically, but temporary storage does not preserve database data across Pod replacement.

## 8. Issues and Fixes

| Issue | Solution |
|---|---|
| Original Docker image was large | Used a multi-stage Docker build |
| Python command unavailable | Used `python3` |
| pip was unavailable | Installed Python pip |
| System Python package installation issue | Created a virtual environment |
| `httpx` package missing | Installed it inside the virtual environment |
| Kubernetes Pods were Pending | Increased the EKS node group from 3 to 4 nodes |

## 9. Improvements for the Future

The following improvements can make the application more production-ready:

1. **Kubernetes Secrets:** Store database credentials securely instead of exposing them in configuration files.
2. **PersistentVolume and PersistentVolumeClaim:** Preserve PostgreSQL data even when its Pod is recreated.
3. **Readiness and Liveness Probes:** Improve application health monitoring and traffic management.
4. **Monitoring:** Add monitoring and logging for application and database health.

## 10. Key Learnings

- How multi-stage Docker builds reduce image size.
- Why applications should run as non-root users.
- How to push Docker images to AWS ECR.
- How to deploy applications using Kubernetes Deployments and Services.
- How Kubernetes automatically replaces failed or deleted Pods.
- How temporary storage behaves when a Pod is deleted.
- Why persistent storage is important for databases.

## 11. Conclusion

I successfully completed the Day 1 ClaimDesk Docker and Kubernetes tasks.

I optimized the Docker image from 1.75 GB to 252 MB, pushed it to AWS ECR, deployed the application on AWS EKS, and verified its health.

I also tested Kubernetes self-healing by deleting an application Pod and the PostgreSQL Pod. Kubernetes recreated both Pods automatically. However, the PostgreSQL deletion experiment showed that data stored using `emptyDir` is lost when the Pod is replaced.

This practical exercise helped me understand Docker optimization, AWS container deployment, Kubernetes self-healing, and database storage persistence.