# ⚡ XENO CRM — AI-Native Marketing & Customer Engagement Platform

<div align="center">

![Xeno CRM Banner](https://img.shields.io/badge/AI--Native-Marketing%20Platform-00F5D4?style=for-the-badge&logo=google-gemini&logoColor=black)
![Stack](https://img.shields.io/badge/Stack-Hono%20%7C%20Prisma%20%7C%20React%20%7C%20BullMQ-3B82F6?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge)

**An intelligent, full-stack CRM platform built specifically for modern e-commerce brands.**
*Designed and developed by **Kriithik SS***

</div>

---

## 🌟 Overview

**XENO CRM** covers the entire marketing lifecycle—from deep customer profiling and RFM health scoring to automated multi-channel campaign orchestration and conversational RAG marketing intelligence. 

By leveraging **Google Gemini AI**, **PostgreSQL with `pgvector`**, and a high-performance **BullMQ distributed worker queue**, Xeno CRM transforms raw transaction data into actionable revenue drivers without requiring a data science team.

---

## 🏗️ System Architecture

```
                      ┌─────────────────────────────────────────────────┐
                      │            React 18 + Vite SPA                  │
                      │  Zustand │ React Query │ Recharts │ Framer Motion │
                      └──────────────────┬──────────────────────────────┘
                                         │ REST API / SSE Streaming
                      ┌──────────────────▼──────────────────────────────┐
                      │           Hono API Server (Node.js)             │
                      │   Auth • Customers • Orders • Segments • Carts  │
                      │   Campaigns • AI Layer • Analytics • Tracking   │
                      └────┬──────────────┬───────────────┬─────────────┘
                           │              │               │
               ┌───────────▼───┐  ┌───────▼────┐  ┌─────▼──────────────┐
               │  PostgreSQL   │  │   Redis    │  │  Google Gemini AI  │
               │ (Prisma + RAG)│  │  (BullMQ)  │  │  + Local Embeddings│
               └───────────────┘  └────────────┘  └────────────────────┘
                                         │
                  ┌──────────────────────▼────────────────────────┐
                  │               BullMQ Workers                  │
                  │  Campaign Dispatch │ Channel Send │ RFM Health│
                  └───────────────────────────────────────────────┘
```

---

## ✨ Key Features

### 🤖 1. Autonomous AI Agent & Campaign Copywriter
* **Multi-Step Agentic Workflow:** Powered by Google Gemini AI and streamed in real-time via SSE (Server-Sent Events). The AI analyzes customer health distributions, searches historical campaign performance, defines segments, and selects ideal communication channels.
* **Explainability Engine:** Every AI recommendation includes a confidence score, logical chain-of-reasoning, and trade-off explanations for alternative strategies.
* **Personalized Copy Generation:** Automatically drafts high-converting message variants (Discount, Loyalty, Urgency, New Arrivals) tailored for Email, SMS, WhatsApp, and Push notifications.

### 🎯 2. Type-Safe Dynamic Segment Engine
* Translates interactive JSON filter structures (with recursive `AND`, `OR`, `NOT` grouping) directly into optimized Prisma queries—with zero raw SQL vulnerabilities.
* Supports 13+ customer attributes including lifetime spend, average order value, days since last purchase, email open/click engagement rates, and custom tagging.
* Features **Natural Language to Segment (NL2Segment)**: Type *"High value shoppers from Bangalore who haven't ordered in 60 days"* and let AI build the exact filtering logic.

### ⚡ 3. Distributed BullMQ Campaign Pipeline
* **Fan-Out Delivery Architecture:** Seamlessly scales from single campaign triggers to thousands of individual customer message dispatch jobs via Redis-backed BullMQ queues.
* **Idempotent Delivery:** Prevents duplicate message dispatch during retries by enforcing strict unique constraints across customer, campaign, and channel keys.
* **Real & Simulated Channels:** Integrates with Nodemailer (SMTP) and Twilio (WhatsApp/SMS) for production delivery, while offering a stochastic simulation engine for zero-cost demo environment validation.

### 🧠 4. Grounded RAG Marketing Intelligence (pgvector)
* Uses `@xenova/transformers` (`all-MiniLM-L6-v2`) to generate 384-dimensional local vector embeddings of past campaign outcomes without costing external embedding API tokens.
* Enables a chat-based Marketing Strategist assistant that performs cosine similarity searches over historical campaign database records, delivering grounded advice backed by real company conversion metrics.

### 📊 5. Customer 360° & RFM Health Scoring
* **Automated RFM Calculation:** Background cron schedulers re-calculate **R**ecency, **F**requency, **M**onetary, and Engagement scores nightly.
* Categorizes audiences into actionable lifecycle tiers: `HIGHLY_LOYAL`, `ACTIVE`, `AT_RISK`, and `CHURN_RISK`.
* **Abandoned Cart Recovery Agent:** Continuously monitors active sessions and flags inactive shopping carts for instant automated recovery nudges.

---

## 💻 Tech Stack

| Component | Technology / Library | Highlights |
| :--- | :--- | :--- |
| **Backend Framework** | [Hono](https://hono.dev/) (Node.js) | Ultra-fast web framework with built-in validation & stream support |
| **Database & ORM** | PostgreSQL + [Prisma ORM](https://www.prisma.io/) | Type-safe migrations, composite indexing, and transactional integrity |
| **Vector Search** | `pgvector` | Native cosine distance vector similarity searches |
| **Message Queues** | [BullMQ](https://docs.bullmq.io/) + Redis | Exponential backoff, concurrency limiting, and robust retry policies |
| **Frontend Framework** | React 18 + Vite 6 + TypeScript | High-performance Single Page Application (SPA) |
| **State & Fetching** | Zustand + React Query (`@tanstack`) | Optimistic caching, auto-invalidation, and lightweight JWT persistence |
| **UI & Styling** | TailwindCSS + Framer Motion | Sleek dark-mode glassmorphism aesthetics and micro-animations |
| **AI & Embeddings** | Google Gemini API + Xenova | Local ML embedding extraction and structured JSON schema outputs |
| **Delivery APIs** | Nodemailer + Twilio | Real Email open pixel tracking (1x1 GIF) and redirected click monitoring |

---

## 🚀 Quick Start Guide

### Prerequisites
* **Node.js** (v20 or higher)
* **PostgreSQL** (with `pgvector` extension enabled)
* **Redis / Upstash** instance for BullMQ background workers

### 1. Repository Setup
```bash
git clone https://github.com/your-username/xeno-crm.git
cd xeno-crm
```

### 2. Backend Installation & Database Seeding
```bash
cd xeno-crm-backend
npm install

# Create environment configuration
cp .env.example .env # Configure DATABASE_URL, REDIS_URL, GEMINI_API_KEY, and JWT_SECRET

# Push schema and generate Prisma client
npx prisma db push

# Seed database with 1,000 realistic customer profiles & simulated campaign history
npx tsx prisma/seed.ts

# Launch backend dev server and workers
npm run dev
```

### 3. Frontend Installation & Launch
```bash
# Open a new terminal from project root
cd xeno-crm-frontend
npm install

# Launch Vite development frontend
npm run dev
```

Visit the dashboard at **`http://localhost:5173`**.

---

## 🔐 Demo Credentials

The database seed automatically prepares pre-configured demo workspaces:

| Role | Email Address | Password | Access Level |
| :--- | :--- | :--- | :--- |
| **Workspace Admin** | `admin@xeno.com` | `admin123` | Full control over campaigns, AI settings, & users |
| **Marketer** | `marketer@xeno.com` | `marketer123` | Create campaigns, view analytics, and query RAG AI |

---

## 📚 Complete Technical Documentation

For an exhaustive technical breakdown of every database model, queue worker algorithm, API endpoint, and state management flow, refer to the included documentation file in the repository root:
👉 **[Xeno CRM — Complete System & Architecture Documentation](./xeno_crm_complete_documentation.md)**

---

## 👨‍💻 Author & Attribution

Developed by **Kriithik SS** as an advanced full-stack AI enterprise application project showcasing agentic workflows, deterministic vector RAG architectures, and scalable distributed system designs.

---

<div align="center">

*Made with ❤️ for performance, reliability, and state-of-the-art AI integration.*

</div>
