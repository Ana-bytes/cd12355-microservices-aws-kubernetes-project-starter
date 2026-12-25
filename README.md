# Coworking Space Service
## Udacity Cloud DevOps Project Submission

### 1. Project Overview

This project demonstrates the containerization, automated building, Kubernetes deployment, and monitoring of the Udacity Coworking Space analytics microservice using AWS.

The application uses Python Flask and PostgreSQL and was successfully deployed to Amazon EKS in the `us-east-1` region on December 24, 2026.

The project was developed using VS Code and AWS Learner Lab without installing Docker Desktop because Docker images were built remotely through AWS CodeBuild.

### 2. Project Structure

| Directory / File | Description |
|---|---|
| `analytics/` | Flask application, dependencies, and Dockerfile |
| `db/` | PostgreSQL table creation and seed scripts |
| `deployment/` | Kubernetes application, PostgreSQL, ConfigMap, Secret template, PVC, and StorageClass manifests |
| `deployment-local/` | Original local Kubernetes configuration |
| `screenshots/` | Original deployment evidence and improved resubmission screenshots |
| `buildspec.yml` | AWS CodeBuild instructions |
| `TRAINING_README.md` | Detailed implementation, verification, and troubleshooting |
| `STARTER_README.md` | Original Udacity starter documentation |

### 3. Docker and CI/CD

The analytics application is containerized using `analytics/Dockerfile`, which installs its dependencies and exposes port `5153`.

AWS CodeBuild builds the Docker image and pushes it to the following Amazon ECR repository:

```text
337350113217.dkr.ecr.us-east-1.amazonaws.com/coworking-analytics:latest
```

The CodeBuild project `coworking-analytics-build` successfully completed both manual and automatically scheduled builds.

GitHub push-triggered automation was unavailable because AWS Learner Lab explicitly denied AWS CodeConnections access, so Amazon EventBridge was used as an alternative scheduled trigger.

The EventBridge rule `coworking-auto-build` automatically initiated a successful CodeBuild execution and pushed the Docker image to ECR, but builds were not triggered by individual GitHub pushes.

### 4. Kubernetes Deployment

The application was deployed to the Amazon EKS cluster `udacity-coworking-cluster` using Kubernetes Deployment, Service, ConfigMap, and Secret resources.

The Flask application runs on port `5153` through an AWS LoadBalancer Service, while PostgreSQL uses an internal ClusterIP Service on port `5432`.

PostgreSQL uses a `2Gi` PersistentVolumeClaim with the `ebs-gp3` StorageClass, and the database was initialized using the SQL scripts in `db/`.

### 5. Kubernetes Secret Configuration

The repository includes `deployment/secret.example.yaml` as a safe template for the database credentials.

Before deployment, copy the template to `deployment/secret.yaml`, replace the password placeholder with a secure password, and keep the actual Secret file excluded from Git.

### 6. Successful Deployment Verification

During the original deployment on December 24, 2026, both the Coworking application and PostgreSQL pods reached `1/1 Running` status, and the Coworking Deployment reported `Available: True`.

Both `/health_check` and `/readiness_check` returned HTTP 200 responses, confirming successful application operation and PostgreSQL connectivity.

The following commands were used for Kubernetes verification:

```powershell
kubectl get svc
kubectl describe deployment coworking
kubectl get pods
kubectl describe svc postgresql
```

### 7. AWS Learner Lab Restriction and Deployment Recovery

After the successful deployment, replacement EKS worker nodes failed to initialize because an AWS Organizations Service Control Policy explicitly denied `ec2:DescribeInstances` to the `AmazonEKSNodeRole`.

The Amazon Linux 2023 `nodeadm` initialization process consequently failed, preventing the replacement nodes from registering with Kubernetes and leaving the current Coworking Deployment with zero available replicas.

Recreating the same worker-node configuration would likely encounter the same organization-level restriction, which cannot be overridden by attaching additional IAM policies.

The original successful deployment screenshots and historical CloudWatch application logs have therefore been retained as evidence of the previously working deployment.

### 8. CloudWatch Monitoring

Amazon CloudWatch Container Insights collected the Coworking application's container logs through the CloudWatch Observability add-on.

Historical Flask logs confirm repeated successful HTTP 200 responses from `/health_check` and `/readiness_check`.

CloudWatch log group:

```text
/aws/containerinsights/udacity-coworking-cluster/application
```

### 9. Submission and Resubmission Evidence

The `screenshots/` directory contains the original successful deployment evidence and additional resubmission screenshots documenting the Kubernetes configuration and historical application health.

| Screenshot | Evidence |
|---|---|
| `01-codebuild-manual-build-success.png` | Successful manual CodeBuild execution |
| `02-codebuild-automatic-success.png` | Successful EventBridge-triggered CodeBuild execution |
| `03-codebuild-ecr-push-success.png` | Docker image successfully pushed to ECR |
| `04-ecr-docker-image.png` | Docker image stored in Amazon ECR |
| `05-kubernetes-services.png` | Kubernetes Services |
| `06-kubernetes-deployment.png` | Original successful Coworking Deployment |
| `06a-eks-deployment-configuration_resubmission.png` | Deployment configuration and ECR image |
| `06b-eks-deployment-health-probes_resubmission.png` | ConfigMap, Secret, liveness probe, and readiness probe |
| `07-kubernetes-pods-running.png` | Original Running Coworking and PostgreSQL pods |
| `08-postgresql-service.png` | PostgreSQL Kubernetes Service |
| `09-cloudwatch-application-logs.png` | Original CloudWatch monitoring evidence |
| `09-cloudwatch-flask-health-logs_resubmission.png` | Historical Flask HTTP 200 health-check logs |

For detailed implementation steps and troubleshooting information, refer to `TRAINING_README.md`.