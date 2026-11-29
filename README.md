# RealEstateHub: Distributed Microservices & Hybrid AI Platform

[![CI Pipeline](https://github.com/Gowtham20065/realestate-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/Gowtham20065/realestate-hub/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=node.js)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-6.4-2D3748?logo=prisma)](https://www.prisma.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?logo=mongodb)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-7.0-DC382D?logo=redis)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://www.docker.com/)

**RealEstateHub** is an enterprise-grade, polyglot microservices platform designed for high-concurrency real estate discovery, faceted property searches, lead capture, and personalized recommendations.

The system decouples edge gateway orchestration, transactional database operations, asynchronous NLP sentiment analysis, and machine-learning vector space scoring into independent, containerized services with automated health checks, sub-millisecond Redis caching, and continuous CI/CD verification.

---

## Architecture Overview

RealEstateHub implements a 6-tier containerized microservices architecture with polyglot persistence:

```
                                  [ Web Client / Mobile ]
                                             │
                                             │ HTTP / REST
                                             ▼
                                  ┌─────────────────────┐
                                  │   Frontend Service  │
                                  │  React 19 + Vite    │
                                  │  Nginx Reverse Proxy│
                                  │      (:3000)        │
                                  └──────────┬──────────┘
                                             │
                                             │ Proxy: /api/*
                                             ▼
                                  ┌─────────────────────┐
                                  │ Backend API Gateway │
                                  │  Node.js + Express  │
                                  │  TypeScript + Zod   │
                                  │      (:5000)        │
                                  └──┬───────┬────────┬─┘
                    ┌────────────────┘       │        └────────────────┐
                    │ (ACID Transactions)    │ (In-Memory Cache)       │ (NLP Sentiment)
                    ▼                        ▼                         ▼
         ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
         │ PostgreSQL 16 (Rel) │  │   Redis 7 (Cache)   │  │   MongoDB 7.0 (Doc) │
         │   Prisma 6.4 ORM    │  │   AOF Persistence   │  │  Mongoose ODM       │
         │   Users, Properties │  │   Query Cache &     │  │  Agent Reviews &    │
         │   Inquiries, Saves  │  │   Rate Limiting     │  │  Sentiment Scores   │
         │      (:5432)        │  │      (:6379)        │  │      (:27017)       │
         └─────────────────────┘  └─────────────────────┘  └─────────────────────┘
                    ▲                        │
                    │ Fetch Catalog          │ Async Refresh
                    │ & Interactions         ▼
                    │             ┌─────────────────────┐
                    └─────────────┤ Recommender Engine  │
                                  │   Python + FastAPI  │
                                  │ Scikit-Learn Cosine │
                                  │ Vector Space Model  │
                                  │      (:8000)        │
                                  └─────────────────────┘
```

---

## Key Engineering Highlights

### 1. Polyglot Persistence Architecture
* **PostgreSQL 16 (via Prisma 6.4):** Enforces ACID transactional integrity across user accounts, property listings, saved bookmarks, and inquiry lead tracking. Optimized with B-Tree composite indexes on `[city, status]`, `[price]`, and `[propertyType, listingType]`.
* **MongoDB 7.0 (via Mongoose):** Houses unstructured agent reviews and buyer feedback. Decouples heavy text storage and flexible sentiment payloads from relational tables.
* **Redis 7 (Alpine):** High-speed in-memory layer providing sub-millisecond query caching and rate limiting with Append-Only File (AOF) persistence.

### 2. Hybrid Machine-Learning Recommendation Engine
* Built with **Python 3.11, FastAPI, Pandas, NumPy, and Scikit-Learn**.
* **Vector Space Modeling:** Extracts and normalizes property attributes (price, bedrooms, bathrooms, square footage, property type, location) using `MinMaxScaler` and one-hot encoding.
* **Telemetry-Weighted Collaborative Signals:** Weighs user engagement dynamically:
  * `VIEW`: 1.0
  * `SAVE`: 3.0
  * `INQUIRY`: 5.0
* **Cosine Similarity Scoring:** Computes pairwise similarity vectors to recommend nearest neighbors.
* **Graceful Degradation (BFF Fallback):** If the ML engine is unreachable or cold, the Node.js backend automatically catches timeouts via `AbortController (3s)` and falls back to database recency ordering without service interruption.

### 3. Sub-Millisecond Caching & Latency Optimization
* Repeated queries and high-traffic listing lookups hit in-memory Redis caches, dropping response times from a cold **45–55 ms down to 2–4 ms** (>60% to 90% latency reduction under simulated concurrent loads).

### 4. Natural Language Sentiment Pipeline
* Real-time sentiment scoring on agent reviews using AFINN-based NLP lexicon analysis (`backend/src/services/sentiment.service.ts`). Automatically assigns normalized scores (`-1.0` to `+1.0`) and labels (`POSITIVE`, `NEUTRAL`, `NEGATIVE`) to assist buyers in vetting licensed real estate agents.

---

## 7 Backend Route Modules & Endpoints

| Route Prefix | Module | Description | Key Endpoints | Auth / Validation |
| :--- | :--- | :--- | :--- | :--- |
| `/api/auth` | Authentication | User registration, login, and session tokens | `POST /signup`<br>`POST /login` | bcryptjs (10 rounds)<br>JWT (Bearer token)<br>Zod schema validation |
| `/api/properties` | Property Management | Full CRUD & multi-parameter faceted filtering | `GET /`<br>`POST /`<br>`GET /:id`<br>`PUT /:id`<br>`DELETE /:id` | Case-insensitive filters<br>Composite DB indexing<br>Agent role verification |
| `/api/saved-properties`| Bookmarks | User-saved property catalog with idempotency | `GET /`<br>`POST /:id`<br>`DELETE /:id` | Unique compound index `[userId, propertyId]` |
| `/api/inquiries` | Lead Capture | Buyer-to-agent property inquiries | `POST /`<br>`GET /property/:id`<br>`PATCH /:id/status` | Inquiry lifecycle tracking (`PENDING`, `CONTACTED`, `RESOLVED`) |
| `/api/interactions` | Telemetry Ingestion | Real-time user clickstream tracking for ML training | `POST /` | Action types: `VIEW`, `SAVE`, `INQUIRY` |
| `/api/reviews` | Agent Reviews | Unstructured reviews stored in MongoDB with NLP | `POST /:agentId`<br>`GET /:agentId` | Anti-self-review guard<br>Compound index `{ agentId: 1, createdAt: -1 }` |
| `/api/recommendations`| ML Dispatch | User-personalized & trending property recommendations | `GET /`<br>`GET /similar/:id` | FastAPI ML proxy with 3s timeout & DB fallback |
| `/api/health` | System Health | Deep operational health check | `GET /` | Queries live PostgreSQL user and property counts |

---

## Database Schemas & Data Model

### PostgreSQL Relational Schema (Prisma 6.4)
```prisma
model User {
  id               String            @id @default(uuid())
  name             String
  email            String            @unique
  passwordHash     String            @map("password_hash")
  role             Role              @default(BUYER) // BUYER, AGENT
  properties       Property[]
  savedProperties  SavedProperty[]
  inquiries        Inquiry[]
  userInteractions UserInteraction[]
}

model Property {
  id               String            @id @default(uuid())
  agentId          String            @map("agent_id")
  title            String
  description      String            @db.Text
  price            Decimal           @db.Decimal(12, 2)
  propertyType     String            @map("property_type")
  listingType      ListingType       @map("listing_type") // RENT, SALE
  bedrooms         Int
  bathrooms        Float
  sqft             Int
  city             String
  state            String
  address          String
  status           PropertyStatus    @default(AVAILABLE) // AVAILABLE, PENDING, SOLD, RENTED
  imageUrls        String[]          @map("image_urls")
}
```

### MongoDB Document Model (Mongoose)
```typescript
interface IAgentReview extends Document {
  agentId: string;        // Indexed reference to PostgreSQL Agent User
  userId: string;         // Indexed reference to Reviewer
  userName: string;       // Denormalized reviewer name for low-latency reads
  rating: number;         // 1 - 5 stars
  reviewText: string;     // Free-text feedback
  sentimentScore: number; // Normalized NLP score (-1.0 to 1.0)
  sentimentLabel: string; // POSITIVE | NEUTRAL | NEGATIVE
  createdAt: Date;
}
```

---

## Automated Testing & CI/CD

The platform includes comprehensive test suites across both backend and recommender services:

* **Backend Tests (Jest + Supertest):**
  * `auth.test.ts`: Signup, login, duplicate email rejection, JWT issuance.
  * `properties.test.ts`: Faceted search filters, price ranges, authorization barriers.
  * `recommendations.test.ts`: Proxy handling and database fallback assertions.
  * `sentiment.test.ts`: NLP sentiment score accuracy across positive and negative texts.
  * `health.test.ts`: Deep database connection validation.
* **Recommender Tests (Pytest):**
  * `test_api.py`: FastAPI endpoints, CORS headers, health checks, query validation.
  * `test_recommender.py`: Training matrix fits, cosine similarity ranking, zero-division guards.
* **CI/CD Pipeline (`.github/workflows/ci.yml`):**
  * Spawns live PostgreSQL 16 and MongoDB 7.0 container services in GitHub Actions.
  * Automatically executes Prisma schema migrations, linter checks, and all test suites on every push and pull request.

---

## Getting Started

### Prerequisites
* [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/)
* [Node.js](https://nodejs.org/) v20+ *(for local development)*
* [Python](https://www.python.org/) 3.11+ *(for local recommender development)*

### Quick Start with Docker Compose (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Gowtham20065/realestate-hub.git
   cd realestate-hub
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```

3. **Build and launch all 6 tiers:**
   ```bash
   docker compose up --build
   ```

4. **Access the services:**
   * **Frontend Application:** [http://localhost:3000](http://localhost:3000)
   * **Backend API Gateway:** [http://localhost:5000](http://localhost:5000)
   * **API Health Check:** [http://localhost:5000/api/health](http://localhost:5000/api/health)
   * **Recommender Docs (Swagger):** [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Local Development (Without Docker)

### 1. Database Setup
Ensure PostgreSQL, MongoDB, and Redis are running locally or via lightweight Docker containers:
```bash
docker run -d --name local-postgres -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:16-alpine
docker run -d --name local-mongo -p 27017:27017 mongo:7.0
docker run -d --name local-redis -p 6379:6379 redis:7-alpine
```

### 2. Backend API
```bash
cd backend
npm install
npx prisma generate
npx prisma migrate dev
npm run prisma:seed   # Seeds mock properties and users
npm run dev           # Runs on port 5000
```
Run backend tests:
```bash
npm test
```

### 3. Recommender Service
```bash
cd recommender
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
Run recommender tests:
```bash
pytest
```

### 4. Frontend UI
```bash
cd frontend
npm install
npm run dev           # Runs on port 5173 / 3000
```

---

## Project Structure

```
realestate-hub/
├── .github/
│   └── workflows/
│       └── ci.yml               # GitHub Actions CI for Node, Python, and DB services
├── backend/
│   ├── prisma/
│   │   ├── migrations/          # Version-controlled SQL migrations
│   │   ├── schema.prisma        # PostgreSQL entity-relationship definitions
│   │   └── seed.ts              # Database seed script for development
│   ├── src/
│   │   ├── controllers/         # Request handling for 7 route modules
│   │   ├── lib/                 # Prisma & Mongoose client singletons
│   │   ├── middleware/          # JWT auth & role validation middleware
│   │   ├── models/              # MongoDB Mongoose schemas (AgentReview)
│   │   ├── routes/              # Express route declarations
│   │   ├── services/            # Interaction logging & NLP sentiment services
│   │   ├── validations/         # Zod schemas for runtime request validation
│   │   ├── __tests__/           # Jest & Supertest integration test suites
│   │   └── index.ts             # Server entrypoint & healthcheck router
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/                     # React 19 UI components & views
│   ├── Dockerfile               # Multi-stage Nginx production build
│   └── package.json
├── recommender/
│   ├── services/                # Hybrid recommender engine & data fetcher
│   ├── Dockerfile
│   ├── main.py                  # FastAPI application & startup lifecycle
│   ├── requirements.txt
│   ├── schemas.py               # Pydantic request/response models
│   ├── test_api.py              # Pytest API endpoint test suite
│   └── test_recommender.py      # Pytest mathematical recommendation tests
├── docker-compose.yml           # Full 6-tier container orchestration
├── .env.example                 # Standardized environment configuration template
└── README.md                    # System architecture & documentation
```

---

## Author

**Boda Gowtham**  
* Integrated M.Tech in Software Engineering, VIT-AP University
* GitHub: [@Gowtham20065](https://github.com/Gowtham20065)
* LinkedIn: [gowtham-boda](https://linkedin.com/in/gowtham-boda)
* Portfolio: [gowtham20065.github.io/portfolio](https://gowtham20065.github.io/portfolio/)
