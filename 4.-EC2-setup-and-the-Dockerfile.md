# AWS EC2 Setup

## Step 1: Launching an EC2 Instance
1. Go to the **EC2 Dashboard** in the AWS Console.
2. Click on **Launch Instance**.
3. Select **Ubuntu Server 20.04 LTS** as the AMI (Free Tier).
4. Choose the **t2.micro** instance type (free-tier eligible).
5. Configure the security group to allow **HTTP**, **HTTPS**, and **SSH** access.
6. **Launch** the instance.

## Step 2: Setting Up CI/CD Pipeline Using Docker
Instead of manually installing software on the EC2 instance, I automates deployments using a **CI/CD pipeline** with **GitHub Actions** and **Docker**. This ensures that the latest code is deployed automatically.

## Step 3: Creating the Dockerfile
To Dockerize the application, I create a **Dockerfile**. This file defines the environment in which the application runs and installs all the necessary dependencies.

```Dockerfile
# Use the official Node.js image for the arm64 platform
FROM node:20

# Set the working directory inside the container
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code to the container
COPY . .

# Expose port 5173 for React development server
EXPOSE 5173

# Start the React development server
CMD ["npm", "run", "dev","--","--host"]