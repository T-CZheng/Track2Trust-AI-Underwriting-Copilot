# Track2Trust: AI-Powered Alternative Credit & Logistics Underwriting Copilot

> **Turning daily DuitNow QR inflows and GDEX parcel fulfilment records into bank-ready credit for unbanked Malaysian micro-SMEs.**

🔗 **Live Interactive App (AWS PartyRock):** [Try Track2Trust Live](https://partyrock.aws/u/zheng0729/FgP09oyJFXBI/Track2Trust)  
📊 **Verified 84/100 Credit Snapshot:** [View Sample Audit Output](https://partyrock.aws/u/zheng0729/FgP09oyJFXBI/Test/snapshot/uT__7NzIFtMG)  
🎥 **3-Minute Video Walkthrough:** [Watch Demo Video](https://drive.google.com/file/d/1xbQIcU-YVaqlaEkDjGmJGrCHEvdL7x0S/view?usp=drive_link)  
📑 **Project Deck & Technical Report:** View [`Track2Trust_Slides.pdf`](./Track2Trust_Slides.pdf) and [`UltraRanger_Track2Trust_Report.pdf`](./UltraRanger_Track2Trust_Report.pdf) in this repository.

---

## 1. Problem Statement
Millions of unbanked Malaysian micro-SMEs—such as home-based bakers and social-commerce merchants—generate consistent daily revenue via **DuitNow QR** and ship parcels nationwide via **GDEX Express**, yet face automatic loan rejection due to missing **CCRIS/CTOS** credit histories and audited financial statements. 

Using a realistic synthetic persona (*Dapur Manis Mak Cik Siti*, a home baker in Ipoh needing **RM6,000** for a commercial deck oven and mixer during peak payday demand), Track2Trust reduces credit evaluation turnaround from **3 weeks to under 3 minutes**.

---

## 2. System Architecture & 4-Stage Workflow
Unlike standalone chatbots, Track2Trust chains four specialized LLM widgets on **AWS PartyRock** into an end-to-end underwriting pipeline:

```text
[Stage 1: Multi-Source Input] ──▶ [Stage 2: AI Audit & Scorecard] ──▶ [Stage 3: HITL Checklist] ──▶ [Stage 4: Actionable Output]
  Messy Multilingual Logs           Exact-Sen Math Reconciliation       Pre-Submission Human         RM6,000 Loan Brief +
  + DuitNow & GDEX PDFs             + 4-Pillar Score (25% GDEX)         Verification Gate            Trilingual Coach (<120w)


4-Pillar Alternative Credit Scoring Framework (100 Points)
1. Cash Flow Health & Margin (35 pts): Cross-verifies self-reported daily logs against third-party DuitNow QR statements.

2. Sales Momentum & Consistency (25 pts): Tracks weekly order growth and seasonal payday spikes.

3. GDEX Logistics Verification (25 pts): Validates real trade fulfilment (99.17% delivery success across 121 parcels) to eliminate fake-order fraud and identifies shipping cost optimizations (RM102.20/month savings via volume       rates and East Malaysia surcharge isolation).

4. Stress-Tested Debt Service Coverage Ratio (15 pts): Simulates a worst-case 0% cash-sales scenario to ensure digital inflows alone cover monthly loan instalments (3.63x DSCR).
```

---

## **3. Prototype Screenshot**
![Track2Trust PartyRock Output](./demo_snapshot.png.jpeg) 

---

## 4. Iterative Prompt Engineering & Validation (V1 → V2)

To eliminate LLM arithmetic hallucinations, we conducted structured benchmark testing and a **3-peer blind test** with UTAR Computer Science classmates:

| Iteration | Prompt & Workflow Architecture | Issues Identified | Measurable Result |
| :--- | :--- | :--- | :--- |
| **V1 Baseline** | Single-step prompt on raw text logs only | Missed hidden utility/platform fees; 0.01% rounding drift; lacked PDF verification | ~70% reconciliation accuracy |
| **V2 Final MVP** | 4-stage `@` widget chain + PDF fusion + step-by-step math breakdown | Zero arithmetic drift; added 3.63x zero-cash stress test; capped coach replies `<120 words` | **100% accuracy (Score: 84/100 Low Risk)** |
---

## **5. Responsible AI & Governance**
• 100% Synthetic Data (PDPA Compliant): All merchant records, DuitNow logs, and GDEX shipping statements are fictional synthetic datasets with zero real NRICs, phone numbers, or bank accounts.

• Hallucination & Error Guardrails: Enforces explicit step-by-step arithmetic and triggers a mandatory "Please Confirm" Pre-Submission Audit Checklist whenever cash discrepancies appear.

• Human-in-the-Loop (HITL) Financial Control: Outputs an indicative advisory score (explicitly non-CCRIS); human officers retain final approval authority, and loan funds are structured for direct disbursement to the          equipment supplier to prevent diversion.

• Digital Inclusion: Supports English, Bahasa Melayu, and Mandarin in plain, jargon-free language (<120 words) for mobile readability, plus advisor-assisted intake for non-smartphone merchants.

---

## **6. Tech Stack & Production Scalability**
• Current MVP: AWS PartyRock (Prompt Chaining, Multi-Modal Document Parsing, Structured JSON/Markdown Generation) — estimated compute cost of ~RM0.015 per evaluation (~RM150/day for 10,000 SMEs).

• Phase 2 Production Roadmap: Migration to Amazon Bedrock, Amazon Textract, and Kiro for direct API integration into the GDEX Merchant Portal.

---

## Team UltraRanger (UTAR Kampar)
**Tan Chong Zheng**, Ho Jin Xuan, Oi Wai Kent, Yeoh Yi Heng, Yim Kar Chun
