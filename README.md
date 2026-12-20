# CI/CD Deployment Pipeline with Automated Monitoring

<p align="center">
  <strong>Automated Flask deployment to AWS EC2 using GitHub Actions, Docker, and CloudWatch</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/Flask-Web%20App-black?logo=flask" alt="Flask" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions" alt="GitHub Actions CI/CD" />
  <img src="https://img.shields.io/badge/AWS-EC2%20%7C%20CloudWatch-orange?logo=amazonaws" alt="AWS EC2 and CloudWatch" />
</p>

## Overview

This project demonstrates an automated **Continuous Integration and Continuous Deployment (CI/CD)** workflow for a lightweight Flask web application. A push to the `main` branch triggers GitHub Actions, which connects to an AWS EC2 instance over SSH, pulls the latest source code, builds a Docker image, and replaces the running application container.

AWS CloudWatch monitors EC2 CPU utilization with a configured alarm, adding basic infrastructure monitoring to the deployment workflow.

## Key Features

- **Push-triggered deployment:** Deploy application updates automatically after a push to `main`.
- **Docker containerization:** Package the Flask application and its dependency in a reproducible container.
- **Remote deployment:** Use GitHub Actions and SSH to deploy on an AWS EC2 instance.
- **Container refresh:** Build a new image and replace the existing application container.
- **Health endpoint:** Provide a simple endpoint to check application health.
- **Cloud monitoring:** Use an AWS CloudWatch alarm to monitor EC2 CPU utilization.
- **Secret-based authentication:** Store SSH connection details in GitHub repository secrets instead of hardcoding them.

## Architecture

```mermaid
flowchart TD
    A[Developer pushes code to main] --> B[GitHub Repository]
    B --> C[GitHub Actions Workflow]
    C -->|SSH using GitHub Secrets| D[AWS EC2 Instance]
    D --> E[Pull latest source code]
    E --> F[Build Docker image]
    F --> G[Stop and remove old container]
    G --> H[Run updated Flask container]
    H --> I[Application available on port 5001]
    J[AWS CloudWatch] --> K[Monitor EC2 CPU utilization]
    K --> L[Configured alarm]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 / Flask | Lightweight web application and endpoints |
| Docker | Containerizes the application and its dependencies |
| Git / GitHub | Source control and repository hosting |
| GitHub Actions | Runs the automated deployment workflow |
| AWS EC2 | Hosts the deployed Docker container |
| AWS CloudWatch | Monitors EC2 CPU utilization with an alarm |
| SSH | Secure remote connection from the workflow to EC2 |

## Repository Structure

```text
devops-mini-project/
├── .github/
│   └── workflows/
│       └── docker-build.yml   # Push-triggered EC2 deployment
├── app.py                     # Flask routes
├── Dockerfile                 # Container build instructions
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

## Application Endpoints

| Endpoint | Description | Expected response |
|---|---|---|
| `/` | Welcome/status endpoint | JSON with status and message |
| `/health` | Health check | JSON health status; HTTP 200 |

The Flask application listens on port `5000` inside the container. The Docker run configuration maps EC2/local port `5001` to container port `5000`.

## CI/CD Deployment Workflow

The GitHub Actions workflow in `.github/workflows/docker-build.yml` runs on pushes to `main`.

1. GitHub Actions checks out the repository.
2. The workflow connects to the EC2 instance using SSH credentials stored in GitHub Secrets.
3. The deployment script clones the repository on the instance if it is not already present.
4. It pulls the latest code from `main`.
5. Docker builds an updated image.
6. The previous container is stopped and removed.
7. A new container starts with port mapping `5001:5000`.

> **Note:** This workflow replaces the running container during deployment. It is a learning/demo setup and does not implement zero-downtime rollout or automatic rollback.

## AWS CloudWatch Monitoring

CloudWatch is configured to monitor the EC2 instance's CPU utilization metric. A configured alarm can signal when resource usage crosses its threshold, helping provide visibility into instance performance.

## GitHub Secrets

Configure these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `EC2_HOST` | Public IP address or hostname of the EC2 instance |
| `EC2_USER` | SSH username for the instance |
| `EC2_SSH_KEY` | Private SSH key used for authentication |

Keep private keys and other credentials out of source code and commit history.

## Run Locally

### Prerequisites

- Git
- Docker

### 1. Clone the repository

```bash
git clone https://github.com/niv7778/devops-mini-project.git
cd devops-mini-project
```

### 2. Build the Docker image

```bash
docker build -t devops-mini-project .
```

### 3. Run the container

```bash
docker run -d --name app -p 5001:5000 devops-mini-project
```

### 4. Test the endpoints

Open these URLs in your browser or call them using curl:

```text
http://localhost:5001/
http://localhost:5001/health
```

## Deployment

After configuring the EC2 instance, GitHub Actions workflow, and required repository secrets:

1. Make a change to the application.
2. Commit and push it to the `main` branch.
3. Check the workflow run under the repository's **Actions** tab.
4. The workflow deploys the updated container to EC2.
5. Verify the application through the instance's configured address and port `5001`.

## Project Outcome

Implemented a push-triggered deployment pipeline for a Flask application using GitHub Actions, Docker, and AWS EC2, with CloudWatch CPU utilization monitoring. The project showcases hands-on experience with **CI/CD automation, containerization, cloud deployment, SSH-based remote operations, and infrastructure monitoring**.
