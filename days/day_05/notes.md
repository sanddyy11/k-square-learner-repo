# Day 5 — ClaimDesk Managed Database, HPA and NetworkPolicy Integration

**Region:** `ap-south-2` (Hyderabad)

## Task

Today I worked on connecting the ClaimDesk application to a managed PostgreSQL database in a new AWS region. I also configured HPA to scale the application pods automatically and NetworkPolicies to control communication between pods and the database.

## Outcome

I completed the main infrastructure setup. ClaimDesk uses an image stored in ECR and runs on the Hyderabad Kubernetes cluster. The application is configured to use a private Aurora PostgreSQL database for storing claims.

I also prepared HPA and NetworkPolicies to manage scaling and network access. Passwords, AWS credentials and decoded Kubernetes Secrets are not stored in these notes.

---

## 1. Delivery Summary

| Area | What I completed |
|---|---|
| AWS Region | Created the setup in `ap-south-2` (Hyderabad). Existing Ohio region `us-east-1` was left untouched. |
| Kubernetes | Reused the existing master and worker EC2 instances with Kubernetes `v1.37.4`. |
| Database | Created Aurora PostgreSQL `17.9` using Serverless v2, with capacity from `0.5` to `4 ACU`. |
| Database access | Configured a private database with writer and reader endpoints. |
| Database security | Allowed database traffic only from the Kubernetes node security group on port `5432`. |
| Container image | Built and pushed the ClaimDesk image to ECR with tag `hyderabad-v1`. |
| Kubernetes app | Deployed ClaimDesk in the `claimdesk` namespace with 2 replicas. |
| Service | Created a ClusterIP service exposing port `80` and forwarding to port `8000`. |
| HPA | Configured CPU target of `70%`, minimum 2 replicas and maximum 4 replicas. |
| NetworkPolicies | Configured default-deny rules and specific permissions for required traffic. |
| Secrets | Stored the database connection URL in AWS Secrets Manager and synchronized it to Kubernetes. |
| Local testing | Python compile check passed, Docker build passed and pytest returned **4 passed** using local PostgreSQL. |

---

## 2. Region and Existing Infrastructure

I used a new AWS region called `ap-south-2`, which is Hyderabad.

The existing Ohio infrastructure in `us-east-1` was not changed. I reused the existing master and worker EC2 instances instead of creating new ones.

### EC2 instance details

| Role | Instance ID | Private IP | Public IP |
|---|---|---|---|
| Master | `i-073ed8b4e8688f8c1` | `172.31.29.47` | `16.113.30.50` |
| Worker | `i-0727abbec73f6b971` | `172.31.22.215` | `16.113.111.253` |

Both machines use Ubuntu 24.04.5 LTS and `c7i-flex.large` instances.

### Kubernetes version check

I used these commands to check the installed versions and container runtime:

```bash
kubeadm version -o short
kubelet --version
kubectl version --client
systemctl is-active containerd
```

Both nodes were using Kubernetes `v1.37.4`.

I also checked that swap was disabled, IP forwarding and bridge networking settings were enabled, and containerd was active.

### Network details

- VPC: `vpc-0a04b4bbaa8d13862`
- VPC CIDR: `172.31.0.0/16`
- Node security group: `sg-02fee16c8cb8b6d11`

Subnets used:

| Subnet | Availability Zone |
|---|---|
| `subnet-08d368f830886ee6e` | `ap-south-2a` |
| `subnet-08a9033a0c23ee438` | `ap-south-2b` |
| `subnet-09450ef056653285c` | `ap-south-2c` |

---

## 3. Managed Database Setup

### 3.1 Creating the database subnet group

First, I created a DB subnet group. A subnet group tells RDS which subnets and Availability Zones it can use when creating the database.

I used three subnets across three Availability Zones.

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name claimdesk-db-subnets \
  --db-subnet-group-description "ClaimDesk DB subnets across ap-south-2a/b/c" \
  --subnet-ids subnet-08d368f830886ee6e subnet-08a9033a0c23ee438 subnet-09450ef056653285c \
  --region ap-south-2
```

To verify it:

```bash
aws rds describe-db-subnet-groups \
  --db-subnet-group-name claimdesk-db-subnets \
  --region ap-south-2
```

### 3.2 Database security group

I created a separate security group for the database.

- Security group name: `claimdesk-rds-sg`
- Security group ID: `sg-0e1256149a6809142`
- Allowed port: TCP `5432`
- Source: Kubernetes node security group `sg-02fee16c8cb8b6d11`

I allowed database traffic only from the Kubernetes nodes. The database was configured without public access.

To check the security group:

```bash
aws rds describe-security-groups \
  --region ap-south-2 \
  --filters Name=group-name,Values=claimdesk-rds-sg
```

### 3.3 Creating Aurora PostgreSQL

Next, I created the Aurora PostgreSQL cluster.

Aurora is an AWS-managed database service. AWS manages much of the database infrastructure, and I can connect my application to it using its endpoint.

```bash
aws rds create-db-cluster \
  --db-cluster-identifier claimdesk-pg-cluster \
  --engine aurora-postgresql \
  --with-express-configuration \
  --enable-vpc-networking \
  --no-enable-internet-access-gateway \
  --db-subnet-group-name claimdesk-db-subnets \
  --vpc-security-group-ids sg-0e1256149a6809142 \
  --network-type IPV4 \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=4 \
  --master-username claimdesk_app \
  --backup-retention-period 1 \
  --no-deletion-protection \
  --tags Key=Project,Value=ClaimDesk \
  --region ap-south-2
```

The database password was supplied securely and was not printed or committed to GitHub.

I also created a reader instance:

```bash
aws rds create-db-instance \
  --db-instance-identifier claimdesk-pg-reader-1 \
  --db-cluster-identifier claimdesk-pg-cluster \
  --engine aurora-postgresql \
  --db-instance-class db.serverless \
  --availability-zone ap-south-2a \
  --tags Key=Project,Value=ClaimDesk \
  --region ap-south-2
```

### 3.4 Database verification

I checked the database cluster status using:

```bash
aws rds describe-db-clusters \
  --db-cluster-identifier claimdesk-pg-cluster \
  --region ap-south-2 \
  --query 'DBClusters[0].[Status,Engine,EngineVersion,VPCNetworkingEnabled,InternetAccessGatewayEnabled,Endpoint,ReaderEndpoint,Port,BackupRetentionPeriod]' \
  --output table
```

The cluster was available and showed Aurora PostgreSQL version `17.9`.

Important database details:

| Setting | Value |
|---|---|
| Cluster | `claimdesk-pg-cluster` |
| Engine | Aurora PostgreSQL |
| Version | `17.9` |
| Capacity | `0.5–4 ACU` |
| Port | `5432` |
| Public access | Disabled |
| Backup retention | 1 day |

I also checked the database instances:

```bash
aws rds describe-db-instances \
  --region ap-south-2 \
  --filters Name=db-cluster-id,Values=claimdesk-pg-cluster \
  --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus,DBInstanceClass,AvailabilityZone,PubliclyAccessible,StorageEncryptionType]' \
  --output table
```

The cluster had these instances:

| Instance | Role | Availability Zone |
|---|---|---|
| `claimdesk-pg-cluster-instance-1` | Writer | `ap-south-2c` |
| `claimdesk-pg-reader-1` | Reader | `ap-south-2a` |

Both were private and used `sse-rds` storage encryption.

The application connects to the default `postgres` database through the writer endpoint.

**Writer endpoint:**

```text
claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com
```

**Reader endpoint:**

```text
claimdesk-pg-cluster.cluster-ro-cfucuaq82hl6.ap-south-2.rds.amazonaws.com
```

---

## 4. Secrets and Application Configuration

I did not put the database password directly inside the Kubernetes Deployment or GitHub repository.

Instead, I stored the database connection URL in AWS Secrets Manager.

Secret name:

```text
claimdesk/database
```

I then copied the connection URL securely into a Kubernetes Secret named `claimdesk-db-secret`.

### Synchronizing the secret

```bash
(
  set -euo pipefail

  DATABASE_URL=$(aws secretsmanager get-secret-value \
    --secret-id claimdesk/database \
    --query SecretString \
    --output text |
    jq -er '.DATABASE_URL | select(type == "string" and length > 0)')

  printf '%s' "$DATABASE_URL" |
    kubectl -n claimdesk create secret generic claimdesk-db-secret \
      --from-file=DATABASE_URL=/dev/stdin \
      --dry-run=client -o yaml | kubectl apply -f -
)
```

After updating the Secret, I restarted the Deployment so that the application could use the updated configuration.

```bash
kubectl -n claimdesk rollout restart deployment/claimdesk

kubectl -n claimdesk rollout status deployment/claimdesk --timeout=180s
```

### Database URL format

```text
postgresql://claimdesk_app:<PASSWORD>@<RDS_WRITER_ENDPOINT>:5432/postgres?sslmode=require
```

Here, `sslmode=require` makes the database connection use SSL.

### Checking the Secret safely

I used these commands without printing the actual password:

```bash
kubectl -n claimdesk get secret claimdesk-db-secret

kubectl -n claimdesk describe secret claimdesk-db-secret
```

To check which database hostname the application was using:

```bash
kubectl -n claimdesk exec deployment/claimdesk -- python -c \
'import os; from urllib.parse import urlparse; print(urlparse(os.environ["DATABASE_URL"]).hostname)'
```

Expected hostname:

```text
claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com
```

---

## 5. Building and Publishing the Docker Image to ECR

I built the ClaimDesk Docker image and pushed it to Amazon ECR.

First, I built the image:

```bash
docker build -t claimdesk:hyderabad-v1 ./claims-app
```

Then I logged in to ECR:

```bash
aws ecr get-login-password --profile nithin --region ap-south-2 |
  docker login --username AWS --password-stdin 945752100047.dkr.ecr.ap-south-2.amazonaws.com
```

I tagged the image with the ECR repository name:

```bash
docker tag claimdesk:hyderabad-v1 \
  945752100047.dkr.ecr.ap-south-2.amazonaws.com/dev/claimdesk:hyderabad-v1
```

Then I pushed it:

```bash
docker push \
  945752100047.dkr.ecr.ap-south-2.amazonaws.com/dev/claimdesk:hyderabad-v1
```

### ECR verification

```bash
aws ecr describe-repositories \
  --profile nithin \
  --region ap-south-2 \
  --repository-names dev/claimdesk

aws ecr describe-images \
  --profile nithin \
  --region ap-south-2 \
  --repository-name dev/claimdesk \
  --image-ids imageTag=hyderabad-v1
```

Verified details:

- Repository: `dev/claimdesk`
- Image tag: `hyderabad-v1`
- Image digest: `sha256:2d4d09236ad46754155994fba07ca1738a59072637e29ef19eb05d97a752dfb7`
- Image size: `64,556,750` bytes
- Scan on push: Enabled
- Encryption: AES256
- Container user: Non-root `appuser`

---

## 6. Deploying ClaimDesk on Kubernetes

I used Kubernetes YAML files inside:

```text
claims-app/k8s/
```

The files have the following purposes:

| File | Purpose |
|---|---|
| `namespace.yaml` | Creates the `claimdesk` namespace. |
| `configmap.yaml` | Stores normal application configuration. |
| `secret-template.yaml` | Contains only a placeholder template for the Secret. |
| `deployment.yaml` | Creates and manages the application Pods. |
| `service.yaml` | Provides access to the application inside the cluster. |
| `hpa.yaml` | Configures automatic Pod scaling. |
| `network-policy.yaml` | Controls which network connections are allowed. |

### Important Deployment settings

My Deployment was configured with:

- 2 application replicas.
- Readiness and liveness probes.
- CPU and memory requests and limits.
- Non-root user with UID `10001`.
- Dropped Linux capabilities.
- `RuntimeDefault` seccomp profile.
- Preferred Pod anti-affinity.

The Service uses ClusterIP with port mapping:

```text
Service port: 80
Container port: 8000
```

### Applying the Kubernetes files

First, I created the namespace and applied the ConfigMap.

```bash
kubectl apply -f claims-app/k8s/namespace.yaml

kubectl apply -f claims-app/k8s/configmap.yaml
```

After creating the database Secret securely, I applied the Deployment and Service.

```bash
kubectl apply -f claims-app/k8s/deployment.yaml

kubectl apply -f claims-app/k8s/service.yaml
```

I checked the Deployment rollout:

```bash
kubectl rollout status deployment/claimdesk -n claimdesk --timeout=180s

kubectl get all -n claimdesk -o wide
```

### Application startup

The application calls `init_db()` during startup to initialize the database connection and required database setup.

The expected startup logs are:

```text
INFO: Started server process [1]
INFO: Waiting for application startup.
INFO: Application startup complete.
INFO: Uvicorn running on http://0.0.0.0:8000
```

---

## 7. Metrics Server and HPA

### What is HPA?

HPA stands for Horizontal Pod Autoscaler.

In simple words, HPA automatically increases or decreases the number of application Pods depending on resource usage.

For example, if many users access ClaimDesk and CPU usage becomes high, HPA can increase the number of Pods. When the load reduces, it can scale them down again.

### Installing Metrics Server

Metrics Server collects CPU and memory usage information from Kubernetes nodes and Pods.

I installed it using:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml
```

I checked whether it was running and whether metrics were available:

```bash
kubectl get deployment metrics-server -n kube-system

kubectl top nodes

kubectl top pods -n claimdesk
```

### Applying HPA

```bash
kubectl apply -f claims-app/k8s/hpa.yaml
```

I checked the HPA:

```bash
kubectl get hpa -n claimdesk

kubectl describe hpa claimdesk-hpa -n claimdesk
```

### HPA configuration

| Setting | Value |
|---|---|
| API version | `autoscaling/v2` |
| CPU target | `70%` |
| Minimum replicas | `2` |
| Maximum replicas | `4` |
| Scale-up | Immediate |
| Scale-down stabilization | `300 seconds` |

### Observing HPA

I used these commands to watch the HPA and Pods:

```bash
kubectl get hpa -n claimdesk -w

kubectl get pods -n claimdesk -w

kubectl top pods -n claimdesk
```

Expected behaviour:

1. Initially, ClaimDesk runs with 2 replicas.
2. When CPU usage goes above the configured target, HPA can increase the replica count.
3. It can scale up to a maximum of 4 replicas.
4. When the load reduces, it can scale down to 2 replicas.

### Checking the Service

I also used the following commands to get the Service IP and send requests:

```bash
SERVICE_IP=$(kubectl get svc claimdesk -n claimdesk \
  -o jsonpath='{.spec.clusterIP}')

for i in $(seq 1 10); do curl -s "http://${SERVICE_IP}/info"; echo; done
```

---

## 8. Kubernetes NetworkPolicies

### What is a NetworkPolicy?

A NetworkPolicy is used to control network communication between Pods.

In simple words, it decides which Pods can communicate with other Pods or external services.

For this project, I wanted only the required traffic to reach ClaimDesk and the database. I did not want every Pod to have unrestricted access.

### Policies created

| Policy | Purpose |
|---|---|
| `claimdesk-default-deny` | Blocks incoming and outgoing traffic by default for selected Pods in the namespace. |
| `claimdesk-allow-ingress` | Allows approved clients and node probes to access ClaimDesk on TCP 8000. |
| `claimdesk-allow-egress` | Allows DNS traffic and PostgreSQL traffic on TCP 5432 to the VPC CIDR. |
| `claimdesk-client-allow-egress` | Allows approved client Pods to access ClaimDesk on TCP 8000 and CoreDNS. |

### Important networking point

A standard Kubernetes NetworkPolicy cannot directly allow traffic based on a DNS hostname.

That is why I used the private VPC CIDR `172.31.0.0/16` for PostgreSQL traffic on port `5432`.

The RDS security group provides another important layer of protection by allowing database access only from the Kubernetes node security group.

### Applying NetworkPolicies

```bash
kubectl apply -f claims-app/k8s/network-policy.yaml
```

To check the policies:

```bash
kubectl get networkpolicy -A

kubectl get networkpolicy -n claimdesk

kubectl describe networkpolicy -n claimdesk
```

I also checked the Pods, labels and Services:

```bash
kubectl get pods -n claimdesk -o wide --show-labels

kubectl get svc -n claimdesk

kubectl get pods -n kube-system
```

### Checking application health after applying policies

```bash
CLAIM_IP=$(kubectl get pods -n claimdesk -l app=claimdesk \
  -o jsonpath='{.items[0].status.podIP}')

curl --max-time 10 "http://${CLAIM_IP}:8000/health"

curl --max-time 10 "http://${CLAIM_IP}:8000/claims"
```

### Checking DNS and database connectivity

I checked whether the application could resolve a Kubernetes DNS name:

```bash
kubectl -n claimdesk exec deployment/claimdesk -- python -c \
'import socket; print(socket.gethostbyname("kubernetes.default"))'
```

I also checked the database connection:

```bash
kubectl -n claimdesk exec deployment/claimdesk -- python -c \
'import socket; socket.create_connection(("claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com",5432),timeout=5); print("Connection successful")'
```

Expected output:

```text
Connection successful
```

### Testing an unauthorized Pod

I created a temporary Pod without the approved client label to check whether it could access the database.

```bash
RDS_HOST=claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com

kubectl -n claimdesk run unauthorized-pod \
  --image=postgres:16 --restart=Never --command -- sleep 3600

kubectl -n claimdesk wait --for=condition=Ready pod/unauthorized-pod --timeout=120s

kubectl -n claimdesk exec unauthorized-pod -- \
  pg_isready -h "$RDS_HOST" -p 5432 -t 5

kubectl -n claimdesk delete pod unauthorized-pod --ignore-not-found
```

Expected result: the unauthorized Pod should not receive a response because it is isolated by the default-deny policy.

### Testing internet access

I also checked whether ClaimDesk could connect to an external IP:

```bash
kubectl -n claimdesk exec deployment/claimdesk -- python -c \
'import socket; socket.create_connection(("1.1.1.1",443),timeout=5)'
```

Expected result: connection timeout or failure because unrestricted internet egress is not allowed.

### Expected network behaviour

| Source | Destination | Port | Expected result |
|---|---|---|---|
| Approved client Pod | ClaimDesk | 8000 | Allowed |
| Node probe | ClaimDesk | 8000 | Allowed |
| ClaimDesk | CoreDNS | 53 | Allowed |
| ClaimDesk | PostgreSQL | 5432 | Allowed |
| Unauthorized Pod | PostgreSQL | 5432 | Denied |
| ClaimDesk | Internet | 443 | Denied |
| Other isolated Pods | Other Pods | Any | Denied |

---

## 9. Application and Database Persistence Validation

After deploying the application, I used port-forwarding to access the ClaimDesk Service from my local machine.

### Port-forwarding

```bash
kubectl -n claimdesk port-forward service/claimdesk 8080:80
```

### Testing application endpoints

```bash
curl http://localhost:8080/health

curl -i --max-time 10 http://localhost:8080/ready

curl http://localhost:8080/info
```

Expected health response:

```json
{
  "status": "ok"
}
```

### Submitting sample claims

I submitted two sample claims using the POST API.

First claim:

```bash
curl -X POST http://localhost:8080/claims \
  -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Car damaged in a road accident"}'
```

Second claim:

```bash
curl -X POST http://localhost:8080/claims \
  -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-10235","customer_name":"Sandeep Vig","claim_type":"motor","amount":"145000.00","description":"Vehicle damaged in an accident"}'
```

To retrieve the claims:

```bash
curl http://localhost:8080/claims | jq
```

Expected result: both claims should be returned with `status: submitted`, with the newest claim first.

### Checking the database directly

I used the PostgreSQL client to check the database tables and number of stored claims.

```bash
sudo apt-get install -y postgresql-client
```

I read the password from Secrets Manager instead of writing it directly in the command.

```bash
RDS_HOST=claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com

PGPASSWORD=$(aws secretsmanager get-secret-value \
  --secret-id claimdesk/database --query SecretString --output text |
  jq -er '.password')

export PGPASSWORD
```

Then I connected to PostgreSQL:

```bash
psql "host=${RDS_HOST} port=5432 dbname=postgres user=claimdesk_app sslmode=require" \
  -c '\dt' -c 'SELECT COUNT(*) FROM claims;'
```

After checking, I removed the password from the environment:

```bash
unset PGPASSWORD
```

### Testing Kubernetes self-healing

Kubernetes Deployments can automatically create replacement Pods when existing Pods are deleted.

I tested this behaviour using:

```bash
kubectl -n claimdesk get pods

kubectl -n claimdesk delete pods -l app=claimdesk

kubectl -n claimdesk get pods -w
```

After the replacement Pods became ready, I checked the claims again:

```bash
curl http://localhost:8080/claims | jq
```

Expected result: the same claims should still be available because the data is stored in the managed database, not inside the application Pods.

---

## 10. Production Database Architecture Concepts

I also learned a few important database concepts during this task.

| Concept | Meaning |
|---|---|
| Vertical scaling | Increasing the CPU, memory or database capacity. |
| Multi-AZ | Keeping database infrastructure across Availability Zones to improve availability and support failover. |
| Read replicas | Using a reader instance to handle read traffic and reduce load on the writer. |
| Cross-region replica | Maintaining a database copy in another AWS region for disaster recovery. |
| Replica promotion | Promoting a replica when the primary database is unavailable or during a planned recovery. |

### Important points

- Increasing ACU capacity is one way to scale Aurora Serverless v2.
- Multi-AZ improves availability.
- The reader endpoint can be used for read traffic, but the application must explicitly route those reads to it.
- A cross-region replica needs its own networking and security configuration.
- For disaster recovery, the application connection URL may need to be updated after promoting the replica.
- This design does not provide active-active writes across regions.

---

## 11. Evidence and Verification Log

### Local verification — 18 December 2026

| Check | Result |
|---|---|
| Python compile check | Passed |
| Docker image build | Passed |
| Container user | Non-root `appuser` |
| Local PostgreSQL tests | **4 passed** |

Commands used:

```bash
python -m compileall claims-app/app claims-app/scripts claims-app/tests

docker build -t claimdesk:hyderabad-v1 ./claims-app

pytest -q
```

The pytest result against the local temporary PostgreSQL database was:

```text
4 passed
```

### AWS verification — 18 December 2026

The following infrastructure was verified:

- Both EC2 nodes were running in `ap-south-2`.
- Kubernetes packages were aligned to `v1.37.4`.
- DB subnet group `claimdesk-db-subnets` was present.
- Database security group `claimdesk-rds-sg` was present.
- Aurora cluster `claimdesk-pg-cluster` was available.
- The Aurora cluster was private and encrypted.
- Writer and reader instances were available across two Availability Zones.
- ECR repository `dev/claimdesk` was present.
- ECR image tag `hyderabad-v1` was present with the recorded digest.

The HPA, NetworkPolicy and API persistence validation commands and their expected results are included in the relevant sections above.

No database passwords, decoded Kubernetes Secret values, AWS credentials or `.env` files are included in these notes.

---

## What I Learned on Day 5

1. How to create an Aurora PostgreSQL managed database in a new AWS region.
2. How DB subnet groups and security groups control database networking.
3. How to connect a Kubernetes application to RDS using a private endpoint.
4. Why passwords should be stored in Secrets Manager instead of GitHub or YAML files.
5. How to build and push a Docker image to Amazon ECR.
6. How Kubernetes Deployments and Services run and expose an application.
7. How Metrics Server provides resource metrics to Kubernetes.
8. How HPA increases or decreases the number of Pods based on CPU usage.
9. How NetworkPolicies control communication between Pods.
10. How managed databases help preserve application data even when Pods are replaced.

**Day 5 takeaway:** I connected ClaimDesk to a private managed Aurora PostgreSQL database, published the application image to ECR, and configured Kubernetes autoscaling and network security for a more production-like setup.