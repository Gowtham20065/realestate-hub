# RealEstateHub — Distributed Microservices Platform

A production-style real estate platform featuring a TypeScript/Express edge gateway, a Python FastAPI recommendation service, polyglot persistence, Redis atomic rate limiting, and a responsive React management dashboard.

---

## 🏗️ Architecture & What It Does
- **Edge Gateway & Auth (Node.js / Express / TypeScript):** Signed JWT bearer tokens, role-based access control (buyer/agent/admin), and Zod request validation across 18+ endpoints and 7 route modules.
- **Recommendation Engine (Python / FastAPI):** Scikit-learn hybrid cosine-similarity engine providing personalized property scoring and similar property matching.
- **Polyglot Persistence:** PostgreSQL 16 (Prisma 6.4) for relational data (5 tables) + MongoDB for agent reviews and sentiment feedback.
- **Caching & Rate Limiting:** Redis 7 with atomic Lua scripts for token-bucket rate limiting and query caching.
- **Web Dashboard (React):** Client-side routing, protected auth routes, search/filter controls, saved properties, buyer inquiry tracking, and agent lead management.

---

## 🛠️ Tech Stack
- **Backend:** Node.js, Express.js, TypeScript, Python 3.12, FastAPI, scikit-learn, Zod, JWT
- **Databases:** PostgreSQL 16 (Prisma ORM 6.4), MongoDB, Redis 7
- **Frontend:** React, TypeScript, CSS
- **DevOps & Testing:** Docker Compose, GitHub Actions, Jest (Supertest), Pytest

---

## 🚀 How to Run Locally

### Prerequisites
- Docker & Docker Compose installed, OR Node.js 18+ and Python 3.10+

### Option 1: One-Command Docker Compose (Recommended)
`ash
git clone https://github.com/Gowtham20065/realestate-hub.git
cd realestate-hub
docker compose up --build
`

### Option 2: Individual Services
`ash
# 1. Backend Gateway
cd backend
npm install
npx prisma migrate dev
npm run dev

# 2. Recommender Service
cd ../recommender
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --port 8000 --reload

# 3. Frontend Dashboard
cd ../frontend
npm install
npm run dev
`

---

## 🧪 Testing & Key Results
- **Latency Benchmarks:** Cold query latency of 45–55 ms drops to 5–10 ms on a Redis cache hit (>60% reduction).
- **Test Automation:** 15+ automated tests across Jest (ackend/src/__tests__/) and Pytest (
ecommender/test_api.py, 
ecommender/test_recommender.py).
`ash
# Run backend tests
cd backend && npm test

# Run recommender tests
cd recommender && pytest
`

---

## 📸 Application Screenshots & Workflows

### 1. Smart Discovery & Faceted Property Search
| AI-Driven Recommendations & Trending | Faceted Filters & Catalog Browse |
| :---: | :---: |
| ![AI Recommendations](docs/screenshots/ai-recommendations.jpg) | ![Browse Filters](docs/screenshots/browse-filters.jpg) |

### 2. Buyer Inquiries & Collections
| Tour Inquiries & Agent Status Tracking | Saved Properties / Favorites |
| :---: | :---: |
| ![Inquiry Tracker](docs/screenshots/inquiry-tracker.png) | ![Saved Properties](docs/screenshots/saved-properties.jpg) |

### 3. Automated CI/CD Pipeline
| GitHub Actions Multi-Job CI Pipeline (Jest & Pytest Passing) |
| :---: |
| ![CI Pipeline Passing](docs/screenshots/ci-pipeline-tests.jpg) |
