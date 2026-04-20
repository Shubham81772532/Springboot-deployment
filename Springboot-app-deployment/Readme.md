# Spring Boot + MySQL on Kubernetes (AWS EC2)

Deploys a Spring Boot application with a MySQL database on Kubernetes running on an AWS EC2 instance.

## initally 

sudo apt install update  -y
install docker.io -y
systemctl enable docker 
systemctl start docker
systemctl status docker
docker --version

## Stack

- Java 17 + Spring Boot 3.2.5
- MySQL 8.0
- Kubernetes (kubeadm on EC2)
- Docker        

## Project Structure

```
├── Dockerfile              # Docker image for Spring Boot app
├── Deployement.yaml        # Spring Boot Deployment (2 replicas)
├── Service.yaml            # NodePort Service (port 30007)
├── mysql-database.yaml     # MySQL Deployment
├── mysql-service.yaml      # MySQL ClusterIP Service
├── mysql-pvc.yaml          # MySQL PersistentVolumeClaim (1Gi)
└── pom.xml                 # Maven dependencies
```

## Prerequisites

- AWS EC2 instance (Ubuntu recommended, t2.medium or higher)
- Docker installed on EC2
- Kubernetes (kubeadm) installed and initialized on EC2
- kubectl configured
- EC2 Security Group allows inbound traffic on port **30007**

## EC2 Security Group

Make sure the following inbound rules are added to your EC2 Security Group:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 30007 | 0.0.0.0/0 |
| SSH | TCP | 22 | Your IP |

## Setup & Deployment

### 1. SSH into EC2

```bash
ssh -i <your-key.pem> ubuntu@<ec2-public-ip>
```

### 2. Build & Push Docker Image

```bash

mvn clean package -DskipTests
docker build -t shubhamnavale/springboot-app:latest .
docker push shubhamnavale/springboot-app:latest
```

### 3. Deploy MySQL

```bash
kubectl apply -f mysql-pvc.yaml
kubectl apply -f mysql-database.yaml
kubectl apply -f mysql-service.yaml
```

### 4. Deploy Spring Boot App

```bash
kubectl apply -f Deployement.yaml
kubectl apply -f Service.yaml
```

### 5. Access the Application

```bash
http://<ec2-public-ip>:30007
```

> Get your EC2 public IP from the AWS Console or run: `curl ifconfig.me`

## Kubernetes Resources

| Resource | Kind | Details |
|---|---|---|
| `springboot-deployment` | Deployment | 2 replicas, port 8080 |
| `springboot-service` | NodePort | port 80 → 8080, nodePort 30007 |
| `mysql` | Deployment | MySQL 8.0, port 3306 |
| `mysql` | ClusterIP Service | Internal DB access |
| `mysql-pvc` | PVC | 1Gi persistent storage |

## Environment Variables (Spring Boot)

| Variable | Value |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://mysql:3306/mydb` |
| `SPRING_DATASOURCE_USERNAME` | `root` |
| `SPRING_DATASOURCE_PASSWORD` | `root123` |

## Verify Deployment

```bash
kubectl get pods
kubectl get svc
kubectl logs -l app=springboot-app
```





![1.](<Screenshot 2026-04-20 at 3.37.48 PM.png>) ![2.](<Screenshot 2026-04-20 at 3.38.28 PM.png>) ![3.](<Screenshot 2026-04-20 at 3.38.55 PM.png>) ![4.](<Screenshot 2026-04-20 at 3.40.10 PM.png>)

