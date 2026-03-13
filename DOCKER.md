# Docker Instructions for Simple Node.js HTTP Server

This document provides instructions for building and running the containerized Node.js application.

## Prerequisites

- Docker installed on your system
- Access to the application source code

## Application Details

- **Application Type:** Node.js HTTP Server
- **Port:** 3000
- **Base Image:** Amazon Linux 2023
- **Node.js Version:** 18.x
- **Dependencies:** None (uses built-in Node.js modules only)

## Building the Docker Image

To build the Docker image, run the following command from the repository root:

```bash
docker build -t simple-nodejs-app:latest .
```

This will:
- Use Amazon Linux 2023 as the base image
- Install Node.js 18
- Create a non-root user (appuser) for security
- Copy the application files
- Expose port 3000

## Running the Container

### Basic Run Command

To run the container:

```bash
docker run -d -p 3000:3000 --name nodejs-server simple-nodejs-app:latest
```

### Run with Custom Port Mapping

To map the container port to a different host port (e.g., 8080):

```bash
docker run -d -p 8080:3000 --name nodejs-server simple-nodejs-app:latest
```

### Run in Foreground (with logs)

To run the container in the foreground and see logs:

```bash
docker run -p 3000:3000 --name nodejs-server simple-nodejs-app:latest
```

## Testing the Application

Once the container is running, test it using:

### Using curl
```bash
curl http://localhost:3000
```

### Using a web browser
Navigate to: `http://localhost:3000`

Expected response:
```
Hello World!
```

## Container Management

### View Running Containers
```bash
docker ps
```

### View Container Logs
```bash
docker logs nodejs-server
```

### Follow Container Logs (real-time)
```bash
docker logs -f nodejs-server
```

### Stop the Container
```bash
docker stop nodejs-server
```

### Start the Container
```bash
docker start nodejs-server
```

### Remove the Container
```bash
docker rm nodejs-server
```

### Remove the Container (force stop and remove)
```bash
docker rm -f nodejs-server
```

## Image Management

### List Docker Images
```bash
docker images
```

### Remove the Image
```bash
docker rmi simple-nodejs-app:latest
```

## Security Features

- **Non-root User:** The application runs as a non-privileged user (appuser) for enhanced security
- **Minimal Base Image:** Uses Amazon Linux 2023 for a secure and up-to-date foundation
- **No External Dependencies:** Only uses Node.js built-in modules, reducing attack surface

## Troubleshooting

### Port Already in Use
If you see an error like "port is already allocated":
```bash
# Check what's using the port
lsof -i :3000

# Use a different host port
docker run -d -p 8080:3000 --name nodejs-server simple-nodejs-app:latest
```

### Container Exits Immediately
Check the logs:
```bash
docker logs nodejs-server
```

### Cannot Connect to Application
Ensure the container is running:
```bash
docker ps
```

Check if the port mapping is correct:
```bash
docker port nodejs-server
```

## Application Changes

The application has been modified from the original to work in a containerized environment:
- **Hostname changed:** From `127.0.0.1` to `0.0.0.0` to accept connections from outside the container

## Deploying to AWS ECS

Deployment templates have been generated for both CloudFormation and Terraform to deploy this containerized application to Amazon ECS with Fargate.

### CloudFormation Deployment

The CloudFormation template is located in the `cloudformation-templates/` directory.

#### Prerequisites
1. AWS CLI configured with appropriate credentials
2. Existing VPC with private subnets (and public subnets if enabling public access)
3. Container image pushed to Amazon ECR
4. Existing certificate from AWS Certificate Manager (if using a load balancer)

#### Deploy with CloudFormation

```bash
# Navigate to the CloudFormation templates directory
cd cloudformation-templates

# Review and customize the parameters.json file with your configuration

# Deploy the stack
aws cloudformation create-stack \
  --stack-name simple-nodejs-app-ecs \
  --template-body file://simple-nodejs-app-ecs-infrastructure.json \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM

# Monitor the deployment
aws cloudformation describe-stacks --stack-name simple-nodejs-app-ecs
```

#### Key Parameters to Configure
- `ImageUri`: Your ECR repository URI (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com/simple-nodejs-app`)
- `ImageTag`: Docker image tag (e.g., `latest` or `v1.0.0`)
- `VpcId`: Your VPC ID
- `PrivateSubnetIds`: Comma-separated list of private subnet IDs
- `TaskCpu`: Recommended value: `256` (0.25 vCPU)
- `TaskMemory`: Recommended value: `512` (512 MB)

For detailed instructions, see `cloudformation-templates/README.md`

### Terraform Deployment

The Terraform configuration is located in the `terraform/` directory.

#### Prerequisites
1. Terraform >= 1.0 installed
2. AWS CLI configured with appropriate credentials
3. Existing VPC with private subnets (and public subnets if enabling public access)
4. Container image pushed to Amazon ECR

#### Deploy with Terraform

```bash
# Navigate to the Terraform directory
cd terraform

# Initialize Terraform
terraform init

# Create a terraform.tfvars file with your configuration
# (See terraform.tfvars.example for reference)

# Plan the deployment
export AWS_REGION="us-east-1"
terraform plan

# Apply the configuration
terraform apply

# Get the Load Balancer DNS (if ALB is created)
terraform output load_balancer_dns
```

#### Key Variables to Configure
- `image_uri`: Your ECR repository URI
- `image_tag`: Docker image tag
- `vpc_id`: Your VPC ID
- `private_subnet_ids`: List of private subnet IDs
- `task_cpu`: Recommended value: `256`
- `task_memory`: Recommended value: `512`

For detailed instructions, see `terraform/README.md`

### Architecture Features

Both deployment options create a **secure-by-default** architecture with:
- ECS Service running on Fargate
- Security Groups with least-privilege access
- CloudWatch Log Group with KMS encryption
- VPC Endpoints for secure AWS service access (ECR, CloudWatch Logs, S3)
- Optional Application Load Balancer (public or internal)
- S3 Bucket for ALB access logs (when ALB is enabled)

## Additional Notes

- The application uses Node.js 18.x from Amazon Linux 2023 repositories
- No package.json is required as the application uses only built-in Node.js modules
- The container exposes port 3000 by default
- The application runs as a non-root user for security best practices
- Recommended ECS task sizing: 256 CPU units (0.25 vCPU) and 512 MB memory
