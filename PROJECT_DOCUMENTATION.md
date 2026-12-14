# 📽️ WatchTogether: Engineering & System Architecture Specification

This document provides a comprehensive technical overview of the **WatchTogether** project covering its Software Development Life Cycle (SDLC), exception handling strategies, package management, design patterns, use cases, technical implementation, and architectural justifications for the selected tech stack.

---

## 📑 Table of Contents

1. [SDLC Cycle](#1-sdlc-cycle)
2. [Exception Handling](#2-exception-handling)
3. [Use of a Package Manager](#3-use-of-a-package-manager)
4. [Design Patterns](#4-design-patterns)
5. [System Use Cases](#5-system-use-cases)
6. [Project Implementation](#6-project-implementation)
7. [Justification for the Chosen Tech Stack](#7-justification-for-the-chosen-tech-stack)

---

## 1. SDLC Cycle

WatchTogether utilizes a **Lean / Agile Prototype-to-Production** model with **Trunk-Based Development**, prioritizing quick iterations, low protocol latency, and rapid feedback loops.

```mermaid
flowchart TD
    A["1. Requirements & Architecture Planning"] --> B["2. Local Development & Integration"]
    B --> C["3. QA & Static Type Verification"]
    C --> D["4. Build & Asset Optimization"]
    D --> E["5. Deployment & Cloud Hosting"]
    E --> F["6. Maintenance & Feedback Iteration"]
    F -.-> B
```

### Phase-by-Phase Breakdown:
1. **Requirements & Architecture Planning:**
   * Prioritized zero-cloud video storage (privacy preservation, bandwidth reduction).
   * Designed a client-side cryptographic hashing pipeline using SHA-256 to ensure exact file parity among viewers.
   * Formulated an adaptive dual-tier drift correction protocol over WebSockets.
2. **Local Development:**
   * **Monorepo Structure:** Segregated into `frontend/` (Vite, React, TypeScript, Tailwind) and `backend/` (Node.js, Express, Socket.IO, Prisma).
   * Independent hot-reloading dev environments (`vite` on port `5173`, `nodemon` on port `5001`).
   * Continuous schema evolution using `npx prisma db push` without blocking migration scripts.
3. **Testing & Static Verification:**
   * **Type-Checking:** TypeScript compilation (`tsc`) runs as a mandatory check during frontend bundling.
   * **Manual Multi-Peer Testing:** Validating timeline drift, network jitter offset calculation, and join/leave events across distributed browser instances.
   * **Integration Scripts:** Custom execution scripts (e.g., `test_resend.js`) for third-party communications.
4. **Build & Asset Optimization:**
   * Frontend: Bundled into static, minified chunks via `vite build` targeting ES modules with Single Page Application (SPA) rewrite rules.
   * Backend: Automated Prisma client generation (`npx prisma generate`) prior to server startup.
5. **Deployment & Operations:**
   * Client deployed to **Vercel** CDN edge servers.
   * Backend API and WebSocket engine hosted on **Render** (as a persistent Web Service running on the **Node.js** runtime).
   * Relational storage deployed on **Neon PostgreSQL**; Auth managed via **Supabase**.
6. **Maintenance & Iterative Refinement:**
   * Commit history reflects iterative enhancements: migrating authentication to Supabase Auth, resolving socket sleep states when browser tabs are in the background, and standardizing SPA routing rules.

---

## 2. Exception Handling

Robust exception handling ensures server stability, graceful client degradation, and security across distributed environments.

```mermaid
flowchart TD
    subgraph Client ["Frontend Exception Handling"]
        C1["Video Play Promise Rejection"] -->|catch| C2["Silent Log / Autoplay Protection"]
        C3["SHA-256 Hash Mismatch"] -->|throw Error| C4["UI Alert: Reject Room Entry"]
        C5["Socket Disconnection"] -->|event: connect| C6["Automatic Room Re-Join"]
        C7["API Network Errors"] -->|Axios Interceptor / Catch| C8["Toast / Banner Error Message"]
    end

    subgraph Server ["Backend Exception Handling"]
        S1["JWT Verification Failure"] -->|catch jwtErr| S2["Fallback to Supabase Auth Token"]
        S2 -->|catch sbErr| S3["401 Unauthorized Response"]
        S4["Database Write Failure in Chat"] -->|catch err| S5["Log Error; Maintain Live Broadcast"]
        S6["Invalid Route / Missing Room"] -->|catch err| S7["404 / 500 Structured JSON Response"]
    end
```

### Key Implementations:

* **Dual-Tier Authentication Fallback (`auth.middleware.js`):**
  * Tries standard internal JWT decoding (`jwt.verify`).
  * If invalid (`jwtErr`), catches the exception and falls back to Supabase session validation (`supabase.auth.getUser`).
  * If that also fails, catches `sbErr` and returns a standardized `{ error: 'Unauthorized' }` with status `401`.
* **Non-Blocking Real-Time Sockets (`socket.handler.js`):**
  * When persisting chat messages to PostgreSQL, database operations are isolated in `try...catch`:
    ```javascript
    try {
      await prisma.message.create({ data: msgData });
    } catch (err) {
      console.error('Error saving message', err);
    }
    // Broadcast message to room even if persistence fails
    io.to(roomId).emit('RECEIVE_MESSAGE', { ... });
    ```
    This prevents a transient database hiccup from crashing the Node.js process or halting live chat for participants.
* **Autoplay Policy Handling (`VideoPlayer.tsx`):**
  * Invoking `HTMLMediaElement.play()` returns a Promise that rejects if the user has not interacted with the DOM or autoplay is disabled.
  * Calls are safely handled via `video.play().catch(console.error)`, eliminating uncaught promise exceptions.
* **Cryptographic Parity Gate (`Dashboard.tsx`):**
  * If a peer's computed SHA-256 hash does not match the room's registered hash, the client explicitly throws an error (`Video files do not match`), aborts navigation, and displays an error message.
* **Socket Disconnect Resilience (`Room.tsx`):**
  * Automatically listens for reconnect events (`socket.on('connect')`) to re-issue `JOIN_ROOM` and synchronize state if the client was temporarily disconnected due to device sleep or network switching.

---

## 3. Use of a Package Manager

The project uses **npm** (Node Package Manager) along with `package-lock.json` lockfiles in both frontend and backend directories to ensure deterministic, reproducible builds.

```
+-------------------------------------------------------------+
|                     PACKAGE MANAGEMENT                      |
|                                                             |
|   Root (Workspace Root)                                     |
|   ├── backend/                                              |
|   │   ├── package.json        (Dependencies & scripts)      |
|   │   ├── package-lock.json   (Locked dependency tree)      |
|   │   └── node_modules/       (Installed backend packages)  |
|   └── frontend/                                             |
|       ├── package.json        (Dependencies & scripts)      |
|       ├── package-lock.json   (Locked dependency tree)      |
|       └── node_modules/       (Installed frontend packages) |
+-------------------------------------------------------------+
```

### Separation of Concerns:
1. **Production Dependencies (`dependencies`):**
   * Backend: Packages required at runtime such as `express`, `socket.io`, `@prisma/client`, `@supabase/supabase-js`, and `jsonwebtoken`.
   * Frontend: Client runtimes including `react`, `react-dom`, `react-router-dom`, `socket.io-client`, and `axios`.
2. **Development Dependencies (`devDependencies`):**
   * Backend: Development tooling like `nodemon` (live reload) and `prisma` CLI (schema compiler).
   * Frontend: Bundling, linting, and preprocessing tools including `vite`, `typescript`, `@types/react`, `tailwindcss`, `postcss`, and `autoprefixer`.

### Script Orchestration:
* **Frontend:**
  * `npm run dev`: Boots Vite with HMR.
  * `npm run build`: Chains type validation (`tsc`) with bundle minification (`vite build`).
  * `npm run preview`: Locally inspects the production build artifact.
* **Backend:**
  * `npm run dev`: Runs server through `nodemon`.
  * `npm run build`: Generates typed Prisma bindings (`prisma generate`).
  * `npm start`: Synchronizes production database schema (`prisma db push`) and starts the server.

---

## 4. Design Patterns

The WatchTogether codebase employs multiple established architectural and software design patterns:

### A. Singleton Pattern
* **Prisma Client (`backend/prisma/client.js`):** A single instance of `PrismaClient` is instantiated and exported, preventing database connection pool exhaustion across multiple incoming requests.
* **Socket Client Service (`frontend/src/services/socket.ts`):** The `SocketService` class maintains a single shared `socket` instance across UI components (`ChatBox`, `VideoPlayer`, `Room`).

### B. Observer / Publish-Subscribe (Pub/Sub) Pattern
* Powered by **Socket.IO**:
  * The server acts as a message broker subscribing to client events (`VIDEO_PLAY`, `VIDEO_PAUSE`, `VIDEO_SEEK`, `SEND_MESSAGE`).
  * The server publishes events to room channels (`io.to(roomId).emit(...)`), and connected clients observe and respond to those state transitions.

### C. Middleware Pattern
* **Express Pipeline (`backend/server.js`):** Request pipeline chaining CORS, body parsing (`express.json()`), and authentication guards (`authMiddleware`) that enrich `req.user` before delegating to downstream controller logic via `next()`.
* **Axios Request Interceptor (`frontend/src/services/api.ts`):** Automatically injects the JWT authorization bearer token into every outgoing HTTP request header.

### D. Adaptive Feedback Control Loop Pattern
* **Dual-Tier Drift Sync Algorithm (`VideoPlayer.tsx`):**
  * Operates like a Proportional Control loop:
  * Computes error signal: $\Delta t = |t_{\text{local}} - (t_{\text{server}} + \text{delay})|$.
  * If $\Delta t < 0.3\text{s}$, control adjustment = 0 (maintain $1.0\times$).
  * If $0.3\text{s} \le \Delta t \le 2.0\text{s}$, applies micro-corrections ($0.95\times$ or $1.05\times$ playback rate) to smoothly resolve desynchronization without causing audio pitch anomalies.
  * If $\Delta t > 2.0\text{s}$, triggers a step reset (hard timestamp seek).

### E. Layered MVC / Separation of Concerns Pattern
* Separation of:
  * **Routing & HTTP Layer:** `rooms.routes.js`, `auth.routes.js`.
  * **Real-Time Event Layer:** `socket.handler.js`.
  * **Persistence Layer:** Prisma Schema & Client.
  * **Presentation Layer:** Modular React components (`VideoPlayer`, `ChatBox`).

---

## 5. System Use Cases

```mermaid
sequenceDiagram
    autonumber
    actor Host as Room Host
    actor Guest as Room Guest
    participant Front as Frontend (React)
    participant Back as Backend (Express/Socket.io)
    participant DB as PostgreSQL (Neon/Prisma)

    Note over Host, DB: Use Case 1: Create Room with Video Hash
    Host->>Front: Selects video file & Clicks "Create Room"
    Front->>Front: Computes SHA-256 via Web Crypto
    Front->>Back: POST /api/rooms/create { video_hash }
    Back->>DB: Store Room (code, host_id, video_hash)
    Back-->>Front: Return room_code
    Front-->>Host: Navigate to Room View

    Note over Guest, DB: Use Case 2: Join Room & Cryptographic Verification
    Guest->>Front: Inputs Room Code & Selects video file
    Front->>Front: Computes SHA-256 of Guest's file
    Front->>Back: GET /api/rooms/:code
    Back->>DB: Query Room by code
    Back-->>Front: Return Room Object (with registered video_hash)
    alt Hash Matches
        Front->>Back: Socket "JOIN_ROOM"
        Back-->>Front: Emit "ROOM_STATE"
        Front-->>Guest: Render Player & Sync Timeline
    else Hash Mismatches
        Front-->>Guest: Reject ("Video files do not match")
    end

    Note over Host, Guest: Use Case 3: Real-Time Playback & Sync
    Host->>Front: Clicks Play
    Front->>Back: Socket "VIDEO_PLAY" { time, timestamp }
    Back->>Guest: Broadcast "VIDEO_PLAY" { time, serverTimestamp }
    Guest->>Guest: Adjust local playback currentTime & Play
```

### Key Use Cases Detailed:
1. **UC-1: User Registration & Session Initialization:** Users register or log in via Supabase Auth; backend synchronizes user identities to PostgreSQL and signs application access tokens.
2. **UC-2: Room Creation & Cryptographic Video Registration:** The host selects a local media file. The browser hashes the file with SHA-256. The server issues a unique 6-character room code and binds the hash to the room record.
3. **UC-3: Peer Join & File Parity Verification:** A peer inputs a room code and selects their local video file. If the client hash does not match the room's recorded hash, access is denied, preventing out-of-sync playback.
4. **UC-4: Low-Latency Playback Synchronization:** Play, Pause, and Seek events triggered by any room participant broadcast across WebSockets in sub-second time.
5. **UC-5: Periodic Server-Driven Drift Correction:** A 10-second server heartbeat broadcasts the current room playback position. Peers subtly speed up or slow down playback rate ($\pm5\%$) to reconcile millisecond drift without jarring jumps.
6. **UC-6: In-Room Live Chat & Notifications:** Real-time chat messages and user join/leave alerts with persistent chat history.
7. **UC-7: Automatic Session Reconnection:** Gracefully handles socket reconnects after network blips or background tab suspension.

---

## 6. Project Implementation

### Repository Architecture:
```
watch-together/
├── backend/
│   ├── auth/                # Auth routes & JWT/Supabase middleware
│   ├── prisma/              # Prisma schema & client singleton
│   ├── rooms/               # Room management endpoints (create, fetch)
│   ├── socket/              # Socket.IO handlers & sync loops
│   ├── supabase/            # Supabase server client configuration
│   ├── package.json         # Backend dependencies & lifecycle scripts
│   └── server.js            # Express & HTTP server entry point
├── frontend/
│   ├── public/              # Static assets & favicon
│   ├── src/
│   │   ├── components/      # UI components (VideoPlayer, ChatBox, AvatarPicker)
│   │   ├── pages/           # Views (Home, Dashboard, Room, Login, Register)
│   │   ├── services/        # API client (Axios) & SocketService
│   │   ├── utils/           # Web Crypto SHA-256 hash generator
│   │   ├── App.tsx          # Route provider
│   │   └── main.tsx         # React root mounting
│   ├── package.json         # Frontend dependencies & Vite scripts
│   ├── tailwind.config.js   # Design system tokens & styling configuration
│   └── vite.config.ts       # Vite bundler configuration
├── vercel.json              # SPA rewrite configuration
├── README.md                # General project documentation
└── SDLC.md                  # Development life cycle documentation
```

### Relational Database Schema:
```prisma
model User {
  id            String    @id @default(uuid())
  email         String    @unique
  password_hash String
  display_name  String
  avatar_id     String
  created_at    DateTime  @default(now())
  host_rooms    Room[]    @relation("RoomHost")
  messages      Message[]
}

model Room {
  id          String    @id @default(uuid())
  room_code   String    @unique
  host_id     String
  video_hash  String
  created_at  DateTime  @default(now())
  host        User      @relation("RoomHost", fields: [host_id], references: [id])
  messages    Message[]
}

model Message {
  id          String   @id @default(uuid())
  room_id     String
  user_id     String
  message     String
  timestamp   DateTime @default(now())
  room        Room     @relation(fields: [room_id], references: [id])
  user        User     @relation(fields: [user_id], references: [id])
}
```

---

## 7. Justification for the Chosen Tech Stack

| Technology Layer | Chosen Technology | Alternatives Considered | Engineering Justification |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | **React 18 + Vite** | Next.js, Create-React-App | High-performance SPA with instant Hot Module Replacement (HMR). Does not require Server-Side Rendering (SSR) since the player operates entirely client-side. |
| **Language** | **TypeScript** | Plain JavaScript | Guarantees strict type safety for socket payloads, media event models, and state shapes, catching edge cases at compile time. |
| **Styling** | **Tailwind CSS** | Plain CSS, Material UI | Rapid UI assembly with utility classes, optimized CSS bundle extraction, and dark-mode styling with glassmorphism. |
| **Media Architecture** | **Client-Side SHA-256 + Local HTML5 Video** | Cloud Video Storage (S3/Cloudflare Stream), WebRTC Mesh | Completely eliminates cloud bandwidth costs and streaming storage fees. Protects user privacy by keeping video files local. |
| **Real-Time Engine** | **Socket.IO (WebSockets)** | Raw WebSockets, HTTP Long-Polling | Provides automatic reconnection, room channel primitives (`io.to(room)`), and fallback transports out-of-the-box. |
| **Backend Runtime** | **Node.js + Express** | Python / FastAPI, Go | Event-driven, non-blocking I/O model is well-suited for WebSocket connection concurrency; shares JavaScript/TypeScript ecosystem with frontend. |
| **Database & ORM** | **PostgreSQL (Neon) + Prisma** | MongoDB / Mongoose, TypeORM | Prisma provides end-to-end type safety and intuitive migrations. Relational integrity enforces foreign keys across Users, Rooms, and Messages. |
| **Authentication** | **Supabase Auth** | Custom OAuth2, Firebase Auth | Handles secure password hashing, email password recovery, and session token generation with minimal operational overhead. |
| **Frontend Deployment** | **Vercel** | AWS S3 + CloudFront, Netlify | Native integration with Vite single-page applications, automated preview deployments, and global edge CDN distribution. |
| **Backend Deployment** | **Render** | Heroku, Railway, AWS EC2 | Managed cloud hosting platform (PaaS) that runs the Node.js server container, provides HTTPS/WSS terminations, and supports persistent WebSocket connections. |
