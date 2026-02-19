# 🛡️ CyberSentinel – AI Cyber Security Monitoring Tool

An AI-powered SOC-style cybersecurity monitoring system that analyzes real-time system processes, detects suspicious activities, aggregates threats by severity, and visualizes insights through a live interactive dashboard.

---

## 🚀 Overview

**CyberSentinel** is a full-stack AI-driven security monitoring tool designed to simulate real-world Security Operations Center (SOC) behavior.

It:

* Monitors system processes in real time
* Detects suspicious behavior using rule-based logic
* Reduces alert noise via intelligent aggregation
* Displays insights in a live interactive dashboard

This project demonstrates practical **Cybersecurity + AI + Full-Stack Development** skills.

---

## 🔗 GitHub Repository

👉 [https://github.com/SubhamSwain2025/ai-threat-detection-system-main.git](https://github.com/SubhamSwain2025/ai-threat-detection-system-main.git)

---

## ✨ Key Features

* 🔍 Real-time system monitoring
* 🚨 Suspicious process detection
* ⚠️ Severity classification (Low / Medium / High)
* 📊 Live SOC-style dashboard
* 🔄 Auto-refresh monitoring
* 🔔 Live alerts panel
* 📈 Threat frequency tracking
* 📥 CSV threat report export

---

## 🧠 System Architecture

System Monitor
→ Threat Detection Engine
→ SQLite Database
→ FastAPI Analytics APIs
→ React Dashboard

---

## 🛠 Tech Stack

### 🔹 Backend

* Python
* FastAPI
* SQLite
* psutil (System Monitoring)

### 🔹 Frontend

* React.js
* Axios
* Recharts (Data Visualization)

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/SubhamSwain2025/ai-threat-detection-system-main.git
cd ai-threat-detection-system-main
```

---

### 2️⃣ Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend runs at:
[http://127.0.0.1:8000](http://127.0.0.1:8000)

---

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm start
```

Dashboard runs at:
[http://localhost:3000](http://localhost:3000)

---

## 📊 Dashboard Capabilities

* Severity distribution analytics
* Top risky processes tracking
* Live security alerts
* Auto refresh every 5 seconds
* CSV report generation

---

## 🎯 Use Case

* SOC monitoring simulation
* Cybersecurity learning project
* Resume / portfolio showcase
* Security analytics demonstration
* Internship & placement portfolio project

---

## 🔐 Security Design Highlights

* False positives reduced via whitelist logic
* Duplicate alert aggregation using frequency tracking
* Severity-based threat grouping
* Clean structured REST APIs for analytics

---

## 📈 Future Improvements

* ML-based anomaly detection
* Authentication & role-based access control
* Docker containerization
* Cloud-based agent integration
* Advanced historical analytics

---

## 💼 Resume Summary Line

Built an AI-powered cybersecurity monitoring system that analyzes real-time processes, detects suspicious behavior, aggregates threats by severity, and visualizes insights via a live SOC-style dashboard using FastAPI and React.

---

## 👨‍💻 Author

**Subham Swain**
Cybersecurity & AI Enthusiast
Full-Stack Security Developer

🔗 GitHub: [https://github.com/SubhamSwain2025](https://github.com/SubhamSwain2025)
🔗 Project Repo: [https://github.com/SubhamSwain2025/ai-threat-detection-system-main](https://github.com/SubhamSwain2025/ai-threat-detection-system-main)
