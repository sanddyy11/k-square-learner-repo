Day 4 -- ClaimDesk Production Configuration
What I did today
Today I worked on the ClaimDesk application and practised how to manage
an application using Docker and Kubernetes on AWS.

I built two Docker image versions, deployed the application on my EKS
cluster, tested the APIs, updated the application, rolled it back,
changed the number of replicas, and checked how Kubernetes recovers when
a Pod or container stops.

I have written the steps below in the same order I followed during the
assignment.
Environment
- Cloud platform: AWS
- Region: ap-south-1
- EKS cluster: claimdesk-dev
- Node group: claimdesk-workers
- Docker Hub repository: sandyy7711/claimdesk
- Application: ClaimDesk
- Application port: 8000
Task 1 -- Build and push Docker images
First, I built the ClaimDesk Docker images and used two tags:
- v1 -- original application version.
- v2 -- updated application version.
In v2, I changed the GET /claims response so that the claim
description is displayed in lowercase.

From the claims-app directory, the build and push commands were:
# Build and push v1
docker build -t sandyy7711/claimdesk:v1 .
docker push sandyy7711/claimdesk:v1

# Build and push v2 after making the application code change
docker build -t sandyy7711/claimdesk:v2 .
docker push sandyy7711/claimdesk:v2

# Check the local images
docker images | grep claimdesk
I also checked Docker Hub to confirm that the image tags were available.

What I learned: Docker packages the application and its dependencies
into an image. Tags such as v1 and v2 help me identify different
application versions.
Task 2 -- Deploy ClaimDesk on Kubernetes
I used Amazon EKS to run the application. Before deploying the
application, I applied the Kubernetes configuration files in this order:
kubectl apply -f k8s/config.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/app.yaml
These files created the following resources:
- ConfigMap: Stores normal application settings, such as
  APP_ENV.
- Secret: Supplies the database connection details and PostgreSQL
  password.
- PostgreSQL Deployment and Service: Runs the database and makes
  it reachable inside the cluster.
- ClaimDesk Deployment: Creates and manages the application Pods.
- ClaimDesk Service: Gives the application a stable way to be
  accessed inside Kubernetes.
I checked the Pods and resources using:
kubectl get pods
kubectl get configmap,secret,services
The ClaimDesk Pods and PostgreSQL Pod were running.

What I learned: Kubernetes uses Deployments to manage Pods, Services
to provide stable access, ConfigMaps for normal settings, and Secrets
for sensitive configuration.
Task 3 -- Test the application APIs
Before running the API tests, I started port-forwarding from the
ClaimDesk Service to my local port 8080:
kubectl port-forward svc/claimdesk 8080:80
I kept this command running in one terminal and used another terminal
for the curl commands.
1. Health check
I checked whether the application was responding:
curl http://localhost:8080/health
The application returned:
{"status":"ok"}
2. Create a claim using POST
I sent a sample claim with the required JSON data:
curl -i -X POST http://localhost:8080/claims \
  -H "Content-Type: application/json" \
  -d '{"policy_number":"MM-K8S-1001","customer_name":"Arjun Mehta","claim_type":"motor","amount":45000,"description":"Car driving damaged"}'
The application returned a successful 201 Created response with the
claim details.
3. View claims using GET
I checked the saved claim:
curl http://localhost:8080/claims
In v1, the description was displayed with its original uppercase and
lowercase letters:

Car driving damaged

What I learned: I used the health endpoint to check whether the
application was responding. POST helped me create a claim, and GET
helped me view the saved claim.
Task 4 -- Rolling update from v1 to v2
After testing v1, I updated the Deployment to use the v2 image:
kubectl set image deployment/claimdesk claimdesk=sandyy7711/claimdesk:v2
I checked whether the update completed:
kubectl rollout status deployment/claimdesk
After the rollout, I called the GET API again:
curl http://localhost:8080/claims
The description was now displayed in lowercase:

car driving damaged

The existing claim was still available after the update.

What I learned: A rolling update allows Kubernetes to replace the
old application Pods with new Pods running the updated image.
Task 5 -- Rollback from v2 to v1
I checked the Deployment history:
kubectl rollout history deployment/claimdesk
Then I rolled back to the previous version:
kubectl rollout undo deployment/claimdesk
kubectl rollout status deployment/claimdesk
After the rollback, I checked the GET API:
curl http://localhost:8080/claims
The description returned to its original format:

Car driving damaged

What I learned: Rollback helps me return to a previous working
application version if I need to undo an update.
Warning I saw during rollback
When I ran the rollback command, Kubernetes displayed a warning that the
Deployment's last-applied-configuration annotation was not updated.

I understood that kubectl rollout undo changes the live Deployment,
but it does not automatically update the original YAML file or its
last-applied annotation. So, the YAML file and the live cluster
configuration can become different. I should check the image in the YAML
file before applying it again, because a later kubectl apply could
change the Deployment back to the image written in that file.
Task 6 -- Scale the application
I practised changing the number of ClaimDesk replicas.
Scale up to 5 replicas
kubectl scale deployment claimdesk --replicas=5
kubectl get pods
I checked that five ClaimDesk Pods were running.
Scale down to 1 replica
kubectl scale deployment claimdesk --replicas=1
kubectl get pods
I checked that one ClaimDesk Pod was running.
Scale back up to 3 replicas
kubectl scale deployment claimdesk --replicas=3
kubectl get pods
I checked that three ClaimDesk Pods were running. PostgreSQL continued
running during these scaling tests.

What I learned: Scaling changes how many copies of the application
are running. Kubernetes tries to maintain the replica count I specify.
Task 7 -- Test Kubernetes self-healing
I tested what happens when a Pod is deleted and when a container stops.
1. Delete a Pod and check its replacement
First, I listed the ClaimDesk Pods:
kubectl get pods -l app=claimdesk
I deleted one of the ClaimDesk Pods:
kubectl delete pod POD_NAME
I replaced POD_NAME with the actual Pod name. Then I checked the Pods
again:
kubectl get pods -l app=claimdesk
Kubernetes created a new Pod to bring the Deployment back to the desired
number of replicas.
2. Stop a container and check its restart
I forwarded a local port directly to one ClaimDesk Pod. I replaced
POD_NAME with the Pod I wanted to test:
kubectl port-forward pod/POD_NAME 8081:8000
I kept the port-forward terminal open. In another terminal, I called the
demo crash endpoint:
curl -i -X POST http://localhost:8081/admin/crash
The request returned curl: (52) Empty reply from server. This happened
because the demo endpoint deliberately stopped the application process.

I checked the Pods and the restart count:
kubectl get pods -l app=claimdesk
kubectl get pod POD_NAME
The container restarted, and I saw the restart count increase to 1.

What I learned: When I deleted a Pod, Kubernetes created a
replacement Pod. When the application process stopped inside a Pod,
Kubernetes restarted the container.
Important commands I practised
# Docker images
docker images | grep claimdesk

# Apply Kubernetes configuration
kubectl apply -f k8s/config.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/app.yaml

# Check Pods and resources
kubectl get pods
kubectl get configmap,secret,services

# Access the application locally
kubectl port-forward svc/claimdesk 8080:80

# Test APIs
curl http://localhost:8080/health
curl -i -X POST http://localhost:8080/claims \
  -H "Content-Type: application/json" \
  -d '{"policy_number":"MM-K8S-1001","customer_name":"Arjun Mehta","claim_type":"motor","amount":45000,"description":"Car driving damaged"}'
curl http://localhost:8080/claims

# Update to v2 and check rollout
kubectl set image deployment/claimdesk claimdesk=sandyy7711/claimdesk:v2
kubectl rollout status deployment/claimdesk

# Check history and roll back
kubectl rollout history deployment/claimdesk
kubectl rollout undo deployment/claimdesk
kubectl rollout status deployment/claimdesk

# Scale replicas
kubectl scale deployment claimdesk --replicas=5
kubectl scale deployment claimdesk --replicas=1
kubectl scale deployment claimdesk --replicas=3

# Test Pod replacement
kubectl get pods -l app=claimdesk
kubectl delete pod POD_NAME

# Test container restart
kubectl port-forward pod/POD_NAME 8081:8000
curl -i -X POST http://localhost:8081/admin/crash
kubectl get pod POD_NAME
Screenshot evidence
I prepared screenshots to show the work I completed:
1. Docker Hub page showing the v1 and v2 tags.
2. Docker images showing v1 and v2.
3. Kubernetes Pods showing ClaimDesk and PostgreSQL running.
4. ConfigMap, Secret, and Services.
5. Health check response.
6. Successful POST request to create a claim.
7. GET request showing the claim in v1.
8. Command to update the image to v2.
9. Successful rolling update.
10. GET response showing the lowercase description in v2.
11. Rollout history showing the revisions.
12. Rollback command and successful rollout.
13. GET response showing the original description after rollback.
14. Five ClaimDesk replicas.
15. One ClaimDesk replica.
16. Three ClaimDesk replicas.
17. Pod deletion command.
18. New replacement Pod running.
19. Pod showing an increased container restart count.
Things I need to be careful about
- If curl cannot connect to port 8080, I should check whether the
  Service port-forward is still running.
- I should wait for Pods to become ready before testing the
  application.
- The PostgreSQL setup in this exercise uses emptyDir storage. It is
  temporary, so deleting or replacing the PostgreSQL Pod can cause the
  sample database data to be lost.
- I should not display passwords or Secret values in screenshots or
  commit real credentials to GitHub.
- I should mask my AWS account ID in screenshots before sharing them.
- After I finish collecting evidence, I should clean up the AWS
  resources that I no longer need so that I do not keep paying for
  them.
Final outcome
By completing this assignment, I practised building and pushing Docker
images, deploying ClaimDesk on Amazon EKS, configuring the application
and database, testing APIs, performing a rolling update, rolling back to
an earlier version, scaling replicas, and testing Kubernetes
self-healing.

The main thing I understood is that Kubernetes helps me manage an
application after deployment. It can maintain the required number of
Pods, update application versions, roll back changes, and restart failed
containers.