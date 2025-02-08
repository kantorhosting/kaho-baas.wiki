# Kaho BaaS Wiki

Welcome to the **Kaho BaaS Wiki**! This documentation will help you understand how to use, configure, and contribute to Kaho BaaS.

## 📌 Table of Contents

1. [Getting Started](#getting-started)
2. [Configuration](#configuration)
3. [API Reference](#api-reference)
4. [Authentication](#authentication)
5. [Database Management](#database-management)
6. [Serverless Functions](#serverless-functions)
7. [Deployment Guide](#deployment-guide)
8. [Contributing](#contributing)
9. [FAQ & Troubleshooting](#faq--troubleshooting)

---

## 🚀 Getting Started

Kaho BaaS is an open-source **Backend as a Service** built with Go. Follow these steps to get started:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/kantorhosting/kaho-baas.git
   cd kaho-baas
   ```
2. **Install Dependencies**
   ```bash
   go mod tidy
   ```
3. **Run the Server**
   ```bash
   go run cmd/api/main.go
   ```
4. **Access the API** at `http://localhost:8080`.

For more details, check the **[Getting Started Guide](#getting-started)**.

---

## ⚙️ Configuration

To configure Kaho BaaS, set the following environment variables:
```env
PORT=8080
APP_ENV=local
BLUEPRINT_DB_HOST=psql_bp
BLUEPRINT_DB_PORT=5432
BLUEPRINT_DB_DATABASE=blueprint
BLUEPRINT_DB_USERNAME=melkey
BLUEPRINT_DB_PASSWORD=password1234
BLUEPRINT_DB_SCHEMA=public
```
More details can be found in the **[Configuration Guide](#configuration)**.

---

## 📖 API Reference

Kaho BaaS provides a **REST and GraphQL API** for managing your backend. Explore available endpoints in the **[API Reference](#api-reference)**.

---

## 🔑 Authentication

Kaho BaaS supports **JWT, OAuth, and API Key authentication**. Learn how to secure your application in the **[Authentication Guide](#authentication)**.

---

## 🗄 Database Management

Easily manage your backend database with Kaho BaaS. Supported databases and query options are documented in the **[Database Management Guide](#database-management)**.

---

## 🛠 Serverless Functions

Deploy custom backend logic without managing servers. Check the **[Serverless Functions Guide](#serverless-functions)**.

---

## ☁️ Deployment Guide

Deploy Kaho BaaS on **Docker, Kubernetes, or Cloud Platforms**. Follow the **[Deployment Guide](#deployment-guide)**.

---

## 🤝 Contributing

We welcome contributions! Read the **[Contributing Guide](#contributing)** to learn how to get involved.

---

## ❓ FAQ & Troubleshooting

Having issues? Find solutions in the **[FAQ & Troubleshooting Guide](#faq--troubleshooting)**.
