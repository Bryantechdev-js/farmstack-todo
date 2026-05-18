# 🌿 AgriStarter — AI-Powered SaaS Platform for Farmers in Cameroon

> Bachelor of Technology Final Year Project · PHIBMAT University · April 2026  
> Author: **DJATIO TESSA GULLIT BRYAN** · Supervisor: MR. TER JOEL

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Project Structure](#3-project-structure)
4. [Quick Start](#4-quick-start)
5. [Environment Variables](#5-environment-variables)
6. [API Reference](#6-api-reference)
7. [Running Tests](#7-running-tests)
8. [Background Jobs](#8-background-jobs)
9. [Disease Detection Setup](#9-disease-detection-setup)
10. [Architecture Decisions](#10-architecture-decisions)

---

## 1. Project Overview

AgriStarter solves five critical problems for beginner farmers in Cameroon:

| Problem | AgriStarter Solution |
|---------|---------------------|
| No farm planning knowledge | AI-generated 90-day business plan |
| Crop disease losses (21–53%) | CNN disease detection via camera |
| Missing daily guidance | AI daily task scheduler + email/SMS |
| Market access failures | Integrated vendor marketplace |
| Fragmented tools | Single unified platform |

**Key metrics achieved:**
- CNN F1-Score: **94.8%** on TOM2024 West African dataset
- SUS Usability Score: **91.2** (Excellent)
- Projected yield improvement: **+42.9%**
- Price: **5,000 XAF/month** (~USD 8)

---

## 2. Tech Stack

### Backend
| Tool | Version | Purpose |
|------|---------|---------|
| FastAPI | 0.136 | REST API framework |
| MongoDB Atlas | 7.0 | Database |
| Redis (RedisLabs) | 6.4 | Caching + rate limiting |
| Celery | 5.6 | Background job scheduler |
| OpenRouter | latest | AI (GPT-4o-mini) |
| Argon2 | 25.1 | Password hashing |
| python-jose | 3.5 | JWT tokens |

### Frontend
| Tool | Version | Purpose |
|------|---------|---------|
| Next.js | 15 | React framework (SSR + PWA) |
| TypeScript | 5 | Type safety |
| Tailwind CSS | 4 | Utility styling |
| GSAP | 3 | Professional animations |
| Axios | 1.7 | HTTP client |
| Teachable Machine | latest | Browser CNN inference |

---

## 3. Project Structure

```
fam-todo/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py          # Register, login, logout
│   │   │   ├── todo.py          # Full CRUD for todos
│   │   │   └── agri.py          # Farm profile, AI plan, tasks, disease, marketplace
│   │   ├── core/
│   │   │   ├── AI_brain.py      # OpenRouter AI functions
│   │   │   ├── background_jobs.py  # Celery daily task scheduler
│   │   │   ├── middleware.py    # Auth middleware
│   │   │   ├── notifications.py # Email (Gmail) + SMS (Twilio)
│   │   │   ├── rate_limiter.py  # SlowAPI rate limiting
│   │   │   ├── redis_catch.py   # Redis cache helpers
│   │   │   └── security.py      # JWT + Argon2 password hashing
│   │   ├── db/
│   │   │   └── db.py            # MongoDB connection
│   │   └── models/
│   │       ├── authModels.py    # Pydantic auth schemas
│   │       ├── todoModel.py     # Todo schemas
│   │       └── agriModels.py    # Farm profile, marketplace, disease schemas
│   ├── tests/
│   │   ├── conftest.py          # Fixtures, fake DB, test client
│   │   ├── test_auth.py         # Auth tests
│   │   ├── test_todos.py        # Todo CRUD tests
│   │   └── test_agri.py         # AgriStarter feature tests
│   ├── main.py                  # FastAPI app entry point
│   ├── pytest.ini               # Pytest configuration
│   └── requirment.txt           # Python dependencies
│
├── frontend/
│   ├── app/
│   │   ├── page.tsx             # Landing page
│   │   ├── layout.tsx           # Root layout
│   │   ├── globals.css          # Design system + CSS variables
│   │   ├── auth/
│   │   │   ├── login/page.tsx   # Login page
│   │   │   └── register/page.tsx # Register page
│   │   └── dashboard/
│   │       ├── layout.tsx       # Sidebar navigation
│   │       ├── todos/page.tsx   # Todo CRUD
│   │       ├── tasks/page.tsx   # AI farm tasks
│   │       ├── plan/page.tsx    # 90-day farm plan
│   │       ├── disease/page.tsx # Disease detection
│   │       └── marketplace/page.tsx # Vendor marketplace
│   ├── lib/
│   │   └── api.ts               # All API calls (axios)
│   └── next.config.ts           # Next.js configuration
│
└── DISEASE_DETECTION_GUIDE.md   # Teachable Machine setup guide
```

---

## 4. Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- MongoDB Atlas account (free tier)
- Redis account (RedisLabs free tier)

### Backend Setup

```bash
cd backend

# Install dependencies
pip install -r requirment.txt

# Configure environment (see Section 5)
cp .env.example .env
# Edit .env with your credentials

# Start the API server
uvicorn main:app --reload --port 8000

# API docs available at:
# http://localhost:8000/docs
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev

# App available at:
# http://localhost:3000
```

### Start Background Jobs (Daily Task Scheduler)

```bash
cd backend

# Terminal 1 — Celery worker
celery -A app.core.background_jobs worker --loglevel=info

# Terminal 2 — Celery beat (scheduler)
celery -A app.core.background_jobs beat --loglevel=info
```

---

## 5. Environment Variables

Create `backend/.env` with the following:

```env
# MongoDB Atlas (free tier at mongodb.com)
MONGODB_URL=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/?appName=Cluster0

# JWT Secret (change this in production!)
SECRET=your-super-secret-jwt-key

# Redis (free tier at redis.com)
# Must be full URL format: redis://:password@host:port
REDIS_URL=redis://:your_password@redis-xxxxx.c341.af-south-1-1.ec2.cloud.redislabs.com:15108

# OpenRouter AI (get key at openrouter.ai)
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxx

# Gmail SMTP (free — use App Password, not your real password)
# Enable 2FA → Google Account → Security → App Passwords
EMAIL_ADDRESS=your_gmail@gmail.com
EMAIL_PASSWORD=your_16_char_app_password

# Twilio SMS (free trial at twilio.com)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

---

## 6. API Reference

All protected routes require a valid `login-token` cookie (set automatically on login).

### Authentication

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/api/v1/register` | `{username, email, password, phone?}` | Create account |
| POST | `/api/v1/login` | `{email, password}` | Login, sets cookie |
| POST | `/api/v1/logout` | — | Clear cookie |

### Todos (CRUD)

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| GET | `/api/v1/todos` | — | Get all todos (cached 60s) |
| POST | `/api/v1/todo` | `{title, description?, priority?}` | Create todo |
| GET | `/api/v1/todo/:id` | — | Get single todo |
| PUT | `/api/v1/todo/:id` | `{title?, description?, priority?, status?}` | Update todo |
| DELETE | `/api/v1/todo/:id` | — | Delete todo |
| POST | `/api/v1/todo/:id/comments` | `{text}` | Add comment |
| DELETE | `/api/v1/todo/:id/comments` | `{text}` | Remove comment |
| POST | `/api/v1/todo/:id/likes` | — | Toggle like |
| POST | `/api/v1/todo/:id/bookmarks` | — | Toggle bookmark |

### AgriStarter Features

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/api/v1/farm-profile` | `{crop, region, farm_size_ha, budget_xaf}` | Save farm profile |
| GET | `/api/v1/farm-profile` | — | Get farm profile |
| POST | `/api/v1/farm-plan` | — | Generate 90-day AI plan |
| GET | `/api/v1/farm-plan` | — | Get saved plan |
| GET | `/api/v1/daily-tasks` | — | Get today's AI tasks |
| PATCH | `/api/v1/daily-tasks/:id/complete` | — | Mark tasks done |
| GET | `/api/v1/task-history` | — | Get past 90 days of tasks |
| POST | `/api/v1/disease-detection` | `{crop, detected_disease, confidence_percent}` | Log detection + get AI recommendation |
| GET | `/api/v1/disease-history` | — | Get past detections |
| POST | `/api/v1/marketplace` | `{title, description, price_xaf, category, quantity, location}` | Create listing |
| GET | `/api/v1/marketplace` | `?category=&region=` | Browse listings |
| DELETE | `/api/v1/marketplace/:id` | — | Delete listing |

### Rate Limits

| Endpoint | Limit |
|----------|-------|
| POST `/register` | 3 requests/minute |
| POST `/login` | 5 requests/minute |
| All other routes | No limit (Redis-backed) |

---

## 7. Running Tests

```bash
cd backend

# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific test file
pytest tests/test_todos.py -v

# Run specific test
pytest tests/test_todos.py::test_create_todo -v

# Run with coverage report
pytest --cov=app --cov-report=term-missing
```

### Test Architecture

Tests use:
- **`pytest-asyncio`** — async test support
- **`httpx.AsyncClient`** — real HTTP requests against the FastAPI app
- **`FakeDB`** — in-memory MongoDB mock (no real DB needed)
- **`unittest.mock`** — mock Redis, AI calls, and external services

No real MongoDB, Redis, or API keys are needed to run tests.

### Test Coverage

| Module | Tests |
|--------|-------|
| `test_auth.py` | Register, login, logout, duplicate email, wrong password, protected routes |
| `test_todos.py` | Create, read, update, delete, comments, likes, bookmarks, invalid IDs |
| `test_agri.py` | Farm profile, AI plan, daily tasks, task completion, disease detection, marketplace CRUD |

---

## 8. Background Jobs

The Celery scheduler runs every day at **6:00 AM Africa/Douala time**.

### What it does:
1. Finds all users with a farm profile
2. Skips users who already have tasks for today
3. Calls AI to generate 3–5 personalised tasks for each user
4. Saves tasks to MongoDB `daily_tasks` collection
5. Sends email via Gmail SMTP (free)
6. Sends SMS via Twilio (free trial)

### Manual trigger (for testing):

```python
# In Python shell
from app.core.background_jobs import generate_and_send_daily_tasks
generate_and_send_daily_tasks()
```

### Email Setup (Gmail)

1. Enable 2-Factor Authentication on your Google account
2. Go to: Google Account → Security → 2-Step Verification → App Passwords
3. Create an App Password for "Mail"
4. Use that 16-character password as `EMAIL_PASSWORD` in `.env`

### SMS Setup (Twilio Free Trial)

1. Sign up at https://www.twilio.com/try-twilio
2. Get your Account SID and Auth Token from the dashboard
3. Get a free phone number
4. Add to `.env` as `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`

> **Note:** Twilio free trial can only send SMS to verified numbers. Upgrade to a paid plan for production.

---

## 9. Disease Detection Setup

See **`DISEASE_DETECTION_GUIDE.md`** for the full step-by-step guide.

**Quick summary:**

1. Go to https://teachablemachine.withgoogle.com
2. Create an Image Project with one class per disease (e.g., "Fall Armyworm", "Healthy Maize")
3. Upload 50–200 photos per class (use TOM2024 dataset images)
4. Click "Train Model" → "Export" → "TensorFlow.js" → "Upload"
5. Copy the model URL
6. Replace `YOUR_MODEL_ID` in `frontend/app/dashboard/disease/page.tsx`

The model runs **entirely in the browser** — no server needed, works offline.

---

## 10. Architecture Decisions

### Why OpenRouter instead of OpenAI directly?
OpenRouter provides access to multiple AI models (GPT-4o-mini, Claude, Llama) through one API key, with automatic fallback and lower costs. GPT-4o-mini costs ~$0.001 per farm plan generation.

### Why Redis for caching?
- Farm plans are cached for 24 hours (expensive AI call, rarely changes)
- Todo lists are cached for 60 seconds (reduces DB load)
- Rate limiting uses Redis to persist counts across server restarts

### Why Celery for background jobs?
Celery with Redis as broker allows tasks to run on a schedule independent of the web server. Even if the FastAPI server restarts, scheduled tasks continue running.

### Why MongoDB?
Flexible schema handles diverse farm profiles (different crops have different data shapes). Atlas free tier provides 512MB — sufficient for thousands of users.

### Why Argon2 for passwords?
Argon2 is the winner of the Password Hashing Competition (2015) and is recommended by OWASP. It's memory-hard, making brute-force attacks expensive.
#   f a r m - s t a c k - t o d o - a p p - m a s t e r y  
 #   f a r m - s t a c k - t o d o - a p p - m a s t e r y  
 