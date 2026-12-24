# Coworking Space Service
## Udacity Cloud DevOps Training Project

### 1. Project Overview

This project demonstrates the containerization, automated building, deployment, and monitoring of the Udacity Coworking Space analytics microservice using AWS and Kubernetes.

The application uses Python Flask and PostgreSQL to provide analytics data, with the infrastructure deployed on Amazon EKS in the `us-east-1` region.

The project was completed using VS Code and AWS Learner Lab without installing Docker Desktop, as Docker images were built remotely through AWS CodeBuild.

### 2. Technologies Used

- Python 3.11 and Flask
- PostgreSQL 16
- Docker
- Amazon Elastic Container Registry (ECR)
- AWS CodeBuild
- Amazon EventBridge
- Amazon Elastic Kubernetes Service (EKS)
- Kubernetes
- Amazon EBS CSI Driver
- Amazon CloudWatch Container Insights
- Git and GitHub
- VS Code
- AWS Learner Lab

### 3. Project Structure

```text
cd12355-microservices-aws-kubernetes-project-starter/
│
├── analytics/
│   ├── __init__.py
│   ├── app.py
│   ├── config.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── db/
│   ├── 1_create_tables.sql
│   ├── 2_seed_users.sql
│   └── 3_seed_tokens.sql
│
├── deployment/
│   ├── configmap.yaml
│   ├── coworking.yaml
│   ├── postgresql-deployment.yaml
│   ├── postgresql-pvc.yaml
│   ├── postgresql-service.yaml
│   ├── secret.yaml
│   └── storageclass.yaml
│
├── deployment-local/
│   ├── configmap.yaml
│   └── coworking.yaml
│
├── screenshots/
│   ├── 01-codebuild-manual-build-success.png
│   ├── 02-codebuild-automatic-success.png
│   ├── 03-codebuild-ecr-push-success.png
│   ├── 04-ecr-docker-image.png
│   ├── 05-kubernetes-services.png
│   ├── 06-kubernetes-deployment.png
│   ├── 07-kubernetes-pods-running.png
│   ├── 08-postgresql-service.png
│   └── 09-cloudwatch-application-logs.png
│
├── .gitignore
├── buildspec.yml
├── README.md
└── TRAINING_README.md
```

**Note:** The original `README.md` contains the Udacity starter instructions, while `TRAINING_README.md` documents the completed training implementation.

The actual `deployment/secret.yaml` contains database credentials and is excluded from GitHub through `.gitignore`.

### 4. Docker Image and Amazon ECR

The analytics application was containerized using `analytics/Dockerfile`, which installs the Python dependencies and exposes port `5153`.

AWS CodeBuild builds the Docker image remotely and pushes it to the following Amazon ECR repository:

```text
337350113217.dkr.ecr.us-east-1.amazonaws.com/coworking-analytics:latest
```

### 5. AWS CodeBuild Automation

The `buildspec.yml` file defines the build process, including ECR authentication, Docker image creation, tagging, and pushing.

The CodeBuild project `coworking-analytics-build` successfully completed both manual and automatically scheduled builds.

#### Automatic Build Configuration

Amazon EventBridge was configured to trigger CodeBuild automatically every 10 minutes using the rule `coworking-auto-build`.

**Why GitHub webhook automation was not used:**

The Udacity AWS Learner Lab account explicitly denied the `codeconnections:ListConnections` permission, preventing the creation and management of an AWS CodeConnections GitHub App connection.

Because of this restriction, Amazon EventBridge was used as an alternative automatic build trigger rather than GitHub push-based automation.

The automatically triggered CodeBuild execution completed successfully and pushed the Docker image to Amazon ECR.

### 6. Kubernetes Deployment

The application was deployed to the Amazon EKS cluster `udacity-coworking-cluster` using Kubernetes Deployment, Service, ConfigMap, and Secret resources.

The analytics application runs on port `5153` and is exposed through an AWS LoadBalancer Service.

PostgreSQL runs internally through a ClusterIP Service on port `5432`, with persistent storage provided by a `2Gi` PersistentVolumeClaim using the `ebs-gp3` StorageClass.

The database was initialized using the three SQL scripts in the `db/` directory, and the `tokens` table was verified to contain 2,500 records.

### 7. Deployment Verification

The following Kubernetes commands were used to verify the deployed resources:

```powershell
kubectl get svc
kubectl describe deployment coworking
kubectl get pods
kubectl describe svc postgresql
```

Both the Coworking application and PostgreSQL pods reached `1/1 Running` status with zero restarts.

The application's `/health_check` and `/readiness_check` endpoints returned HTTP `200 OK`, confirming application availability and successful PostgreSQL connectivity.

### 8. CloudWatch Monitoring

Amazon CloudWatch Observability and Fluent Bit were configured to collect Kubernetes application logs through CloudWatch Container Insights.

The application logs showed periodic successful metric-export messages, including:

```text
INFO - Exported 2 endpoint metrics
```

The logs are available under:

```text
/aws/containerinsights/udacity-coworking-cluster/application
```

### 9. Submission Evidence

The `screenshots/` directory contains evidence of the Docker image stored in ECR, successful automatic CodeBuild execution, Kubernetes deployments and services, running pods, PostgreSQL connectivity, and CloudWatch application logs.

### 10. Security and Resource Management

Database credentials are stored in Kubernetes Secrets and excluded from GitHub, while the EventBridge schedule and temporary AWS resources should be disabled or removed after submission to prevent unnecessary Learner Lab charges.