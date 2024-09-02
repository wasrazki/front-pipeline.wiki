Welcome to the front-pipeline (CI/CD Pipeline) wiki!
# Project Title: Secure CI/CD Pipeline 
# Introduction:
## Overview: 
This project is a comprehensive Secure CI/CD Pipeline built using Jenkins, HashiCorp Vault, SonarQube, Grafana, and Prometheus. The pipeline automates the entire process of building, scanning, testing, and deploying applications while integrating robust security practices at every stage. This project ensures that only secure, tested, and signed artifacts make it to production, minimizing risks associated with vulnerabilities.
## Key Features: 
### Jenkins 
### Hashicorp Vault: securely stores secrets (tokens, keys ...) 
### SonarQube: Static Application Security Testing (SAST) tool.
### Grafana/Prometheus
# Pipeline Stages Overview: 
## Pipeline Structure:

### Cleanup Workspace
Purpose: Clean the Jenkins workspace to avoid any conflicts with previous builds.
Command:  `cleanWs()`

### Checkout from SCM
Purpose: Fetch the latest code from the main branch of the Git repository.
Command:  `git branch: "main", credentialsId: 'vault-gitlab-access-token', url:'https://gitlab.com/pfa8681917/devsecops-pipeline-front' `

### Install Modules
Purpose: Install all necessary Node.js modules required for the build.
Command: `sh 'npm install --verbose -d'`

### SBOM Report Generation and Upload: 
Purpose: Generate an SBOM report using Syft and upload it to cloud storage for auditing.
Commands: 
```
sh 'syft packages dir:. --scope AllLayers -o json > sbom.json'
sh 'syft packages dir:. --scope AllLayers -o table > sbom-file'
sh "azcopy copy './sbom-file'  '${SBOM_REPORT_CLOUD_UPLOADING}'  "
```
### SBOM Scanning with Grype: 
Purpose: Scan the SBOM for vulnerabilities using Grype and store the report in cloud storage.
Commands:
```
sh 'grype sbom:./sbom.json > grype-scanning'
sh "azcopy copy './grype-scanning'  '${GRYPE_REPORT_CLOUD_UPLOADING}'  "
```
### SAST with SonarQube:
Runs static code analysis using SonarQube.
### Dockerfile Scanning with Checkov
### Docker Build and Push
### Image Signing with Cosign
### Image Verification
### Image Scanning with Trivy
### Trigger Release Pipeline

 

