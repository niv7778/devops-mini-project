# CI/CD Deployment Pipeline with Automated Monitoring

<p align="center">
  <strong>Automated deployment of a Flask web application to AWS EC2 using GitHub Actions and Docker, with CloudWatch monitoring.</strong>
</p>

## Project Overview

This project demonstrates a CI/CD pipeline that automates the deployment of a Flask web application to an AWS EC2 instance. Whenever code is pushed to the `main` branch, a GitHub Actions workflow connects to the EC2 instance over SSH, retrieves the latest repository code, builds a Docker image, and replaces the currently running application container.

AWS CloudWatch is used to monitor EC2 CPU utilization through a configured alarm.

## What the Project Does

- Runs a lightweight Flask web application with two endpoints.
- Packages the application into a Docker container.
- Uses GitHub Actions to trigger deployment when changes are pushed to `main`.
- Connects to the EC2 instance using SSH credentials stored in GitHub Secrets.
- Pulls the latest code and builds a new Docker image on EC2.
- Stops and removes the previous container, then starts the updated container.
- Monitors EC2 CPU utilization using AWS CloudWatch and a configured alarm.

## Deployment Architecture

```mermaid
flowchart TD
    A[Push code to main] --> B[GitHub Repository]
    B --> C[GitHub Actions Workflow]
    C -->|SSH with GitHub Secrets| D[AWS EC2]
    D --> E[Pull latest code]
    E --> F[Build Docker image]
    F --> G[Stop and remove existing container]
    G --> H[Run updated Flask container]
    H --> I[Application on port 5001]
    J[AWS CloudWatch] --> K[Monitor EC2 CPU utilization]
    K --> L[Configured alarm]
```

## Technologies Used

| Technology | Role in the Project |
|---|---|
| Python 3.11 | Application runtime |
| Flask | Web application and HTTP endpoints |
| Docker | Containerizes the Flask app |
| Git & GitHub | Source control and code hosting |
| GitHub Actions | Push-triggered deployment automation |
| AWS EC2 | Hosts the Docker container |
| AWS CloudWatch | EC2 CPU utilization monitoring and alarm |
| SSH | Secure connection from the workflow to EC2 |

## Repository Structure

```text
devops-mini-project/
├── .github/
│   └── workflows/
│       └── docker-build.yml   # Automated EC2 deployment workflow
├── app.py                     # Flask application and routes
├── Dockerfile                 # Docker image configuration
├── requirements.txt            # Flask dependency
└── README.md                   # Project documentation
```

## Flask Application

The app defines two routes:

| Endpoint | Purpose | Response |
|---|---|---|
| `/` | Returns a simple application status and welcome message | JSON |
| `/health` | Reports the application health status | JSON with HTTP 200 |

The Flask app listens on port `5000` inside the container. Docker maps host port `5001` to container port `5000`.

## CI/CD Workflow

The workflow is defined in `.github/workflows/docker-build.yml` and runs when code is pushed to the `main` branch.

1. GitHub Actions starts a workflow run on the push.
2. The workflow connects to the EC2 instance using the SSH action and repository secrets.
3. It clones the repository to the instance if it does not already exist.
4. It pulls the latest code from `main`.
5. Docker builds the application image.
6. The currently running `app` container is stopped and removed.
7. A new container is launched using the updated image, with port mapping `5001:5000`.

## AWS CloudWatch Monitoring

AWS CloudWatch monitors the EC2 instance's CPU utilization metric. A configured alarm provides an alert when the metric crosses its set threshold.

## GitHub Actions Secrets

The deployment workflow expects these repository secrets:

| Secret | Description |
|---|---|
| `EC2_HOST` | EC2 public IP address or hostname |
| `EC2_USER` | SSH login username for EC2 |
| `EC2_SSH_KEY` | SSH private key used by the workflow |

Secrets are stored in the repository's **Settings → Secrets and variables → Actions** section rather than directly in the workflow file.

## Run the Application Locally

### Prerequisites
- Python 3.11
- pip

### 1. Clone the repository

```bash
git clone https://github.com/niv7778/devops-mini-project.git
cd devops-mini-project
```

### 2. Install the dependency

```bash
pip install -r requirements.txt
```

### 3. Start the Flask app

```bash
python app.py
```

### 4. Open the endpoints

- http://localhost:5000/
- http://localhost:5000/health

## Run with Docker

### Build the image

```bash
docker build -t devops-mini-project .
```

### Start the container

```bash
docker run -d --name app -p 5001:5000 devops-mini-project
```

### Test the endpoints

- http://localhost:5001/
- http://localhost:5001/health

## Deploy to EC2

Once the EC2 instance, GitHub Actions workflow, and required repository secrets are configured:

1. Commit and push an application change to `main`.
2. Open the repository's **Actions** tab and check the workflow run.
3. The workflow deploys the updated container to EC2.
4. Access the application using the EC2 host and port `5001`.

## Project Screenshots

These screenshots show the Flask endpoints, a successful local Docker image build, the Docker build details, a running container, and GitHub Actions workflow history. Screenshots 4 and 5 are two uploads of the same Docker build details screen.

### 1. Flask Application — Root Endpoint

![Flask root endpoint](docs/images/screenshot_1.png)

### 2. Flask Application — Health Endpoint

![Flask health endpoint](docs/images/screenshot_2.png)

### 3. Docker Desktop — Completed Image Build

![Docker Desktop completed image build](docs/images/screenshot_3.png)

### 4. Docker Desktop — Build Timing and Dependency Details

![Docker build timing and dependency details](docs/images/screenshot_4.png)

### 5. Docker Desktop — Duplicate Build Details Screenshot

![Duplicate Docker build details screenshot](docs/images/screenshot_5.png)

### 6. Docker Desktop — Running Container and Port Mapping

![Docker Desktop running container](docs/images/screenshot_6.png)

### 7. GitHub Actions — Workflow Run History

![GitHub Actions workflow history](docs/images/screenshot_7.png)

The workflow history screenshot includes both successful and failed runs; it is evidence of run history, not a claim that every run passed.

## Project Summary

A push-triggered CI/CD deployment pipeline for a Flask application, using GitHub Actions, SSH, Docker, and AWS EC2, with EC2 CPU utilization monitoring through CloudWatch.
