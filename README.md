TRACK_ID=PS6

<div align="center"> 

# 🛡️ TransactionGuard AI   

### Banking · Transaction Risk Investigation Assistant

**Find the pattern. Show the evidence. Keep the decision human.**

[![Track](https://img.shields.io/badge/NexusTiq24-PS06-2563eb?style=for-the-badge)](https://github.com/HareshK-14/RAZORPAY)
[![Run](https://img.shields.io/badge/Run-python_app.py-10b981?style=for-the-badge)](https://github.com/HareshK-14/RAZORPAY)
[![Port](https://img.shields.io/badge/Single_Port-8000-8b5cf6?style=for-the-badge)](http://localhost:8000)
[![Safety](https://img.shields.io/badge/Safety-Defense--Only_AI-6366f1?style=for-the-badge)](https://github.com/HareshK-14/RAZORPAY)
[![Grounding](https://img.shields.io/badge/Gemini-Grounded_%2B_Deterministic_Fallback-f59e0b?style=for-the-badge)](https://github.com/HareshK-14/RAZORPAY)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

</div>

---

## 📑 Table of Contents

1. [The Problem](#-the-problem)
2. [The Answer in One Line](#-the-answer-in-one-line)
3. [Safety Mandate: We Never Assert Fraud](#-safety-mandate-we-never-assert-fraud)
4. [Quickstart for Judges (2 commands)](#-quickstart-for-judges-2-commands)
5. [How It Works](#-how-it-works)
6. [Feature Tour](#-feature-tour)
7. [The 6 Deterministic PS06 Rules](#-the-6-deterministic-ps06-rules)
8. [Walkthrough: One Case, Start to Finish](#-walkthrough-one-case-start-to-finish)
9. [Why TransactionGuard Is Different](#-why-transactionguard-is-different)
10. [Tech Stack](#-tech-stack)
11. [Roadmap](#-roadmap)
12. [Ethics & Data Disclosure](#-ethics--data-disclosure)

---

## 🔥 The Problem

Fraud and risk analysts face millions of transactions a day. Most tools hand them a **mystery number**: a risk score with no evidence, no reasoning, and no way to defend it in a review, an audit, or a courtroom.

The result:

| Pain | Consequence |
|---|---|
| Opaque ML scores | Analysts can't justify decisions |
| Alert fatigue | Real signals get buried in noise |
| Auto-accusation risk | Legal and reputational liability |
| No audit trail | Reviews can't be reproduced |

## 🎯 The Answer in One Line

TransactionGuard AI is a **court-defensible, human-in-the-loop investigation workspace** that answers one question unambiguously:

> ### *"Does anything in this customer's transaction history need attention?"*

| Verdict | Meaning |
|---|---|
| 🔴 **`YES — INVESTIGATION RECOMMENDED`** | Exact pattern shifts, triggered rules, and an evidence chain are surfaced |
| 🟢 **`NO SIGNIFICANT UNUSUAL ACTIVITY`** | Activity conforms to the customer's 90-day baseline (the *Normal Case Guarantee*) |

---

## ⚖️ Safety Mandate: We Never Assert Fraud

> **TransactionGuard AI performs behavioural anomaly detection, risk explanation, connected-activity clustering, and human-review assistance. It NEVER states that fraud has occurred or that a customer is guilty.**
> It surfaces mathematical departures, extracts evidence, cites deterministic banking rules, and **reserves final judgment for authorized human investigators.**

**Approved, non-accusatory language used throughout the product:**

`Investigation Recommended` · `Elevated Risk Activity` · `Unusual Pattern Detected` · `Needs Attention` · `Human Review Recommended`

---

## 🚀 Quickstart for Judges (2 commands)

The platform is fully self-contained and runs on a **single port**.

```bash
# 1. Install
pip install -r requirements.txt

# 2. Run
python app.py
```

Then open **http://localhost:8000**

> **Single-port architecture:** FastAPI serves both the REST APIs (`/api/*`) and the compiled production frontend (`frontend/dist/index.html`). No second server, no extra setup.

<details>
<summary><b>🧑‍💻 Local development mode (live reload)</b></summary>

```bash
npm run dev
```

Starts the Python backend on `http://localhost:8000` and the Vite dev server on `http://localhost:5173` with one command.

</details>

### 🧭 Suggested 3-Minute Demo Path

1. Open a flagged customer and read the **Smart Case Summary Card**.
2. Expand **Why This Needs Attention** and walk the 6-step explainability stack.
3. Open the **Investigation Graph** to see the connected activity cluster.
4. Ask the **Copilot**: *"What should I check first?"*
5. Record a reviewer disposition, then **export the Evidence Pack**.
6. Open a clean customer to see the **Normal Case Guarantee** in action.

---

## 🧬 How It Works

```mermaid
flowchart LR
    A[Transaction Ledger] --> B[Adaptive Baselines<br/>90d · 7d · current batch]
    B --> C[6 Deterministic<br/>PS06 Rules]
    C --> D[Evidence Chain<br/>+ Pattern Clustering]
    D --> E[Priority Engine<br/>URGENT / HIGH / MEDIUM / LOW]
    D --> F[Case Similarity Engine]
    E --> G[Investigator Workspace]
    F --> G
    G --> H[Grounded Copilot<br/>Gemini + local fallback]
    G --> I[Human Disposition]
    I --> J[(Tamper-evident<br/>SHA-256 Audit Log)]
    G --> K[Evidence Pack<br/>JSON · HTML · CSV]
```

**Design principle:** *rules decide, AI explains, humans judge.*
The risk verdict comes only from deterministic, auditable logic. The language model never decides anything. It narrates what the rules already found, and only from local data.

---

## 🧠 Feature Tour

### 1. 🗂️ Smart Case Summary Card
One executive card per customer:

| Field | What it shows |
|---|---|
| Case Status | `YES — INVESTIGATION RECOMMENDED` or `NO SIGNIFICANT UNUSUAL ACTIVITY` |
| Attention Score | Deterministic composite score, 0–100 |
| Evidence Confidence | Verification strength (e.g. 94%) |
| Triggered Rules | Count of deterministic rules fired |
| Connected Transactions | Only the relevant transactions, isolated |
| Behaviour Shift | Temporal deviation flag |
| Human Review | Mandatory investigator sign-off |

### 2. 👤 Customer Risk Profile
Account age, typical amount, typical daily frequency, habitual active hours, known payee count, common channels, open cases, and previous reviews, all in one persistent profile.

### 3. 📈 Adaptive Baseline Calculation
Compares **long-term 90-day** behaviour against the **recent 7-day** window and the **current batch**. It flags `BASELINE CHANGE DETECTED` (for example, a **4.46× upward shift**) *without* jumping to a fraud conclusion; the deterministic rules decide whether investigation is warranted.

### 4. 🔍 "Why This Needs Attention": the 6-Step Explainability Stack

| # | Question | Answered with |
|---|---|---|
| 1 | **What changed?** | Velocity spike, off-hour beneficiary addition |
| 2 | **Which rule triggered?** | Exact PS06 rule citations |
| 3 | **Which transactions are involved?** | Specific IDs and amounts |
| 4 | **How different from normal?** | Comparative deviation multiples |
| 5 | **How strong is the evidence?** | Data completeness and citation strength |
| 6 | **What remains unknown?** | Customer intent, existence of an external contract |

### 5. 💬 Investigation Copilot
Ask in plain language:

- *"What changed recently?"*
- *"Why is this customer being investigated?"*
- *"Show the transactions responsible."*
- *"Compare current behaviour with the previous month."*
- *"What should I check first?"*

Every answer follows the same auditable structure:

$$\text{Question} \rightarrow \text{Interpretation} \rightarrow \text{Data Used} \rightarrow \text{Findings} \rightarrow \text{Evidence}$$

Answers come **only** from local transaction data and rules. If Gemini is unavailable, a **deterministic local fallback** takes over automatically, so the Copilot never goes dark and never invents facts.

### 6. 🕸️ Investigation Graph & Pattern Clustering
- **Graph:** maps flow across *Customer → Transactions → Payees, Channels, Devices*, with connected activity clusters highlighted.
- **Clusters:** groups transactions into discrete behavioural patterns, e.g. *Pattern 01: nocturnal rapid burst* vs *Pattern 02: routine daytime groceries*.

### 7. ⏳ Temporal Change Detection
A three-phase reconstruction of how behaviour evolved:

```
 PHASE 1: BEFORE        PHASE 2: CHANGE EVENT       PHASE 3: AFTER
 Stable spending   ───▶  New beneficiary added  ───▶  Rapid high-value
 envelope                (timestamped)                outflow transfers
```

### 8. 🚦 Investigation Priority Engine
Deterministic triage into **`URGENT` · `HIGH` · `MEDIUM` · `LOW`**:

$$\text{Priority} = f(\text{deviation magnitude},\ \text{rules count},\ \text{connected txns},\ \text{confidence},\ \text{recency})$$

### 9. 🧩 Case Similarity Engine
Matches the current pattern against historical synthetic cases and shows past dispositions and investigator takeaways:

| Case | Match | Pattern |
|---|---|---|
| `CASE-102` | **88%** | Nocturnal rapid IMPS drain |
| `CASE-214` | **76%** | Rapid account drain |

### 10. 🌫️ Uncertainty Center & Responsible AI
The system is honest about what it *doesn't* know. It shows data completeness, baseline strength, and the material unknowns, so reviewers never over-trust a clean-looking score.

### 11. 📦 Smart Evidence Pack & Export

| Format | Use |
|---|---|
| **JSON** | Full machine-readable investigation payload |
| **HTML** | Standalone, printable executive dossier |
| **CSV** | Filtered ledger of connected transactions |

### 12. ✅ Investigator Feedback Loop
Reviewer dispositions are written to **tamper-evident SQLite audit logs** (SHA-256 sealed):

`Confirmed Explained Activity` · `Needs Further Review` · `No Material Concern` · `Escalated`

---

## ⚖️ The 6 Deterministic PS06 Rules

| Rule ID | Name | Category | Detection Threshold |
|---|---|---|---|
| `RULE-NEW-PAYEE-BURST` | Rapid Outflow After Payee Addition | Beneficiary Exposure | Transfer within **2 hours** of beneficiary registration |
| `RULE-LARGE-TRANSFER` | High-Value Transfer Deviation | Amount Divergence | Amount **> 3.5× mean** AND **> mean + 2.5 σ** |
| `RULE-RAPID-VELOCITY` | Unusual Transaction Frequency Burst | Frequency Spike | **≥ 3 transactions** in a 60-minute sliding window |
| `RULE-ODD-HOURS` | Circadian Rhythm Deviation | Circadian Anomaly | Outbound transfer **23:00–05:00** for daytime transactors |
| `RULE-CHANNEL-ANOMALY` | Atypical Payment Channel Switching | Channel Anomaly | Channel used **< 10%** of history, combined with elevated amount |
| `RULE-ROUND-AMOUNT` | Structured Round Amount Pattern | Structuring Pattern | Exact multiple of **₹5,000** and **> ₹10,000** |

Every rule is transparent, reproducible, and cited by ID in the evidence chain.

---

## 🎬 Walkthrough: One Case, Start to Finish

> *An illustrative scenario built from the platform's synthetic data patterns.*

1. **Before:** a customer's spending is stable and daytime-heavy across the 90-day baseline.
2. **Change event:** a new beneficiary is added at an unusual hour.
3. **After:** rapid, high-value IMPS transfers follow within the 2-hour window.
4. **TransactionGuard responds:**
   - Verdict → `YES — INVESTIGATION RECOMMENDED`
   - Rules cited → `RULE-NEW-PAYEE-BURST`, `RULE-RAPID-VELOCITY`, `RULE-ODD-HOURS`
   - Baseline → `BASELINE CHANGE DETECTED` (~4.46× upward shift)
   - Similar history → `CASE-102` (88% match)
   - Unknowns flagged → customer intent, external contract existence
5. **The analyst** reviews the graph, asks the Copilot what to check first, records a disposition, and exports the HTML dossier. **No accusation was ever made by the system.**

---

## 🏆 Why TransactionGuard Is Different

| Typical risk tool | TransactionGuard AI |
|---|---|
| Opaque score | 6-step explainability stack with rule citations |
| "Fraud detected" | Non-accusatory, human-final language only |
| LLM may hallucinate | Grounded in local data, with deterministic fallback |
| Flags everything | **Normal Case Guarantee** reduces false alarms |
| No history | Case similarity with past dispositions |
| Editable logs | SHA-256 tamper-evident audit trail |
| Overconfident | Uncertainty Center shows what is *not* known |
| Hard to demo | `pip install` + `python app.py`, one port |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.12, FastAPI, Uvicorn, Pydantic, NumPy |
| **AI** | Google GenAI SDK (`google-genai`), Gemini 1.5 Flash (grounded prompt synthesis), local deterministic Copilot |
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide React, Recharts, Axios |
| **Persistence** | SQLite (`database/transactionguard.db`), dynamic schema migration, SHA-256 sealed audit logs |
| **Explainability** | Deterministic rules engine + grounded narration |

---

## 🔮 Roadmap

| Phase | Focus | Status | Deliverables |
|---|---|---|---|
| **1** | Enhanced Behavioural Baselines | ✅ Implemented | Adaptive baselines (90d vs 7d), Customer Risk Profile, circadian windows, Normal Case Guarantee |
| **2** | Investigation Graph & Clustering | ✅ Implemented | Entity graph, pattern clustering, temporal evolution, priority engine |
| **3** | Copilot & Explainability | ✅ Implemented | Grounded Copilot, 6-step stack, explainable query mode, rule library modal |
| **4** | Case Similarity & Human Feedback | ✅ Implemented | Similarity matching, non-accusatory dispositions, Evidence Pack export |
| **5** | Enterprise Risk Operations Integration | 🧭 Planned | Multi-tenant core-banking webhooks, Kafka event sinks, federated learning on anonymized baseline shifts, cross-institution beneficiary reputation networks |

---

## 📜 Ethics & Data Disclosure

Built for **NexusTiq24, Track PS06 (Banking: Transaction Risk Investigation Assistant)**.

All customer identities and financial transactions in the dataset are **entirely synthetic and fictitious**, engineered for algorithmic benchmark evaluation. No real customer data is used.

<div align="center">

**🛡️ Find the pattern. Show the evidence. Keep the decision human.**

</div>
