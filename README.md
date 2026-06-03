# 🎬 BookMyShow (BMS) – End-to-End DevOps Capstone Project on AWS EKS

<p align="center">
  <img src="https://img.shields.io/badge/DevOps-Capstone-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Kubernetes-Production-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Jenkins-CI/CD-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Docker-Containerized-blue?style=for-the-badge">
</p>

---

# 🚀 Project Overview

This project demonstrates a complete **DevOps CI/CD pipeline** for deploying a BookMyShow-inspired web application on **Amazon EKS (Elastic Kubernetes Service)** using modern DevOps tools and best practices.

The application is containerized using Docker, automatically built and deployed through Jenkins, managed with Ansible, and orchestrated using Kubernetes on AWS EKS.

---

# 🏗️ Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins Pipeline
    │
    ├── Source Code Checkout
    ├── Docker Image Build
    ├── DockerHub Push
    └── Ansible Deployment
    │
    ▼
Amazon EKS Cluster
    │
    ├── Kubernetes Deployment
    ├── Kubernetes Service
    └── Pods
    │
    ▼
Application Access
```

---

# 🛠️ Tech Stack

| Category                        | Tools                |
| ------------------------------- | -------------------- |
| Version Control                 | Git & GitHub         |
| CI/CD                           | Jenkins              |
| Containerization                | Docker               |
| Configuration Management        | Ansible              |
| Container Orchestration         | Kubernetes           |
| Cloud Platform                  | AWS                  |
| Managed Kubernetes              | AWS EKS              |
| Container Registry              | DockerHub            |
| Monitoring (Future Enhancement) | Prometheus & Grafana |

---

# 📂 Project Structure

```text
BMS-Capstone-Project
│
├── Jenkinsfile
├── Dockerfile
├── deployment.yml
├── service.yml
├── ansibledeploy.yml
│
└── bookmyshow-app
    ├── public
    ├── src
    ├── package.json
    └── package-lock.json
```

---

# ⚙️ CI/CD Pipeline Workflow

## Stage 1: Source Code Checkout

Jenkins pulls the latest code from GitHub.

```bash
git clone https://github.com/HajeeAboothahir/BookMyShow--End-to-End-CI-CD-Platform-on-AWS-EKS.git
```

---

## Stage 2: Docker Image Build

Docker image is built from the application source.

```bash
docker build -t mybmsimage .
```

---

## Stage 3: DockerHub Push

Docker image is tagged and pushed to DockerHub.

```bash
docker tag mybmsimage hajee1994/mybmsimage:latest

docker push hajee1994/mybmsimage:latest
```

---

## Stage 4: Kubernetes Deployment

Ansible deploys the application into the EKS cluster.

```bash
kubectl apply -f deployment.yml

kubectl apply -f service.yml
```

---

# ☁️ AWS EKS Setup

### Create EKS Cluster

```bash
eksctl create cluster \
--name=hajee-eks \
--region=ap-south-1 \
--zones=ap-south-1a,ap-south-1b \
--without-nodegroup
```

### Create Node Group

```bash
eksctl create nodegroup \
--cluster=hajee-eks \
--name=worker-nodes \
--node-type=t3.medium \
--nodes=2
```

### Verify Cluster

```bash
kubectl get nodes
```

---

# 🐳 Docker Commands Used

```bash
docker build -t mybmsimage .

docker images

docker tag mybmsimage hajee1994/mybmsimage:latest

docker push hajee1994/mybmsimage:latest
```

---

# ☸️ Kubernetes Commands Used

### Verify Pods

```bash
kubectl get pods
```

### View Logs

```bash
kubectl logs <pod-name>
```

### Describe Pod

```bash
kubectl describe pod <pod-name>
```

### Verify Services

```bash
kubectl get svc
```

### Verify Endpoints

```bash
kubectl get endpoints
```

---
📊 Monitoring Setup
Install Monitoring Stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack
Prometheus

Verify:

kubectl get pods

Prometheus collects:

Node Metrics
Pod Metrics
CPU Usage
Memory Usage
Cluster Health
Grafana

Retrieve Password:

kubectl get secret monitoring-grafana \
-o jsonpath="{.data.admin-password}" \
| base64 --decode

Expose Service:

kubectl edit svc monitoring-grafana

Change:

type: ClusterIP

To:

type: LoadBalancer

Access:

http://<Grafana-LoadBalancer-DNS>

# 🔥 Major Challenges & Troubleshooting

## Issue #1 – Docker Build Failure

### Error

```text
invalid reference format
```

### Solution

Fixed Docker build syntax.

```bash
docker build -t mybmsimage .
```

---

## Issue #2 – DockerHub Authentication Failure

### Error

```text
incorrect username or password
```

### Solution

Configured DockerHub Access Token in Jenkins Credentials.

---

## Issue #3 – Ansible Playbook Not Found

### Error

```text
playbook could not be found
```

### Solution

Copied deployment files into Jenkins workspace.

---

## Issue #4 – Kubernetes CrashLoopBackOff

### Error

```text
Could not find index.html
```

### Solution

Identified incorrect Docker build context and rebuilt image from correct application directory.

---

## Issue #5 – Jenkins Unable to Access EKS

### Error

```text
Authentication Required
```

### Solution

Configured:

```bash
/var/lib/jenkins/.kube/config
```

and

```bash
/var/lib/jenkins/.aws/
```

for Jenkins user access.

---

## Issue #6 -Jenkins Workspace Issue

Problem:

deployment.yml not found

Solution:

Moved Kubernetes manifests into Jenkins workspace.

## Issue #7 - Permission Issue

Problem:

Permission denied

Solution:

sudo chown -R jenkins:jenkins /var/lib/jenkins/workspace

## Issue #8 - Service Not Accessible

Problem:

Pods Running but Application Unreachable

Solution:

Changed Kubernetes Service from NodePort to LoadBalancer.

# Issue #9 - EKS Connectivity Issue

Problem:

kubectl timeout

Solution:

Created a clean management instance and reconfigured kubectl.

## Issue #10 – Grafana Access Issue

Problem:

Grafana inaccessible externally

Solution:

Changed Grafana service type to LoadBalancer.

# 🎯 Key Learning Outcomes

✅ Git & GitHub Integration

✅ Docker Image Creation

✅ DockerHub Registry Management

✅ Jenkins CI/CD Pipeline Creation

✅ AWS EKS Cluster Deployment

✅ Kubernetes Deployments & Services

✅ Ansible Automation

✅ Troubleshooting Production Issues

✅ DevOps Best Practices

---

# 📈 Future Enhancements

* Prometheus Monitoring
* Grafana Dashboards
* Helm Charts
* ArgoCD GitOps
* Terraform Infrastructure Automation
* SonarQube Code Quality Checks
* Trivy Security Scanning

---

# 👨‍💻 Author

**Hajee Syed Aboothahir**

DevOps Engineer | AWS | Kubernetes | Docker | Jenkins | Terraform | Ansible

GitHub: `https://github.com/HajeeAboothahir`

---

# ⭐ If You Like This Project

Give this repository a **Star ⭐** and feel free to fork and contribute.

---

> **"DevOps is not about tools. It's about automating reliability, scalability, and continuous delivery."** 🚀
