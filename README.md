# E-IDX (Energy-Efficient Smart Identity & Academic Intelligence Platform)

An end-to-end smart campus platform integrating ultra-low-power electronic identity credentials (E-Ink) with privacy-first, interpretable machine learning for early academic risk detection and proactive mentor intervention.

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Core Pillars](#core-pillars)
  - [1. Smart E-Ink Identity & Verification](#1-smart-e-ink-identity--verification)
  - [2. Machine Learning & Academic Intelligence](#2-machine-learning--academic-intelligence)
  - [3. Secure Fastify & PostgreSQL Backend](#3-secure-fastify--postgresql-backend)
  - [4. Role-Based Responsive Frontend](#4-role-based-responsive-frontend)
- [Repository Structure](#repository-structure)
- [Privacy & Security Invariants](#privacy--security-invariants)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Machine Learning Environment](#2-machine-learning-environment)
  - [3. Frontend Setup](#3-frontend-setup)
- [Automated Verification & Testing](#automated-verification--testing)
- [Research & Documentation](#research--documentation)
- [License](#license)

---

## Overview

Traditional campus ID cards are static, prone to credential cloning, and detached from student academic welfare. **E-IDX** modernizes campus identity and student support through two tightly coupled innovations:

1. **Energy-Efficient Smart Identity**: Dynamic E-Ink identity credentials featuring cryptographic rotating passes, reader verification, automated lecture attendance capture, and campus service integration (library, exams, fee verification).
2. **Actionable Academic Intelligence**: A day-60 machine learning pipeline trained locally on learning analytics data (OULAD) that flags academic risk early in the term and surfaces explainable, SHAP-derived behavioral drivers directly to faculty mentors—without ever exposing sensitive predictions to students or third parties.

---

## System Architecture

```text
 ┌─────────────────────────────────────────────────────────────────────────┐
 │                               FRONTEND                                  │
 │         React 19 + TypeScript + Vite + Tailwind CSS (Port 5173)         │
 ├──────────────────┬──────────────────────┬───────────────────────────────┤
 │   Student View   │     Faculty View     │          Admin View           │
 │  • Digital Pass  │  • Cohort Tiers      │  • Campus Overview            │
 │  • Service Access│  • Student Detail    │  • Students & Card Studio     │
 │  • Attendance    │  • Sessions & Taps   │  • Verifications & Insights   │
 └────────┬─────────┴──────────┬───────────┴───────────────┬───────────────┘
          │                    │                           │
          └────────────────────┼───────────────────────────┘
                               │ (HttpOnly Session / Vite Proxy)
                               ▼
 ┌─────────────────────────────────────────────────────────────────────────┐
 │                                BACKEND                                  │
 │           Node 22 + TypeScript + Fastify 5 API (Port 4000)              │
 ├─────────────────────────────────────────────────────────────────────────┤
 │ • Role-Based Authentication & Session Guard                             │
 │ • Privacy Guard (Strips risk fields from student scopes)                │
 │ • Backend-Authoritative Pass Verification & Audit Log                   │
 └─────────────────────────────┬───────────────────────────────────────────┘
                               │
       ┌───────────────────────┴───────────────────────┐
       ▼                                               ▼
┌───────────────────────────────┐     ┌──────────────────────────────────┐
│          POSTGRESQL           │     │          ML SUBSYSTEM            │
│       (Docker Port 5433)      │     │    CatBoost + DuckDB Pipeline    │
├───────────────────────────────┤     ├──────────────────────────────────┤
│ public:                       │     │ • Day-60 Cutoff Training         │
│   Users, Cards, Sessions,     │◀────┤ • Capacity Tiers (Support/Watch) │
│   Attendance, Verifications   │seed │ • SHAP Driver Explanations       │
│ risk (Staff-only scoped views)│     │ • Fairness & Leakage Audited     │
│   Snapshots & Predictions     │     │                                  │
└───────────────────────────────┘     └──────────────────────────────────┘
```

---

## Core Pillars

### 1. Smart E-Ink Identity & Verification
- **Dynamic Display Support**: Designed for low-power bistable E-Ink hardware with dynamic QR and NFC tap capabilities.
- **Cryptographically Signed Passes**: The backend issues short-lived, signed campus passes (`POST /me/pass`) preventing credential replay and pass duplication.
- **Hardware-Ready Reader Verification**: Dedicated reader endpoints authenticated with `x-reader-key` for instant backend-authoritative verification at campus gates, libraries, labs, and exam halls.

### 2. Machine Learning & Academic Intelligence
- **Day-60 Early Intervention**: Predicts course outcome (`at_risk` = Fail or Withdrawn) exactly at Day 60 of the academic presentation, providing timely opportunity for academic mentorship before withdrawal cutoffs.
- **Reproducible Local Pipeline**: Trained on 26,361 active module enrolments (23,985 students) using DuckDB and CatBoost without external cloud dependencies.
  - **Grouped CV ROC-AUC**: `0.8344` | **PR-AUC**: `0.8151` | **Recall@20%**: `0.4314`
  - **Temporal Holdout (2014J) ROC-AUC**: `0.8044`
- **Capacity-Based Risk Tiers**:
  - `support`: Top 10% risk (probability $\ge 0.9134$)
  - `watch`: Next 20% risk ($0.5409 \le \text{probability} < 0.9134$)
  - `on-track`: Remaining 70%
- **Interpretable Guidance**: Out-of-fold TreeSHAP calculations attribute risk to concrete factors (assessment score trajectories, VLE study patterns, submission delays) to provide constructive guidance rather than opaque scores.
- **Fairness & Demographic Isolation**: Demographic attributes (gender, age band, region, IMD band, disability, education) are strictly excluded from model features and used exclusively in post-training fairness audits (`ml/artifacts/fairness.json`).

### 3. Secure Fastify & PostgreSQL Backend
- **Database Schema Isolation**: Platform data resides in `public`, while model predictions and feature snapshots reside in `risk`.
- **Role-Level Enforcement**: The application connects as `eidx_app`, which cannot query the raw `risk` tables directly. Risk signals are exposed exclusively through `risk.staff_predictions` and `risk.staff_feature_snapshots` within explicit, staff-scoped database transactions (`risk.enable_staff_scope()`).
- **Audit Trails**: All card updates, revocations, and mentor intervention notes are logged with timestamps, actors, and reasons.

### 4. Role-Based Responsive Frontend
- **Built for Three Primary Audiences**:
  - **Admin**: Campus-wide KPIs, card lifecycle studio, comprehensive verification logs, and global model insights.
  - **Faculty**: Cohort monitoring, risk explanations, chronological intervention notes, and lecture attendance session management.
  - **Student**: Live e-card preview, dynamic access pass, course attendance records, and student services (exams, fee receipts, library loans).
- **Interactive Reader Simulation**: Dedicated verification console with pre-configured scan scenarios for gate checks and test verification.
- **Dual-Mode Operation**: Automatically runs against the live Fastify backend or seamlessly falls back to a rich client-side sample register (`src/data/mock.ts`) when offline.

---

## Repository Structure

```text
E-IDX/
├── backend/                  # Fastify 5 + TypeScript backend & database scripts
│   ├── docker/               # Docker configuration for PostgreSQL
│   ├── scripts/              # Seed data generator & risk export scripts
│   ├── sql/                  # Sequential schema migrations (tables, roles, views)
│   ├── src/                  # API routes, auth plugins, privacy guards, adapters
│   ├── tests/                # Automated API and privacy invariant test suite
│   ├── docker-compose.yml    # Local PostgreSQL service definition
│   └── package.json          # Backend dependencies and run scripts
│
├── frontend/                 # React 19 + TypeScript single-page application
│   ├── src/
│   │   ├── api/              # Typed HTTP client, endpoint definitions, adapters
│   │   ├── components/       # Card preview, QR pass, status badges, layout shell
│   │   ├── data/             # Mock datasets, preview adapters, and data hooks
│   │   ├── pages/            # Admin, Faculty, Student, and Verification views
│   │   └── App.tsx           # Application route definitions and role guards
│   ├── vite.config.ts        # Vite configuration with API reverse proxy
│   └── package.json          # Frontend dependencies and UI toolchain
│
├── ml/                       # Local machine learning pipeline
│   ├── artifacts/            # Trained CatBoost model, metrics, SHAP plots, model card
│   ├── data/                 # Feature definitions, schemas, and processed parquets
│   ├── build_features.py     # Leakage-free DuckDB feature extraction pipeline
│   ├── train.py              # CatBoost & baseline model training with grouped CV
│   ├── predict.py            # CLI inference & JSON payload export engine
│   ├── verify.py             # Automated contract, leakage, and fairness test suite
│   └── requirements.txt      # Python dependencies
│
├── DOCUMENTATION/            # Extended research papers, pitch decks, and hardware docs
├── SKILLS/                   # Engineering, frontend, and landing page design guidelines
└── README.md                 # Project root documentation
```

---

## Privacy & Security Invariants

E-IDX enforces five strict product and engineering invariants:

1. **Risk Data Never Reaches Students**:
   - `GET /me/risk` explicitly returns `403 Forbidden`.
   - The privacy guard (`backend/src/lib/privacy.ts`) recursively strips any risk-related keys from all `/me/*` responses and pass payloads.
2. **Backend-Authoritative Access**:
   - Physical cards and mobile views display signed tokens with strict expiration windows. Readers never independently determine access rights without server verification.
3. **Replay & Tamper Resistance**:
   - Dynamic QR passes rotate with cryptographic signatures; expired or replayed tokens trigger rejection in reader verification logs.
4. **No Raw Activity Tracking**:
   - Raw granular VLE clickstreams and continuous location pings are never stored; only aggregated, time-bounded feature snapshots at the day-60 cutoff are retained.
5. **Ethical Framing**:
   - Academic risk is framed strictly as an institutional support indicator to facilitate mentorship, never as a punitive score or metric accessible by external parties.

---

## Getting Started

### Prerequisites

- **Node.js**: v22.x or newer
- **Docker & Docker Compose**: For local PostgreSQL 16
- **Python**: 3.10+ (for ML pipeline verification and risk export)
- **Git**

---

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   cp .env.example .env
   ```

2. Start the PostgreSQL container:
   ```bash
   docker compose up -d
   ```
   *PostgreSQL will be accessible on `localhost:5433`.*

3. Install dependencies and run database migrations:
   ```bash
   npm install
   npm run migrate
   ```

4. Populate seed data (generates 4,786 students, cards, attendance sessions, and risk predictions):
   ```bash
   npm run seed
   ```

5. Start the backend development server:
   ```bash
   npm run dev
   ```
   *Backend API runs at `http://localhost:4000`.*

---

### 2. Machine Learning Environment

To inspect the ML pipeline, verify model artifacts, or re-export risk seed predictions:

1. Navigate to the `ml` directory and set up a virtual environment:
   ```bash
   cd ml
   python -m venv .venv
   source .venv/bin/activate       # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Run automated artifact and data verification:
   ```bash
   python -m ml.verify
   ```

3. Export risk predictions for the backend seed (if retrained):
   ```bash
   cd ../backend
   npm run export:risk
   npm run seed
   ```

---

### 3. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   npm install
   ```

2. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *Frontend interface opens at `http://localhost:5173`.*

3. **Signing In**:
   - Navigate to `http://localhost:5173/signin`.
   - Choose a role (**Admin**, **Faculty**, or **Student**).
   - In preview mode or local development, click **Sign In** to log into seeded accounts.

---

## Automated Verification & Testing

Each tier includes automated checks to maintain data integrity and strict privacy boundaries:

- **Backend Invariant & Route Tests**:
  ```bash
  cd backend
  npm test
  npm run typecheck
  ```
  *Executes 26 checks including role-level DB scoping, risk isolation guards, and route assertions.*

- **ML Pipeline Contract Checks**:
  ```bash
  cd ml
  python -m ml.verify
  ```
  *Executes 25 checks validating cutoff-day leakage prevention, artifact checksums, calibration, and schema adherence.*

- **Frontend Build & API Smoke Tests**:
  ```bash
  cd frontend
  npm run lint
  npm run build
  npm run smoke:api
  ```
  *Type-checks the React application, lints codebase, and verifies adapter compatibility against live backend endpoints.*

---

## Research & Documentation

Comprehensive research papers, hardware specifications, and technical slides are located in `DOCUMENTATION/`:

- `E-IDX_Research_Paper_Extended.pdf`: Extended academic paper detailing the system methodology, fairness audit, and ML validation.
- `E-IDX_Pitch_Script.md.pdf`: Executive pitch and functional walkthrough.
- `E-ink.pdf` & `3_34-38_An+Energy-Efficient.pdf`: Hardware and display architecture for energy-efficient electronic identity devices.
- `Predicting Student Academics.pdf`: Research grounding for early academic risk detection.
- `ml/artifacts/model_card.md`: Standard model card documenting dataset lineage, training specifications, ethical considerations, and evaluation metrics.

---

## License

This repository is maintained for research, demonstration, and development of the E-IDX platform. Please review the included documentation in `DOCUMENTATION/` for further details.
