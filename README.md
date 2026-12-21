# CloudDeploy — Automated CI/CD Pipeline on AWS

## Project Overview

CloudDeploy is a containerized web application deployed on AWS EC2 using an automated CI/CD pipeline.

The project demonstrates how GitHub Actions, Docker, Docker Hub, and AWS EC2 work together to automate application building, image publishing, and deployment.

## Architecture

```text
Developer
   |
   | Git Push
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   | Build Docker Image
   v
Docker Hub
   |
   | Pull Latest Image
   v
AWS EC2
   |
   v
Docker Container
   |
   v
CloudDeploy Website
```

## Technologies Used

- AWS EC2 — Cloud hosting
- Docker — Application containerization
- Docker Hub — Container image registry
- GitHub — Source code management
- GitHub Actions — CI/CD automation
- Linux Ubuntu — EC2 operating system
- Nginx — Web server
- HTML and CSS — Frontend development

## Project Features

- Containerized static web application.
- Automated Docker image building.
- Automatic image publishing to Docker Hub.
- GitHub self-hosted runner hosted on AWS EC2.
- Automatic deployment whenever code is pushed to the main branch.
- Docker container restart policy for availability.

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions triggers the pipeline.
3. Docker image is built using the Dockerfile.
4. Image is pushed to Docker Hub with the latest tag.
5. Self-hosted runner on AWS EC2 receives the deployment job.
6. EC2 pulls the latest Docker image.
7. Existing container is replaced.
8. Updated application starts automatically.

## Docker Commands

Build the image:

```bash
docker build -t clouddeploy-app:v1 .
```

Run locally:

```bash
docker run -d --name clouddeploy-container -p 8080:80 clouddeploy-app:v1
```

Pull the published image:

```bash
docker pull sakshi0813/clouddeploy-app:latest
```

## Repository Links

- GitHub: https://github.com/sakshi3056/aws-ec2-docker-cicd
- Docker Hub: https://hub.docker.com/r/sakshi0813/clouddeploy-app

## Screenshots

Project screenshots are available in the `screenshots/` directory.

1. GitHub Actions pipeline success
2. Docker Hub image repository
3. AWS EC2 instance
4. Running Docker container
5. Deployed CloudDeploy website

## Learning Outcomes

- Practical experience with Docker containerization.
- Understanding CI/CD pipeline automation.
- Deploying applications on AWS EC2.
- Configuring GitHub self-hosted runners.
- Managing Docker images through Docker Hub.
- Automating cloud application deployments.

## Author

**Sakshi Dabhade**

B.Sc. Computer Science — Cloud Computing

Project: CloudDeploy — Automated CI/CD Pipeline on AWS