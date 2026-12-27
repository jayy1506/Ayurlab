# Ayurlab — Ayurvedic Virtual Laboratory

![React](https://img.shields.io/badge/React-3776AB) ![Node.js](https://img.shields.io/badge/Node.js-009688) ![Gemini](https://img.shields.io/badge/Gemini-646CFF)

**BAMS practical simulations and educational AI**

[Practical specification](PRACTICAL_PROCESS_SPEC.md) · [Experiments](README_EXPERIMENTS.md) · [Docs](docs/)

---

> Educational simulation; clinical validity has not been independently established.

[![CI/CD Pipeline](https://github.com/jayy1506/Ayurlab/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/jayy1506/Ayurlab/actions/workflows/ci-cd.yml)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](./package.json)
[![Tests: 30 passing](https://img.shields.io/badge/tests-30%20passing-brightgreen.svg)](./tests)
[![Node Version](https://img.shields.io/badge/node-%3E%3D22.12.0-green.svg)](./frontend/package.json)

> **An Interactive Digital Simulation Laboratory and Generative AI Assistant for BAMS Medical Students, Researchers, and Practitioners in *Rasashastra & Bhaishajya Kalpana* (Ayurvedic Pharmaceutical Sciences).**

---

## 📖 Executive Summary

**Ayurlab** is a full-stack interactive virtual laboratory and educational platform designed to modernize Ayurvedic pharmaceutical training across the BAMS practical curriculum.

Traditional Ayurvedic drug preparation requires strict procedural adherence to classical texts (*Charaka Samhita*, *Sushruta Samhita*, *Rasa Tarangini*, *Sharangadhara Samhita*), precise thermal regulation (*Agni Pariksha*), multi-stage purification (*Shodhana*), and accurate observation of preparation endpoints (*Siddhi Lakshana*). Ayurlab replicates physical laboratory compounding through an interactive drag-and-drop & touch-accessible simulation canvas, video demonstrations, deterministic evaluation engines, in-browser MediaRecorder exam proctoring with privacy consent, and a context-aware RAG AI Tutor powered by Google Gemini.

---

## 🏛️ System Architecture Overview

```
                          ┌─────────────────────────────────────────────────────────┐
                          │               AYURLAB CLIENT (React 19 + Vite 6)        │
                          ├─────────────────────────────────────────────────────────┤
                          │  • Interactive Canvas (Drag-and-Drop + Tap/Click Touch) │
                          │  • BAMS Practical Syllabus & Video Demonstrator         │
                          │  • Exam Mode with MediaRecorder Proctoring & Audit      │
                          │  • Pre-Exam Privacy Consent & Supervised Alternative    │
                          │  • Student Analytics Dashboard & Performance Curves     │
                          │  • Faculty / Admin Management & Exam Review Portal      │
                          │  • Bilingual Classical Sanskrit (देवनागरी) & English    │
                          │  • Zero-Client-Key Architecture (Strict Backend Proxy)  │
                          └────────────────────────────┬────────────────────────────┘
                                                       │
                                        HTTPS / Dual-Token Cookie REST
                                                       │
                                                       ▼
                          ┌─────────────────────────────────────────────────────────┐
                          │              EXPRESS 5 BACKEND ENGINE (Node ESM)        │
                          ├─────────────────────────────────────────────────────────┤
                          │  • Dual-Token Auth (Access Token + HTTP-Only Refresh)   │
                          │  • Security: Helmet, Strict CORS Whitelist, Rate Limit  │
                          │  • Zod Request Validation Middleware                    │
                          │  • Deterministic Simulation Evaluator (±5% Tolerance)   │
                          │  • Multi-Part Streaming Video Upload (Local / AWS S3)   │
                          │  • Automated 30-Day Recording Retention Cleanup Job     │
                          │  • Structured JSON Application Logger                   │
                          │  • Health & Resource Diagnostics Probe (/health)        │
                          └──────────────┬───────────────────────────┬──────────────┘
                                         │                           │
                   Domain Data & Cache   │                           │ RAG Retrieval & AI Guardrails
                                         ▼                           ▼
            ┌────────────────────────────────────────┐  ┌───────────────────────────────────────┐
            │         PERSISTENT STORAGE TIER        │  │           AI & KNOWLEDGE TIER         │
            ├────────────────────────────────────────┤  ├───────────────────────────────────────┤
            │ • MongoDB Atlas (Users, Practicals,    │  │ • AI Safety Guardrails (108/112 Triage│
            │   Attempts, Exam Logs, AI History)     │  │   Allopathic Blocker, Prompt Shield)  │
            │ • Upstash Redis (High-Speed LLM Cache) │  │ • Classical Samhita RAG Retriever     │
            │ • S3 / Local Media Storage (Exam Recs) │  │ • Google Gemini Dynamic Key Pool      │
            └────────────────────────────────────────┘  └───────────────────────────────────────┘
```

---

## ✨ Core Feature Modules

### 1. 🧪 Laboratory Simulation Engine & Evaluator
- **Dual Interaction Modes**: Full drag-and-drop (`@dnd-kit/core`) plus **click/tap-to-place** touch fallback with WAI-ARIA keyboard navigation (`Enter` / `Space`) for mobile and assistive technology users.
- **Classical Apparatus & Actions**: Simulates *Khalva Yantra* (Mortar & Pestle), *Dola Yantra*, *Valuka Yantra*, and crucible vessels with classical actions (*Mardana*, *Bhavana*, *Vastragalita*, *Agnidana*, *Galana*, *Vati Nirmana*).
- **Deterministic Evaluation Engine**: Validates student attempts against canonical Standard Operating Procedures (`frontend/src/utils/simulationEvaluator.js` & `backend/utils/simulationEvaluator.js`):
  - ±5% ingredient compounding weight tolerances.
  - Required sequence verification.
  - Temperature levels (*Mridu*, *Madhyama*, *Teekshna Agni*).
  - Organoleptic endpoint gating (*Siddhi Lakshanas* such as *Rekhapurnatva*, *Varitara*, *Sukshmatva*).
- **Process & Manual Documentation**:
  - Faculty SOP schema documented in [PRACTICAL_PROCESS_SPEC.md](./PRACTICAL_PROCESS_SPEC.md).
  - Step-by-step recipe & procedure manual in [README_EXPERIMENTS.md](./README_EXPERIMENTS.md).

### 2. 🛡️ Exam Mode with In-Browser MediaRecorder Proctoring
- **Client-Side Media Capture**: Students complete compounding assessments under browser-native HTML5 `MediaRecorder` video capture (`.webm` / `.mp4`) running locally on the device — no continuous raw video streams leave the browser until explicit submission.
- **Automated Anti-Cheat Auditing**: Tracks and timestamps window blur, tab switching, fullscreen exit violations, and client-side face presence via `@mediapipe/tasks-vision`.
- **Streaming Multi-Part Upload**: Supports exam video recordings up to 100MB via Multer or direct S3 pre-signed URLs, with automatic fallback to local storage (`backend/utils/cloudStorage.js`).
- **Faculty Review Dashboard**: Dedicated playback interface in [Faculty.jsx](./frontend/src/pages/Faculty.jsx) displaying synchronized video playback, violation event markers, and grading controls.

### 3. 🤖 AI Tutor with Clinical Safety Guardrails & Samhita RAG
- **Zero Client-Key Exposure**: Complete isolation of Gemini API credentials on the server with multi-tier caching (in-memory + Upstash Redis) and multi-key failover.
- **Safety & Emergency Triage**: Intercepts emergency queries with official medical helpline information (108 / 112 / 911 / 999), restricts synthetic allopathic prescribing, blocks harmful extraction queries, and defends against prompt injection attempts (`backend/utils/aiSafetyGuardrails.js`).
- **Classical Samhita RAG**: Grounds responses with textual citations from *Charaka Samhita*, *Sushruta Samhita*, *Ashtanga Hridaya*, *Bhaishajya Ratnavali*, and *Sharangadhara Samhita* (`backend/utils/ragRetriever.js`).
- **Persistent Analytics & Ratings**: Records user interactions, star ratings (1–5), and feedback to MongoDB (`AIInteraction`) for faculty quality monitoring.

### 4. 🌐 Classical Sanskrit & Bilingual i18n
- **Devanagari & English Support**: Dynamic dictionary in [i18n.js](./frontend/src/utils/i18n.js) providing authentic Sanskrit terminology for classical equipment, compounding actions, *Agni* levels, *Siddhi Lakshanas*, and formulations.
- **Instant Language Switcher**: Global navbar toggle (`EN` / `संस्कृत`) with persistent preferences and screen-reader status announcements.

### 5. 🔒 Security & Access Control
- **Dual-Token Authentication**: Short-lived JWT `accessToken` paired with HTTP-only `refreshToken` cookies, automatic renewal, and college-scoped access control (`COLLEGE_ID`).
- **Strict Headers & Whitelisting**: Helmet security headers, fine-grained CORS origin whitelist, 1MB request body limits, and Upstash/Express rate limiting.
- **Strict Schema Validation**: Zod-powered request body, params, and query parsing middleware (`backend/middleware/validate.js`).

---

## 🔒 Exam Recording Privacy & Retention

### 1️⃣ Pre-Exam Consent Screen
- Students see a **consent modal** before the camera starts, explaining:
  - **What is recorded**: Video, audio, tab switches, and timeline events during the practical.
  - **Who can view it**: Authorized course faculty instructors and administrators only.
  - **Retention duration**: 30 days maximum before automated deletion.
- An explicit **checkbox** must be checked to proceed.
- Consent metadata (`consentVersion`, `consentTimestamp`, `consentGiven`) is stored on the `ExamAttempt` document.

### 2️⃣ Retention Policy & Scheduled Cleanup
- Configured via environment variable **`RECORDING_RETENTION_DAYS`** (default **30**).
- A daily background scheduled job (`backend/jobs/recordingCleanup.js`) deletes recordings older than the retention period from AWS S3 or local `backend/uploads/exam_recordings`, clears `recordingUrl`, sets `recordingDeletedAt`, and logs each deletion with structured metadata.

### 3️⃣ Non-Blocking Alternative Path (Faculty-Supervised Exam)
- If a student declines consent, they are **not blocked** from completing their coursework.
- They are routed to the **Faculty-Supervised Examination Path** (`examModeType: 'faculty_supervised'`):
  - **Direct Simulation (No Camera)**: Completes the compounding simulation with camera completely disabled; the session audit trail is submitted and flagged for manual faculty review.
  - **In-Person Wet Lab**: Clear scheduling instructions for taking the practical during in-person department laboratory hours.

### 4️⃣ Role-Based Course Ownership Restrictions
- Recording files and attempt details are strictly accessible to **the faculty who created/owns the course** (`practical.createdBy`) and **administrators**.
- Unauthorized faculty and student peers receive a **403 Forbidden** response.
- Direct downloads from `/uploads/exam_recordings` are protected with `authenticateUser` and `requireFacultyOrAdmin`.

---

## 📸 Screenshots & Workflow Walkthrough

### Application Preview

| Home & Virtual Lab Entry | College Portal Login | Help & Policies Center |
| :---: | :---: | :---: |
| ![Ayurlab Home](./docs/screenshots/home.png) | ![Ayurlab Login](./docs/screenshots/login.png) | ![Ayurlab Help Center](./docs/screenshots/help.png) |

> **Demo Video**: To attach a playable walkthrough video on GitHub, drag and drop an `.mp4` recording directly into the GitHub `README.md` editor (GitHub hosts it automatically) or link a `.gif`/`.mp4` from `docs/media/`.

### Core Modules

| Module | Description |
|---|---|
| **Compounding Canvas** | Interactive laboratory workbench simulating classical vessels (*Khalva Yantra*), ingredient ratios, and heating stages (*Mridu/Madhyama/Teekshna Agni*). |
| **Exam Proctoring HUD** | Floating exam timer, active proctoring status pill, live preview toggle, and advisory anti-cheat flags counter. |
| **Privacy Consent Modal** | Pre-exam disclosure detailing data collection, authorized faculty access, and retention terms with an explicit agreement checkbox. |
| **Faculty Timeline Review** | Video player synchronized with timestamped proctoring flags (tab switches, focus loss, fullscreen exits) for instructor sign-off. |
| **Student Dashboard** | Performance trajectory, historical practical scores, organoleptic quality badges, and AI interaction history. |

---

## 🌐 Live Demo & Deployment Architecture

- **Live Deployment**: [https://ayurlab-1.onrender.com/](https://ayurlab-1.onrender.com/) (Health Check: [`/health`](https://ayurlab-1.onrender.com/health))
- **Development Server**: `http://localhost:5173` (Vite Frontend) & `http://localhost:5000` (Express Backend API).
- **Production Container**: Multi-stage Docker build (`node:22-alpine`) compiling `frontend/dist` and serving both the SPA and API from Express 5.
- **CI/CD & Monitoring**: GitHub Actions workflows for automated testing, production build verification, `npm audit`, Render deploy hooks (`.github/workflows/ci-cd.yml`), and scheduled `/health` uptime monitoring (`.github/workflows/health-monitor.yml`).

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
|---|---|
| **Frontend UI** | React 19, Vite 6, React Router 7, `@dnd-kit/core`, `@dnd-kit/sortable`, `@mediapipe/tasks-vision`, Lucide Icons, Axios, Custom Vanilla CSS |
| **Accessibility & i18n** | WAI-ARIA live regions, bilingual Devanagari Sanskrit dictionary, Touch-tap controls |
| **Backend API** | Node.js (ES Modules, `>=22.12.0 <24`), Express 5, Helmet 8, CORS, Multer 2, Zod, Cookie-Parser, bcryptjs, jsonwebtoken |
| **Testing & CI** | Vitest 5 test runner (7 suites, 30 tests passing across auth, evaluator, grading visibility, safety, storage, privacy, and i18n) |
| **AI & LLM** | Google Gemini SDK (`@google/genai`), Multi-Key failover pool, classical Samhita RAG |
| **Database & Cache** | MongoDB Atlas (Mongoose 9), Upstash Redis & Ratelimit |
| **Storage & Deployment** | AWS S3 (`@aws-sdk/client-s3`) / Local media storage fallback, Multi-stage Docker, Docker Compose |

---

## 📁 Repository Directory Structure

```
ayurveda/
├── .github/workflows/                # GitHub Actions CI/CD & Render health monitoring
│   ├── ci-cd.yml                     # Test, build, security audit & Render deploy hook
│   └── health-monitor.yml            # Scheduled /health probe & webhook alerts
├── backend/                          # Express 5 REST API Server
│   ├── config/                       # Database connection configuration
│   ├── controllers/                  # Auth, Admin, AI, Practical, Simulation & Exam controllers
│   ├── jobs/                         # Background scheduled jobs (recording retention cleanup)
│   ├── middleware/                   # Auth (cookie/Bearer JWT), RateLimiter, Zod Validation
│   ├── models/                       # User, Practical, SimulationAttempt, AIInteraction, ExamAttempt, ActivityLog
│   ├── routes/                       # REST routes (/api/auth, /api/admin, /api/practicals, /api/simulation, /api/ai, /api/exam)
│   ├── utils/                        # Evaluator, AI Safety, RAG Retriever, Cloud Storage, Logger, Seed scripts
│   └── server.js                     # Server entrypoint with /health probe & SPA fallback
│
├── frontend/                         # React 19 + Vite 6 Web Application
│   ├── src/
│   │   ├── components/               # Auth, Layout, Practical (Canvas, Inventory, Camera), Shared
│   │   ├── contexts/                 # AuthContext, SimulationContext, DataContext
│   │   ├── data/                     # Expected process SOPs & 65+ syllabus practicals
│   │   ├── pages/                    # Home, Login, Dashboard, Learning, Practical, Faculty, Admin, Help, ChangePassword
│   │   ├── services/                 # Backend API proxy & Gemini client service
│   │   └── utils/                    # Bilingual i18n dictionary, Activity tracking, Evaluator
│   ├── package.json
│   └── vite.config.js
│
├── tests/                            # Automated Vitest Test Suites (7 files, 30 tests)
│   ├── auth.test.js                  # Authentication & dual-token security tests
│   ├── evaluator.test.js             # Simulation evaluator & ±5% tolerance tests
│   ├── grading_visibility.test.js    # Faculty grading & student result visibility tests
│   ├── i18n.test.js                  # Classical Sanskrit & bilingual dictionary tests
│   ├── privacy.test.js               # Exam privacy consent, retention cleanup & access control
│   ├── safety.test.js                # AI triage & clinical safety guardrails tests
│   └── storage.test.js               # Multi-part cloud and local storage fallback tests
│
├── evaluation/                       # Samhita RAG Evaluation Harness
│   └── questions.json                # Benchmark questions for RAG accuracy & citation recall
│
├── docs/screenshots/                 # Application screenshots embedded in README.md
│
├── Dockerfile                        # Multi-stage production container (node:22-alpine)
├── docker-compose.yml                # Multi-service deployment (App, MongoDB 7, Redis 7)
├── PRACTICAL_PROCESS_SPEC.md         # Faculty SOP & process evaluation specification
├── README_EXPERIMENTS.md             # Master practical manual & recipe guide
├── vitest.config.js                  # Root test runner configuration
├── package.json                      # Monorepo scripts & dependencies
└── README.md                         # Master Documentation
```

---

## ⚙️ Environment Configuration

Copy `.env.example` to `.env` in the root directory and configure your values:

```env
# Server Network & Security Configuration
PORT=5000
NODE_ENV=development
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:5000,http://127.0.0.1:5173

# College & Authentication Secrets (Dual-Token JWT)
COLLEGE_ID=COLLEGE_001
DEFAULT_STUDENT_PASSWORD=Student@123
JWT_SECRET=your_super_secret_jwt_access_key_min_32_characters
JWT_REFRESH_SECRET=your_super_secret_jwt_refresh_key_min_32_characters

# Initial College Administrator Account
ADMIN_EMAIL=admin@college.edu
ADMIN_PASSWORD=Admin@SecurePassword123
ADMIN_NAME="Head of Dept / Admin"

# MongoDB Atlas or Local MongoDB
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/ayurveda_lab?retryWrites=true&w=majority

# Distributed Redis Cache (Upstash - Optional)
UPSTASH_REDIS_REST_URL=https://your-upstash-redis-instance.upstash.io
UPSTASH_REDIS_REST_TOKEN=your_upstash_rest_token

# Google Gemini Multi-Key AI Pool (Backend Only - Never expose on client!)
GEMINI_API_KEY=your_primary_gemini_api_key
GEMINI_KEY_1=your_gemini_key_1
GEMINI_KEY_2=your_gemini_key_2
GEMINI_KEY_3=your_gemini_key_3
GEMINI_KEY_4=your_gemini_key_4

# Cloud Storage for Exam Recordings (Optional - Auto-falls back to local /uploads/exam_recordings)
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=your_aws_access_key_id_optional
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key_optional
AWS_S3_BUCKET=ayurlab-exam-recordings
RECORDING_RETENTION_DAYS=30  # Number of days to keep exam recordings (default: 30)

# Frontend Firebase Configuration (Optional, client-safe)
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
```

---

## 🚀 Installation & Running Locally

### 1. Prerequisites
- **Node.js**: v22.12.0 or higher (`>=22.12.0 <24`)
- **npm**: v8.0.0 or higher
- **MongoDB Atlas** or local MongoDB instance

### 2. Install Dependencies
```bash
# Install dependencies across all workspaces
npm install
```

### 3. Seed Admin & Classical Practical Catalog
*(Note: `backend/server.js` also runs `seedAdmin()` and `seedPracticals()` automatically on startup.)*
```bash
# Seed initial admin user
npm run seed --workspace=backend

# Seed classical practicals (65 formulations) with Samhita SOPs and Siddhi Lakshanas
npm run seed:practicals --workspace=backend
```

### 4. Run Development Servers
```bash
# Concurrently launch frontend (port 5173) and backend (port 5000)
npm run dev
```

### 5. Execute Automated Test Suites
```bash
# Run all Vitest suites (7 files, 30 tests)
npm test
```

### 6. Build Frontend for Production
```bash
npm run build
```

---

## 🐳 Docker Deployment

To build and run the entire application stack (`app`, `mongo`, `redis`) using Docker Compose:

```bash
# Build multi-stage production image and launch services
docker compose up -d --build

# View container logs
docker compose logs -f

# Verify container health
curl http://localhost:5000/health
```

---

## 🩺 System Health Diagnostics

The backend provides a public health diagnostic endpoint suitable for container orchestrators, load balancers, and Render uptime monitors (`GET /health`):

```json
{
  "status": "ok",
  "uptimeSeconds": 3600,
  "timestamp": "2026-12-01T15:50:00.000Z",
  "environment": "production",
  "database": "connected",
  "memory": {
    "rssMb": 96,
    "heapUsedMb": 48
  }
}
```

*(Returns HTTP 200 with `"status": "degraded"` if the database is disconnected/connecting so container orchestrators do not enter restart loops during cold starts.)*

---

## ⚠️ Known Limitations

1. **Client-Side Face Presence**: In-browser face detection models (`@mediapipe/tasks-vision`) run locally on the client's WebAssembly/WebGL thread. Detection accuracy depends on student ambient lighting, camera resolution, and unobstructed facial visibility.
2. **Discrete Thermal Simulation**: Formulation heating curves simulate canonical temperature bands (*Mridu/Madhyama/Teekshna Agni*) using discrete thermodynamic state transitions rather than continuous fluid dynamic simulations.
3. **Local Media Fallback in Containers**: When running in ephemeral container environments (e.g. Render, Heroku) without S3 credentials, local uploads stored in `backend/uploads/exam_recordings/` are non-persistent across redeployments. AWS S3 configuration is recommended for production persistence.

---

## ⚖️ Educational-Use Disclaimer

**Ayurlab is engineered exclusively for academic training, laboratory education, and research simulations within the accredited BAMS (*Bachelor of Ayurvedic Medicine and Surgery*) medical curriculum.**

- Compounding calculations, Siddhi Lakshana simulations, and AI tutor outputs are designed for didactic learning and laboratory preparation only.
- The platform **does not** provide medical diagnosis, clinical consultation, or direct patient prescribing guidance.
- Any medicinal formulations containing classical poisonous plants or heavy metals (*Schedule E-1*) must adhere to the Drugs and Cosmetics Act (1940) and should only be prepared in physical laboratories under licensed Ayurvedic pharmacy supervision.

---

## 📄 License & Attribution

Ayurlab is open-source academic software licensed under the **ISC License**. Developed for the preservation and digital advancement of Ayurvedic Pharmaceutical Sciences (*Rasashastra & Bhaishajya Kalpana*).

---

Maintained by [Jay Thakre](https://github.com/jayy1506).
