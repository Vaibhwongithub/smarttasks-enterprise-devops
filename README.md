# 🚀 SmartTasks Enterprise DevOps Project  
**End-to-End CI/CD Pipeline with Jenkins, Docker, Terraform & Azure AKS**

---

## 📌 Overview
This project demonstrates a **production-grade DevOps pipeline** that automates the build, deployment, and scaling of a containerized application using modern cloud-native tools.

It showcases:
- Infrastructure provisioning using **Terraform**
- Containerization using **Docker**
- CI/CD automation using **Jenkins**
- Deployment on **Azure Kubernetes Service (AKS)**
- Image storage using **Azure Container Registry (ACR)**

---

## 🧠 Architecture
GitHub → Jenkins → Docker → Azure Container Registry (ACR)
→ Azure Kubernetes Service (AKS) → Public Application
→ Terraform (Infrastructure Provisioning)


---

## 🛠️ Tech Stack

- **Cloud**: Microsoft Azure (AKS, ACR)
- **Infrastructure as Code**: Terraform
- **CI/CD**: Jenkins
- **Containerization**: Docker
- **Orchestration**: Kubernetes (AKS)
- **Backend**: Python (Flask)
- **Version Control**: GitHub

---

## 📁 Project Structure
smarttasks-enterprise-devops/
│
├── app/
│ ├── app.py
│ ├── requirements.txt
│
├── Dockerfile
├── Jenkinsfile
│
├── k8s/
│ ├── deployment.yaml
│ ├── service.yaml
│
├── terraform/
│ ├── main.tf
│ ├── variables.tf
│ ├── outputs.tf
│
└── README.md


---

## ⚙️ Setup & Deployment Guide

### 🔹 Step 1: Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/smarttasks-enterprise-devops.git
cd smarttasks-enterprise-devops


Step 2: Provision Infrastructure (Terraform)
terraform init
terraform plan
terraform apply

👉 Creates:

Azure Resource Group
AKS Cluster

Step 3: Configure Azure CLI
az login
az aks get-credentials --resource-group smarttasks-rg --name smarttasks-aks
🔹 Step 4: Create Azure Container Registry (ACR)
az acr create --name <your-acr-name> --resource-group smarttasks-rg --sku Basic
az acr login --name <your-acr-name>
🔹 Step 5: Build & Push Docker Image
docker build -t <your-acr-name>.azurecr.io/smarttasks:latest .
docker push <your-acr-name>.azurecr.io/smarttasks:latest
🔹 Step 6: Deploy to AKS
kubectl apply -f k8s/
kubectl get pods
kubectl get svc
🔹 Step 7: Access Application
kubectl get svc smarttasks-service

👉 Open the EXTERNAL-IP in browser

🔁 CI/CD Pipeline (Jenkins)

The Jenkins pipeline automates:

Code checkout from GitHub
Docker image build
Push image to ACR
Deploy to AKS
Validate deployment


🧑‍💻 Author

Vaibhav Ojha
Cloud & DevOps Engineer