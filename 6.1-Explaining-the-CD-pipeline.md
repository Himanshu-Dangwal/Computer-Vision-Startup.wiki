## Explanation of Each Step

1. **Triggering the Deployment**:
   - The deployment is triggered when the CI workflow completes. This ensures that only after a successful build and test, the new version of the application is deployed to the EC2 instance.

2. **Checkout Code**:
   - The `actions/checkout@v2` step checks out the code from the GitHub repository, ensuring that the latest codebase is used for deployment.

3. **Deploy to EC2**:
   - The `appleboy/ssh-action@master` is used to connect to the EC2 instance via SSH.
   - The host, username, and SSH key are securely stored in GitHub secrets for security purposes.
   - The script executed on the EC2 instance includes:
     - Pulling the latest Docker image from DockerHub.
     - Stopping any currently running container named `computer-vision` (if it exists) to prevent conflicts.
     - Removing the stopped container to ensure a clean state.
     - Running a new Docker container with the latest image, mapping port 80 on the host to port 5173 in the container.

## Conclusion

This deployment pipeline allows for seamless updates to the application hosted on AWS EC2. By leveraging GitHub Actions for CI/CD, I can ensure that the application is always running the latest version, improving efficiency and reliability.
