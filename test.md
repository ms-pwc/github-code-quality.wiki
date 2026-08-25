# 🚀 Project Name – Azure DevOps Overview

> [Home](Home) > test

## 📌 1. Introduction

This wiki provides an overview of the project, architecture, CI/CD pipelines, and operational guidelines.

  

---

  

## 🧩 2. Project Overview

- **Project Name**: Sample-App

- **Environment**: Dev / QA / Prod

- **Cloud**: Azure

- **Repo**: Azure DevOps Repos

- **Pipeline Tool**: Azure Pipelines

  

---

  

## 🏗️ 3. Architecture

  

### High-Level Architecture

- Frontend hosted on App Service

- Backend APIs deployed on AKS

- Database hosted in Azure SQL

- Storage using Azure Blob

  

### Diagram

![Architecture Diagram](./images/architecture.png)

  

---

  

## ⚙️ 4. CI/CD Pipeline

  

### Build Pipeline

- Trigger: PR / Commit to main branch 

- Steps:

  - Restore dependencies

  - Build application

  - Run unit tests

  - Publish artifacts

  

### Release Pipeline

- Deploy to Dev → QA → Prod

- Uses approval gates before production

- Secrets managed via Azure Key Vault

  

---

  

## 🔐 5. Security Best Practices

- Use Managed Identity instead of secrets

- Store secrets in Key Vault

- Enable RBAC for all resources

- Scan images using Trivy

  

---

  

## 📦 6. Repository Structure