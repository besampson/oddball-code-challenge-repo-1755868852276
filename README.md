# oddball-code-challenge-repo-1755868852276

# Coding Challenge

## Problem Description
As a DevOps Engineer, you will be responsible for creating a CI/CD pipeline that automates the deployment of a simple web application to an AWS environment. This application will be containerized using Docker and orchestrated using Kubernetes. The pipeline should include steps for building the Docker image, pushing it to a container registry, deploying the application to a Kubernetes cluster, and performing health checks.

You will also need to write an Ansible playbook to provision the necessary infrastructure on AWS using Terraform. Your solution should adhere to best practices for CI/CD, infrastructure as code (IaC), and container management.

## Requirements
1. **CI/CD Pipeline**: 
   - Create a GitHub Actions workflow that builds a Docker image from a provided Dockerfile, pushes it to a Docker registry, and deploys it to a Kubernetes cluster.
   - Implement health checks to ensure the application is running correctly after deployment.

2. **Infrastructure Provisioning**:
   - Write a Terraform configuration file to provision the following AWS resources:
     - An S3 bucket for static file hosting.
     - An RDS instance for database storage.
     - An ECS cluster to host the Docker containers.
   - Create an Ansible playbook that automates the application deployment to the provisioned infrastructure.

3. **Documentation**: 
   - Document your CI/CD pipeline, Terraform configuration, and Ansible playbook clearly in a README.md file.

## Technical Specifications
- Use Docker for containerization.
- Use Kubernetes for orchestration.
- Use GitHub Actions for CI/CD.
- Use Terraform for infrastructure provisioning.
- Use Ansible for configuration management.
- Write the CI/CD pipeline and infrastructure code in a way that adheres to security best practices.

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline successfully build, push, and deploy the application? Are the health checks implemented correctly?
- **Code Quality**: Is the code well-structured, readable, and follows best practices for DevOps?
- **Documentation**: Is the README.md file clear and informative?
- **Infrastructure**: Are the Terraform and Ansible configurations correct and efficient?
- **Creativity**: Are there any innovative solutions or optimizations applied in the implementation?

## Submission Instructions
1. Fork this repository and clone it to your local machine.
2. Implement the required features in the provided starter files.
3. Ensure that all bugs are fixed before submission.
4. Push your changes back to your forked repository.
5. Submit a pull request with a brief description of your solution and any assumptions you made during the implementation.

## Starter Code Files

### Dockerfile
```Dockerfile
# Start from a base image
FROM nginx:alpine

# Copy static files to the Nginx html folder
COPY ./dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start the Nginx server
CMD ["nginx", "-g", "daemon off;"]
```

### terraform/main.tf
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "static_files" {
  bucket = "my-unique-bucket-name"
}

resource "aws_db_instance" "default" {
  allocated_storage = 20
  engine = "mysql"
  instance_class = "db.t2.micro"
  name = "mydb"
  username = "foo"
  password = "bar"
  skip_final_snapshot = true
}

resource "aws_ecs_cluster" "example" {
  name = "my-ecs-cluster"
}
```

### ansible/playbook.yml
```yaml
---
- hosts: all
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Pull the Docker image
      docker_image:
        name: my-docker-image
        tag: latest
        source: pull

    - name: Run the Docker container
      docker_container:
        name: my_container
        image: my-docker-image:latest
        state: started
        ports:
          - "80:80"
```

### .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Check out the code
        uses: actions/checkout@v2

      - name: Log in to Docker Hub
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Build Docker image
        run: docker build -t my-docker-image .

      - name: Push Docker image to registry
        run: docker push my-docker-image

      - name: Deploy to Kubernetes
        run: |
          kubectl apply -f k8s/deployment.yml
          kubectl apply -f k8s/service.yml
```

### README.md (template)
```markdown
# DevOps CI/CD Challenge

## Overview
This project implements a CI/CD pipeline for deploying a simple web application using Docker, Kubernetes, Terraform, and Ansible.

## Getting Started
- Clone the repository
- Follow the instructions to set up your environment
- Deploy the application

## CI/CD Pipeline
- Description of your pipeline

## Infrastructure Provisioning
- Description of your Terraform and Ansible setup

## Conclusion
- Any additional notes or observations
```

**Note**: Please ensure you identify and fix any bugs present in the starter files before submitting your solution. Good luck!