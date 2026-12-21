# PixelChat

### Distributed, encrypted and gamified real-time messaging platform

PixelChat is a full-stack real-time chat application that combines browser-based cryptography, event-driven communication, distributed backend infrastructure, performance engineering and a retro 8-bit gaming experience.

The application is built with **Python, FastAPI, WebSockets, Go, Valkey, SQLite and vanilla JavaScript**. It provides an interactive messaging interface alongside a custom, health-aware Go load balancer, an optimized HTTP benchmarking path, a database proxy and a configurable concurrent load generator.

PixelChat was developed as a computer systems project to explore how real-time communication, network protocols, concurrency, persistent state, cryptography and performance optimization interact in a multi-server application.

## Table of contents

- [Features](#features)
- [Technology stack](#technology-stack)
- [System architecture](#system-architecture)
- [Load balancing and performance engineering](#load-balancing-and-performance-engineering)
- [Cryptography and security](#cryptography-and-security)
- [Gamification](#gamification)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Distributed deployment](#distributed-deployment)
- [Load testing and benchmarks](#load-testing-and-benchmarks)
- [Limitations and future improvements](#limitations-and-future-improvements)
- [Contributing](#contributing)

## Features

### Real-time communication

- Real-time, bidirectional messaging over WebSockets.
- Public and private rooms with unique six-character room codes.
- Room discovery, search, themed room avatars and join-by-code functionality.
- Live user presence, join and leave notifications, and typing indicators.
- Direct whispers using the `/w @username message` command.
- Threaded replies with quoted message previews and @mentions.
- Message editing within five minutes and message deletion.
- Optimistic client rendering and message delivery status indicators.
- Connection status feedback and automatic reconnect with exponential backoff.

### Multimedia and user experience

- File attachments, including images, videos, audio and documents.
- Inline media previews and downloadable file cards.
- In-browser voice recording and encrypted voice-message payloads.
- An emoji picker, retro sound effects, pixel-inspired avatars and animated interface elements.
- A lightweight, framework-free single-page frontend with login, lobby and chat screens.

### Accounts and progression

- Persistent user accounts backed by SQLite.
- Password hashing with bcrypt and one-time WebSocket session tokens.
- Twelve selectable user avatars and themed room avatars.
- Room-owner actions for removing rooms and clearing their history.
- Persistent experience points (XP), six progression ranks, activity rewards and streak bonuses.

### Systems engineering

- Custom Go reverse-proxy load balancer with adaptive backend selection.
- Periodic backend health and utilization monitoring.
- Concurrent fan-out writes for the HTTP load-test message endpoint.
- Backend overload protection, connection reuse and request tracking.
- Valkey-backed room-message storage with atomic deduplication and batching.
- A shared SQLite database proxy for user, room and session operations.
- Asynchronous database writes, cached feed snapshots and compression for HTTP benchmarks.
- Concurrent Go load generator, recorded experiment data and Python plotting tools.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript, Web Crypto API, MediaRecorder API |
| Application API | Python, FastAPI, Uvicorn, asyncio, ASGI |
| Real-time communication | WebSocket, JSON event messages, HTTPS/WSS |
| Reverse proxy and routing | Go, goroutines, atomic operations, HTTP reverse proxy |
| Storage | SQLite, Valkey, database proxy |
| Cryptography | AES-256-GCM, ECDSA P-256, HMAC-SHA256, bcrypt |
| Monitoring | psutil, backend health/status endpoints, latency percentiles |
| Benchmarking | Go concurrent HTTP generator, CSV/JSON result collection |
| Data visualization | Python, Matplotlib, pandas, NumPy |
| Deployment | Shell scripts, environment configuration, TLS certificates |

## System architecture

PixelChat supports a single-server development deployment and a distributed experimental setup with a frontend host, a Go load balancer, three FastAPI backend instances and a shared database service.

```mermaid
flowchart TD
    U["Browser clients"] --> F["Frontend static server"]
    U -->|"REST / WebSocket"| LB["Go reverse-proxy load balancer"]
    G["Go load generator"] -->|"HTTP benchmark requests"| LB
    LB --> B1["FastAPI backend 1"]
    LB --> B2["FastAPI backend 2"]
    LB --> B3["FastAPI backend 3"]
    B1 --> V1["Local Valkey"]
    B2 --> V2["Local Valkey"]
    B3 --> V3["Local Valkey"]
    B1 --> D["Shared database service / SQLite"]
    B2 -->|"Database proxy"| D
    B3 -->|"Database proxy"| D
    B1 --> L1["Local benchmark feed and SQLite"]
    B2 --> L2["Local benchmark feed and SQLite"]
    B3 --> L3["Local benchmark feed and SQLite"]
```

### Component responsibilities

| Component | Responsibility |
| --- | --- |
| `client/` | Account flow, lobby, chat UI, encryption/decryption, digital signatures, reconnect handling and gamification |
| `server/server.py` | FastAPI routes, WebSocket connection management, message lifecycle, session authentication and benchmark endpoints |
| `server/db.py` | SQLite schemas, migrations, connection pooling, account state, room state, session tokens and message-related operations |
| `server/feed_store.py` | Backend-local Valkey room-message storage and chronological retrieval |
| `server/db_proxy_server.py` and `server/db_client.py` | Remote access to shared SQLite operations from additional backend instances |
| `load_balancer/` | Request forwarding, health checks, adaptive routing, fan-out, backpressure and monitoring |
| `load_generator/` | Concurrent workloads, benchmark metrics, CSV/JSON outputs and result analysis |

### Distinct data paths

The interactive chat and HTTP benchmark endpoints are separate paths:

| Data or operation | Implementation |
| --- | --- |
| Accounts, rooms, XP and session tokens | Shared SQLite state, with a database proxy for remote backend nodes |
| Interactive WebSocket messages and history | Encrypted message payloads in backend-local Valkey; live delivery via the local connection manager |
| HTTP load-test ingestion (`POST /message`) | Local in-memory feed and queued, batched SQLite writes |
| HTTP load-test retrieval (`GET /feed`) | Cached JSON feed snapshots, optionally GZIP-compressed, with a streaming response |

Valkey uses a per-room hash and sorted set for message payloads and chronological ordering. Lua-based atomic insertion and pipelined batches help avoid duplicate message records.

**Important:** WebSocket connection registries and Valkey room stores are local to individual backends. The benchmark write fan-out mechanism does not, by itself, provide cluster-wide WebSocket broadcasting or synchronized interactive chat history.

## Load balancing and performance engineering

### Adaptive backend selection

The Go load balancer combines **Power of Two Choices (P2C)** with latency estimates based on an **Exponentially Weighted Moving Average (EWMA)**.

For ordinary proxied requests, it samples two backends and selects the healthier, lower-scoring candidate. The score incorporates:

- Current in-flight requests.
- Recent observed response latency, with time decay.
- Backend CPU utilization.
- Reported event-loop lag.

Health checks track repeated backend successes and failures, while overload limits and capped connections help protect the proxy from excessive demand.

### Concurrent fan-out writes

For `POST /message` on the HTTP benchmarking path, the load balancer forwards the request concurrently to reachable backends using Go goroutines. It can acknowledge the request after the first successful response while other upstream requests complete in the background.

Ordinary feed reads are routed to a single backend. This design is intended to make local feed copies available across the backend pool while reducing the client-facing latency of fan-out writes.

Fan-out writes are best-effort, not a consensus or quorum replication protocol. A successful first response does not guarantee that every backend accepted the write, and a feed can temporarily omit recent messages.

### Performance optimization techniques

- Atomic counters for concurrent request and backend state tracking.
- HTTP connection pooling and keep-alive reuse in the Go reverse proxy.
- Global and per-backend backpressure to control overload.
- Periodic backend health and resource monitoring.
- SQLite write-ahead logging (WAL) and pooled connections.
- Asynchronous message ingestion and batched SQLite writes.
- Raw ASGI handling of performance-sensitive HTTP endpoints.
- Bounded in-memory feeds and periodically rebuilt JSON snapshots.
- Pre-compressed GZIP snapshots and chunked response streaming.
- Valkey pipelines and atomic Lua-based message deduplication for interactive chat.

## Cryptography and security

PixelChat implements several complementary security mechanisms to demonstrate message encryption, digital signatures and data-integrity checks.

| Mechanism | Purpose |
| --- | --- |
| AES-256-GCM | Encrypts message content and voice-message payloads in the browser using a fresh initialization vector |
| ECDSA P-256 / SHA-256 | Signs encrypted message content and enables signature verification |
| HMAC-SHA256 | Adds integrity digests to stored encrypted message payloads; the SQLite history path includes HMAC verification |
| bcrypt | Hashes user passwords before they are stored |
| One-time session tokens | Authenticates WebSocket joins by consuming a server-issued token |
| TLS | Supports encrypted HTTPS and WSS transport in development deployments |

### Message lifecycle

```mermaid
sequenceDiagram
    participant S as Sender browser
    participant API as FastAPI backend
    participant Store as Valkey message store
    participant R as Recipient browser
    S->>S: Encrypt payload using AES-GCM
    S->>S: Sign ciphertext and IV with ECDSA
    S->>API: Send encrypted payload and signature over WebSocket
    API->>API: Verify signature and compute integrity digest
    API->>Store: Store message metadata and ciphertext
    API->>R: Forward message to intended recipient(s)
    R->>R: Verify signature and decrypt payload
    API-->>S: Send delivery status
```

### Security scope

PixelChat is an educational implementation, not a production-audited secure messaging protocol. It uses **client-side encryption with a server-managed shared group key**, rather than server-blind end-to-end encryption. The backend has access to that key, and the current group-key endpoint is not authenticated.

Ordinary uploaded attachments use a separate upload API; they should not be assumed to have the same encryption guarantees as message text or encrypted voice payloads. The HTTP load-test endpoints also process synthetic benchmark messages without the interactive chat's cryptographic workflow.

Before public deployment, strengthen key distribution, token refresh, endpoint authorization, upload access controls, signature identity binding, integrity verification across all storage paths and TLS certificate validation. Use trusted certificates and keep Valkey and database-proxy services on a restricted network.

## Gamification

XP rewards are awarded for messaging, room creation and participation. User progression is persisted across sessions.

| Activity | XP |
| --- | ---: |
| Send a message | +10 |
| Receive a message | +2 |
| Every tenth message (streak bonus) | +25 |
| Create a room | +20 |
| Another user joins the room | +3 |
| Minute spent in a room (heartbeat) | +5 |

### Rank progression

| Rank | Required XP |
| --- | ---: |
| Newbie | 0 |
| Squire | 200 |
| Knight | 600 |
| Champion | 1,500 |
| Warlord | 4,000 |
| Legend | 10,000 |

An XP progress bar, rank indicators, themed avatars and animated level-up notifications help make everyday chat feel like an interactive quest.

## API reference

### Application REST API

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/register` | Create a user account |
| POST | `/login` | Verify credentials and issue a session token |
| POST | `/refresh-token` | Issue another one-time session token |
| GET | `/rooms` | List public rooms |
| POST | `/rooms` | Create a room |
| GET | `/rooms/{room_id}` | Retrieve room information |
| DELETE | `/rooms/{room_id}` | Delete a room |
| DELETE | `/rooms/{room_id}/history` | Clear room history |
| POST | `/upload` | Upload a file and return metadata |
| GET | `/uploads/{filename}` | Retrieve an uploaded file |
| GET | `/group-key` | Retrieve the configured shared AES key (development design) |
| GET | `/users/{username}/xp` | Retrieve a user's accumulated XP |

### WebSocket protocol

**Endpoint:** `/ws`

Events are JSON objects with a `type` property. The first client event authenticates the connection and joins a room.

| Direction | Event types |
| --- | --- |
| Client → server | `join`, `message`, `edit_message`, `delete_message`, `typing`, `heartbeat`, `clear_room_history`, `delete_room` |
| Server → client | `system`, `join`, `leave`, `message`, `history`, `userList`, `receipt`, `typing`, `xp_update`, `message_edited`, `message_deleted`, `room_history_cleared`, `room_deleted`, `error` |

A delivery receipt indicates server-side forwarding status; it is not proof that a recipient has read or decrypted the message.

### Benchmark and monitoring APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/message` | Ingest a synthetic benchmark message |
| GET | `/feed` | Retrieve the benchmark feed |
| POST | `/clear` | Clear benchmark message data (destructive; test environments only) |
| GET | `/health` | Backend liveness and utilization information |
| GET | `/stats` | Backend CPU, event-loop lag and other statistics |
| GET | `/lb/health` | Load balancer liveness |
| GET | `/lb/status` | Backend health, in-flight requests and load scores |
| GET | `/lb/metrics` | Request totals, failures, dropout and latency percentiles |

## Project structure

```text
PixelChat-ChatApp/
├── client/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── serve.py
│   └── sounds/
├── server/
│   ├── server.py
│   ├── db.py
│   ├── db_client.py
│   ├── db_proxy_server.py
│   ├── feed_store.py
│   └── requirements.txt
├── load_balancer/
│   ├── main.go
│   ├── backend.go
│   ├── metrics.go
│   ├── go.mod
│   └── pprof_patch.patch
├── load_generator/
│   ├── main.go
│   ├── go.mod
│   ├── plot_results.py
│   ├── results/
│   └── plots/
├── scripts/
├── .env.example
├── .gitignore
├── generate_certs.py
├── start_backend.sh
├── LOAD_BALANCER_SETUP.md
└── README.md
```

## Getting started

The following instructions are for local development on Linux. For a multi-machine setup, see [LOAD_BALANCER_SETUP.md](LOAD_BALANCER_SETUP.md) and review the current source and configuration.

### Prerequisites

- Python 3.11 or newer
- Go (a version compatible with the versions specified in the repository's `go.mod` files)
- Valkey or a compatible Redis server running locally
- Git and a modern browser with Web Crypto and WebSocket support

### 1. Clone the repository

```bash
git clone https://github.com/harshitap1305/PixelChat-ChatApp.git
cd PixelChat-ChatApp
```

### 2. Create a Python environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r server/requirements.txt
```

For benchmarking and plot generation, install the plotting dependencies as needed:

```bash
pip install matplotlib pandas numpy
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Generate two independent 32-byte secrets and place them in `.env`:

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
python3 -c "import secrets; print(secrets.token_hex(32))"
```

Example local-development settings (replace the placeholder values):

```dotenv
PORT=5000
BACKEND_PORT=5000
FRONTEND_PORT=3269
BACKEND_NAME=backend-1

VALKEY_HOST=127.0.0.1
VALKEY_PORT=4000

AES_GROUP_KEY=replace_with_64_hex_characters
HMAC_SECRET=replace_with_a_different_64_hex_character_value
```

The current backend uses `PORT` for its bind port; the frontend uses `BACKEND_PORT` to locate the backend. Keep these values consistent for a single-server deployment. Do not commit `.env`, database files, private keys or generated credentials.

### 4. Generate TLS certificates

```bash
python3 generate_certs.py
```

For local development, configure the self-signed certificate as trusted in your development browser/environment. Use certificates valid for the intended host/IP; production deployments should use certificates issued by a trusted CA.

### 5. Start Valkey

Run the Valkey-compatible service on the configured host and port before starting the backend. For example, if the Valkey binary is installed:

```bash
valkey-server --bind 127.0.0.1 --port 4000
```

The repository also provides Valkey startup scripts under `scripts/` for the experimental deployment.

### 6. Initialize the local database

On a fresh checkout, initialize SQLite before the backend attempts to restore its benchmark feed:

```bash
python -c "from dotenv import load_dotenv; load_dotenv('.env'); from server import db; db.init_db()"
```

### 7. Run the backend

In a terminal from the repository root, with the virtual environment activated:

```bash
python3 server/server.py
```

### 8. Run the frontend

In a separate terminal:

```bash
source .venv/bin/activate
python3 client/serve.py
```

Open **https://localhost:3269/** (or your configured frontend port).

The example uses separate backend and frontend ports. Ensure the development TLS certificates match the hosts you access.

## Distributed deployment

The experimental deployment runs multiple FastAPI instances behind the custom Go load balancer.

| Host | Services |
| --- | --- |
| Frontend / proxy node | Frontend static server and Go load balancer |
| Backend node 1 | FastAPI backend, local Valkey and shared SQLite database proxy |
| Backend node 2 | FastAPI backend and local Valkey |
| Backend node 3 | FastAPI backend and local Valkey |
| Benchmark client | Concurrent Go load generator |

Deployment configuration is controlled through `.env` files and runtime arguments. Backend nodes accessing shared database operations use the `DB_PROXY_URL` configuration; local Valkey instances and local benchmark storage remain separate.

Start the local Valkey services first, then the database proxy, backend instances, load balancer and frontend. The backend and frontend certificates must match the hosts being used.

Build the load balancer:

```bash
cd load_balancer
go build -o load_balancer .
```

Example reverse-proxy startup (replace the example hostnames with your actual backend URLs):

```bash
./load_balancer \
  -port 5000 \
  -backends "https://backend-1:5000,https://backend-2:5000,https://backend-3:5000" \
  -cert ../cert.pem \
  -key ../key.pem
```

The load balancer also supports HTTP mode for isolated benchmark experiments. Browser clients served over HTTPS need a compatible HTTPS/WSS backend endpoint.

For the detailed lab topology, service ports, environment variables and operational steps, see [Load Balancer & Valkey Deployment Guide](LOAD_BALANCER_SETUP.md).

## Load testing and benchmarks

PixelChat includes a Go-based workload generator that supports:

- Write-only, read-only, mixed and health-check workloads.
- Configurable request count, concurrent workers, simulated users and message sizes.
- Configurable read/write ratios and inter-request delays.
- Throughput (successful requests per second), failed requests and dropout rate.
- P50, P95 and P99 latency measurements.
- Periodic CPU, Valkey latency and active WebSocket connection measurements.
- CSV and JSON result files with plotting utilities.

### Running an experiment

```bash
cd load_generator
go build -o load_generator .

# Example: mixed benchmark with 80% writes and 20% reads
./load_generator \
  -url https://localhost:5000 \
  -requests 20000 \
  -concurrency 200 \
  -experiment local_mixed \
  -mode mixed \
  -read-ratio 0.2 \
  -out ./results
```

Set the URL to the isolated test backend or load balancer being evaluated. The benchmark endpoints are for synthetic traffic; do not run load tests against unrelated or production services without authorization.

Generate performance plots:

```bash
python3 plot_results.py \
  --results results/results.csv \
  --utilization results/utilization.csv \
  --out plots/
```

### Recorded benchmark results

The following results are taken from the repository's [results.csv](load_generator/results/results.csv). These six recorded experiments each used **20,000 HTTP requests and 200 concurrent workers**.

| Workload | Single backend (req/s) | Load-balanced backends (req/s) | Throughput ratio | Single / LB median latency (ms) |
| --- | ---: | ---: | ---: | ---: |
| Write-only | 353.84 | 445.28 | 1.26× | 488 / 309 |
| Read-only | 160.83 | 327.68 | 2.04× | 1,080 / 464 |
| Mixed | 206.30 | 492.55 | 2.39× | 673 / 326 |

| Workload | Single backend dropout | Load-balanced dropout | Single / LB P95 latency (ms) | Single / LB P99 latency (ms) |
| --- | ---: | ---: | ---: | ---: |
| Write-only | 0.00% | 0.61% | 796 / 901 | 1,147 / 2,354 |
| Read-only | 0.00% | 0.03% | 1,409 / 1,119 | 1,577 / 2,032 |
| Mixed | 2.15% | 0.00% | 1,280 / 738 | 3,245 / 1,710 |

In the recorded mixed-workload experiment, the load-balanced deployment achieved **2.39× the throughput** and approximately **51.6% lower median latency** compared with the single-backend experiment, completing all 20,000 requests successfully.

These are historical, environment-specific results for synthetic HTTP requests, not a measurement of concurrent chat users or a guarantee for the current revision. Recorded higher-concurrency experiments also experienced substantial dropout, illustrating the trade-offs and remaining bottlenecks under heavier load.

Experiment output is available in [load_generator/results/](load_generator/results/) and generated visualizations in [load_generator/plots/](load_generator/plots/).

## Limitations and future improvements

PixelChat is a systems engineering and educational project. Potential areas of extension include:

- Cross-node WebSocket delivery and presence synchronization using a shared pub/sub or event service.
- Durable replication and recovery of missed fan-out writes, with explicit consistency semantics.
- Per-room or per-recipient authenticated key exchange and rotation.
- Authenticated key distribution, secure token refresh, stronger authorization and attachment protection.
- Consistent verification of stored integrity digests across all message storage paths.
- Rate limiting, upload validation, trusted TLS certificates and private internal service networking.
- Bounded database-write queues, richer overload metrics and backpressure tuning.
- Automated integration tests, repeatable benchmarking and failure-recovery experiments.

## Contributing

Contributions, feedback and suggestions are welcome. Open an issue or a pull request to propose improvements to the application, documentation, encryption model, infrastructure or benchmark methodology.

---

[GitHub repository](https://github.com/harshitap1305/PixelChat-ChatApp) · [Distributed deployment guide](LOAD_BALANCER_SETUP.md) · [Benchmark results](load_generator/results/results.csv)
