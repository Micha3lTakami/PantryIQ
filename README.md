# PantryIQ — AI-Powered Food Bank Operations Platform

**Sprint @ ND Hackathon | 12-Hour Build | Awarded Best Technical Implementation (25+ teams)**

![Status](https://img.shields.io/badge/status-live-22c55e) ![Frontend](https://img.shields.io/badge/frontend-React%20%2B%20Tailwind-61dafb) ![Backend](https://img.shields.io/badge/backend-Python%20%2B%20Flask-3776ab) ![Database](https://img.shields.io/badge/database-Firebase%20Realtime%20DB-ffca28) ![AI](https://img.shields.io/badge/AI-Anthropic%20Claude-7c3aed) ![Deploy](https://img.shields.io/badge/deploy-Vercel-000000) ![Hackathon](https://img.shields.io/badge/Sprint%40ND-Best%20Technical%20Implementation-f97316)

**Live Demo:** [https://pantry-iq-theta.vercel.app/](https://pantry-iq-theta.vercel.app/)

---

## Situation

Food banks across the U.S. operate with inconsistent supply chains, unpredictable demand spikes, and limited staff. Most rely on spreadsheets or outdated inventory systems that only tell them what they have right now, not what they're about to run out of, who to contact, or how to prioritize during a crisis.

The Sprint @ ND Hackathon encouraged us to look at local social issues and how our team's innovation knowledge could solve a real problem. Multiple members of our team had previously volunteered at the Community Food Pantry of St. Joseph and seen the operational gaps that could be solved with more efficient systems. Before writing a single line of code, we called other local food banks directly to validate that inventory management was a real operational pain point. Every conversation confirmed the same thing: staff spend hours manually tracking stock levels and can struggle to coordinate outreach, often due to a lack of CRM tooling.

---

## Task

Build a full-stack operations platform in the 12-hour hackathon timeframe that moves food banks from reactive stock tracking to proactive decision-making. The system needed to not only track the food bank's current inventory, but also surface critical shortages early, prioritize items by expiration risk and demand, and generate ready-to-send supplier outreach tailored to urgency and relationship history to streamline the process end to end.

---

## Action

### Architecture

We built a three-layer system: a React frontend for the operations dashboard, a Python backend with AI-powered analysis endpoints, and Firebase Realtime Database for instant inventory updates across the organization. I was the sole developer on the team, responsible for the entire technical implementation, while my two teammates focused on customer discovery, product strategy, and the pitch.

**Frontend (React + Firebase Realtime DB)**
- Live inventory dashboard showing supply days remaining, low-stock alerts, expiration risk scores, and category balance across all items
- Distribution tracking with recent and historical views for accountability and trend analysis
- AI workflow panels for inventory analysis, crisis detection, and supplier outreach generation

**Backend (Python + Anthropic Claude API)**
- `/api/analyze-inventory` — scans current stock levels against historical demand to surface shortages before they become critical
- `/api/detect-crisis` — identifies crisis-amplified scenarios (e.g., winter storm incoming + low canned goods + high community demand) and escalates priority
- `/api/generate-emails` — drafts supplier outreach emails tailored to the urgency of the shortage and the food bank's relationship with each supplier
- `/api/full-workflow` — end-to-end pipeline: "What are we short on?" → "Is this crisis-amplified?" → "Who should we contact and what should we ask for?"
- `/api/health` — system status check

**Data Layer (Firebase Realtime DB)**
- Instant sync across all connected clients so staff see the same inventory state in real time
- Structured around inventory items, distribution records, and supplier relationships

### AI Integration

The AI workflow combines structured analysis with LLM-generated outreach. The backend evaluates current inventory against demand inputs from analytics, supports crisis-context evaluation from provided scenario data, and generates supplier emails using shortage severity, requested category, and supplier relationship metadata. The `/api/full-workflow` endpoint chains these steps (analyze inventory → evaluate crisis context → draft outreach) into a single assisted flow that compresses a manual multi-step process while still requiring human review before sending.

### Wizard-of-Oz / Simulated Components

To keep the demo honest, these parts are currently simulated or manually provided:

- **Crisis inputs are not live external feeds.** `detect-crisis` uses internal analytics data and optional scenario input; it does not ingest real-time weather, news, or emergency APIs.
- **Demand signals are derived from available app analytics.** The system uses current inventory plus demand values in the dataset; it is not a full forecasting model trained on long historical time-series data.
- **Supplier outreach is AI-drafted, not auto-sent.** Emails are generated as drafts for staff review in their native email application, rather than automatically dispatched to vendors.

### Tools & Stack
- **Frontend:** React, Tailwind CSS
- **Backend:** Python, Flask
- **AI:** Anthropic Claude API
- **Database:** Firebase Realtime Database
- **Development:** Claude Code, Cursor
- **Timeline:** 12 hours, 3-person team (sole developer)

---

## Result

- **Awarded Best Technical Implementation** out of 25+ student teams at Sprint @ ND Hackathon as the sole developer on the team
- Delivered a working full-stack application with real-time inventory tracking, AI-powered shortage analysis, and automated supplier outreach in a single 12-hour sprint
- Customer discovery calls with food banks validated that the core workflow (shortage detection → crisis amplification → outreach generation) addresses a real operational gap

---

## What We'd Build With More Time

**Authentication & persistent backend database.** The MVP uses Firebase Realtime DB which works for the demo, but a production deployment would need proper user authentication (role-based access for staff vs. managers), a relational database (Postgres/Supabase) for more complex querying, and multi-location support for food bank networks.

**Vision-based inventory intake.** We envisioned staff being able to scan or photograph incoming donation batches and have the system automatically identify items, quantities, and expiration dates through computer vision, dramatically reducing the manual data entry bottleneck that every food bank we spoke to described.