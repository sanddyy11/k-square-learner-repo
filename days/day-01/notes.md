# Day 1 – ClaimDesk Docker Setup and Optimization

## 1. Introduction

Today I worked on the ClaimDesk project. The main goal was to run the application using Docker and make the Docker image smaller and more suitable for production.

## 2. Creating the EC2 Instance

- First, I created an Ubuntu EC2 instance in AWS.
- I connected to the EC2 instance using the AWS console.
- After connecting, I cloned the project repository from GitHub.
- Then I entered the `claims-app` folder.

Commands used:

```bash
git clone https://github.com/sanddyy11/k-square-learner-repo.git
cd k-square-learner-repo/claims-app
```

## 3. Building the Original Docker Image

- First, I checked the existing Dockerfile.
- I built the Docker image using the original Dockerfile.
- Then I checked the image size using `docker images`.

Commands:

```bash
docker build -t claimdesk:before .
docker images
```

The original Docker image size was **1.75 GB**.

## 4. Optimizing the Dockerfile

After building the original image, I modified the Dockerfile to reduce its size and improve security.

I made the following changes:

- Changed the Python base image from `python:3.12` to `python:3.12-slim`.
- Used a multi-stage build to separate dependency installation from the final application image.
- Copied only the required application files.
- Created a new user called `appuser`.
- Configured the application to run using a non-root user.
- Added port 8000.
- Added a health check to check whether the application is running properly.

## 5. Creating the .dockerignore File

I created a `.dockerignore` file to avoid copying unnecessary files into the Docker image.

I added:

```text
.git
tests/
k8s/
__pycache__/
*.pyc
```

This helps to keep unnecessary files out of the Docker build context.

## 6. Building the Optimized Docker Image

After modifying the Dockerfile, I built the optimized image.

```bash
docker build -t claimdesk:day1 .
```

Then I checked the image size:

```bash
docker images
```

The optimized Docker image size was **252 MB**.

## 7. Checking the Non-Root User

I ran the following command to check whether the container was running as a non-root user.

```bash
docker run --rm claimdesk:day1 whoami
```

The output was:

```text
appuser
```

This confirmed that the container was running as `appuser` instead of `root`.

## 8. Comparing the Image Sizes

| Image | Size |
|---|---:|
| Original image | 1.75 GB |
| Optimized image | 252 MB |

After optimization, the image size was reduced by approximately **85.6%**.

## 9. Pushing the Image to Docker Hub

After building the optimized image, I logged in to Docker Hub.

```bash
docker login
```

Then I tagged the image with my Docker Hub repository name.

```bash
docker tag claimdesk:day1 sandy57/claimdesk:day1
```

Finally, I pushed the image to Docker Hub.

```bash
docker push sandy57/claimdesk:day1
```

## 10. Pushing the Notes to GitHub

I created this `notes.md` file to document all the steps I followed during the task.

I also added and pushed my changes to GitHub.

```bash
git add notes.md Dockerfile .dockerignore
git commit -m "Add Day 1 Docker task notes"
git push origin main
```

## 11. What I Learned

Through this task, I learned:

- How to create and connect to an AWS EC2 instance.
- How to clone a GitHub repository into a Linux VM.
- How to build Docker images.
- How to reduce Docker image size using multi-stage builds.
- How to use `.dockerignore`.
- How to run a container using a non-root user.
- How to add a Docker health check.
- How to tag and push Docker images to Docker Hub.

## 12. Pending Work from the Official Assignment

The original assignment asks us to use Google Cloud VM, GKE, and Google Artifact Registry.

I completed my current work using AWS EC2 and Docker Hub. So I still need to complete the Google Cloud setup and push the image to Google Artifact Registry to finish all the official assignment requirements.