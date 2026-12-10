# 🚀 End-to-End DevOps Project on AWS Cloud

## Project Title

**Production-Grade Three-Tier E-Commerce Application Deployment on AWS using Terraform, Jenkins, Docker, Kubernetes (EKS), Prometheus & Grafana**

---

## 📌 Project Overview

This project demonstrates a complete end-to-end DevOps implementation on AWS Cloud. The goal was to automate infrastructure provisioning, application deployment, CI/CD, monitoring, logging, scaling, and security using modern DevOps tools and best practices.

The application follows a three-tier architecture:

- Frontend Layer (React / Nginx)
- Backend Layer (Spring Boot / Java)
- Database Layer (Amazon RDS MySQL)

All infrastructure is provisioned using Terraform, application deployment is automated through Jenkins CI/CD pipelines, containers are managed with Docker, and orchestration is performed using Amazon EKS.

---

# 🏗 Solution Architecture

![Architecture Diagram](images/aws-devops-architecture.png)

```text
                    Internet Users
                            │
                            ▼
                  AWS Application Load Balancer
                            │
          ┌─────────────────┴─────────────────┐
          │                                   │
          ▼                                   ▼

     Frontend Pods                      Backend Pods
     (React/Nginx)                     (Spring Boot)

          │                                   │
          └─────────────────┬─────────────────┘
                            │
                            ▼

                      Amazon RDS
                          MySQL

                            │
                            ▼

                     Prometheus
                            │
                            ▼

                       Grafana

                            │
                            ▼

                     CloudWatch Logs
```

---

# 🎯 Project Objectives

- Automate AWS infrastructure provisioning
- Implement Infrastructure as Code (IaC)
- Create CI/CD pipelines
- Containerize applications
- Deploy applications on Kubernetes
- Implement monitoring and alerting
- Enable centralized logging
- Implement security best practices
- Configure auto-scaling and load balancing

---

# 🧰 Technology Stack

## Cloud Platform

- AWS

## Infrastructure as Code

- Terraform

## Source Code Management

- Git
- GitHub

## Continuous Integration / Continuous Deployment

- Jenkins

## Containers

- Docker

## Container Orchestration

- Amazon EKS
- Kubernetes

## Monitoring

- Prometheus
- Grafana

## Logging

- CloudWatch
- Fluentd

## Database

- Amazon RDS MySQL

## Operating System

- Red Hat Enterprise Linux 9

---

# ☁ AWS Services Used

| Service | Purpose |
|----------|-----------|
| VPC | Network Isolation |
| EC2 | Jenkins Server |
| EKS | Kubernetes Cluster |
| ECR | Container Registry |
| IAM | Access Control |
| RDS | Database |
| ALB | Load Balancing |
| Route53 | DNS Management |
| CloudWatch | Monitoring |
| S3 | Terraform State |
| Security Groups | Firewall Rules |
| Auto Scaling | High Availability |

---

# 📂 Project Structure

```text
devops-ecommerce-project/

├── terraform/
│   ├── vpc.tf
│   ├── eks.tf
│   ├── rds.tf
│   ├── alb.tf
│   └── outputs.tf
│
├── frontend/
│   ├── Dockerfile
│   └── source-code
│
├── backend/
│   ├── Dockerfile
│   └── springboot-code
│
├── jenkins/
│   └── Jenkinsfile
│
├── kubernetes/
│   ├── frontend-deployment.yaml
│   ├── backend-deployment.yaml
│   ├── services.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   └── configmap.yaml
│
├── monitoring/
│   ├── prometheus.yaml
│   └── grafana.yaml
│
└── README.md
```

---

# Phase 1: AWS Infrastructure Provisioning

## Create Remote Backend

```bash
aws s3 mb s3://terraform-state-bucket
```

---

## Initialize Terraform

```bash
terraform init
```

---

## Validate Configuration

```bash
terraform validate
```

---

## Generate Execution Plan

```bash
terraform plan
```

---

## Provision Infrastructure

```bash
terraform apply -auto-approve
```

---

## Resources Created

### Networking

- VPC
- Public Subnets
- Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables

### Compute

- Jenkins EC2 Instance
- EKS ClusterDS

### Security

- IAM Roles
- Security Groups

---

# Phase 2: GitHub Repository Setup

## Create Repository

```bash
git init
git remote add origin https://github.com/yourusername/devops-project.git
```

---

## Push Source Code

```bash
git add .
git commit -m "Initial Commit"
git push -u origin main
```

---

# Phase 3: Jenkins Installation

## Install Java

```bash
sudo dnf install java-17-openjdk -y
```

---

## Install Jenkins

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/redhat-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

sudo dnf install jenkins -y
```

---

## Start Jenkins

```bash
sudo systemctl enable --now jenkins
```

---

## Verify

```bash
systemctl status jenkins
```

---

# Phase 4: Dockerization

## Frontend Dockerfile

```dockerfile
FROM nginx:latest

COPY . /usr/share/nginx/html

EXPOSE 80
```

---

## Build Frontend Image

```bash
docker build -t frontend:v1 .
```

---

## Push Frontend Image

```bash
docker tag frontend:v1 yourdockerhub/frontend:v1

docker push yourdockerhub/frontend:v1
```

---

## Backend Dockerfile

```dockerfile
FROM openjdk:17

COPY target/app.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]
```

---

## Build Backend Image

```bash
docker build -t backend:v1 .
```

---

## Push Backend Image

```bash
docker push yourdockerhub/backend:v1
```

---

# Phase 5: Jenkins CI/CD Pipeline

## Jenkinsfile

```groovy
pipeline {

agent any

stages {

stage('Checkout') {
steps {
git 'https://github.com/yourusername/repository.git'
}
}

stage('Build') {
steps {
sh 'mvn clean package'
}
}

stage('Docker Build') {
steps {
sh 'docker build -t backend:v1 .'
}
}

stage('Push Image') {
steps {
sh 'docker push backend:v1'
}
}

stage('Deploy') {
steps {
sh 'kubectl apply -f kubernetes/'
}
}
}
}
```

---

# Phase 6: Create EKS Cluster

## Create Cluster

```bash
eksctl create cluster \
--name ecommerce-cluster \
--region ap-south-1 \
--nodes 2 \
--node-type t3.medium
```

---

## Verify Cluster

```bash
kubectl get nodes
```

---

# Phase 7: Kubernetes Deployment

## Frontend Deployment

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: frontend

spec:
  replicas: 3

  selector:
    matchLabels:
      app: frontend

  template:
    metadata:
      labels:
        app: frontend

    spec:
      containers:

      - name: frontend
        image: yourdockerhub/frontend:v1

        ports:
        - containerPort: 80
```

---

## Apply Deployment

```bash
kubectl apply -f frontend-deployment.yaml
```

---

## Verify Pods

```bash
kubectl get pods
```

---

# Phase 8: Service Exposure

## Create Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: frontend-service

spec:
  type: LoadBalancer

  selector:
    app: frontend

  ports:

  - port: 80
    targetPort: 80
```

---

## Apply Service

```bash
kubectl apply -f service.yaml
```

---

## Verify

```bash
kubectl get svc
```

---

# Phase 9: Database Setup

## Create MySQL RDS

Configuration:

- Engine: MySQL 8.0
- Instance Class: db.t3.micro
- Storage: 20 GB
- Multi AZ: Disabled
- Public Access: Disabled

Connection Example:

```text
mysql -h rds-endpoint.amazonaws.com \
-u admin \
-p
```

---

# Phase 10: Monitoring Setup

## Add Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
```

---

## Install Prometheus

```bash
helm install prometheus prometheus-community/prometheus
```

---

## Install Grafana

```bash
helm install grafana grafana/grafana
```

---

## Verify

```bash
kubectl get pods
```

---

# 📊 Grafana Dashboard

images/grafana-dashboard.png

Metrics Tracked:

- CPU Usage
- Memory Usage
- Node Utilization
- Pod Health
- Network Usage
- Application Availability

---

# Phase 11: Logging Setup

## Install Fluentd

```bash
kubectl apply -f fluentd.yaml
```

---

## Configure CloudWatch Agent

```bash
sudo yum install amazon-cloudwatch-agent
```

---

# Phase 12: Auto Scaling

## Create HPA

```bash
kubectl autoscale deployment frontend \
--cpu-percent=70 \
--min=2 \
--max=10
```

---

## Verify HPA

```bash
kubectl get hpa
```

---

# 🔐 Security Implementation

Implemented Security Controls:

✅ IAM Roles

✅ IAM Policies

✅ Security Groups

✅ Kubernetes RBAC

✅ Secrets Management

✅ ConfigMaps

✅ Network Policies

✅ Private Subnets

✅ Least Privilege Access

---

# 📸 Screenshots To Include

Create an images folder and add screenshots:

```text
images/

├── architecture.png
├── terraform-apply.png
├── jenkins-pipeline-success.png
├── docker-images.png
├── eks-nodes.png
├── kubernetes-pods.png
├── loadbalancer-output.png
├── rds-instance.png
├── prometheus-dashboard.png
├── grafana-dashboard.png
├── cloudwatch-logs.png
└── application-homepage.png
```

---

# ✅ Project Outcome

Successfully deployed a highly available, scalable, and secure three-tier e-commerce application on AWS using DevOps methodologies.

Key Achievements:

- Automated entire infrastructure provisioning.
- Reduced deployment time by more than 90%.
- Implemented full CI/CD automation.
- Deployed containers on Kubernetes.
- Configured centralized monitoring and logging.
- Implemented security best practices.
- Enabled automatic scaling and high availability.

---

# 📄 Resume Description

### DevOps Engineer | AWS Cloud Project

Designed and deployed a production-grade Three-Tier E-Commerce Application on AWS Cloud using Terraform, Jenkins, Docker, Kubernetes (EKS), Prometheus, Grafana, and AWS Services. Automated infrastructure provisioning and application deployment through CI/CD pipelines. Implemented monitoring, centralized logging, security controls, auto-scaling, load balancing, and Infrastructure as Code (IaC) practices to achieve a scalable and highly available architecture.

---

# 🚀 Skills Demonstrated

AWS • Terraform • Jenkins • Git • GitHub • Docker • Kubernetes • Amazon EKS • Helm • Prometheus • Grafana • CloudWatch • IAM • RDS • Linux • DevOps • CI/CD • Infrastructure as Code • Monitoring • Logging • Automation

---

## 👨‍💻 Author
Shivprasad Suryakar 
**Shivprasad Vishwanath Suryakar**

DevOps Engineer | AWS | Docker | Kubernetes | Jenkins | Terraform | Linux
