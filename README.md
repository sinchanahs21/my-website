# DNSWatch — DNS Resolution and Website Connectivity Simulator

**Course:** Visvesvaraya Technological University (VTU) — Computer Networks (`BCS502`)  
**Institution:** Government Engineering College, Hassan (Department of CSE, 2026–2027)  
**Guidance:** Prof. Kiran M P, B.E., MTech  
**Team:** Milana (`4GH24CS073`), Sinchana H S (`4GH24CS109`), Yashasvitha K S (`4GH24CS125`)

---

## Overview

**DNSWatch** is a full-stack web application combining **live DNS lookups**, **interactive 5-stage DNS hierarchy visualization**, **safe DNS failure simulations**, **independent website reachability checks**, and **persistent SQLite lookup history & diagnostic reporting**.

### Implemented Modules (Mapped to Synopsis)
1. **User Interface Module** (`client/src/components/Header.jsx`, `DomainSearchBar.jsx`) — Clean, beginner-friendly responsive web interface with Dark/Light modes.
2. **DNS Query Module** (`server/src/services/dnsService.js`) — Uses Node.js `node:dns` (`dns.promises` and `Resolver`) via Express REST endpoints with latency measurement (`performance.now()`).
3. **DNS Resolution Simulation Module** (`client/src/components/DnsFlowSimulator.jsx`, `server/src/services/simulationService.js`) — Animated SVG 5-node hierarchy (Client → Recursive Resolver → Root → TLD → Authoritative NS) with Play/Pause/Step controls and Cache Hit vs Cache Miss mode.
4. **DNS Record Display Module** (`client/src/components/DnsRecordsPanel.jsx`) — Structured view for `A` (IPv4), `AAAA` (IPv6), `MX`, `NS`, `CNAME`, `TXT`, and `SOA` records with copy actions and equivalent `nslookup` / `dig` CLI commands.
5. **Failure Simulation Module** (`client/src/components/FailureSimulator.jsx`) — Safe sandbox simulations for `NXDOMAIN`, `SERVFAIL`, `Query Timeout`, `Stale Cache / Wrong IP`, and `DNS OK + Website Down`, complete with root-cause and troubleshooting steps.
6. **Website Connectivity Module** (`server/src/services/connectivityService.js`, `client/src/components/ConnectivityChecker.jsx`) — Separates DNS resolution from TCP handshake (ports `443`/`80`) and HTTP/HTTPS availability.
7. **History and Report Module** (`server/src/db/database.js`, `client/src/components/HistoryAndReports.jsx`) — Persistent SQLite storage (`server/data/dnswatch.db` via `node:sqlite`), SVG response-time bar chart, filtering, and CSV/JSON/Print report export.

---

## Technology Stack

- **Frontend:** React.js (Vite), HTML5, CSS3, SVG, `lucide-react`
- **Backend:** Node.js, Express.js, CORS
- **DNS Lookup:** Node.js built-in `node:dns` module
- **Database:** SQLite via Node.js built-in `node:sqlite` (`DatabaseSync`)

---

## Running the Project

Run these commands from the `DNS` folder, which contains `client`, `server`, and the root `package.json`. Use Node.js 22.13 or newer for SQLite.

### 1. Install Dependencies
```bash
npm.cmd run install:all
```

### 2. Development Mode (Frontend + Backend)
```bash
npm.cmd run dev
```
- Frontend Vite dev server: `http://127.0.0.1:5173`
- Backend Express API server: `http://127.0.0.1:5000`

### 3. Production Build & Single-Server Start
```bash
npm.cmd run build
npm.cmd start
```
Then open `http://127.0.0.1:5000` in Chrome or Firefox.

### 4. Run Backend Unit Tests
```bash
npm --prefix server test
```

---

## REST API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health, resolver list, and SQLite stats |
| `POST` | `/api/lookup` | Live DNS lookup + 5-stage simulation + SQLite history save |
| `POST` | `/api/compare-resolvers` | Side-by-side lookup across System, Google (`8.8.8.8`), Cloudflare (`1.1.1.1`), Quad9 (`9.9.9.9`) |
| `POST` | `/api/connectivity` | Layered DNS + TCP (443/80) + HTTP/HTTPS reachability test |
| `GET` | `/api/simulations` | Predefined educational DNS failure scenarios |
| `GET` | `/api/history` | Retrieve lookup history and summary metrics |
| `DELETE` | `/api/history/:id` | Delete a single history entry |
| `DELETE` | `/api/history` | Clear all lookup history |

