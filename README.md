# oddball-code-challenge-repo-1756382697053-undefined-

# Coding Challenge

## Problem Description
You are tasked with building a simple CI/CD pipeline using GitHub Actions for a containerized application. The application is a basic Node.js web server that responds with "Hello, World!" when accessed. Your goal is to set up the following:

1. Build the Docker image for the application.
2. Run tests on the application.
3. Push the image to a Docker registry.
4. Deploy the application to an AWS ECS cluster.

Additionally, you need to create an Ansible playbook to configure the necessary AWS resources (ECS, S3) and ensure that the application is properly deployed.

## Requirements
1. **Dockerfile**: Create a Dockerfile that builds the Node.js application.
2. **GitHub Actions**: Implement a workflow in GitHub Actions that:
   - Triggers on push to the main branch.
   - Builds the Docker image.
   - Runs unit tests.
   - Pushes the Docker image to a Docker Hub repository.
   - Deploys the application to an AWS ECS cluster.
3. **Ansible Playbook**: Write an Ansible playbook that:
   - Creates an S3 bucket for storing logs.
   - Deploys the Docker container to an ECS cluster.
4. **Terraform**: Provide a basic Terraform configuration that defines the infrastructure required for the application, including the ECS service and cluster.

## Technical Specifications
- The application should be a basic Node.js server that listens on port 3000.
- Ensure that the Docker image is tagged with the Git commit SHA.
- The Ansible playbook should be idempotent and should not recreate existing resources.
- Use AWS IAM roles for secure access to AWS resources.

## Evaluation Criteria
- **Functionality**: The pipeline successfully builds, tests, and deploys the application.
- **Documentation**: Clear documentation of the setup process, including how to run the CI/CD pipeline and deploy the application.
- **Code Quality**: Well-structured and maintainable code, following best practices for Docker, CI/CD, and infrastructure as code.
- **Error Handling**: Graceful handling of potential errors during the build, test, and deployment processes.

## Submission Instructions
1. Fork the provided GitHub repository containing the starter code (link to be provided).
2. Implement the required Dockerfile, GitHub Actions workflow, Ansible playbook, and Terraform configuration.
3. Document your process and any assumptions made in a `README.md` file.
4. Push your changes to your forked repository and submit a pull request with a clear description of your implementation.

---

## Starter Code Files

### Dockerfile
```dockerfile
# Start with the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package.json ./
RUN npm install

# Copy the application code
COPY . .

# Expose the application port
EXPOSE 3000

# Start the application
CMD ["node", "server.js"]
```

### server.js
```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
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
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Build Docker image
      run: |
        docker build -t yourusername/yourapp:${{ github.sha }} .
      
    - name: Run tests
      run: |
        docker run --rm yourusername/yourapp:${{ github.sha }} npm test
      
    - name: Push Docker image
      run: |
        echo "${{ secrets.DOCKER_HUB_TOKEN }}" | docker login -u yourusername --password-stdin
        docker push yourusername/yourapp:${{ github.sha }}

    - name: Deploy to ECS
      run: |
        # Add your deployment script here
```

### playbook.yml
```yaml
---
- name: Deploy application to AWS
  hosts: localhost
  tasks:
    - name: Create S3 bucket for logs
      aws_s3:
        bucket: your-log-bucket
        state: present

    - name: Deploy Docker container to ECS
      ecs_task:
        cluster: your-cluster-name
        service: your-service-name
        task_definition: your-task-definition
        desired_count: 1
```

### terraform/main.tf
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task_definition.id
  desired_count   = 1
}
```

### Notes
- Make sure to replace `yourusername`, `yourapp`, `your-log-bucket`, `your-cluster-name`, and `your-service-name` with your actual values.
- Implement error handling and logging as required.
- Test your CI/CD pipeline thoroughly before submission.