# Azure VM Deployment with Automated Django Application Provisioning

## Overview

This project automates the full deployment of a Django web application on an Azure Virtual Machine using PowerShell and Azure VM Extensions.

The solution eliminates manual setup by provisioning infrastructure and automatically configuring the application after VM creation.

## Architecture

- Azure Resource Group (resource isolation)
- Azure Virtual Machine (Ubuntu Linux)
- PowerShell deployment script (Az module)
- Azure Custom Script Extension (runs installation script)
- Bash installation script (install-app.sh)
- Django web application
- Automated deployment without manual SSH access

## Features

- Automated Azure VM provisioning using PowerShell (Az module)
- Automated application deployment using Azure VM Extensions
- Fully automated post-deployment configuration
- Django application deployment on port 8080
- Artifact-based deployment consistency
- Reproducible infrastructure setup

## Tech Stack

- Microsoft Azure (Virtual Machines)
- PowerShell (Az module)
- Bash scripting
- Django (Python web framework)
- Ubuntu Linux
- GitHub Actions (basic validation)

## Deployment Flow

1. PowerShell script provisions Azure Virtual Machine
2. Azure VM Extension executes installation script (install-app.sh)
3. Repository is cloned on the virtual machine
4. Dependencies are installed automatically
5. Django application is configured and started on port 8080

## Project Structure

- django-app/ - Django application source code
- scripts/ - Supporting automation scripts
- install-app.sh - Linux VM setup script
- task.ps1 - Azure VM provisioning script
- artifacts.json - Deployment metadata
- README.md - Project documentation

## How to Run

### Prerequisites

- Azure subscription
- Azure PowerShell Az module installed
- Logged in to Azure via PowerShell

### Deployment Steps

1. Clone the repository:

git clone <repository-url>
cd azure-vm-django-deployment


2. Authenticate with Azure:

Connect-AzAccount


3. Run deployment script:

pwsh task.ps1


4. Wait for provisioning to complete

5. Access application:

http://<VM_PUBLIC_IP>:8080


## Notes

- This project is intended for learning and demonstration purposes
- No manual SSH access is required for deployment
- All provisioning is handled through Azure automation mechanisms

## Possible Improvements

- Add Terraform/Bicep for full Infrastructure-as-Code coverage
- Add CI/CD pipeline using GitHub Actions
- Add monitoring and logging (Azure Monitor)
- Containerize application using Docker