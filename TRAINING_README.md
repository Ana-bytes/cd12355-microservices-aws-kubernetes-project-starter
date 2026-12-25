# Coworking Space Service
## Udacity Cloud DevOps Training Project

### 1. Project Overview

This project demonstrates the containerization, automated building, deployment, and monitoring of the Udacity Coworking Space analytics microservice using AWS and Kubernetes.

The application uses Python Flask and PostgreSQL to provide analytics data, with the infrastructure deployed on Amazon EKS in the `us-east-1` region.

The project was completed using VS Code and AWS Learner Lab without installing Docker Desktop, as Docker images were built remotely through AWS CodeBuild.

The original Udacity project instructions are preserved in `STARTER_README.md`, while the root `README.md` provides a concise submission overview.

### 2. Technologies Used

- Python 3.11
- Flask 3.0.2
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
- Visual Studio Code
- AWS CLI
- AWS Learner Lab

### 3. Project Structure

```text
cd12355-microservices-aws-kubernetes-project-starter/
│
├── .github/
│   └── workflows/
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
│   ├── secret.example.yaml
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
│   ├── 09-cloudwatch-application-logs.png
│   └── 09-cloudwatch-flask-health-logs_resubmission.png
│
├── .gitignore
├── buildspec.yml
├── LICENSE.txt
├── README.md
├── STARTER_README.md
└── TRAINING_README.md
```

**Note:** The actual `deployment/secret.yaml` exists locally but is excluded from GitHub to protect database credentials.

### 4. Docker Image and Amazon ECR

The analytics application was containerized using `analytics/Dockerfile`, which installs the Python dependencies and exposes port `5153`.

The Docker image was built remotely through AWS CodeBuild, eliminating the need to install Docker Desktop locally.

The resulting image was pushed to the following Amazon ECR repository:

```text
337350113217.dkr.ecr.us-east-1.amazonaws.com/coworking-analytics:latest
```

### 5. AWS CodeBuild Automation

The `buildspec.yml` file defines the build process, including:

1. Authenticating with Amazon ECR.
2. Building the Docker image.
3. Tagging the image.
4. Pushing the image to Amazon ECR.

**CodeBuild project:**

```text
coworking-analytics-build
```

The project successfully completed both a manually initiated build and an automatically triggered build.

#### Why GitHub Push Automation Was Not Used

The Udacity AWS Learner Lab account restricted AWS CodeConnections access.

An attempt to access AWS CodeConnections returned:

```text
AccessDeniedException

Action:
codeconnections:ListConnections

Reason:
Explicit deny in an identity-based policy
```

Because GitHub webhook integration could not be configured through the restricted Learner Lab account, Amazon EventBridge was used as an alternative automatic build trigger.

#### EventBridge Configuration

```text
Rule name: coworking-auto-build
Target: coworking-analytics-build
Schedule: Every 10 minutes
Source branch: udacity-training
```

The EventBridge rule successfully initiated CodeBuild Build #2 without manual intervention.

The build completed successfully and pushed the Docker image to Amazon ECR.

**Important:** This implementation demonstrates scheduled automatic builds, not builds automatically triggered by individual GitHub pushes.

The recurring EventBridge rule should be disabled after collecting submission evidence to avoid unnecessary AWS resource consumption.

### 6. Amazon EKS Deployment

The application was deployed to:

```text
Cluster: udacity-coworking-cluster
Region: us-east-1
Kubernetes: 1.36
```

The EKS environment used a managed node group with two `t3.medium` worker nodes during successful deployment verification.

The application configuration uses:

- Kubernetes Deployment
- Kubernetes LoadBalancer Service
- ConfigMap
- Kubernetes Secret
- Liveness probe
- Readiness probe

The Flask application listens on port `5153`.

### 7. PostgreSQL Configuration

PostgreSQL 16 was deployed inside Kubernetes using a Deployment and ClusterIP Service.

The database configuration uses:

```text
Service name: postgresql
Database name: postgres
Database port: 5432
StorageClass: ebs-gp3
PersistentVolumeClaim: postgresql-pvc
Requested storage: 2Gi
```

Database credentials are provided through the Kubernetes Secret `coworking-db-secret`.

The actual Secret is excluded from GitHub.

#### Database Initialization

The following scripts were executed in order:

```text
db/1_create_tables.sql
db/2_seed_users.sql
db/3_seed_tokens.sql
```

Database initialization was verified using:

```sql
SELECT COUNT(*) FROM tokens;
```

**Verified result:**

```text
2500
```

### 8. Kubernetes Secret Configuration

The repository provides a safe example:

```text
deployment/secret.example.yaml
```

Before deployment, copy it to:

```text
deployment/secret.yaml
```

Replace the placeholder password with a secure value.

The same database credentials must be used by PostgreSQL and the Flask analytics application.

The real `secret.yaml` is excluded from Git through `.gitignore`.

### 9. Kubernetes Deployment Verification

The following commands were used to verify the deployment:

```powershell
kubectl get svc
kubectl describe deployment coworking
kubectl get pods
kubectl describe svc postgresql
```

During successful deployment verification:

- The Coworking application pod reached `1/1 Running`.
- The PostgreSQL pod reached `1/1 Running`.
- The PostgreSQL PersistentVolumeClaim reached `Bound`.
- The Coworking Deployment reported an available replica.
- The application LoadBalancer was accessible.

#### Application Health Checks

The following endpoints were tested:

```text
/health_check
/readiness_check
```

Both returned:

```text
HTTP 200 OK
```

The readiness endpoint also verified successful PostgreSQL database connectivity.

### 10. Amazon CloudWatch Monitoring

Amazon CloudWatch Observability and Fluent Bit were configured to collect Kubernetes application logs through CloudWatch Container Insights.

**CloudWatch log group:**

```text
/aws/containerinsights/udacity-coworking-cluster/application
```

Historical application logs confirmed repeated successful Flask health-check responses.

Example:

```text
GET /readiness_check HTTP/1.1" 200
GET /health_check HTTP/1.1" 200
```

These logs provide evidence that the application was healthy and successfully communicating with PostgreSQL during deployment verification.

**Updated resubmission screenshot:**

```text
screenshots/09-cloudwatch-flask-health-logs_resubmission.png
```

This screenshot replaces the earlier monitoring evidence that primarily showed OpenTelemetry metric-export messages.

### 11. AWS Learner Lab Restrictions

The AWS Learner Lab environment imposed restrictions on certain AWS operations.

#### CodeConnections Restriction

GitHub webhook integration could not be configured because the account explicitly denied AWS CodeConnections access.

Amazon EventBridge was therefore used for scheduled automatic CodeBuild execution.

#### EKS Worker-Node Restriction

The EKS application and PostgreSQL database were successfully deployed and verified on December 24, 2026.

During subsequent recovery work, replacement worker nodes failed to initialize because an AWS Organizations Service Control Policy explicitly denied the following operation:

```text
ec2:DescribeInstances
```

The affected IAM role was:

```text
AmazonEKSNodeRole
```

The Amazon Linux 2023 `nodeadm` initialization process failed with:

```text
UnauthorizedOperation
Explicit deny in a service control policy
```

This restriction prevented the replacement nodes from registering with the EKS cluster.

The original successful deployment screenshots and historical CloudWatch application logs were preserved as evidence of the earlier working deployment.

### 12. Submission Evidence

The `screenshots/` directory contains evidence of:

1. Successful AWS CodeBuild execution.
2. Automatically scheduled CodeBuild execution.
3. Docker image pushed to Amazon ECR.
4. Docker image stored in the ECR repository.
5. Kubernetes Services.
6. Kubernetes Deployment configuration.
7. Running Kubernetes pods.
8. PostgreSQL database Service.
9. CloudWatch application logs.
10. Successful Flask health-check responses.

The improved CloudWatch screenshot was added specifically for resubmission.

### 13. Security and Resource Management

The following security practices were applied:

- Database credentials stored in Kubernetes Secrets.
- Actual Secret file excluded from GitHub.
- AWS access keys and session tokens not committed.
- Public Kubernetes API endpoint access restricted by CIDR.
- PostgreSQL exposed internally through ClusterIP.
- GitHub repository contains a safe Secret template.

The EventBridge schedule and temporary AWS resources should be disabled or removed after submission evidence is secured to avoid unnecessary Learner Lab charges.