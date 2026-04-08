# 🚀 DevOps Demo Project – Docker + CI/CD

## 📌 Overview

This project demonstrates basic DevOps practices by containerizing a Node.js application and setting up a CI/CD pipeline using GitHub Actions.

---

## Live Link
- Live: https://devops-demo-app-2nbg.onrender.com
---

## 🛠️ Tech Stack

* Node.js
* Docker
* GitHub Actions (CI/CD)
* Git & GitHub

---

## 📂 Project Structure

```
.
├── index.js
├── package.json
├── Dockerfile
└── .github/workflows/ci.yml
```

---

## 🐳 Docker Setup

### Build Image

```bash
docker build -t devops-demo .
```

### Run Container

```bash
docker run -p 3000:3000 devops-demo
```

---

## ⚙️ CI/CD Pipeline

* Triggered on every push to `main` branch
* Installs dependencies
* Runs the application
* Ensures build success

---

## ▶️ Run Locally

```bash
npm install
npm start
```

---

## 🌐 Deployment (Optional)

Can be deployed using platforms like Render / Railway / AWS.

---

## 📚 Learning Outcomes

* Containerization using Docker
* CI/CD automation with GitHub Actions
* Basic DevOps workflow understanding
* Application deployment concepts

---

