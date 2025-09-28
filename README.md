# 🚀 Ultimate Guide to Deploying ROMA on AWS ECS (Fargate)

## 1. Introduction
Running ROMA locally is fine for testing, but production workloads demand **scalability, uptime, and global access**. Deploying ROMA to a cloud environment allows you to:

- Scale horizontally (multiple agents running in parallel)  
- Access ROMA via secure endpoints from anywhere  
- Integrate with external APIs, bots, and apps in real-time  
- Monitor logs and performance with cloud-native tools  

This guide focuses on deploying ROMA on **AWS ECS (Fargate)**.

---

## 2. Prerequisites
- ✅ AWS account  
- ✅ AWS CLI installed & configured (`aws configure`)  
- ✅ Docker installed  
- ✅ Git installed  
- ✅ ROMA repo cloned:
  ```bash
  git clone https://github.com/sezaras85/roma-installer-eng
  cd roma-installer-eng
  # Integrating-# Build the Docker image
docker build -t roma-app:latest .

# Authenticate Docker with AWS ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

# Create an ECR repo
aws ecr create-repository --repository-name roma-app

# Tag the image for ECR
docker tag roma-app:latest <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/roma-app:latest

# Push the image
docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/roma-app:latest
ROMA-on-AWS-
aws ecs create-cluster --cluster-name roma-cluster
{
  "family": "roma-task",
  "networkMode": "awsvpc",
  "containerDefinitions": [
    {
      "name": "roma-app",
      "image": "<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/roma-app:latest",
      "essential": true,
      "memory": 2048,
      "cpu": 1024,
      "portMappings": [
        {
          "containerPort": 8080,
          "hostPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "ROMA_PORT", "value": "8080" },
        { "name": "ROMA_MODE", "value": "production" }
      ]
    }
  ],
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "2048",
  "executionRoleArn": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole"
}
aws ecs register-task-definition --cli-input-json file://roma-task.json

SECURITY_GROUP=$(aws ec2 create-security-group \
  --group-name roma-sg \
  --description "ROMA ECS SG" \
  --vpc-id <VPC_ID> \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $SECURITY_GROUP \
  --protocol tcp --port 8080 --cidr 0.0.0.0/0
  
