# Docker Instructions for Simple Node.js HTTP Server

## Overview
This document provides instructions for building, running, and deploying the containerized Node.js HTTP server application.

## Prerequisites
- Docker installed on your system
- AWS CLI configured (for ECR deployment)
- Access to AWS Elastic Container Registry (ECR)

## Building the Docker Image

To build the Docker image locally:

```bash
docker build -t simple-nodejs-app .
```

## Running the Container Locally

To run the container on your local machine:

```bash
docker run -p 3000:3000 simple-nodejs-app
```

The application will be accessible at `http://localhost:3000`

### Running in Detached Mode

To run the container in the background:

```bash
docker run -d -p 3000:3000 --name simple-nodejs simple-nodejs-app
```

### Viewing Container Logs

```bash
docker logs simple-nodejs
```

### Stopping the Container

```bash
docker stop simple-nodejs
docker rm simple-nodejs
```

## Application Details

- **Port**: 3000
- **Endpoint**: All paths return "Hello World!"
- **Base Image**: Amazon Linux 2023
- **Node.js Version**: 18.x
- **User**: Runs as non-root user `appuser` for security

## Testing the Application

Once the container is running, test it with:

```bash
# Using curl
curl http://localhost:3000

# Expected output: Hello World!
```

Or open `http://localhost:3000` in your web browser.

## Security Features

- ✅ Runs as non-root user (`appuser`)
- ✅ Uses official Amazon Linux 2023 base image
- ✅ Minimal attack surface (no unnecessary packages)
- ✅ Listens on all interfaces (0.0.0.0) for container networking

## Troubleshooting

### Port Already in Use
If port 3000 is already in use, map to a different host port:
```bash
docker run -p 8080:3000 simple-nodejs-app
```
Then access at `http://localhost:8080`

### Container Exits Immediately
Check the logs:
```bash
docker logs <container-id>
```

### Permission Issues
Ensure Docker daemon is running and you have proper permissions:
```bash
sudo systemctl status docker
```

## Deploying to AWS ECS with CloudFormation

### Prerequisites for AWS Deployment

1. AWS CLI configured with appropriate credentials
2. Existing VPC with private subnets (and public subnets if enabling public access)
3. Container image pushed to Amazon ECR
4. Route table IDs for your private subnets

### Step 1: Push Image to Amazon ECR

First, authenticate Docker to your ECR registry:

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 072920695157.dkr.ecr.us-east-1.amazonaws.com
```

Tag your image:

```bash
docker tag simple-nodejs-app:latest 072920695157.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo:aws_transform_83358
```

Push the image:

```bash
docker push 072920695157.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo:aws_transform_83358
```

### Step 2: Deploy with CloudFormation

The CloudFormation template creates a secure-by-default ECS deployment with:
- ECS Service running on Fargate
- Security Groups with least-privilege access
- CloudWatch Log Group with KMS encryption
- VPC Endpoints for secure AWS service access
- Optional Public Load Balancer

#### Review Parameters

Update the `cloudformation-templates/parameters.json` file with your configuration:
- VPC ID
- Private Subnet IDs
- Public Subnet IDs (if using public ALB)
- Route Table IDs
- SSL Certificate ARN (if using ALB)

#### Deploy the Stack

```bash
# Deploy with CloudFormation
aws cloudformation create-stack \
  --stack-name simple-nodejs-app-ecs \
  --template-body file://cloudformation-templates/simple-nodejs-app-ecs-infrastructure.json \
  --parameters file://cloudformation-templates/parameters.json \
  --capabilities CAPABILITY_NAMED_IAM
```

#### Monitor Deployment

```bash
aws cloudformation describe-stacks --stack-name simple-nodejs-app-ecs
```

#### Access Your Application

**Private Deployment (default)**: Access via VPC resources or VPN/Direct Connect.

**Public Deployment** (if ALB enabled): Get the Load Balancer DNS:

```bash
aws cloudformation describe-stacks \
  --stack-name simple-nodejs-app-ecs \
  --query 'Stacks[0].Outputs[?OutputKey==`LoadBalancerDNS`].OutputValue' \
  --output text
```

### Recommended Configuration

For this simple Node.js application, the following configuration is recommended:

- **TaskCpu**: 256 (0.25 vCPU)
- **TaskMemory**: 512 MB
- **DesiredCount**: 1 (increase for high availability)
- **ContainerPort**: 3000

### Terraform Alternative

Terraform templates are also available in the `terraform/` directory for infrastructure-as-code deployment.

## Next Steps

After successful deployment:
1. Monitor application logs in CloudWatch
2. Set up CloudWatch alarms for monitoring
3. Configure auto-scaling policies
4. Set up CI/CD pipelines for automated deployments
5. Implement blue/green deployments for zero-downtime updates
