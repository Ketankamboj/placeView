# PlaceView <sub>FresherAI</sub>

[![Node.js](https://img.shields.io/badge/Node.js-20.19+-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![License](https://img.shields.io/badge/license-project-blue)](#)

> AI interview practice for fresher candidates — with resume scoring, adaptive verbal/written/coding interviews, detailed reports, personalized roadmaps, and interview-coin billing.

<div align="center">

**[Features](#-features) · [Architecture](#-architecture) · [Quick start](#-quick-start) · [Commands](#-commands) · [API](#-api-reference) · [Troubleshooting](#-troubleshooting)**

</div>

---

<details open>
<summary><strong>📚 Table of contents</strong></summary>

- [Tech stack](#-tech-stack)
- [Features](#-features)
- [Architecture](#-architecture)
- [Quick start](#-quick-start)
- [Environment setup](#-environment-setup)
- [Run the application](#-run-the-application)
- [Tests and checks](#-tests-and-checks)
- [API reference](#-api-reference)
- [Behaviour changes and bug fixes](#-behaviour-changes-and-bug-fixes)
- [Known limitations](#-known-limitations)
- [Troubleshooting](#-troubleshooting)

</details>

## 🧰 Tech stack

| Area | Technology |
|---|---|
| Frontend | React 19, Vite 8, Tailwind CSS 4, Redux Toolkit, Monaco Editor, Firebase Google Sign-In |
| Backend | Node.js ES modules, Express 5 microservices, API gateway |
| Data | MongoDB + Mongoose 9, Redis, GridFS for original resume PDFs |
| AI | Groq `openai/gpt-oss-120b` via LangChain / LangGraph |

## ✨ Features

<details open>
<summary><strong>🎯 Adaptive interviews</strong></summary>

- AI plans topics and question types, then presents one question at a time.
- Difficulty adapts from your answers:
  - **Harder:** one answer ≥ 90 or two in a row ≥ 75
  - **Easier:** one answer < 40 or two in a row < 55
  - **Unchanged:** all other cases
- Up to 2 follow-up questions per interview, with follow-ups never chained.
- Choose **4, 6, 8, or 10 questions**.
- HR interviews are verbal-only.
- Technical interviews contain coding questions for at most one third of the interview.

</details>

<details open>
<summary><strong>🎙️ Interview interface</strong></summary>

- Questions are labelled **Verbal**, **Written**, or **Coding**, with on-screen instructions.
- Continuous microphone with one-time permission:
  - automatically pauses during AI speech and 0.7 seconds afterward
  - resumes during silence
  - restarts after recognition hiccups
  - removes echo matching phrases spoken by the interviewer
- Status panel for Listening, Hearing you, Paused, Muted, and errors.
- **Mute**, **Skip** (interrupt the AI), and **Repeat question** controls.
- Permission denial, missing/unplugged microphones, unsupported browsers, and tab switching are handled; typing always remains available.
- Monaco supports JavaScript, Python, Java, and C++.
- JavaScript runs in a sandboxed Web Worker with a 5-second limit.
- Python runs through Pyodide in a worker; Java and C++ are AI-evaluated and cannot run in the browser.
- The timer starts after the question is read.
- Failed submissions preserve the answer and offer **Retry**.

</details>

<details>
<summary><strong>📊 Question-specific feedback</strong></summary>

Each answer includes an overall score and 8 dimension scores, a verdict, answer-specific feedback, what was correct, what was missing, improvement guidance, a model answer, concepts used/missed, and skills demonstrated.

For coding answers, model answers include a complete solution and complexity. Recent feedback is passed back to the model to reduce repetition.

</details>

<details>
<summary><strong>🧾 Interview reports</strong></summary>

- Weighted overall score
- Difficulty path
- Summary, strengths, weaknesses, and prioritized improvement areas
- Technical skills and keywords found in your answers
- Recommendations
- Question-by-question breakdown
- Verbal communication analysis:
  - words per minute
  - filler-word counts
  - long pauses over 2.5 seconds
  - AI clarity rating
- If AI summary generation fails, scores and feedback are saved and **Generate summary** allows retry.

</details>

<details>
<summary><strong>🗺️ Personalized roadmaps</strong></summary>

- Durations: **3 months**, **6 months**, **1 year**, or custom **2 weeks–24 months**
- Configurable study hours per week
- Date-scheduled modules grouped into milestones
- Feasibility estimates and progress tracking
- Statuses: in progress, completed
- Overall progress, expected progress, and ahead/on-track/behind status
- Rescheduling of unfinished modules from today
- Personalization from resume gaps and interview weaknesses
- Update support that preserves progress on remaining modules
- Article links are retained only when they resolve

</details>

<details>
<summary><strong>📚 History</strong></summary>

The sidebar History page includes:

- Interviews — view, continue, or delete
- Resumes — view analysis, open the original PDF, make it current, or delete
- Roadmaps — view progress or delete

All history is scoped to the signed-in user.

</details>

## 🏗️ Architecture

```mermaid
flowchart LR
    Browser[Browser :5173] --> Gateway[API Gateway :8000]
    Gateway --> Auth[Auth :6001]
    Gateway --> Resume[Resume :6002]
    Gateway --> Interview[Interview :6003]
    Gateway --> Roadmap[Roadmap :6004]
    Gateway --> Billing[Billing :6005]
    Auth <--> Redis[(Redis)]
    Resume <--> Mongo[(MongoDB)]
    Interview <--> Mongo
    Roadmap <--> Mongo
    Billing <--> Mongo
```

| Component | Port | Responsibilities |
|---|---:|---|
| API gateway | 8000 | Session checks, header signing |
| Auth | 6001 | Firebase login, sessions, coins |
| Resume | 6002 | PDF analysis and resume history |
| Interview | 6003 | Adaptive interviews, feedback, reports |
| Roadmap | 6004 | Scheduled roadmaps and progress |
| Billing | 6005 | Razorpay orders and coin credit |

## 🚀 Quick start

### 1. Prerequisites

- Node.js **20.19+** — 22 LTS recommended
- npm
- MongoDB, local or Atlas
- Redis
- Groq API key
- Firebase Admin key file
- Razorpay keys
- Optional YouTube Data API key

### 2. Install dependencies

Run once from the project root:

```bash
cd backend && npm install
cd gateway && npm install
cd services/auth && npm install
cd services/resume && npm install
cd services/interview && npm install
cd services/roadmap && npm install
cd services/billing && npm install
cd frontend && npm install
```

> `npm ci` also works in each folder.

## 🔐 Environment setup

Copy each `.env.example` to `.env` in the same folder, then fill in its values.

<details>
<summary><strong>Required shared variables</strong></summary>

| Variable | Add to | Purpose |
|---|---|---|
| `INTERNAL_SERVICE_SECRET` | Gateway, Auth, Resume, Interview, Roadmap, Billing | Trusts gateway-signed requests and protects internal coin endpoints. Use the same value everywhere. |
| `AUTH_SERVICE_URL` | Resume, Interview, Roadmap, Billing | Contacts Auth for server-side charging and crediting. |
| `INTERVIEW_SERVICE_URL` | Roadmap | Lets Roadmap read interview data. |

</details>

Generate a secure shared secret:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Place the Firebase Admin key at:

```text
backend/services/auth/serviceAccountKey.json
```

Or set `FIREBASE_SERVICE_ACCOUNT_PATH`.

> **Gateway port:** use `PORT=8000` for the gateway and `VITE_BACKEND_URL=http://localhost:8000` in `frontend/.env`. Browsers may refuse to connect to port 6000.

Validate environment configuration:

```bash
cd backend
npm run check-env
```

## ▶️ Run the application

### Option A — seven terminals

Start Redis first:

```bash
cd backend
docker compose up -d
```

| # | Directory | Command | Port |
|---:|---|---|---:|
| 1 | `backend/gateway` | `npm run dev` | 8000 |
| 2 | `backend/services/auth` | `npm run dev` | 6001 |
| 3 | `backend/services/resume` | `npm run dev` | 6002 |
| 4 | `backend/services/interview` | `npm run dev` | 6003 |
| 5 | `backend/services/roadmap` | `npm run dev` | 6004 |
| 6 | `backend/services/billing` | `npm run dev` | 6005 |
| 7 | `frontend` | `npm run dev` | 5173 |

Open **http://localhost:5173**.

### Option B — one terminal

```bash
cd backend
npm run dev:all
```

This runs all seven services with prefixed output. Press `Ctrl+C` to stop them.

## 🧪 Tests and checks

```bash
cd backend
npm test
```

Runs 111 shared, gateway, auth, billing, resume, interview, and roadmap tests using Redis, fake Groq responses, LangGraph flows, and in-memory MongoDB storage.

```bash
cd frontend
npm test
npm run lint
npm run build
```

The frontend suite covers voice-activity detection, echo guard, JavaScript sandbox, and roadmap duration behavior.

## 📡 API reference

<details>
<summary><strong>New and expanded endpoints</strong></summary>

| Method | Gateway path | Purpose |
|---|---|---|
| GET | `/api/interview/history?page=&limit=` | Paginated interview history |
| POST | `/api/interview/:id/summary` | Retry a failed summary |
| DELETE | `/api/interview/:id` | Delete an interview |
| GET | `/api/resume/history` | List resume uploads |
| GET | `/api/resume/history/:id` | Get one resume analysis |
| GET | `/api/resume/history/:id/file` | Download the original PDF |
| POST | `/api/resume/history/:id/activate` | Make an upload current |
| DELETE | `/api/resume/history/:id` | Delete an upload and file |
| GET | `/api/roadmap/by-interview/:interviewId` | Get a roadmap from an interview |
| PATCH | `/api/roadmap/:id/modules/:index` | Set module status |
| POST | `/api/roadmap/:id/reschedule` | Re-plan unfinished modules |
| DELETE | `/api/roadmap/:id` | Delete a roadmap |

</details>

### Request fields

- `POST /api/interview/start` accepts `questionCount`.
- `POST /api/interview/answer` accepts `questionIndex`, `answerMode`, `codeLanguage`, `timeTakenSec`, `timedOut`, and `speechMetrics`.
- `POST /api/roadmap/generate` accepts `duration`, `hoursPerWeek`, `startDate`, `interviewId`, and `updateRoadmapId`.

Existing request and response fields remain unchanged; new fields are additive. Interviews and roadmaps created before these additions remain compatible.

## 🛠️ Behaviour changes and bug fixes

<details>
<summary><strong>Security</strong></summary>

- Coin endpoints now require internal access; coin amounts must be positive whole numbers and deductions are atomic.
- Paid features are charged by the server and automatically refunded if generation fails.
- Billing verifies user ownership and Razorpay signatures, credits exactly once, and supports retry after failed credit.
- The gateway strips client identity headers and signs internal requests.
- Roadmap cache keys now include the user.
- Resume files use random names and are validated as PDFs.

</details>

<details>
<summary><strong>Reliability</strong></summary>

- Redis environment loading now occurs before the Redis client is created.
- Gateway upload limits now support the 20 MB resume limit.
- Frontend Tailwind/Vite configuration is restored.
- Fixed failed-summary state loss, duplicate grading, AI JSON parsing, undefined agent variables, validation logic, resume object serialization, report loading crashes, re-upload state clearing, and scanned-PDF handling.
- Frontend lint was reduced from 50 problems to 0.

</details>

## ⚠️ Known limitations

- Speech input works best in Chrome or Edge. Other browsers fall back to typing.
- Filler-word counts are a lower bound because browser recognition may omit filler words.
- Python downloads Pyodide (~10 MB) from jsDelivr on first use.
- Monaco also loads from jsDelivr; offline editor or Python execution may show an error.
- Java and C++ cannot run in the browser.
- Testing used real application code with fake LLM responses, in-memory MongoDB, Redis, and headless Chromium with a fake microphone.
- Real MongoDB, Groq, Firebase, Razorpay, YouTube, and human microphone end-to-end testing remains recommended.
- Coins for PDF download are still deducted by the browser before printing.
- Existing resumes uploaded before PDF history support may not have an original PDF.

## 🔧 Troubleshooting

<details>
<summary><strong>Redis will not start</strong></summary>

Run Redis from the backend directory:

```bash
cd backend
docker compose up -d
docker compose ps
```

Redis should be available on port `6379`.

</details>

<details>
<summary><strong>Environment values are missing</strong></summary>

```bash
cd backend
npm run check-env
```

Ensure `.env` files exist in the gateway and service directories and that `INTERNAL_SERVICE_SECRET` is identical everywhere.

</details>

<details>
<summary><strong>Frontend cannot reach the API</strong></summary>

Set this in `frontend/.env`:

```dotenv
VITE_BACKEND_URL=http://localhost:8000
```

Restart the Vite server after changing the file.

</details>

<details>
<summary><strong>Microphone or speech recognition is unavailable</strong></summary>

- Use Chrome or Edge.
- Allow microphone permission for `localhost`.
- Use headphones for the best echo protection.
- If speech remains unavailable, use the typing input; it works as a fallback.

</details>
