JavaScript ensures that users provide a valid email address and that all required fields are filled out before submitting the contact form.

```javascript
const validateForm = () => {
  let isValid = true;
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  if (!emailPattern.test(document.getElementById('email').value)) {
    isValid = false;
    alert('Please enter a valid email address.');
  }
  return isValid;
};


---

### **AWS EC2 Setup**

```markdown
# AWS EC2 Setup

## Step 1: Launching an EC2 Instance
1. Go to the **EC2 Dashboard** in the AWS Console.
2. Click on **Launch Instance**.
3. Select **Ubuntu Server 20.04 LTS** as the AMI (Free Tier).
4. Choose **t2.micro** instance type (free-tier eligible).
5. Configure security groups to allow HTTP, HTTPS, and SSH access.
6. **Launch** the instance.

## Step 2: Setting Up CI/CD Pipeline Using Docker
Instead of manually installing software on the EC2 instance, we automate deployments using a **CI/CD pipeline** with GitHub Actions and Docker.

## Step 3: Setting Up Dockerfile
To Dockerize the application, we create a **Dockerfile**. This will ensure that the application runs in a containerized environment with all necessary dependencies.

```Dockerfile
# Use node as base image
FROM node:14

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
COPY package*.json ./
RUN npm install

# Bundle app source
COPY . .

# Expose port and start the application
EXPOSE 8080
CMD ["npm", "start"]
