# Welcome to the Cognoscent Echo Interactive Platform Wiki

**Cognoscent Echo** (`SMP_Novels`) is an AI-orchestrated, interactive sci-fi narrative platform built on the *Cognoscent Echo* manuscript. Readers step directly into the system as a protocol engineer, legal arbiter, and quantum analyst—shaping world states through live WebAssembly sandboxes, cryptographic audits, and Byzantine Fault Tolerant (BFT) governance.

* **Live Demo:** [rwilliamspbg-ops.github.io/SMP_Novels](https://rwilliamspbg-ops.github.io/SMP_Novels/)
* **Source Manuscript:** `THE_COGNOSCENT_ECHO.pdf` (located in the repository root)

---

## 🏗️ System Architecture

The platform bridges narrative branching with deterministic systems-engineering challenges:

* **Narrative Intelligence:**
  * **Saga Plot Engine:** State-machine branching that persists `decisions_made` in PostgreSQL `JSONB` format for deterministic story continuity.
  * **AI Memory System:** Core characters (**Elias**, **Priya**, **Thorne**) maintain persistent memory of player choices, dynamically shifting dialogue and alignment.
* **Interactive Protocol Modules:**
  * **Code Playground (Ch. 1):** Live Go/WASM sandbox validating memory allocation and zero-copy patterns.
  * **Governance DAO (Ch. 3 & 26):** Real-time BFT voting system backed by Redis that dictates global world states.
  * **Forensic Tool (Ch. 12):** Binary-diff analyzer for tracing "Mirror Layer" shims in the ledger.
  * **Security Audit (Ch. 14):** Pull-request review interface for catching malicious post-quantum cryptography (PQC) bypasses.
  * **Quantum Simulator (Ch. 36):** High-pressure lattice resilience stress test with real-time waveform feedback.
* **Cinematic & Audio Layer:**
  * **Glitch Aesthetic:** CSS/JS visual distortions triggered during "Dark Node" failures.
  * **Generative Soundscape:** Web Audio API synthesizer shifting from ambient hum to high-tension dissonance based on narrative stress.
  * **Sovereign Epilogues:** Three distinct endings (**Sovereign**, **Corporate**, **Broken**) driven by aggregate player decisions.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Fastify (`backend/src/server_fastify.js`), PostgreSQL (`init-db.sql`), Redis |
| **Frontend** | React, Vanilla JS Bridge, Monaco Editor, Web Audio API |
| **Compute & State** | WebAssembly (WASM) sandboxes, JSONB state persistence |
| **Infrastructure** | Docker, Docker Compose, Prometheus monitoring, GitHub Actions CI |

---

## 🚀 Quick Navigation

Use the links below to jump directly to key setup, deployment, and architectural guides in the repository:

### Getting Started & Local Setup
* [Installation Guide](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/INSTALLATION_GUIDE.md) — Step-by-step environment setup.
* [Startup Guide](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/STARTUP_GUIDE_FIXED.md) — Running the Fastify backend (port `3001`) and frontend client.
* [Quick Reference](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/QUICK_REFERENCE.md) — Common commands, ports, and endpoints.

### Docker & Production Deployment
* [Docker Setup Summary](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/DOCKER_SETUP_SUMMARY.md) — Containerizing the stack with `docker-compose.yml`.
* [Docker Testing Guide](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/DOCKER_TESTING_GUIDE.md) — Running verification scripts (`test-docker.sh` / `docker-launch-test.ps1`).
* [Production Deployment Guide](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/DEPLOYMENT_GUIDE_FINAL.md) — Deploying to Vercel, Fly.io, or production Docker hosts (`docker-compose.prod.yml`).

### Architecture & Roadmap
* [UI Architecture](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/UI_ARCHITECTURE.md) — Frontend layout, Monaco integration, and audio/glitch pipelines.
* [Copilot & Navigator Integration](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/COPILOT_NAVIGATOR_INTEGRATION.md) — AI-driven UI navigation and state hooks.
* [Project Roadmap](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/ROADMAP.md) — Completed phases (Phases 1–4) and upcoming milestones.
* [Documentation Index](https://github.com/rwilliamspbg-ops/SMP_Novels/blob/main/DOCUMENTATION_INDEX.md) — Complete directory of technical reports and audit logs.

---

## ⚡ Quick Start (Local Development)

```bash
# 1. Start the Fastify Backend
cd backend
npm install
node src/server_fastify.js

# 2. Launch the Frontend
# Open frontend/index.html in your browser (requires backend active on port 3001)

