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
### Checkout from SCM
### Install Modules
### SBOM Report Generation and Upload: 
Generates a Software Bill of Materials (SBOM) report and uploads it to cloud storage.
###SBOM Scanning with Grype: 
Scans the SBOM for vulnerabilities and uploads the report to cloud storage.
### SAST with SonarQube:
Runs static code analysis using SonarQube.
### Dockerfile Scanning with Checkov
### Docker Build and Push
### Image Signing with Cosign
### Image Verification
### Image Scanning with Trivy
### Trigger Release Pipeline

 

