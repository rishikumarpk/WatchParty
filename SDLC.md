# 🔄 Software Development Life Cycle (SDLC) - WatchTogether

This document details the Software Development Life Cycle (SDLC), engineering workflows, architecture patterns, and operational practices for the **WatchTogether** project.

---

## 📑 Table of Contents

1. [SDLC Model Overview](#1-sdlc-model-overview)
2. [Phase 1: Architecture & Requirements](#2-phase-1-architecture--requirements)
3. [Phase 2: Local Development Workflow](#3-phase-2-local-development-workflow)
4. [Phase 3: Testing & Quality Assurance](#4-phase-3-testing--quality-assurance)
5. [Phase 4: Build & Release Engineering](#5-phase-4-build--release-engineering)
6. [Phase 5: Deployment & Infrastructure](#6-phase-5-deployment--infrastructure)
7. [Phase 6: Maintenance & Iteration](#7-phase-6-maintenance--iteration)
8. [Recommended SDLC Roadmap](#8-recommended-sdlc-roadmap)

---

## 1. SDLC Model Overview

WatchTogether currently employs a **Lean / Agile Prototype-to-Production** development model with **Trunk-Based Development**:

```mermaid
flowchart LR
    A["1. Architecture & Design"] --> B["2. Local Development"]
    B --> C["3. QA & Verification"]
    C --> D["4. Build & Release"]
    D --> E["5. Deployment & Ops"]
    E --> F["6. Iterative Maintenance"]
    F -.-> B
```

* **Repository Structure:** Monorepo architecture separating the client (`frontend/`) and server (`backend/`).
* **Branching Strategy:** Direct-to-trunk (`Main` branch) with rapid, atomic commits covering feature integrations, auth refactors, and network synchronization improvements.
* **Release Cadence:** Continuous iterative deployments tied directly to code commits.

---

## 2. Phase 1: Architecture & Requirements

The requirements and core technical design decisions focus on zero-cloud media storage, low bandwidth consumption, and synchronized playback:

### Core Architectural Decisions
* **Zero-Cloud Local Media Storage:** Rather than streaming video files through a server, media stays entirely on participants' local filesystems. Verification is handled client-side using the Web Crypto API to generate SHA-256 hashes of video files.
* **Dual-Tier Real-Time Synchronization:**
  * Transport layer powered by Socket.IO.
  * Server emits periodic synchronization pulses (every 10 seconds).
  * Client implements adaptive drift correction:
    * **Diff < 0.3s:** Playback rate remains normal (`1.0x`).
    * **Diff between 0.3s and 2.0s:** Micro-rate adjustments (`0.95x` or `1.05x`) for seamless speed matching without audio distortion.
    * **Diff > 2.0s:** Hard timestamp seek to realign the client with the room timeline.
* **Hybrid Auth & Data Layer:**
  * Authentication: Managed through Supabase Auth (email/password with direct token generation).
  * Relational State: PostgreSQL (hosted on Neon) managed via Prisma ORM for Room state, user profiles, and chat message history.

---

## 3. Phase 2: Local Development Workflow

Both frontend and backend are maintained as independent Node.js packages with decoupled lifecycles:

### Frontend (`frontend/`)
* **Stack:** React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, Socket.IO Client.
* **Local Run Command:**
  ```bash
  cd frontend
  npm install
  npm run dev
  ```
  * Boots the Vite development server with Hot Module Replacement (HMR) on `http://localhost:5173`.
* **Configuration:** Managed via `frontend/.env`:
  ```env
  VITE_API_URL="http://localhost:5001"
  VITE_SUPABASE_URL="https://<project-id>.supabase.co"
  VITE_SUPABASE_ANON_KEY="<supabase-anon-key>"
  ```

### Backend (`backend/`)
* **Stack:** Node.js, Express, Socket.IO, Prisma Client, Supabase JS, Nodemon.
* **Local Run Command:**
  ```bash
  cd backend
  npm install
  npm run dev
  ```
  * Boots Express and Socket.IO on `http://localhost:5001` with Nodemon watching for file changes.
* **Configuration:** Managed via `backend/.env`:
  ```env
  DATABASE_URL="postgresql://<user>:<password>@<host>:5432/<dbname>?sslmode=require"
  JWT_SECRET="<secret>"
  PORT=5001
  SUPABASE_URL="https://<project-id>.supabase.co"
  SUPABASE_ANON_KEY="<supabase-anon-key>"
  ```

### Database Evolution Workflow
* Schema modifications are authored in `backend/prisma/schema.prisma`.
* Applied directly to the development database:
  ```bash
  npx prisma db push
  ```
* Generates typed Prisma client bindings:
  ```bash
  npx prisma generate
  ```

---

## 4. Phase 3: Testing & Quality Assurance

Current QA practices rely on a combination of compile-time static analysis and manual verification:

| Testing Level | Current Implementation | Status |
| :--- | :--- | :--- |
| **Static Type Checking** | TypeScript compiler check (`tsc`) executed prior to bundling | Active (`npm run build`) |
| **Integration Scripts** | Ad-hoc service verification scripts (e.g. `backend/test_resend.js`) | Manual on-demand |
| **Sync Testing** | Multi-browser peer sync sessions testing Play/Pause/Seek events | Manual exploratory |
| **Automated Unit Testing** | Vitest / Jest test suites for sync algorithm and utilities | Planned / Not yet configured |
| **End-to-End Testing** | Playwright / Cypress for room joining and video player sync | Planned / Not yet configured |

---

## 5. Phase 4: Build & Release Engineering

### Frontend Build
* Executed with:
  ```bash
  cd frontend
  npm run build
  ```
* **Process:**
  1. Invokes TypeScript compiler (`tsc`) to validate all types.
  2. Runs `vite build` to generate static assets into `frontend/dist/`.
* SPA client-side routing is enforced across all environments via rewrite rules defined in `vercel.json`:
  ```json
  {
    "rewrites": [
      {
        "source": "/(.*)",
        "destination": "/index.html"
      }
    ]
  }
  ```

### Backend Build & Startup
* Defined in `backend/package.json`:
  * Build step: `npm run build` $\rightarrow$ `npx prisma generate`
  * Production launch: `npm start` $\rightarrow$ `npx prisma db push && node server.js`
* Automatically ensures database schema synchronization prior to opening network ports.

---

## 6. Phase 5: Deployment & Infrastructure

The project uses a split deployment topology:

```
+-------------------------------------------------------------+
|                     DEPLOYMENT TOPOLOGY                     |
|                                                             |
|   [Client Browser]                                          |
|          |                                                  |
|          +---> Vercel CDN (Static React Single Page App)    |
|          |                                                  |
|          +---> Render (Node.js / Express Server & Socket.IO) |
|                      |                                      |
|                      +---> Supabase Cloud (Auth Service)    |
|                      |                                      |
|                      +---> Neon DB (Managed PostgreSQL)     |
+-------------------------------------------------------------+
```

1. **Frontend Hosting (Vercel):**
   * Configured via root and frontend `vercel.json` rewrite configurations.
   * Delivers static assets and client-side routing.
2. **Backend Hosting (Render):**
   * Web Service hosting the Node.js runtime process (`node server.js`).
   * Hosts REST API routes (`/api/rooms`) and persistent WebSocket connections via Socket.IO with WSS/HTTPS.
3. **Database & External Services:**
   * **Database:** Serverless PostgreSQL on Neon.
   * **Authentication:** Supabase Auth with token validation.

---

## 7. Phase 6: Maintenance & Iteration

Historical changes in the codebase show active iterative cycles around:
* **Authentication Evolution:** Migrated from legacy OTP/custom email tokens to integrated Supabase Auth sessions.
* **Network & Socket Reliability:** Fixes for socket disconnections during background tab sleep states.
* **Routing Consistency:** Addition of root and frontend Vercel rewrite manifests to prevent 404 errors on browser page refresh.

---

## 8. Recommended SDLC Roadmap

To advance the development lifecycle towards enterprise production readiness:

1. **Automated CI/CD (GitHub Actions):**
   * Create `.github/workflows/ci.yml` to automatically run `tsc`, ESLint, and build verification on all pull requests.
2. **Automated Test Coverage:**
   * **Unit Tests:** Add Vitest tests for the drift correction logic in `frontend/src/components/VideoPlayer.tsx`.
   * **API Tests:** Add Supertest suites for room creation and validation endpoints in `backend/rooms/`.
3. **Branch Protection & Code Reviews:**
   * Enforce branch protection rules on `Main` requiring pull requests and successful CI checks before merging.
4. **Monorepo Task Coordination:**
   * Add a root `package.json` with workspace configuration or tools like `concurrently` / Turborepo to run `npm run dev` for both frontend and backend concurrently from the workspace root.
