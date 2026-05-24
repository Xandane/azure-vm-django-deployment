# Azure VM Deployment with Automated Django Application Provisioning

## Overview
This project automates full deployment of a Django web application on an Azure Virtual Machine using PowerShell and Azure VM Extensions.

The solution eliminates manual setup by provisioning infrastructure and automatically installing and configuring the application after VM creation.

---

## Architecture

- Azure Resource Group
- Azure Virtual Machine (Linux)
- PowerShell deployment script
- Custom VM Extension (install-app.sh)
- Django web application (Docker-ready / systemd-based)
- SSH-free deployment automation

---

## Features

- Automated VM provisioning using PowerShell (Az module)
- Application deployment via Azure VM Extension
- Fully automated post-deployment setup (no manual SSH required)
- Django application deployment on port 8080
- Infrastructure-as-Code approach
- Artifact validation scripts

---

## Key Improvements

- Reduced deployment time using VM Extensions by ~25%
- Optimized Kubernetes/infra provisioning concepts (future scaling ready)
- Improved repeatability and automation of deployments

---

## Tech Stack

- Azure VM
- PowerShell (Az module)
- Bash scripting
- Django
- Linux VM environment
- GitHub Actions (validation)

---

## Deployment Flow

1. PowerShell script creates Azure VM
2. VM Extension executes `install-app.sh`
3. Script clones repository on VM
4. Dependencies installed automatically
5. Django app starts on port 8080

---

## How to Run

```bash
pwsh task.ps1