# Task 1: CI/CD Pipeline Using Azure

A Dockerized Nginx web app with an Azure Pipelines workflow. Pull requests build and smoke-test the container. A successful change to main pushes a versioned image to Azure Container Registry (ACR), deploys it to Azure App Service, and checks the live page.

## Overview

The sample app serves an Azure CI/CD project landing page. Azure Pipelines builds the Docker image, starts it for an HTTP smoke check, and publishes the build-ID-tagged image to ACR. The deploy stage updates an App Service Linux web app and confirms it returns the expected page.

## Architecture

~~~text
GitHub pull request or push to main
                 |
                 v
        Azure Pipelines
                 |
        Docker build + smoke check
                 |
       +---------+-----------+
       |                     |
 Pull request             main branch
 validate only                |
                              v
                     Push image to ACR
                              |
                              v
                  Deploy image to App Service
                              |
                              v
                 Check live HTTP response
~~~

## Project structure

~~~text
.
├── azure-pipelines.yml   # Build, ACR push, App Service deploy, smoke checks
├── Dockerfile            # Nginx container image
├── index.html            # Azure pipeline project page
├── serve-local.js        # Local preview on port 8081
└── README.md             # Setup and monitoring guide
~~~

## Technical stack

- Azure Pipelines
- Azure Container Registry
- Azure App Service for Linux custom containers
- Docker
- Nginx Alpine
- HTML

## Run locally

Choose one preview method at a time because both use host port 8081.

### Docker container

Install and start Docker Desktop or Docker Engine. From the repository folder, run:

~~~powershell
docker build -t ci-cd-webapp .
docker run -d --name ci-cd-webapp-local -p 8081:80 ci-cd-webapp
~~~

Open [http://localhost:8081](http://localhost:8081). This maps host port 8081 to Nginx's container port 80. Stop and remove the container with:

~~~powershell
docker rm -f ci-cd-webapp-local
~~~

### Node.js preview

This serves the same project page without Docker. From PowerShell in the repository folder, run:

~~~powershell
node .\serve-local.js
~~~

Open [http://localhost:8081](http://localhost:8081) and keep the terminal open while using the preview.

## Azure resource setup

Create these resources in your Azure subscription:

1. Azure Container Registry.
2. Linux App Service web app configured for a custom container.
3. An App Service plan that supports Linux containers.

The app's system-assigned managed identity needs pull access to ACR. In Azure Cloud Shell (Bash), replace the names and run:

~~~bash
RESOURCE_GROUP="your-resource-group"
APP_NAME="your-linux-web-app"
ACR_NAME="your-registry-name"

az acr config authentication-as-arm update --registry "$ACR_NAME" --status enabled
PRINCIPAL_ID=$(az webapp identity assign --resource-group "$RESOURCE_GROUP" --name "$APP_NAME" --query principalId --output tsv)
ACR_ID=$(az acr show --resource-group "$RESOURCE_GROUP" --name "$ACR_NAME" --query id --output tsv)
az role assignment create --assignee "$PRINCIPAL_ID" --scope "$ACR_ID" --role AcrPull
az webapp config set --resource-group "$RESOURCE_GROUP" --name "$APP_NAME" --generic-configurations '{"acrUseManagedIdentityCreds": true}'
~~~

## Azure DevOps setup

In Azure DevOps, create these service connections under **Project settings → Service connections**:

- Azure Resource Manager connection for deployments; workload identity federation is recommended.
- Docker Registry connection for ACR with permission to push images.

In azure-pipelines.yml, replace the placeholder values with:
- acrLoginServer: your ACR login server, such as myregistry.azurecr.io
- acrServiceConnection: the exact name of the ACR Docker Registry connection
- azureServiceConnection: the exact name of the Azure Resource Manager connection
- webAppName: the App Service name

Then create a pipeline:
1. Open **Pipelines → New pipeline** in Azure DevOps.
2. Choose GitHub and authorize the repository annemsreeja267-dev/CI-CD-pipeline-using-azure.
3. Select **Existing Azure Pipelines YAML file** and choose /azure-pipelines.yml.
4. Authorize the service connections and run the pipeline.

Do not commit credentials or registry passwords. Keep them in service connections.

## Pipeline flow and monitoring

- Pull requests to main build and smoke-test the image; they do not push to ACR or deploy.
- Changes to main build and test the image, push the build ID tag to ACR, deploy it to App Service, and check the live response.
- View run results and task logs in **Azure DevOps → Pipelines → Runs**.
- Verify the image tag under **ACR → Repositories → ci-cd-webapp**.
- Investigate container startup or availability issues in the App Service **Log stream** and **Metrics** views.

## Limitations and future work

- The sample site is static and has no backend or database.
- Azure resources and service connections must exist before the pipeline can deploy.
- ACR and App Service usage may incur charges.
- A useful next improvement is a staging slot with a smoke check before swapping to production.

## References

- [Deploy a container to App Service with Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/apps/cd/deploy-docker-webapp?view=azure-devops)
- [Configure App Service to pull from ACR with managed identity](https://learn.microsoft.com/en-us/azure/app-service/configure-custom-container?pivots=container-linux&tabs=debian)

## Summary

This project demonstrates container build validation, ACR publishing, automated App Service deployment, and post-deployment monitoring through Azure Pipelines.
