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
Purpose: Perform static analysis of the codebase to identify vulnerabilities.    
Commands:   
``` 
withSonarQubeEnv(installationName: 'sonarqube-scanner' , credentialsId: 'vault-sonarqube-access-token'){
    sh """
        sonar-scanner \
        -Dsonar.projectKey=angular-scanning \
        -Dsonar.sources=src \
        -Dsonar.tests=src \
        -Dsonar.test.inclusions=**/*.spec.ts \
        -Dsonar.exclusions=**/node_modules/**,**/dist/** \
        -Dsonar.typescript.lcov.reportPaths=coverage/lcov.info \
        -Dsonar.host.url=${SONARQUBE_URL} \
        -Dsonar.login=${SONARQUBE_ACCESS_TOKEN}
    """
}
``` 
### Dockerfile Scanning with Checkov   
Purpose: Scan the Dockerfile for security misconfigurations and best practice violations.    
Commands: ` sh "/home/jenkinsagentuser/.local/bin/checkov -f Dockerfile > dockerfile-scan || true" ` 
### Docker Build and Push
Purpose: Build the Docker image and push it to a Docker registry.   
Commands: 
```
docker_image = docker.build "${IMAGE_NAME}"
docker_image.push("${IMAGE_TAG}")
docker_image.push('latest')
```  
### Image Signing with Cosign: 
Purpose: Sign the Docker image using Cosign for integrity verification.    
Commands: 
```
sh """
cosign sign --yes --key /home/jenkinsagentuser/cosign.key ${IMAGE_NAME}:${IMAGE_TAG}
cosign sign --yes --key /home/jenkinsagentuser/cosign.key ${IMAGE_NAME}:latest
"""
```

### Image Verification
Purpose: Verify the signed Docker image to ensure its authenticity.   
Commands: 
```
sh """
cosign verify --key /home/jenkinsagentuser/cosign.pub ${IMAGE_NAME}:${IMAGE_TAG} 
cosign verify --key /home/jenkinsagentuser/cosign.pub ${IMAGE_NAME}:latest 
"""
``` 


### Image Scanning with Trivy:
Purpose: Scan the Docker image for vulnerabilities using Trivy and upload the report to cloud storage.     
Commands: 
` sh "trivy image --no-progress --exit-code 0 --severity HIGH,CRITICAL ${IMAGE_NAME}:${IMAGE_TAG} > trivy-image-scan" `


# Download and Installation Guide 
## Jenkins Controller 
### The OS: Linux (Ubuntu 22.04 LTS) 
### Update Package Repository and Upgrade Packages
```
sudo apt update
sudo apt upgrade
```
### Installation of Java
 ```
sudo apt update
sudo apt install fontconfig openjdk-17-jre
java -version
```
### Agent installation 
```
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

## SonarQube
### Update Package Repository and Upgrade Packages
```
sudo apt update
sudo apt upgrade
```

### PostgreSQL 
Add PostgresSQL repository
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget -qO- https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo tee /etc/apt/trusted.gpg.d/pgdg.asc &>/dev/null
```
Install PostgreSQL   
```
sudo apt update
sudo apt-get -y install postgresql postgresql-contrib
sudo systemctl enable postgresql
``` 
Create Database for Sonarqube
```
//Set password for postgres user
sudo passwd postgres 
// Change to the postgres user 
su - postgres 
// Create database user postgres
createuser sonar 
// Set password and grant privileges
psql 
ALTER USER sonar WITH ENCRYPTED password 'sonar';
CREATE DATABASE sonarqube OWNER sonar;
grant all privileges on DATABASE sonarqube to sonar;
\q
exit
```









 

