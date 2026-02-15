# 🚀 Jenkins CI/CD Pipeline with Docker

## 📌 Objective
This project demonstrates a simple CI/CD pipeline using Jenkins and Docker to automate build, test, and deployment of a Flask application.

---

## 🛠️ Tools Used
- Jenkins
- Docker
- Python (Flask)
- GitHub

---

## 📁 Project Structure

jenkins-ci-cd-demo/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── README.md

---

## ⚙️ Pipeline Stages

1️⃣ Checkout Code  
2️⃣ Build Docker Image  
3️⃣ Test Application  
4️⃣ Deploy Application  

---

## 🔄 How It Works

- Jenkins monitors the GitHub repository.
- On every commit:
  - Code is pulled
  - Docker image is built
  - Container is tested
  - Application is deployed automatically

---

## 🧪 Test Result

After deployment, visit:

http://localhost:5000

You should see:

CI/CD Pipeline is Working Successfully!

---

## 🎯 Learning Outcome

- Understood Jenkins pipeline configuration
- Learned difference between Declarative and Scripted pipeline
- Automated Docker build and deployment
- Implemented CI/CD best practices

