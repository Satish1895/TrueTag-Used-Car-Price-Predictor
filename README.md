# T₹ueTag 🚗

**Algorithmic pricing and real-time AI insights specifically tuned for used daily commuter cars.**

![Deployment Status](https://img.shields.io/badge/Deployment-Live-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
[![CI/CD Pipeline](https://github.com/Satish1895/TrueTag-Used-Car-Price-Predictor/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/Satish1895/TrueTag-Used-Car-Price-Predictor/actions)

T₹ueTag is a full-stack machine learning application designed to predict the fair market value of used commuter cars based on historical Cars24 marketplace data. Beyond returning a predicted price, the FastAPI backend calls the Groq API asynchronously (with fallback handling) to generate a short market summary explaining the valuation.

## 🏗️ System Architecture

* **Frontend:** Next.js, React, and Tailwind CSS
* **Backend:** FastAPI (Python) serving REST endpoints (`/api/predict`, `/api/metadata`, `/metrics`)
* **AI/ML:** CatBoost regression model trained on log-transformed prices + Groq LLM integration (`AsyncGroq`)
* **Observability:** FastAPI request metrics exposed via `prometheus-fastapi-instrumentator` (`/metrics`)
* **Infrastructure & CI/CD:** Docker Compose (`frontend`, `backend`, `caddy`) behind Caddy HTTPS reverse proxy on AWS EC2, with GitHub Actions running Pytest before SSH deployment

## 🚀 Live Demo
**[truetagapp.me](https://truetagapp.me)**

## ⚙️ Local Development Setup

### Prerequisites
* Docker & Docker Compose (or Python 3.12+ and Node.js 20+ for local runs)
* A Groq API Key

### Option 1: Docker Compose
1. **Clone the repository**
   ```bash
   git clone https://github.com/Satish1895/TrueTag-Used-Car-Price-Predictor.git
   cd TrueTag-Used-Car-Price-Predictor
   ```
2. **Configure environment variables**
   ```bash
   echo "GROQ_API_KEY=your_groq_api_key" > backend/.env
   ```
3. **Build and run**
   ```bash
   docker compose up -d --build
   ```

### Option 2: Run Backend & Frontend Separately
```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

### Run Backend Tests
```bash
cd backend
python -m pytest
```
