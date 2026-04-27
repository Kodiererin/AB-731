# AB-731 — Practice Test (Mock Exam)
**Microsoft Certified: AI Transformation Leader**

> 40 questions · suggested time: 60 minutes · pass mark: 70 % (28 / 40)
> Mix mirrors the real exam: Domain 1 (15 Qs · 35–40 %) · Domain 2 (15 Qs · 35–40 %) · Domain 3 (10 Qs · 20–25 %)
> Question types: single-best-answer, multi-select, drag-and-drop ordering, and short scenarios.
> **Answer key + rationale is at the bottom — don't peek!**

---

## Domain 1 — Business Value of Generative AI (Q1–Q15)

**Q1.** A retail company wants to reduce customer-service handle time by giving agents instant, accurate answers from the product catalog and return-policy PDFs. Which approach delivers the *fastest* time-to-value with the *lowest* risk of hallucination?

A. Train a new foundation model on the catalog
B. Fine-tune GPT-4 on the catalog every night
C. Implement a RAG solution that grounds an LLM on the catalog and policies
D. Have agents copy-paste catalog text into ChatGPT

---

**Q2.** Which two are *direct* cost drivers when running a generative-AI workload? (Choose 2)

A. Number of input + output tokens
B. Number of users who have never logged in
C. Choice of model (small vs reasoning vs multimodal)
D. The color theme of the chat UI

---

**Q3.** A finance director asks you to estimate ROI for deploying Microsoft 365 Copilot to 500 analysts. Which metric is the *least* useful for that ROI case?

A. Average minutes saved per task × tasks per week × hourly cost
B. Reduction in error rate on quarterly reports
C. Pixel density of the user's monitor
D. Employee satisfaction (eNPS) uplift

---

**Q4.** Drag-and-drop: place the ML lifecycle phases in the correct order.

`Deploy · Train · Define business problem · Monitor · Collect / prepare data · Evaluate · Retrain / retire`

---

**Q5.** Which statement about prompt engineering is TRUE?

A. A well-engineered prompt can dramatically change output quality without retraining the model
B. Prompts only matter for image models
C. Once a system prompt is set, no further prompting techniques help
D. Few-shot prompting requires fine-tuning

---

**Q6.** A marketing team wants Copilot to write blog posts in their company's voice — playful, concise, second-person. The simplest *first* technique to try is:

A. Fine-tune a custom model
B. Add a persona / role + tone constraints in the prompt
C. Move to a larger reasoning model
D. Build a custom engine agent

---

**Q7.** Which generative-AI risk is *specifically* mitigated by Microsoft's **Copilot Copyright Commitment**?

A. Hallucination
B. Prompt injection
C. Third-party IP infringement claims arising from Copilot output
D. Data residency violations

---

**Q8.** A pharmaceutical company is worried that an LLM might output disallowed medical advice. Which Azure capability is the *primary* control?

A. Azure DevOps
B. Azure AI Content Safety (with custom categories / blocklists)
C. Azure Monitor
D. Azure Key Vault

---

**Q9.** Which scenario is BEST solved by **traditional / discriminative ML**, not generative AI?

A. Drafting a customer apology email
B. Forecasting next-quarter demand from 5 years of sales data
C. Summarizing a 30-page contract
D. Generating product images from descriptions

---

**Q10.** Multi-select: which two are characteristics of **fine-tuning** vs prompt-only use? (Choose 2)

A. Requires curated, labeled domain data
B. Reduces inference cost to zero
C. Adds ongoing hosting + training cost
D. Eliminates the need for responsible-AI review

---

**Q11.** What does "grounding" an LLM mean?

A. Disabling its reasoning
B. Restricting it to a single language
C. Providing authoritative, in-scope source data so answers are factual and citable
D. Running it on on-prem hardware

---

**Q12.** Which Microsoft framework alignment maps the responsible-AI lifecycle to **Govern → Map → Measure → Manage**?

A. ISO 27001
B. NIST AI Risk Management Framework
C. EU GDPR
D. PCI-DSS

---

**Q13.** A bank wants to use AI to approve or deny loans automatically. Which Microsoft Responsible AI principle is MOST at risk and must be addressed first?

A. Inclusiveness only
B. Fairness (and Accountability via human oversight)
C. Reliability only
D. Transparency only

---

**Q14.** Which is the BEST definition of a "hallucination" in GenAI?

A. The model crashes
B. The model produces output that sounds plausible but is factually wrong or fabricated
C. The model refuses to answer
D. The model returns an empty string

---

**Q15.** Scenario: your CFO wants predictable monthly AI spend on a high-volume customer-facing chatbot built on Azure OpenAI. Which billing model fits BEST?

A. Pay-as-you-go (Standard)
B. Provisioned Throughput Units (PTU)
C. Batch
D. Free tier

---

## Domain 2 — Microsoft AI Apps & Services (Q16–Q30)

**Q16.** A user has an eligible Microsoft 365 subscription but **no** Copilot add-on license. Which experience can they still use at no extra cost?

A. Copilot embedded in Excel formulas
B. The Researcher agent
C. Microsoft 365 Copilot Chat (web-grounded, with Enterprise Data Protection)
D. Copilot in Outlook for drafting replies grounded on their mailbox

---

**Q17.** Which two Microsoft-built agents are pinned in Microsoft 365 Copilot for licensed users? (Choose 2)

A. Researcher
B. Analyst
C. Sales Copilot
D. Forms Wizard

---

**Q18.** A business owner wants to build a **low-code** agent that answers HR-policy questions, pulls data from SharePoint, and triggers a Power Automate flow to file tickets. Which tool is the BEST fit?

A. Microsoft Foundry (custom engine agent)
B. Microsoft Copilot Studio (declarative agent + actions)
C. Visual Studio with the Teams Toolkit
D. Azure Machine Learning Studio

---

**Q19.** Which Microsoft component grounds Microsoft 365 Copilot on a user's work data while respecting **ACLs and sensitivity labels**?

A. Microsoft Graph + the semantic index
B. Azure Storage account
C. OneDrive recycle bin
D. Microsoft Defender for Endpoint

---

**Q20.** A retailer wants Copilot to be able to reason over data stored in **ServiceNow** and **Confluence**. Which feature should they implement?

A. SharePoint syntex labels
B. Microsoft Graph connectors
C. Power BI dataflows
D. Azure Data Factory pipelines

---

**Q21.** Match the Microsoft AI app to its primary purpose (Drag-and-drop):

| App / Service | |
|---|---|
| 1. Microsoft 365 Copilot | |
| 2. Microsoft Copilot Studio | |
| 3. Microsoft Foundry | |
| 4. Microsoft Copilot Chat (free) | |

Choices:
A. Build & evaluate fully custom GenAI apps and agents (pro-code)
B. Embedded productivity AI inside Word/Excel/PPT/Outlook/Teams grounded on work data
C. Low-code builder for declarative + custom agents
D. Web-grounded chat with Enterprise Data Protection, free with eligible M365

---

**Q22.** A developer needs to build a customer-facing iOS app that uses a **fine-tuned** open-source model and a **vector index** of product manuals. Which Microsoft offering fits?

A. Microsoft 365 Copilot add-on
B. Microsoft Foundry (Foundry Models catalog + Azure AI Search + Foundry Agent Service)
C. Copilot Chat
D. Power Apps canvas app only

---

**Q23.** Which Foundry tool is the RAG retrieval backbone — providing hybrid (vector + lexical) search?

A. Azure Document Intelligence
B. Azure AI Search
C. Azure Translator
D. Azure Cosmos DB

---

**Q24.** Multi-select: which two statements about the **Foundry Models catalog** are TRUE? (Choose 2)

A. It contains only Microsoft-built models
B. It includes models sold directly by Azure (with first-party SLA) and models from partners/community
C. Models can be filtered by capability, deployment option, license, and benchmark
D. All models are free of charge

---

**Q25.** When would you choose a **Phi** small language model over GPT-4-class?

A. You need maximum reasoning depth on a multi-step research task
B. You need low cost, low latency, edge / on-device inference for a focused task
C. You need multimodal image generation
D. You need to extract tables from PDFs

---

**Q26.** Which Copilot **API** lets your custom application securely retrieve Microsoft 365 content while honoring user permissions?

A. Microsoft Graph Sites API
B. Copilot Retrieval API
C. Defender API
D. Power Automate REST API

---

**Q27.** A team wants an autonomous agent that monitors a shared mailbox and, when a vendor invoice arrives, extracts the data and posts it to Dynamics 365. The BEST build pattern is:

A. A user-invoked declarative agent in Copilot Chat
B. An autonomous agent in Copilot Studio with a mail-arrival trigger + Document Intelligence + Dataverse / D365 action
C. An Excel macro
D. A static Power BI report

---

**Q28.** Which statement about **Microsoft 365 Copilot Tuning** is TRUE?

A. It requires moving tenant data to a public dataset
B. It is a low-code way to fine-tune a Copilot agent inside the M365 trust boundary using tenant data
C. It is only available on Linux
D. It replaces the need for the Copilot add-on license

---

**Q29.** Decision rule — Build / Buy / Extend. A team needs an answer-bot grounded on a single SharePoint policy library, with no custom orchestration. The MOST appropriate choice is:

A. **Buy** — use a prebuilt Microsoft agent from the agent store, OR **Extend** — declarative agent in Copilot Studio pointing at the library
B. **Build** — custom engine agent in Microsoft Foundry
C. Train a new foundation model
D. Migrate the library to Azure SQL first

---

**Q30.** Which Azure AI service is BEST for converting recorded customer-support calls into searchable transcripts in 40 languages?

A. Azure Vision
B. Azure Document Intelligence
C. Azure Speech (Speech-to-Text + Translator)
D. Azure OpenAI embeddings only

---

## Domain 3 — Implementation & Adoption Strategy (Q31–Q40)

**Q31.** Memorize-and-recall: the SIX Microsoft Responsible AI principles are…

A. Speed, Scale, Security, Simplicity, Savings, Service
B. Fairness, Reliability & Safety, Privacy & Security, Inclusiveness, Transparency, Accountability
C. Compliance, Cost, Capacity, Coverage, Change, Communication
D. Accuracy, Availability, Auditability, Adaptability, Affordability, Agility

---

**Q32.** Your CIO is worried that rolling out Copilot will surface oversharing in SharePoint (users seeing files they technically have access to but shouldn't). Which two tools / features address this BEST? (Choose 2)

A. SharePoint Advanced Management (SAM)
B. Microsoft Purview (sensitivity labels, DLP, DSPM for AI)
C. Disabling Microsoft Graph
D. Switching the tenant to GCC High

---

**Q33.** Which role is MOST responsible for coaching peers, gathering early feedback, and showcasing wins inside business units during a Copilot rollout?

A. Tenant administrator
B. AI champion
C. License procurement officer
D. Network engineer

---

**Q34.** A department of 50 occasional users needs Copilot for ad-hoc web-grounded chat plus a few SharePoint agents. Daily heavy use in Office apps is NOT required. Which licensing strategy is MOST cost-effective?

A. Buy 50 Microsoft 365 Copilot add-on licenses
B. Use Microsoft 365 Copilot Chat (free with M365) + Pay-as-you-go agents via Copilot Credits
C. Buy Copilot Studio standalone licenses for everyone
D. Buy Azure OpenAI PTUs

---

**Q35.** Which barrier to adoption is BEST mitigated by an **AI champions program + on-demand prompt library**?

A. Lack of skills / prompt fluency
B. Data oversharing
C. Networking latency
D. License procurement delays

---

**Q36.** Which statement about an **AI Council** is TRUE?

A. It is a purely technical group of developers
B. It is a cross-functional steering body (business, IT, security, legal, HR, RAI lead) that sets vision, prioritizes use cases, and approves high-risk projects
C. It owns hardware procurement
D. It replaces the CISO role

---

**Q37.** Which two are appropriate KPIs for measuring Copilot adoption success? (Choose 2)

A. Active-user rate (DAU / MAU) of Copilot features
B. Average minutes saved per task self-reported by users (validated with sampling)
C. Number of CPU cores in the data center
D. Number of unread emails company-wide

---

**Q38.** Scenario: A regulated insurer wants to deploy Copilot but must export and review user-Copilot interactions for a regulator. Which capability supports this?

A. Copilot Interaction Export API
B. Excel data refresh
C. Power BI subscription email
D. Outlook auto-archive

---

**Q39.** Drag-and-drop: place these adoption-program activities in a sensible sequence.

`Define use cases & KPIs · Pilot with champions · Establish AI Council & governance · Measure & iterate · Scale to all employees · Train & enable broadly`

---

**Q40.** Which framework should an AI Transformation Leader review for *external* AI compliance obligations in the European Union?

A. EU AI Act
B. PCI-DSS
C. HIPAA
D. SOC 1 only

---

# Answer Key & Rationale

| # | Answer | Rationale (1-line) |
|---|---|---|
| 1 | **C** | RAG = grounded, current, citable — fastest, lowest hallucination risk. |
| 2 | **A, C** | Tokens and model choice directly drive cost. |
| 3 | **C** | Monitor pixel density is irrelevant to ROI. |
| 4 | **Define problem → Collect/prep data → Train → Evaluate → Deploy → Monitor → Retrain/retire** | Standard ML lifecycle. |
| 5 | **A** | Prompt engineering changes output quality without retraining. |
| 6 | **B** | Try persona + tone constraints first — cheapest, fastest. |
| 7 | **C** | Copilot Copyright Commitment defends customers against third-party IP claims on Copilot output. |
| 8 | **B** | Azure AI Content Safety (with custom categories / blocklists) controls disallowed content. |
| 9 | **B** | Demand forecasting from labeled history = classic supervised ML. |
| 10 | **A, C** | Fine-tuning needs curated data and adds training + hosting cost. |
| 11 | **C** | Grounding = giving the LLM authoritative source data. |
| 12 | **B** | NIST AI RMF = Govern, Map, Measure, Manage. |
| 13 | **B** | Loan decisions raise Fairness + Accountability (human-in-the-loop) concerns first. |
| 14 | **B** | Hallucination = plausible but false output. |
| 15 | **B** | PTU gives predictable, reserved capacity — best for high-volume real-time. |
| 16 | **C** | Copilot Chat is free with eligible M365 and includes Enterprise Data Protection. |
| 17 | **A, B** | Researcher and Analyst are the two pinned, GA Microsoft-built agents. |
| 18 | **B** | Copilot Studio = low-code declarative agents + actions. |
| 19 | **A** | Microsoft Graph + semantic index grounds Copilot on work data with ACLs. |
| 20 | **B** | Microsoft Graph connectors bring third-party data into the semantic index. |
| 21 | **1-B, 2-C, 3-A, 4-D** | M365 Copilot = embedded productivity AI; Copilot Studio = low-code agents; Foundry = pro-code build; Copilot Chat = free web-grounded. |
| 22 | **B** | Foundry covers model choice, fine-tuning, vector search, agents — full custom build. |
| 23 | **B** | Azure AI Search provides hybrid vector + lexical retrieval. |
| 24 | **B, C** | Catalog spans Azure-direct + partner/community models; rich filters. |
| 25 | **B** | Phi SLMs fit low-cost, low-latency, edge/on-device focused tasks. |
| 26 | **B** | Copilot Retrieval API securely retrieves M365 content honoring ACLs. |
| 27 | **B** | Autonomous agent in Copilot Studio with event trigger + Document Intelligence + D365 action. |
| 28 | **B** | M365 Copilot Tuning = low-code fine-tuning inside the M365 trust boundary. |
| 29 | **A** | Buy or Extend (declarative agent) — no need to build from scratch. |
| 30 | **C** | Azure Speech (STT + Translator) for multilingual transcription. |
| 31 | **B** | Fairness, Reliability & Safety, Privacy & Security, Inclusiveness, Transparency, Accountability (FRPITA). |
| 32 | **A, B** | SharePoint Advanced Management + Purview (labels, DLP, DSPM for AI). |
| 33 | **B** | AI champions coach peers and gather feedback. |
| 34 | **B** | Copilot Chat (free) + PAYG agents via Copilot Credits is most cost-effective for occasional users. |
| 35 | **A** | Champions + prompt library address skill / prompt-fluency gaps. |
| 36 | **B** | AI Council = cross-functional steering, vision, prioritization, high-risk approvals. |
| 37 | **A, B** | Active-user rate and validated time-saved are meaningful adoption KPIs. |
| 38 | **A** | Copilot Interaction Export API exports interactions for compliance / archive. |
| 39 | **Establish AI Council & governance → Define use cases & KPIs → Pilot with champions → Train & enable broadly → Scale to all employees → Measure & iterate** | Governance first, then plan, pilot, enable, scale, measure. |
| 40 | **A** | EU AI Act is the EU's external AI compliance framework. |

---

## Quick last-minute reminders before you walk in

1. **FRPITA** — Fairness, Reliability & Safety, Privacy & Security, Inclusiveness, Transparency, Accountability.
2. **NIST RAI lifecycle** — Govern → Map → Measure → Manage.
3. **Build / Buy / Extend** — always start at the right of the spectrum (Buy → Extend → Build).
4. **Researcher** = multi-step research across web + work + connected agents. **Analyst** = data analysis on files (runs Python sandbox).
5. **Copilot Chat** = free w/ eligible M365. **Copilot add-on** = embedded in Office apps + Researcher/Analyst. **PAYG agents** = metered via Copilot Credits.
6. **Azure billing tiers** — PAYG, **PTU** (predictable high-volume), Batch, Managed compute, Prepaid commitment.
7. **Grounding > Fine-tuning** as the first lever for accuracy.
8. **Microsoft Graph + semantic index** is what makes M365 Copilot enterprise-grade.
9. Data-readiness levers: **SharePoint Advanced Management**, **Restricted SharePoint Search**, **Microsoft Purview** (labels, DLP, DSPM for AI).
10. Read every scenario question twice — the exam loves to hide the constraint ("low-code", "no add-on license", "predictable cost", "regulated industry").

**You've got this. Good luck!**
