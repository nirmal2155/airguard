# 🌬️ AirGuard — Autonomous Air Quality Multi-Agent System

> Detects pollution. Debates a plan. Acts — or asks you first.

Built for **Build with AI: Code for CleanAir & Clear Streets** on Hack2Skill.  
Powered by NVIDIA NIM · NeMo Retriever · NeMo Guardrails · LangGraph

---

## 🚨 Real Problem This Solves

Every day in India:
- 14 out of 20 most polluted cities are in India (WHO 2024)
- Air pollution causes 1.67 million deaths per year in India
- Current monitoring systems DETECT pollution but cannot ACT on it
- Manual response takes 15–45 minutes per incident
- No system coordinates cleaning actions autonomously

**AirGuard fixes this.**

---

## 🤖 How It Works — 5 Agents

| Agent | Job |
|---|---|
| **Sensor Agent** | Monitors PM2.5, CO₂, VOC, Humidity in real time |
| **Retrieval Agent** | RAG search over pollution pattern knowledge base |
| **Reasoning Agent** | Creates action plan with risk level + blast-radius preview |
| **Critic Agent** | Stress-tests the plan, scores confidence 0–100, forces revision if needed |
| **Execution Agent** | Triggers ventilation, purifiers, alerts — with strict allow-list |

---

## ✨ What Makes This Different

### 1. Agents Debate Before Acting
The Critic Agent rejects weak plans and forces the Reasoning Agent to revise.
- First pass: 55% confidence → REJECTED
- Revised plan: 78% confidence → APPROVED

### 2. Autonomy Dial
Not a fixed rule — a live control:
- **Advisory Only** — every action needs human approval
- **Auto Safe** — low-risk actions execute automatically
- **Full Auto** — medium+low auto-execute, HIGH RISK always gates

### 3. Blast-Radius Preview
Every approval card shows:
- Affected people/areas
- Estimated downtime
- Rollback plan

So humans make INFORMED decisions in 5 seconds, not blind yes/no.

### 4. Self-Improving Knowledge Base
After every resolved incident, the system writes a new pattern back
into retrieval — getting smarter with every event.

---

## 🗺️ Monitored Zones (Demo)

| Zone | Location | Risk Level |
|---|---|---|
| Zone A | Office Floor 3 | 🟢 Low (AQI 42) |
| Zone B | Factory Hall | 🟡 Moderate (AQI 88) |
| Zone C | Parking Basement | 🔴 Hazardous (AQI 156) |
| Zone D | Server Room | 🟢 Low (AQI 28) |

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| NVIDIA NIM | LLM inference for all agent reasoning |
| NVIDIA NeMo Retriever | Embeddings for RAG knowledge search |
| NVIDIA NeMo Guardrails | Constrains execution agent actions |
| NVIDIA Triton Inference Server | Production model serving |
| LangGraph | Multi-agent state machine orchestration |
| Milvus Vector DB | Pollution pattern knowledge base |
| Python + FastAPI | Backend agent pipeline |
| HTML5 + JavaScript | Real-time dashboard UI |

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/nirmal2155/airguard

# Open the prototype directly
open index.html
```

No installation needed for the prototype!

---

## 🎯 Demo Scenarios

### Scenario 1 — Low Risk (Auto-executes)
1. Select Zone A — Office Floor 3
2. Set dial to **Auto Safe**
3. Click **Simulate pollution spike**
4. Watch: Critic scores 91% → AUTO-EXECUTES in 2 seconds ✅

### Scenario 2 — High Risk (Human gate)
1. Select Zone C — Parking Basement
2. Click **Simulate critical event**
3. Watch: Critic REJECTS first plan (55%) → Reasoning revises → 76%
4. STILL requires human approval — high risk always gates ✅

---

## 📊 Real-World Impact

- ⏱️ Response time: 15–45 min manual → under 60 seconds
- 👁️ 100% human oversight on all high-risk actions
- 🧠 System gets smarter after every resolved incident
- 🏢 Works across offices, factories, parking, hospitals

---

## 👩‍💻 Built for Hack2Skill — Build with AI

**Challenge:** CleanAir & Clear Streets — Spotting and Fixing Local Pollution Hotspots  
**Deadline:** 08/07/2026

---

*AirGuard — because clean air shouldn't wait for a human to notice.*
