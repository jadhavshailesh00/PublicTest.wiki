# Configuring CI/CD

## Introduction

Configuring Continuous Integration/Continuous Deployment (CI/CD) pipelines is essential for automating the build, test, and deployment processes in software development. This guide outlines how to set up CI/CD pipelines with specific trigger points and job configurations.

## Prerequisites

Before configuring CI/CD pipelines, ensure that you have the necessary permissions and access to the repository settings.

## Step-by-Step Guide

### 1. Removal of Old Files

- Start by removing the old CI/CD files, such as `feature.yml` and `upgrade.yml`, from the repository. These files are no longer needed and may cause conflicts with the new pipeline configurations.

### 2. Creation of New Files

- Create three new CI/CD files with the following names and configurations:

1. **testserverCICD.yml**:
   - Configure the pipeline with the following jobs:
     - PR Validator: Validates pull requests to ensure they meet specified criteria.
     - Build: Builds the application code.
     - Deploy: Deploys the application to the test server.
     - Notification Post Jobs: Sends notifications about the deployment status.

2. **stageServerCICD.yml**:
   - Configure the pipeline with the following jobs:
     - Build: Builds the application code.
     - Deploy: Deploys the application to the staging server.
     - Notification Post Jobs: Sends notifications about the deployment status.

3. **prodServerCICD.yml**:
   - Configure the pipeline with the following jobs:
     - Build: Builds the application code.
     - Deploy: Deploys the application to the production server.
     - Notification Post Jobs: Sends notifications about the deployment status.

### 3. Trigger Points and Configuration

- Specify the trigger points for each pipeline:
  - **testserverCICD**:
    - Triggered when developers create pull requests.
  - **stageServerCICD**:
    - Triggered when code is merged into the main branch.
  - **prodServerCICD**:
    - Triggered when a new tag is created on the main branch (e.g., V0.0.1 - major, minor, micro).

### 4. Configuration Process

- Navigate to the repository settings on GitHub.
- Go to the "Actions" tab and click on "Set up a workflow yourself" to create a new workflow file.
- Copy the content of the respective `testserverCICD.yml`, `stageServerCICD.yml`, or `prodServerCICD.yml` file and paste it into the new workflow file.
- Review and customize the configuration as per your project requirements.
- Commit the changes to the main branch to trigger the CI/CD pipelines.

## Conclusion

Configuring CI/CD pipelines with specific trigger points and job configurations streamlines the software development process, ensuring efficient and consistent deployment of applications across different environments.
