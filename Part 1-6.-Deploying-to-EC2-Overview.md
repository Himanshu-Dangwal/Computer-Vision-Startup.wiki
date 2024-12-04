# Deployment to EC2 Using GitHub Actions

This document outlines the deployment process for our application to an AWS EC2 instance using GitHub Actions. The deployment is managed through a Continuous Deployment (CD) pipeline that automates the process of updating the application on the EC2 instance whenever changes are made in the codebase.

## GitHub Actions Configuration

The deployment is triggered based on the completion of a previous CI workflow, which is responsible for building and pushing the Docker image. The following GitHub Actions configuration defines the deployment process:

```yaml
name: Deploy

on:
  workflow_run:
    workflows: ['CI']  # This specifies that the deployment should occur after the CI workflow completes successfully
    types: [completed]  # Trigger the deployment only when the CI workflow is completed

jobs:
  build:
    runs-on: ubuntu-latest  # Specify the environment for the job

    steps:
    - name: Checkout code
      uses: actions/checkout@v2  # Checkout the code from the repository

    - name: Deploy to EC2
      uses: appleboy/ssh-action@master  # Use the SSH action for deployment
      with:
        host: ${{ secrets.SSH_HOST }}          # Your EC2 public IP or hostname (stored in GitHub secrets)
        username: ${{ secrets.SSH_USERNAME }}  # The SSH username for your EC2 instance (e.g., ec2-user, ubuntu)
        key: ${{ secrets.SSH_KEY }}            # Your SSH private key (stored in GitHub secrets)
        script: |
          sudo docker pull himanshudangwal/computer-vision:latest  # Pull the latest Docker image from DockerHub
          sudo docker stop computer-vision || true  # Stop the running container if it exists
          sudo docker rm computer-vision || true  # Remove the existing container
          sudo docker run -d --name computer-vision -p 80:5173 himanshudangwal/computer-vision:latest  # Run a new container from the latest image
