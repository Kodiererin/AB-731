# AB-731 — One-Page Cheat Sheet

> **Exam:** AB-731 Microsoft Certified: AI Transformation Leader  
> **Pass:** 700 / 1000 · **Renewal:** Annually (free, on Microsoft Learn) · **Sandbox:** https://aka.ms/examdemo

---

## Domain Weights

| # | Domain | Weight |
|---|---|---|
| 1 | Business value of generative AI | **35–40 %** |
| 2 | Microsoft AI apps & services | **35–40 %** |
| 3 | Implementation & adoption strategy | **20–25 %** |

---

## Responsible AI — 6 Principles (FRPITA)

**F**airness · **R**eliability & Safety · **P**rivacy & Security · **I**nclusiveness · **T**ransparency · **A**ccountability

**RAI Lifecycle (NIST AI RMF):** **Govern → Map → Measure → Manage**

**Governance chain:** Microsoft Board → RAI Council → **Office of Responsible AI (ORA)** → Aether Committee → Engineering teams. Standard: **Responsible AI Standard v2** (6 domains, 14 goals).

---

## Microsoft 365 Copilot — License Decision

| Need | License |
|---|---|
| Occasional use, web-grounded chat, PAYG agents | **Copilot Chat (Basic)** — included with eligible M365 |
| Daily use, embedded in Word/Excel/PPT/Outlook/Teams + Researcher/Analyst | **M365 Copilot add-on** (per-user / month) |
| Tenant-scope or non-licensed user agents (metered) | **PAYG agents** (Copilot Credits via Azure) |
| Predictable annual workloads, dept allocation | **Copilot Credit Pre-Purchase** (CCCUs) |
| Makers building agents independent of Copilot | **Copilot Studio standalone** |

---

## Build / Buy / Extend

| Path | Use when |
|---|---|
| **Buy / Use** | Prebuilt agent in Copilot agent store solves it |
| **Extend** | Need org data + light customization → declarative agent / Graph connector / plugin (Copilot Studio) |
| **Build** | Custom orchestration / different model / non-M365 channel → custom-engine agent or full app on **Microsoft Foundry** |

---

## Pinned Microsoft-Built Agents (GA)

| Agent | Use it for |
|---|---|
| **Researcher** | Multi-step research over **web + work + connected agents** (up to **10**) → structured reports |
| **Analyst** | Data analysis on Excel/CSV — runs **Python in sandbox**, charts, hypotheses |

---

## Microsoft Foundry — Models & Deployment

**Model catalog (1,900+):** **Models sold directly by Azure** (1st-party SLA + RAI) · **Models from partners & community** (provider-supported)

| Need | Model family |
|---|---|
| General chat / drafting / reasoning | **GPT-class (Azure OpenAI)** |
| Deep multi-step reasoning | **o-series reasoning models** |
| Low-cost / edge / SLM | **Phi** |
| Open-source flexibility | **Llama / Mistral** |
| Multimodal (image+text) | **GPT-4o / multimodal** |

| Azure AI billing | Use when |
|---|---|
| **PAYG (Standard)** | Variable / unpredictable |
| **PTU (Provisioned)** | Predictable, real-time, high volume |
| **Batch** | Cost-optimized, latency-tolerant |
| **Managed compute** | Host open models on VMs |
| **Prepaid commitment** | Discount for committed usage |

---

## Foundry Tools → Task Map

| Task | Service |
|---|---|
| LLM / embeddings / image gen | **Azure OpenAI** |
| OCR, image analysis, face | **Azure Vision** |
| STT / TTS / custom voice | **Azure Speech** |
| NLP, sentiment, NER, summarization | **Azure Language** |
| 100+ language translation | **Azure Translator** |
| Form / document extraction | **Azure Document Intelligence** |
| Vector + lexical hybrid (RAG) | **Azure AI Search** |
| Hate / sexual / violence / self-harm / jailbreak / protected material | **Azure AI Content Safety** |

---

## Grounding & RAG

**RAG** = retrieve authoritative data → feed LLM → cited, current, **ACL-respecting** answer.  
M365 Copilot grounds on **Microsoft Graph + semantic index** (mail, files, chats, meetings, Teams, SharePoint).  
**Microsoft Graph connectors** ingest external data (Jira, ServiceNow, Confluence, file shares) into the semantic index.

---

## Copilot APIs (Extensibility)

| API | Purpose |
|---|---|
| **Retrieval API** | Securely fetch M365 content for your AI app (respects ACLs / sensitivity labels) |
| **Search API** (preview) | Hybrid search over OneDrive |
| **Interaction Export API** | Export Copilot interactions for compliance / archive |

---

## Prompt Engineering

**Framework (GCSE):** **G**oal · **C**ontext · **S**ource · **E**xpectations  
**Techniques:** Zero-shot · Few-shot · Chain-of-thought · Persona · Constraints (tone/length/format) · Iteration · System prompts

---

## Cost Drivers (GenAI)

Tokens (in + out) · Model size · Context length · Throughput tier (PAYG / PTU / Batch) · RAG storage & indexing · Fine-tuning + hosting

---

## GenAI Risks

Hallucination · Bias · Privacy leakage · Prompt injection / jailbreak · IP / copyright (mitigated by **Copilot Copyright Commitment**) · Cost runaway

---

## Data Readiness Levers

- **SharePoint Advanced Management (SAM)**
- **Restricted SharePoint Search (RSS)**
- **Microsoft Purview** — sensitivity labels, DLP, **DSPM for AI**

---

## Adoption Pillars

Executive sponsor · **AI Council** · Adoption / change manager · **AI Champions program** · Use cases · KPIs · Training · Governance · Measurement (**Copilot Analytics / Copilot Control System**)

---

## Per-App Copilot Capabilities

| App | What Copilot does |
|---|---|
| Word | Draft / summarize / rewrite / transform to table |
| PowerPoint | Build deck from prompt or Word file (enterprise template), reference up to 5 files |
| Excel | Suggest formulas, charts, insights |
| Outlook | Summarize threads, draft replies, **coaching tips** |
| Teams | Summarize chats (30 days), real-time meeting Q&A, recap, action items |
| OneNote | Plans, ideas, lists |
| Loop / Whiteboard / Forms | Co-create, organize, draft surveys |

---

## ML Lifecycle

Define problem → Collect/prep data → Train → Evaluate → Deploy → Monitor → Retrain / retire

---

## Quick Compare

| Concept | One-liner |
|---|---|
| **Copilot** | AI assistant grounded in M365 |
| **Copilot Studio** | Low-code platform to build/extend agents |
| **Microsoft Foundry** | Pro-code platform to build full custom AI apps & agents |
| **Pretrained** | General foundation model, lower cost |
| **Fine-tuned** | Domain-adapted from pretrained, higher cost |
| **M365 Copilot Tuning** | Low-code fine-tune inside M365 trust boundary |
| **Enterprise Data Protection** | Prompts/responses stay in tenant; not used to train foundation models |
