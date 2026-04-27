# AB-731 — AI Transformation Leader  
## Complete Study Pack (Notes + Cheat Sheet + Revision Q&A)

> **Sources:** Compiled from the official Microsoft Learn study guide for Exam AB-731, plus official docs for Microsoft 365 Copilot, Microsoft Copilot Studio, Microsoft Foundry (Azure AI Foundry), Microsoft Graph, Responsible AI Standard v2, Microsoft Purview, and the Cloud Adoption Framework for AI.  
> **Last refreshed:** April 2026.

---

## 1. Exam Overview (read this first)

| Item | Detail |
|---|---|
| Exam code | **AB-731** |
| Title | **Microsoft Certified: AI Transformation Leader** |
| Audience | Business decision-makers leading AI adoption / change management — **no coding required** |
| Format | Standard Microsoft online proctored or test-center exam (multiple choice, multi-select, drag-and-drop, scenario / case study). No labs. |
| Number of questions | ~40–60 (typical for this exam family) |
| Duration | Typically ~60 min seat time + ~30 min total session (Microsoft does not officially publish the exact count; expect ~60–90 min) |
| Passing score | **700 / 1000** |
| Languages | English (others ~8 weeks after English updates). Non-native speakers can request +30 min. |
| Cost | Standard Microsoft exam fee (varies by region) |
| Prerequisites | None enforced. Recommended: experience with Microsoft 365 + general AI fluency |
| Renewal | **Annually**, free online assessment on Microsoft Learn |
| Status | Recently graduated from beta — questions may still be evolving |
| Sandbox | https://aka.ms/examdemo |

### Skills measured (and weights)

| Domain | Weight |
|---|---|
| **1. Identify the business value of generative AI solutions** | **35–40 %** |
| **2. Identify benefits, capabilities & opportunities for Microsoft's AI apps and services** | **35–40 %** |
| **3. Identify an implementation and adoption strategy for Microsoft's AI apps and services** | **20–25 %** |

---

## 2. Domain 1 — Business Value of Generative AI (35–40 %)

### 2.1 Foundational concepts

**Types of AI**
- **Traditional / Discriminative AI** – classifies or predicts (e.g., spam filter, fraud detection).
- **Generative AI (GenAI)** – produces *new* content (text, image, code, audio) using LLMs / diffusion models.
- **Machine Learning (ML)** – broader umbrella; supervised, unsupervised, reinforcement learning.
- **Deep Learning** – neural networks with many layers; foundation for modern LLMs.

**Pretrained vs Fine-tuned models**
- **Pretrained (foundation) model** – trained on massive general data; good general capability, lower cost, faster to deploy.
- **Fine-tuned model** – pretrained model further trained on **your domain data** to improve tone, terminology, accuracy. Higher cost, requires curated data, governance.
- **Microsoft 365 Copilot Tuning** – low-code way to fine-tune a Copilot agent inside the M365 trust boundary using tenant data.

**Cost drivers in GenAI**
- **Tokens** – input + output tokens are billed (1 token ≈ 4 chars / 0.75 word).
- **Model choice** – larger / reasoning models (e.g., GPT-class reasoning) cost more than small models (Phi).
- **Context size** – long prompts / RAG retrieval increases tokens.
- **Throughput option** – Pay-as-you-go (PAYG) vs **Provisioned Throughput Units (PTU)** vs **Batch**.
- **Fine-tuning + hosting** – training cost + per-hour hosting.
- **Storage + indexing** for RAG (Azure AI Search vector index, blob storage).
- **ROI considerations** – measure productivity gain, time saved per task, error reduction, employee satisfaction, revenue uplift.

**Challenges of GenAI**
- **Hallucinations / fabrications** – plausible but false output.
- **Bias** – inherited from training data; may discriminate.
- **Reliability** – non-deterministic outputs.
- **Privacy / data leakage** – sensitive data in prompts.
- **IP / copyright** – Microsoft offers **Copilot Copyright Commitment**.
- **Prompt injection / jailbreak** attacks.
- **Cost overruns** – uncontrolled token usage.

**When GenAI delivers value**
- Repetitive content drafting (email, reports, summaries).
- Knowledge retrieval over enterprise data (RAG).
- Code generation and modernization.
- Personalization at scale.
- Conversational self-service.

### 2.2 Benefits & capabilities of GenAI

**Prompt engineering**
- A well-crafted prompt dramatically changes quality. Components: **Goal · Context · Source · Expectations** (Microsoft's GCSE pattern, also called "Goal, Context, Source, Expectations" or GCSE/PROMPT framework).
- Techniques:
  - **Zero-shot** – ask directly.
  - **Few-shot** – include examples.
  - **Chain-of-thought** – ask the model to "think step by step".
  - **Role / persona** – "Act as a financial analyst…".
  - **Constraints** – tone, length, audience, format (table, JSON).
  - **Iteration / refinement** – follow-up prompts.
  - **System prompts / instructions** – set agent behavior.

**Grounding & RAG**
- **Grounding** = giving the model authoritative, current, in-scope data so answers are factual.
- **Retrieval-Augmented Generation (RAG)** = retrieve relevant docs from a knowledge store (e.g., **Azure AI Search**, SharePoint, Microsoft Graph) → feed to the LLM → generate answer with citations.
- Reduces hallucinations, supports citations, respects ACLs (Microsoft 365 Copilot uses **Microsoft Graph** + **semantic index**).
- Business requirements for grounding: data freshness, source authority, sensitivity labels, ACL respect, observability.

**Data quality matters**
- Output quality ≤ input quality.
- Need **representative** datasets (diversity to avoid bias), **clean** data, **labeled / categorized**, **rights to use**, **sensitivity-classified**.
- Use **Microsoft Purview** to label, classify, DLP.

**Secure AI**
- Defend prompts, models, and data.
- Categories of security: **application security** (auth, identity, secure dev), **data security** (encryption, sensitivity labels, DLP, Purview), **identity & authentication** (Entra ID, MFA, conditional access), **content safety** (Azure AI Content Safety: hate, sexual, self-harm, violence, jailbreak, protected material).
- Microsoft Responsible AI guardrails: Guardlist, Allow list, Dynamic Blocklist, prompt-injection checks.

**Machine Learning lifecycle**
1. Define business problem
2. Collect / prepare data
3. Train model
4. Evaluate (accuracy, fairness, drift)
5. Deploy
6. Monitor (data drift, model drift, performance, responsible-AI metrics)
7. Retrain / retire
- Microsoft's RAI lifecycle aligns with **NIST AI RMF**: **Govern → Map → Measure → Manage**.

**When ML adds value**
- Demand forecasting, recommendation, anomaly/fraud detection, predictive maintenance, churn prediction, pricing optimization, computer-vision QA. Use ML when patterns exist in data and decisions repeat.

---

## 3. Domain 2 — Microsoft AI Apps & Services (35–40 %)

### 3.1 Microsoft 365 Copilot family

**Three flavors users see in apps**
| Label | Meaning |
|---|---|
| **M365 Copilot (Premium)** | User has the **Copilot add-on license**; full experience + priority access. |
| **M365 Copilot (Basic)** | No add-on; standard access to Copilot chat in Word, Excel, PowerPoint, OneNote. |
| **Copilot Chat (Basic)** | No add-on and no chat in those apps. |

**Microsoft 365 Copilot Chat (free with M365)**
- Web/mobile/Teams/Outlook chat **grounded on the web**.
- Includes: file upload, image generation, **Copilot Pages**, **pay-as-you-go agents**, IT controls, **Enterprise Data Protection**.
- URLs: `https://m365copilot.com`, `https://m365.cloud.microsoft/chat`.
- No Copilot license required.

**Microsoft 365 Copilot (paid add-on)**
- Adds **work grounding** via **Microsoft Graph** + **semantic index**.
- Embedded in **Word, Excel, PowerPoint, Outlook, Teams, OneNote, Loop, Whiteboard, Forms**.
- Unlocks **Researcher**, **Analyst**, **Copilot Studio agent extensibility**, **Copilot Control System**, **Copilot Analytics**.
- Eligible Microsoft 365 / Office 365 subscription required.

**Per-app capabilities (high-level)**
| App | What Copilot does |
|---|---|
| **Word** | Draft, summarize, rewrite, transform text into table, reference other docs |
| **PowerPoint** | Create deck from prompt or Word file (uses enterprise template), summarize, light commanding (add slide, reformat), reference up to 5 files |
| **Excel** | Suggest formulas, charts, insights from data |
| **Outlook** | Summarize threads, draft replies, **coaching tips** (clarity, tone, sentiment) |
| **Teams** | Summarize chats (up to 30 days), real-time meeting Q&A from transcript, recap calls, capture action items |
| **OneNote** | Draft plans, ideas, lists |
| **Loop** | Collaborative AI co-creation |
| **Whiteboard** | Generate / organize ideas, visual designs |
| **Forms** | Draft surveys/polls |

**Researcher vs Analyst (Microsoft-built agents, GA, pinned in Copilot)**
| Agent | Use it when… |
|---|---|
| **Researcher** | You need deep, multi-step research synthesizing **web + work data + connected agents** (up to 10 connected agents). Generates structured research reports. |
| **Analyst** | You need to perform data analysis on files (Excel, CSV) — runs Python in a sandbox, produces charts, insights, hypotheses. |
- Both inherit M365 commercial data-protection boundary; **not** governed by agent settings (they're core Copilot features).

**Microsoft Copilot Studio**
- **Low-code** platform to build / customize **agents** (declarative agents, custom engine agents).
- Connect to data via **1,400+ connectors**, **Microsoft Graph**, **Dataverse**, web search, custom APIs, MCP.
- **Topics** (conversation flows), **knowledge sources**, **actions**, **triggers**, **generative orchestration**.
- Publish to: Microsoft 365 Copilot, Teams, Microsoft 365 Copilot Chat, Web, custom channels.
- Uses **Power Platform** governance (environments, DLP, security roles).
- Supports **autonomous agents** that can be triggered by events (email arrival, schedule).

**Microsoft Graph**
- The **API + data fabric** for Microsoft 365: users, mail, files, chats, meetings, calendar, Teams, SharePoint.
- Powers Copilot grounding.
- Honors **ACLs and sensitivity labels**.
- Supports **Microsoft Graph connectors** to bring third-party data (Jira, ServiceNow, Confluence, file shares) into the **semantic index** so Copilot can reason over it.

**Copilot extensibility framework — Build / Buy / Extend**
- **Buy / Use** prebuilt Microsoft & partner agents from the Copilot agent store.
- **Extend Copilot** with:
  - **Declarative agents** (instructions + knowledge + actions, no code, in Copilot Studio or Agent Builder).
  - **Custom engine agents** (developer-built, full control over LLM and orchestration; published via Teams Toolkit).
  - **Plugins / actions / Microsoft Graph connectors / Copilot APIs** (Retrieval API, Search API, Interaction Export API).
- **Build** entirely custom AI applications on **Microsoft Foundry** when you need full control.

**Decision rule – Build / Buy / Extend**
1. Does an existing M365 Copilot capability solve it? → **Use it**.
2. Need org data + light customization? → **Extend** with a declarative agent or connector.
3. Need fully custom orchestration / different model / non-M365 channel? → **Build** in Microsoft Foundry.

**Integrated Microsoft AI – why it matters**
- Single identity (Entra ID), single data plane (Microsoft Graph), single security plane (Purview, Defender), single responsible-AI framework, single billing.
- Risk mitigation: **Enterprise Data Protection** (prompts/responses not used to train foundation models), tenant boundary, encryption in transit/at rest, region residency, content safety built-in, **Copilot Copyright Commitment**.

**Copilot APIs (extensibility)**
| API | Purpose |
|---|---|
| **Retrieval API** | Securely retrieve M365 content for your own AI app, respecting ACLs / sensitivity labels |
| **Search API (preview)** | Hybrid (semantic + lexical) search over OneDrive |
| **Interaction Export API** | Export Copilot interactions for compliance / archive |

### 3.2 Microsoft Foundry & Foundry Tools

**Microsoft Foundry (formerly Azure AI Foundry)**
- Unified platform for **discovering, building, evaluating, deploying** generative AI apps and agents.
- Components: **Foundry portal** (ai.azure.com), **Foundry Models catalog**, **Foundry Agent Service**, **Foundry SDK**, **Evaluation tools**, **Content Safety**, **Tracing & observability**.

**Foundry Models catalog (1,900 + models)**
- **Models sold directly by Azure** – first-party Microsoft support, integrated, SLA, RAI-vetted (Azure OpenAI – GPT, o-series; Phi; Mistral certain models; Meta Llama certain; etc.).
- **Models from partners and community** – Hugging Face, Cohere, NVIDIA, DeepSeek, etc., supported by their providers.
- Filter by: **collection, industry, capability** (reasoning, tool calling), **deployment option** (Standard PAYG, Provisioned, Batch, Managed compute), **inference task, license**.
- Includes a **leaderboard**, benchmarks, side-by-side comparison.

**Match a model to a need (rule of thumb)**
| Need | Choose |
|---|---|
| General-purpose chat, drafting, reasoning | GPT-class (Azure OpenAI) |
| Long-form deep reasoning / agents | Reasoning models (e.g., o-series) |
| Low-cost / on-device / edge | **Phi** small language models (SLM) |
| Multilingual / open source flexibility | Meta Llama / Mistral |
| Image understanding / multimodal | GPT-4o / multimodal models / Azure Vision |
| Speech | Azure Speech (TTS / STT) |
| Translation | Azure Translator |
| Document extraction | Azure Document Intelligence |
| Vector / hybrid search | **Azure AI Search** |
| Vision tasks | **Azure Vision in Foundry Tools** |

**Foundry Tools – key Azure AI services**
- **Azure OpenAI** (GPT, embeddings, image)
- **Azure Vision** (image analysis, OCR, face)
- **Azure Speech** (STT, TTS, translation, custom voice)
- **Azure Language** (NLP, sentiment, key phrase, NER, summarization, custom classification)
- **Azure Translator** (100+ languages)
- **Azure Document Intelligence** (form/document extraction)
- **Azure AI Search** (vector + lexical hybrid retrieval — RAG backbone)
- **Azure AI Content Safety** (hate, sexual, violence, self-harm, jailbreak, protected material)

**Benefits of Microsoft Foundry**
- **Scalability** (PAYG, PTU, batch).
- **Security** (Entra ID, private endpoints, customer-managed keys, VNet, region selection).
- **Responsible AI** (built-in evaluators, content safety, tracing).
- **Choice** (1,900+ models, BYO model, fine-tuning, observability).

---

## 4. Domain 3 — Implementation & Adoption Strategy (20–25 %)

### 4.1 Responsible AI

**Microsoft's six Responsible AI principles** *(memorize)*  
**F R P I T A** → **Fairness · Reliability & Safety · Privacy & Security · Inclusiveness · Transparency · Accountability**

| Principle | What it means |
|---|---|
| **Fairness** | Treat all groups equitably; avoid biased outcomes |
| **Reliability & Safety** | Behaves as designed, fails safely, resists manipulation |
| **Privacy & Security** | Protect data and individuals' privacy |
| **Inclusiveness** | Serve people of all abilities, languages, contexts |
| **Transparency** | Be open about capabilities, limits, and decisions (publish *transparency notes*) |
| **Accountability** | Humans remain accountable; clear ownership and oversight |

**Microsoft's RAI governance structure (Org-level)**
- **Microsoft Board → Responsible AI Council (co-led by Brad Smith & Kevin Scott) → Office of Responsible AI (ORA) → Aether Committee → Engineering teams**.
- **Responsible AI Standard v2** = framework with 6 domains + 14 goals.

**Responsible AI lifecycle (NIST-aligned)**: **Govern · Map · Measure · Manage**.

**Establish governance for AI use in your org**
- Adopt frameworks: **Microsoft RAI principles**, **NIST AI RMF**, **ISO/IEC 42001**, **EU AI Act** (review quarterly).
- Define **AI policies** that align with existing data, security, risk, and procurement policies.
- Implement **"ethical by design"** — bias-test checklists, ethical impact assessments, transparency documentation.
- Deploy mandatory **Responsible AI training**.

**AI Council**
- Cross-functional steering group: business, IT, security, legal, HR, comms, finance, RAI lead.
- Sets vision, prioritizes use cases, approves high-risk projects, owns metrics.

### 4.2 Adoption strategy

**Adoption team (typical roles)**
- Executive sponsor, AI Council, business owners, IT/Sec/Compliance, **Adoption manager / change manager**, **AI champions network**, training lead, comms lead, success/measurement lead.

**AI champions program**
- Recruit enthusiastic users in each business unit.
- Train them deeply, give them early access, ask them to coach peers and gather feedback.
- Measure impact: usage growth, satisfaction, story library.

**Common barriers to adoption** (and mitigations)
| Barrier | Mitigation |
|---|---|
| Fear of job loss / AI anxiety | Clear comms, training, focus on augmentation |
| Lack of skills / prompt fluency | Champions program, on-demand training, prompt libraries |
| Data not ready (oversharing, sensitivity) | **SharePoint Advanced Management (SAM)**, **Restricted SharePoint Search**, **Purview** labels |
| Unclear ROI / pilot fatigue | Define KPIs up-front (time saved, NPS, $); pilot → measure → scale |
| Compliance / privacy concerns | Enterprise Data Protection, Purview DSPM for AI, RAI policies |
| Tool sprawl & shadow AI | Copilot Control System, agent governance, blocked-app list |
| Cost surprises | Choose right license model, monitor consumption, set Copilot Credit policies |

**Data, security, privacy, cost impacts of Copilot/AI**
- **Data**: clean up oversharing, apply sensitivity labels, restrict over-permissive SharePoint sites.
- **Security**: Entra ID conditional access, Defender for Cloud Apps, audit Copilot interactions.
- **Privacy**: Purview DSPM for AI, data residency, Interaction Export for review.
- **Cost**: choose license type, monitor PAYG meters, allocate Copilot Credit policies per dept.

### 4.3 Licensing & subscription models *(memorize)*

**Microsoft 365 Copilot license types**
| Option | Model | Best for |
|---|---|---|
| **Copilot Chat (Basic)** | **Included** with eligible M365 subscription | Occasional users; web-grounded chat + PAYG agents |
| **Microsoft 365 Copilot add-on** | **Per-user, monthly subscription** (annual or monthly commit) | Frequent users; embedded in Word/Excel/PPT/Outlook/Teams + Researcher/Analyst |
| **Pay-as-you-go (PAYG) agents** | **Metered** via Azure subscription (Copilot Credits) | Tenant-scope agents, SharePoint agents, Retrieval API for non-Copilot users |
| **Copilot Credit Pre-Purchase** | Annual prepaid pool of Copilot Credit Commit Units (CCCUs) | Predictable workloads, departmental allocation |
| **Copilot Studio standalone** | Tenant license for makers | Building agents independent of M365 Copilot |

> Quick rule: **employees who use Copilot daily across Office apps → add-on license**; **occasional or partner users → Copilot Chat + PAYG**.

**Azure AI / Foundry subscription models**
| Model | Use when |
|---|---|
| **Pay-as-you-go (Standard)** | Variable / unpredictable usage; pay per token/API call |
| **Provisioned Throughput Units (PTU)** | Predictable high-volume, low-latency, real-time |
| **Batch** | Cost-optimized, latency-tolerant workloads |
| **Managed compute** | Bring/host open models on Azure VMs |
| **Prepaid commitment / reservations** | Discount for committed usage |

---

## 5. Cheat Sheet (one-page recall)

```
EXAM:        AB-731  |  Pass: 700/1000  |  Renew yearly (free MS Learn)
WEIGHTS:     35-40 / 35-40 / 20-25

RAI 6 PRINCIPLES (FRPITA):
  Fairness · Reliability & Safety · Privacy & Security ·
  Inclusiveness · Transparency · Accountability

RAI LIFECYCLE (NIST):  Govern → Map → Measure → Manage

COPILOT LICENSES:
  Chat (free w/ M365)  |  Copilot add-on (per user/month)
  PAYG agents (Copilot Credits via Azure)
  Copilot Credit Pre-Purchase (annual prepaid CCCU pool)
  Copilot Studio standalone

AZURE AI BILLING:
  PAYG  |  PTU  |  Batch  |  Managed compute  |  Prepaid

GROUNDING / RAG = retrieve authoritative data → feed LLM →
                  cited, current, ACL-respecting answers

PROMPT FRAMEWORK (GCSE):
  Goal · Context · Source · Expectations
  Techniques: zero-shot, few-shot, chain-of-thought, persona,
  constraints, iteration

COST DRIVERS:  tokens (in+out), model size, context length,
               throughput tier, RAG storage, fine-tuning

KEY M365 COPILOT AGENTS (pinned, GA):
  Researcher  → multi-step research over web+work+connected agents
  Analyst     → data analysis on files (runs Python sandbox)

BUILD / BUY / EXTEND:
  Buy  → prebuilt agents in agent store
  Extend → declarative agent / connector / plugin (Copilot Studio)
  Build  → custom engine agent or full app on Microsoft Foundry

MICROSOFT GRAPH = data fabric for M365 (mail, files, chats,
                  meetings) + connectors + semantic index → grounds Copilot

FOUNDRY TOOLS (Azure AI services):
  Azure OpenAI · Vision · Speech · Language · Translator ·
  Document Intelligence · AI Search · Content Safety

DATA-READINESS LEVERS:
  SharePoint Advanced Management (SAM)
  Restricted SharePoint Search (RSS)
  Microsoft Purview (labels, DLP, DSPM for AI)

ADOPTION PILLARS:
  Exec sponsor + AI Council + Adoption team + Champions program
  + Use cases + KPIs + Training + Governance + Measurement

GENAI RISKS:  hallucination · bias · privacy leak · prompt
              injection · IP/copyright · cost runaway
```

---

## 6. Revision Questions (60+ with answers)

> Format ≈ what you'll see on the exam: single-best-answer, multi-select, and short scenario.  
> Answers and brief rationale below each block.

### A. Foundational GenAI (Q 1–15)

**Q1.** Which best describes generative AI versus traditional AI?  
A. GenAI predicts numerical outcomes from labeled data  
B. GenAI creates new content based on patterns learned from training data  
C. GenAI requires no training data  
D. GenAI replaces all forms of machine learning  
**A:** **B**.

**Q2.** What is a token in the context of LLM pricing?  
A. A user license key  
B. A unit of text (~4 chars / 0.75 word) billed for input and output  
C. A security credential  
D. A model checkpoint  
**A:** **B**.

**Q3.** Your team needs an AI solution that uses your private policies and current product catalog to answer employee questions accurately. Which approach is most appropriate?  
A. Use a base GPT model with no customization  
B. Fine-tune the model nightly on the catalog  
C. Implement Retrieval-Augmented Generation (RAG) with grounding to your data sources  
D. Train your own foundation model  
**A:** **C** — RAG provides current, cited answers without retraining.

**Q4.** Which two are common challenges of generative AI? (Choose 2)  
A. Hallucinations  
B. Deterministic output  
C. Bias inherited from training data  
D. Inability to generate text  
**A:** **A, C**.

**Q5.** Pretrained vs fine-tuned: which statement is true?  
A. Fine-tuned models always outperform pretrained for general tasks  
B. Fine-tuning adapts a pretrained model to specific domain data  
C. Pretrained models cannot be customized  
D. Fine-tuning eliminates the need for prompt engineering  
**A:** **B**.

**Q6.** Which factor is NOT a primary cost driver for GenAI?  
A. Number of input tokens  
B. Color of the UI  
C. Model size  
D. Throughput / provisioned capacity  
**A:** **B**.

**Q7.** What is grounding?  
A. Connecting the model to electrical earth  
B. Providing authoritative source data so the model gives factual answers  
C. Limiting the model to web search only  
D. Disabling the model's reasoning ability  
**A:** **B**.

**Q8.** Which prompt-engineering technique includes example inputs and outputs in the prompt?  
A. Zero-shot  B. Few-shot  C. Chain-of-thought  D. Role-play  
**A:** **B**.

**Q9.** What does "chain-of-thought" prompting encourage?  
A. The model to skip reasoning steps  
B. The model to reason step-by-step before answering  
C. The model to copy from training data  
D. The user to write longer prompts only  
**A:** **B**.

**Q10.** Why does data quality matter for AI?  
A. It doesn't — modern models compensate fully  
B. Bad or unrepresentative data leads to biased / inaccurate / unsafe outputs  
C. Only structured data matters  
D. Quality only matters during inference, not training  
**A:** **B**.

**Q11.** Which Microsoft service helps classify and label data sensitivity for use with Copilot?  
A. Microsoft Purview  B. Azure DevOps  C. Microsoft Forms  D. Power BI  
**A:** **A**.

**Q12.** Which is a security consideration unique to AI applications?  
A. SQL injection only  B. Prompt injection / jailbreak  C. Disk fragmentation  D. Cable management  
**A:** **B**.

**Q13.** Order the ML lifecycle phases.  
**A:** Define problem → Collect/prep data → Train → Evaluate → Deploy → Monitor → Retrain/retire.

**Q14.** Microsoft's responsible-AI lifecycle aligns with the **NIST AI RMF** functions. Name them.  
**A:** **Govern · Map · Measure · Manage.**

**Q15.** Best scenario for traditional ML rather than GenAI?  
A. Drafting a marketing email  B. Generating a meeting recap  C. Predicting equipment failure from sensor data  D. Creating a logo  
**A:** **C** — predictive maintenance is classic supervised ML.

### B. Microsoft 365 Copilot (Q 16–30)

**Q16.** Which Copilot offering is INCLUDED with eligible Microsoft 365 subscriptions at no extra charge?  
A. Microsoft 365 Copilot add-on  B. Microsoft 365 Copilot Chat  C. Copilot Studio standalone  D. Azure OpenAI  
**A:** **B**.

**Q17.** A user wants Copilot embedded in Word, Excel, PowerPoint, Outlook and Teams. What do they need?  
A. Copilot Chat only  B. Microsoft 365 Copilot add-on license  C. Azure subscription only  D. Power Apps license  
**A:** **B**.

**Q18.** Which two Microsoft-built agents are pinned in Copilot Chat for licensed users? (Choose 2)  
A. Researcher  B. Analyst  C. Forms Agent  D. Translator Agent  
**A:** **A, B**.

**Q19.** When should you use the **Analyst** agent vs **Researcher**?  
A. Analyst for web search; Researcher for charts  
B. Researcher for multi-step research across web/work; Analyst for data analysis on files (runs Python)  
C. They are identical  
D. Analyst writes code only; Researcher only summarizes email  
**A:** **B**.

**Q20.** What does Microsoft Graph provide to Copilot?  
A. Charting library  B. Identity, mail, files, chats, meetings — the data fabric Copilot uses for grounding  C. A model-training service  D. A billing engine  
**A:** **B**.

**Q21.** Which feature reduces oversharing risk so Copilot only surfaces appropriate content?  
A. SharePoint Advanced Management + Restricted SharePoint Search + Purview labels  
B. Removing all SharePoint sites  
C. Disabling Microsoft Graph  
D. Anonymizing all users  
**A:** **A**.

**Q22.** Which decision matches "extend"?  
A. Use a prebuilt agent from the store unmodified  
B. Build a custom-engine agent with your own LLM  
C. Add an enterprise data source to Copilot via a Microsoft Graph connector and a declarative agent  
D. Buy more Office licenses  
**A:** **C**.

**Q23.** Which two are valid extensibility paths for Microsoft 365 Copilot? (Choose 2)  
A. Declarative agent via Copilot Studio  B. Custom engine agent (Teams Toolkit)  C. Direct edit of GPT-4 weights  D. Manual replacement of Microsoft Graph  
**A:** **A, B**.

**Q24.** A frequent Copilot user across Office apps. Right license?  
**A:** Microsoft 365 **Copilot add-on**.

**Q25.** Occasional users who only need web-grounded chat and pay-as-you-go agents?  
**A:** Microsoft 365 **Copilot Chat** with PAYG.

**Q26.** Which platform is best for a low-code business user to build a customer-service agent over a SharePoint knowledge base?  
A. Microsoft Foundry SDK  B. Microsoft Copilot Studio  C. Azure ML Designer  D. Visual Studio  
**A:** **B**.

**Q27.** What does "Enterprise Data Protection" guarantee for Microsoft 365 Copilot?  
A. Prompts/responses are used to train Microsoft's foundation models  
B. Prompts/responses stay within your tenant boundary; not used to train foundation models  
C. Data is shared with all Microsoft customers  
D. Copilot becomes free  
**A:** **B**.

**Q28.** Which Copilot API is used to securely retrieve M365 content for your own AI app, respecting ACLs?  
A. Search API  B. Retrieval API  C. Interaction Export API  D. Translator API  
**A:** **B**.

**Q29.** Which API supports compliance archiving of Copilot interactions?  
**A:** **Interaction Export API**.

**Q30.** Connected Agents in Researcher — maximum count an admin can add?  
**A:** **10**.

### C. Microsoft Foundry & Foundry Tools (Q 31–42)

**Q31.** What is Microsoft Foundry?  
A. A SharePoint template  B. A unified platform to discover, build, evaluate, deploy GenAI apps and agents  C. A Power BI dashboard  D. A Windows feature  
**A:** **B**.

**Q32.** Which two categories organize the Foundry Models catalog? (Choose 2)  
A. Models sold directly by Azure  B. Models from partners and community  C. Models exclusive to Bing  D. Models for Xbox only  
**A:** **A, B**.

**Q33.** A workload needs predictable real-time latency at high volume on Azure OpenAI. Which deployment option fits?  
A. Standard PAYG  B. Provisioned Throughput Units (PTU)  C. Batch  D. Trial  
**A:** **B**.

**Q34.** Best Azure service for storing and retrieving vectors for RAG?  
A. Azure SQL  B. **Azure AI Search**  C. Azure Maps  D. Azure DevOps  
**A:** **B**.

**Q35.** Best service for OCR and image analysis?  
**A:** **Azure Vision in Foundry Tools**.

**Q36.** Best service to detect hate, sexual, violence, self-harm content and jailbreak attempts in prompts/responses?  
**A:** **Azure AI Content Safety**.

**Q37.** Match the model family to the need: low cost, edge-friendly, small language model.  
**A:** **Phi**.

**Q38.** Which Foundry deployment is best for cost-optimized non-real-time workloads?  
**A:** **Batch**.

**Q39.** Which is true about Models from Partners and Community?  
A. Microsoft provides first-party SLA support for them  B. Their providers manage support and maintenance  C. They cannot be deployed  D. Only available in preview regions  
**A:** **B**.

**Q40.** Two benefits of Microsoft Foundry mentioned on the exam? (Choose 2)  
A. Scalability  B. Security  C. Free unlimited compute  D. Replaces all Office apps  
**A:** **A, B**.

**Q41.** Which Foundry capability helps mitigate hallucinations during evaluation?  
A. Tracing & Evaluation tools (groundedness, relevance, safety evaluators)  B. Disabling logging  C. Larger fonts  D. PowerPoint themes  
**A:** **A**.

**Q42.** A team wants to compare two LLMs side-by-side on a benchmark before adoption. Where do they go?  
**A:** **Foundry portal** model catalog → **Browse leaderboard / Compare models**.

### D. Responsible AI & Governance (Q 43–52)

**Q43.** List Microsoft's six Responsible AI principles.  
**A:** Fairness · Reliability & Safety · Privacy & Security · Inclusiveness · Transparency · Accountability.

**Q44.** Which principle requires that AI explains capabilities, limitations and decisions?  
A. Fairness  B. **Transparency**  C. Accountability  D. Privacy  
**A:** **B**.

**Q45.** Which principle ensures AI behaves as designed and resists harmful manipulation?  
**A:** **Reliability & Safety**.

**Q46.** Which principle ensures human ownership and oversight of AI outcomes?  
**A:** **Accountability**.

**Q47.** Why establish an AI Council?  
A. To replace IT  
B. To give cross-functional leadership a single forum to align strategy, prioritize use cases, oversee responsible AI, and approve high-risk deployments  
C. To handle Excel formulas  
D. To grant employee bonuses  
**A:** **B**.

**Q48.** Two industry frameworks Microsoft recommends for grounding RAI policy? (Choose 2)  
A. Microsoft RAI principles  B. NIST AI RMF  C. PCI-DSS  D. SWIFT  
**A:** **A, B** (also ISO/IEC 42001, EU AI Act).

**Q49.** Which technique is part of Microsoft's RAI guardrails before / after sending a prompt to an LLM?  
A. Guardlist + Allow list + Dynamic Blocklist + Azure AI Content Safety + post-response checks  B. Disabling logs  C. Removing all filters  D. Storing prompts in plaintext  
**A:** **A**.

**Q50.** A government customer needs models with first-party Microsoft support, integration, SLA, and RAI alignment. Pick from Foundry models category:  
**A:** **Models sold directly by Azure**.

**Q51.** Which document type does Microsoft publish to be transparent about an AI feature's purpose, capabilities, limits and intended use?  
**A:** **Transparency note** (and Responsible AI Standard / Impact Assessment).

**Q52.** What is the Office of Responsible AI (ORA)?  
A. A volunteer club  B. The Microsoft team that sets RAI policy, governance, sensitive-use review, and public-policy engagement  C. The product marketing team  D. A vendor  
**A:** **B**.

### E. Adoption & Licensing (Q 53–65)

**Q53.** Best first step when planning AI adoption across the organization?  
A. Buy licenses for everyone  B. Establish executive sponsor + AI council + adoption team and define use cases / KPIs  C. Disable security  D. Replace existing apps  
**A:** **B**.

**Q54.** A common adoption barrier and matching mitigation:  
- Barrier: Lack of prompt fluency → Mitigation: ?  
**A:** **Champions program + targeted training + prompt libraries**.

**Q55.** Which Microsoft 365 service helps an admin understand Copilot usage and ROI?  
A. **Copilot Analytics / Copilot Control System**  B. Defender for Endpoint  C. Power BI Embedded  D. Outlook  
**A:** **A**.

**Q56.** A finance team wants to allocate prepaid Copilot capacity to specific departments. Which option fits?  
A. Copilot Studio trial  B. **Copilot Credit Pre-Purchase plan + Copilot Credit Policies**  C. Free Copilot Chat  D. Azure VM purchase  
**A:** **B**.

**Q57.** Two Azure AI subscription models? (Choose 2)  
A. Pay-as-you-go  B. Provisioned (PTU)  C. Donation  D. Lottery  
**A:** **A, B** (plus Batch, Managed Compute, prepaid commitment).

**Q58.** A retailer wants pay-only-for-what-you-use AI agents accessible from Copilot Chat for non-licensed users. Which model?  
**A:** **Pay-as-you-go agents (Copilot Credits via Azure)**.

**Q59.** Which Microsoft 365 capability is required to build a custom engine agent that fully controls the orchestration?  
**A:** A developer-built **custom engine agent** (Teams Toolkit / Copilot extensibility) — typically requires **Microsoft 365 Copilot license** to publish into Copilot.

**Q60.** Which feature in Purview helps you continuously assess data risks introduced by GenAI use?  
**A:** **Microsoft Purview DSPM for AI (Data Security Posture Management for AI)**.

**Q61.** A pharma company asks: which Copilot license type best lets infrequent contributors use only web-grounded chat with enterprise data protection?  
**A:** **Microsoft 365 Copilot Chat (Basic)** — included with M365.

**Q62.** Which deployment of an open-source model on Azure infrastructure billed for VM hosting + inference?  
**A:** **Managed compute**.

**Q63.** Two outcomes of a successful AI champions program? (Choose 2)  
A. Faster peer learning  B. Better feedback loop to product/IT  C. Replaces help desk forever  D. Eliminates need for governance  
**A:** **A, B**.

**Q64.** A scenario question — A bank's risk committee asks how Microsoft mitigates copyright exposure when using Copilot to generate text. Best answer?  
**A:** Microsoft offers the **Customer Copyright Commitment (Copilot Copyright Commitment)** that defends customers from third-party IP claims when they use the service with the included guardrails.

**Q65.** A company has data scattered across SharePoint, Confluence, Jira and ServiceNow. They want Copilot to answer questions across all of it. What do they implement?  
**A:** **Microsoft Graph connectors** to ingest external content into the **semantic index**, plus appropriate sensitivity labels and ACL hygiene.

---

## 7. Last-mile tips for exam day

1. **Know the six RAI principles cold** and which scenario maps to which.
2. **License decision tree** (Chat vs add-on vs PAYG vs Pre-purchase) shows up in multiple questions.
3. Be able to **distinguish Copilot vs Copilot Studio vs Microsoft Foundry** in one sentence each.
4. Practice the **Build / Buy / Extend** decision.
5. Memorize which **Foundry Tool** matches which task (Vision, Speech, Language, Translator, Document Intelligence, Search, Content Safety).
6. Know **Researcher vs Analyst** roles.
7. Remember **RAG = grounding + retrieval**, and that grounding **respects ACLs and sensitivity labels**.
8. Cost questions usually have one tempting "always cheapest" option — pick the one that **matches the workload pattern** (real-time → PTU; bursty/variable → PAYG; tolerant batch → Batch).
9. For adoption questions, **people + process** answers usually beat "buy more tech" answers.
10. Read scenarios carefully — exam loves contrasting **Copilot Chat vs Copilot add-on** and **declarative vs custom-engine agents**.

---

## 8. Authoritative resources (bookmark these)

- **Official study guide AB-731** – https://learn.microsoft.com/credentials/certifications/resources/study-guides/ab-731
- **Certification page** – https://learn.microsoft.com/credentials/certifications/ai-transformation-leader/
- **Exam page (training paths)** – https://learn.microsoft.com/credentials/certifications/exams/AB-731
- **Microsoft 365 Copilot overview** – https://learn.microsoft.com/microsoft-365/copilot/microsoft-365-copilot-overview
- **Decide which Copilot is right** – https://learn.microsoft.com/copilot/microsoft-365/which-copilot-for-your-organization
- **Copilot extensibility / cost considerations** – https://learn.microsoft.com/microsoft-365/copilot/extensibility/cost-considerations
- **Copilot APIs overview** – https://learn.microsoft.com/microsoft-365/copilot/extensibility/copilot-apis-overview
- **Microsoft Copilot Studio docs** – https://learn.microsoft.com/microsoft-copilot-studio/
- **Copilot Studio licensing** – https://learn.microsoft.com/microsoft-copilot-studio/billing-licensing
- **Microsoft Foundry Models** – https://learn.microsoft.com/azure/foundry/concepts/foundry-models-overview
- **Foundry Tools (Azure AI services)** – https://learn.microsoft.com/azure/ai-services/what-are-ai-services
- **Azure AI Foundry docs** – https://learn.microsoft.com/azure/ai-foundry/
- **Microsoft Responsible AI (principles + Standard)** – https://www.microsoft.com/ai/responsible-ai
- **What is Responsible AI? (Azure ML)** – https://learn.microsoft.com/azure/machine-learning/concept-responsible-ai
- **Cloud Adoption Framework — Responsible AI for agents** – https://learn.microsoft.com/azure/cloud-adoption-framework/ai-agents/responsible-ai-across-organization
- **Microsoft Purview for generative AI** – https://learn.microsoft.com/purview/ai-microsoft-purview
- **SharePoint Advanced Management** – https://learn.microsoft.com/sharepoint/get-ready-copilot-sharepoint-advanced-management
- **Restricted SharePoint Search** – https://learn.microsoft.com/sharepoint/restricted-sharepoint-search
- **Microsoft Graph overview** – https://learn.microsoft.com/graph/overview
- **Exam Readiness Zone (videos)** – https://learn.microsoft.com/shows/exam-readiness-zone/
- **Exam sandbox (try the UI)** – https://aka.ms/examdemo

> Plan: spend ~60 % time on Domain 1 + 2 (these are 70-80 % of the exam), ~25 % on Domain 3 (governance + adoption + licensing), ~15 % on practice questions and the cheat sheet.
