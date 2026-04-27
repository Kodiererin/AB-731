# AB-731 — Tips, Tricks & Memory Aids

> Battle-tested shortcuts for passing **AB-731 (AI Transformation Leader)** with confidence.

---

## 1. Mnemonics to Memorize

### Responsible AI Principles → **"FRPITA"**
- **F**airness
- **R**eliability & Safety
- **P**rivacy & Security
- **I**nclusiveness
- **T**ransparency
- **A**ccountability

> Trick: *"**F**riendly **R**obots **P**rotect **I**ndividuals **T**hrough **A**ccountability."*

### RAI Lifecycle (NIST AI RMF) → **"GMMM"** = **G**overn · **M**ap · **M**easure · **M**anage
> Trick: *"**G**ood **M**anagers **M**easure **M**indfully."*

### Prompt Framework → **"GCSE"** = **G**oal · **C**ontext · **S**ource · **E**xpectations
> Same letters as the UK exam — easy to remember.

### ML Lifecycle → **"D-C-T-E-D-M-R"**
**D**efine → **C**ollect → **T**rain → **E**valuate → **D**eploy → **M**onitor → **R**etrain

### Build / Buy / Extend Decision → **"BEX ladder"**
1. **B**uy first (prebuilt agent in store)
2. **E**xtend next (declarative agent + Graph connector)
3. e**X**tend to Build last (custom engine / Microsoft Foundry)

---

## 2. Decision Trees the Exam Loves

### Which Copilot License?
```
Daily user in Word/Excel/PPT/Outlook/Teams?
  └── YES → Microsoft 365 Copilot ADD-ON
  └── NO  → Occasional / web-grounded only?
            └── YES → Copilot Chat (Basic, free with M365)
            └── Tenant-scope agents / non-licensed users?
                       └── YES → PAYG agents (Copilot Credits)
                       └── Predictable annual spend / dept allocation?
                                  └── YES → Copilot Credit Pre-Purchase
```

### Which Azure AI Billing?
```
Real-time, predictable high volume?  → PTU
Variable / unpredictable spikes?     → PAYG (Standard)
Latency tolerant, large jobs?        → Batch
Hosting an open-source model on VMs? → Managed compute
Want a discount on committed usage?  → Prepaid commitment / reservations
```

### Build / Buy / Extend?
```
Prebuilt agent solves it?                → BUY (agent store)
Need org data + simple customization?    → EXTEND (declarative agent + Graph connector)
Need own model / orchestration / channel?→ BUILD (custom engine agent OR Microsoft Foundry app)
```

### Researcher vs Analyst?
```
"Multi-step research, web + work + connected agents, structured report"
   → RESEARCHER (up to 10 connected agents)

"Analyze data in a file (Excel/CSV), create charts, run Python"
   → ANALYST (sandboxed Python)
```

---

## 3. Easy-to-Confuse Pairs

| Pair | Distinguishing fact |
|---|---|
| **Copilot Chat** vs **Copilot add-on** | Chat = free w/ M365, **web-grounded**. Add-on = paid, **work-grounded** via Graph + embedded in apps. |
| **Copilot Studio** vs **Microsoft Foundry** | Studio = **low-code** for business makers. Foundry = **pro-code** SDK / portal for full custom AI. |
| **Declarative agent** vs **Custom engine agent** | Declarative = instructions + knowledge + actions, no code. Custom engine = developer-built, full LLM/orchestration control (Teams Toolkit). |
| **Pretrained** vs **Fine-tuned** | Pretrained = general, cheaper, faster. Fine-tuned = domain-adapted, higher cost, governance needed. |
| **Grounding** vs **Fine-tuning** | Grounding (RAG) = give it data at runtime. Fine-tuning = bake new behavior into model weights. |
| **Models sold directly by Azure** vs **Partners & community** | Azure-direct = **1st-party SLA + RAI vetted**. Partners = **provider-supported**. |
| **Retrieval API** vs **Search API** vs **Interaction Export API** | Retrieval = fetch M365 content for your app (ACL-aware). Search = hybrid search on OneDrive (preview). Export = compliance archive of Copilot chats. |
| **PTU** vs **PAYG** vs **Batch** | PTU = predictable real-time. PAYG = variable. Batch = latency-tolerant + cheap. |
| **SAM** vs **RSS** vs **Purview** | SAM = SharePoint admin tooling. RSS = restrict Copilot's SharePoint scope. Purview = labels / DLP / DSPM for AI. |

---

## 4. Keyword → Answer Cheats

When a question contains the keyword on the left, the answer almost always involves the right:

| Keyword in stem | Likely answer |
|---|---|
| "**hallucinations**" / "**up-to-date authoritative**" / "**citations**" | **RAG / Grounding** |
| "**oversharing**" / "**too much SharePoint**" | **SAM + Restricted SharePoint Search + Purview labels** |
| "**Jira / ServiceNow / Confluence + Copilot**" | **Microsoft Graph connectors** |
| "**copyright defense**" / "**IP indemnification**" | **Copilot Copyright Commitment** |
| "**not used to train foundation models**" | **Enterprise Data Protection** |
| "**low-code agent over SharePoint KB**" | **Microsoft Copilot Studio** |
| "**compliance archive of Copilot chats**" | **Interaction Export API** |
| "**securely retrieve M365 content for my app**" | **Retrieval API** |
| "**vector / hybrid search for RAG**" | **Azure AI Search** |
| "**hate / sexual / jailbreak / protected material**" | **Azure AI Content Safety** |
| "**OCR / image analysis**" | **Azure Vision** |
| "**form / invoice / document extraction**" | **Azure Document Intelligence** |
| "**predictive maintenance / churn / forecasting**" | **Traditional ML (not GenAI)** |
| "**small / edge / low-cost model**" | **Phi (SLM)** |
| "**deep multi-step research over web + work**" | **Researcher agent** |
| "**analyze CSV / Excel / charts / Python**" | **Analyst agent** |
| "**predictable real-time low latency**" | **Provisioned Throughput Units (PTU)** |
| "**latency-tolerant cost-optimized**" | **Batch** |
| "**cross-functional steering for AI strategy**" | **AI Council** |
| "**peer-led training / change agents**" | **AI Champions program** |
| "**continuously assess data risks from GenAI**" | **Purview DSPM for AI** |
| "**measure Copilot ROI / usage**" | **Copilot Analytics / Copilot Control System** |
| "**publish capabilities, limits, intended use**" | **Transparency note** |

---

## 5. Numbers Worth Memorizing

| Number | What it is |
|---|---|
| **6** | Responsible AI principles |
| **4** | NIST RMF / RAI lifecycle stages (Govern, Map, Measure, Manage) |
| **10** | Max **connected agents** in Researcher |
| **5** | Max files PowerPoint Copilot can reference |
| **30 days** | Teams chat summarization window |
| **1,400+** | Copilot Studio connectors |
| **1,900+** | Models in Foundry catalog |
| **700 / 1000** | AB-731 passing score |
| **~4 chars / 0.75 word** | One token (approx.) |
| **Annually** | Certification renewal cadence |

---

## 6. Scenario Reading Tactics

1. **Underline the persona** ("a low-code business user", "a developer", "a finance team"). It usually telegraphs the answer (Copilot Studio vs Foundry; add-on vs PAYG).
2. **Spot the constraint** — "predictable", "variable", "real-time", "latency-tolerant", "edge". Each constraint maps to one billing/model option.
3. **People > Tech for adoption questions.** When in doubt, answers about **executive sponsor, AI Council, champions, training, KPIs** beat "buy more licenses" or "install more software".
4. **Eliminate distractors with absolutes.** Options containing "always", "never", "eliminates the need for governance", or "replaces all" are almost always wrong.
5. **Watch for "two correct" multi-select.** Often the two are *Microsoft RAI principles* + *NIST AI RMF*, or *PAYG* + *PTU*, or *Researcher* + *Analyst*.
6. **"Respects ACLs and sensitivity labels"** is a tell for **Microsoft Graph / Retrieval API / RAG via Graph**.
7. **"First-party Microsoft SLA / RAI vetted"** = **Models sold directly by Azure**. **"Provider-supported"** = **Partners & community**.

---

## 7. Common Traps (Don't Fall For These)

- ❌ Choosing **fine-tuning** when the scenario only needs **current data** → that's **RAG**, not fine-tuning.
- ❌ Picking **Copilot add-on** for an occasional/external user → that's **Chat + PAYG**.
- ❌ Picking **Foundry** for a low-code business maker → that's **Copilot Studio**.
- ❌ Picking **Custom engine agent** when a **declarative agent** suffices → exam favors the lighter option.
- ❌ Picking **traditional ML** for content drafting (and vice versa: picking **GenAI** for forecasting).
- ❌ Forgetting that **Researcher + Analyst** are core Copilot features, **not** governed by agent settings.
- ❌ Confusing **PTU** ("predictable, real-time") with **Prepaid commitment** (a discount mechanism, not a deployment type).
- ❌ Assuming Copilot Chat has **no** enterprise protection — it includes **Enterprise Data Protection**.
- ❌ Choosing "disable" or "remove" answers for security questions — exam prefers **layered defense** (Content Safety + Purview + Entra ID + RAI guardrails).

---

## 8. 7-Day Study Sprint

| Day | Focus |
|---|---|
| **1** | Domain 1 — GenAI fundamentals, tokens, RAG, prompt engineering, ML lifecycle |
| **2** | Domain 2 — M365 Copilot family, license types, Researcher vs Analyst |
| **3** | Domain 2 — Copilot Studio, Build/Buy/Extend, Graph + connectors, Copilot APIs |
| **4** | Domain 2 — Microsoft Foundry, model catalog, Foundry Tools, Azure AI billing |
| **5** | Domain 3 — Responsible AI principles, governance, Office of Responsible AI |
| **6** | Domain 3 — Adoption (Council, Champions, KPIs), Purview, SAM/RSS, cost mgmt |
| **7** | Practice questions + cheat sheet + sandbox at https://aka.ms/examdemo |

---

## 9. Day-Before & Exam-Day Tips

- ✅ Re-read the **6 RAI principles** and **4 RAI lifecycle stages** out loud.
- ✅ Re-do the **license decision tree** and the **billing decision tree** from memory.
- ✅ Skim the **"Keyword → Answer"** table once — it covers a lot of ground fast.
- ✅ Get **8+ hours sleep**; bring ID; arrive / log in **15 min early**.
- ✅ For online proctored: clear desk, single monitor, stable internet, quiet room.
- ✅ Non-native English speakers: **request +30 min** before booking.
- ✅ During the exam: **flag and move on** when stuck — case studies often clue you in for earlier questions.
- ✅ Use the **review screen**; you usually have time to revisit flagged items.
- ✅ Trust your first instinct unless you find direct evidence to change it.

---

## 10. Final Frame

> **Domain 1 + 2 = ~75 % of the exam.** Spend most prep time there.  
> **Domain 3** is where governance, licensing, and adoption questions live — short but high-yield.  
> When two answers feel right, pick the one that is **safer, more responsible, and more aligned with the customer's stated constraint.**
