# AI agent for healthcare analytics and market forecasting

**Created:** 6/9/2026 14:23:36  
**Updated:** 6/9/2026 16:31:30  
**Exported:** 6/9/2026 18:38:52  
**Link:** [https://claude.ai/chat/43b96121-afe1-4f69-9c38-26b2a95730ac](https://claude.ai/chat/43b96121-afe1-4f69-9c38-26b2a95730ac)  

## User:

> 6/9/2026 14:23:36

Help me develop a 8-10 week project plan creating an AI agent to assist in the areas of: Real-World Evidence Data Analytics, Text Mining and Natural Language Processing (NLP), Market Analysis and Forecasting, Clinical Trial Design and Analysis

## Assistant:

> 6/9/2026 14:24:16

> Architected phased AI agent plan with structured assumptions and deliverables.
>
> - I'm thinking through how to structure this response—the user is asking for a substantial 8-10 week project plan for an AI agent with multiple components, which calls for a conversational, prose-based format rather than a rigid document structure.
>   
>   I should deliver a solid plan with clear phases and stated assumptions upfront, then offer to adjust based on their specific team size and whether they're building a prototype or production system. I'm sketching out a 10-week breakdown starting with discovery and foundation work in the first two weeks, then moving into architecture decisions, data pipeline setup, and iterative development of the core agent components.
> - **Done**

Here's a phased 10-week plan. I'm assuming a small team (2–4 people: a lead, an ML/data engineer, and access to a clinical/commercial SME), a prototype-to-pilot goal rather than a validated production system, and an LLM-based agent architecture with specialized tools per domain rather than four separate models. If any of those assumptions are off, tell me and I'll rework it.

## Phase 1 — Discovery & Foundation (Weeks 1–2)

The biggest risk in a project like this is building four shallow capabilities instead of one useful agent, so this phase is about ruthless scoping. For each of the four domains, define 2–3 concrete user stories (e.g., "given a claims dataset, summarize treatment patterns and persistence for drug X" rather than "do RWE analytics"). Inventory your data assets: claims/EHR access for RWE, literature and regulatory text corpora for NLP, sales/epidemiology data for forecasting, and trial protocols or ClinicalTrials.gov data for trial design. This is also when you do your compliance review — HIPAA/GDPR exposure, data use agreements, and whether any output could be construed as making clinical or regulatory claims.

Deliverables: scoped use-case document, data access confirmed, architecture decision (single orchestrating agent with domain tools is usually right here), success metrics defined per use case.

## Phase 2 — Core Infrastructure (Weeks 2–4)

Build the skeleton everything else hangs on: data ingestion pipelines for your structured (claims, sales) and unstructured (literature, protocols) sources; the agent orchestration layer (LangGraph, Claude with tool use, or similar) with a tool registry; retrieval infrastructure (vector store + structured query tools); and critically, an evaluation harness from day one — a set of golden questions per domain with expected answers, so you can measure regression as you build.

Deliverables: working agent shell that can route queries, ingest data, and call at least one dummy tool end-to-end.

## Phase 3 — NLP/Text Mining + RWE Analytics (Weeks 4–6)

Build these two first because they're synergistic — NLP extraction (entity recognition for drugs, indications, endpoints; literature summarization; protocol parsing) feeds directly into RWE work. On the RWE side, build tools for cohort definition, descriptive analytics (treatment patterns, adherence, outcomes), and basic comparative analyses with appropriate caveats about confounding. Give the agent the ability to generate and execute analysis code against your datasets rather than trying to pre-build every analysis.

Deliverables: agent can answer your golden questions for these two domains against real data; SME review session at end of week 6.

## Phase 4 — Market Analysis/Forecasting + Trial Design (Weeks 6–8)

Market analysis tools: epidemiology-based market sizing, competitor pipeline monitoring (this pairs well with the NLP capability you just built), and forecasting models — start with patient-flow or time-series baselines the agent can parameterize, not bespoke models per query. Trial design support: sample size/power calculations, endpoint selection informed by precedent trials, eligibility criteria benchmarking against ClinicalTrials.gov, and feasibility assessment using your RWE data (a genuinely high-value cross-domain workflow: "how many patients in our data would meet these criteria?").

Deliverables: all four domains functional; cross-domain workflows demonstrated.

## Phase 5 — Integration, Evaluation & Validation (Weeks 8–9)

Run the full evaluation suite and fix the worst failures. Have SMEs stress-test with realistic queries and adversarial ones (ambiguous questions, requests outside scope, questions where the honest answer is "the data can't support that"). Hallucination and overconfidence are your main risks in this domain — add guardrails that force the agent to cite sources, show its analysis code, and flag statistical limitations. Tighten the UX (chat interface, notebook integration, or Slack — whatever fits your users).

## Phase 6 — Pilot & Handoff (Weeks 9–10)

Run a structured pilot with 5–10 real users on real questions, capture feedback systematically, and write documentation: capability boundaries (what it should not be trusted for is as important as what it can do), data refresh procedures, and a prioritized roadmap for what comes next (often: deeper statistical methods for RWE, validated forecasting, regulatory-grade outputs).

A few cross-cutting points worth flagging: budget roughly 20% of total effort for the evaluation harness and validation — in pharma-adjacent work, an agent that's confidently wrong is worse than no agent. Sequence risk lives in data access, so confirm DUAs and credentials in week 1, not week 4. And keep a running "out of scope" list; the temptation to expand each domain will be constant.

What's your team size and intended end state (internal prototype vs. something headed toward production)? I can adjust the depth and sequencing accordingly.

## User:

> 6/9/2026 16:25:56

This is for a unpaid summer internship where I am mentoring 2 mentees (computer science  and data science undergrads). We want to use free public datasets and the deliverable is a public GitHub repo to showcase to employers.

## Assistant:

> 6/9/2026 16:26:35

That changes the framing significantly — this is a portfolio-building project, not an enterprise build. The priorities shift to: clean, readable code that impresses technical recruiters, demonstrated breadth across a compelling domain, and a repo that tells a story. Let me rebuild the plan accordingly.

## Guiding Principles for This Context

**Scope ruthlessly.** Two undergrads, 8–10 weeks, unpaid — you're not building production software. You're building something that *looks impressive and works end-to-end on a focused problem.* One polished demo beats four half-finished modules every time.

**Public datasets first.** The good news is this domain has excellent free data. Here's what I'd anchor to:

- **RWE:** MIMIC-IV (ICU clinical data, free with credentialing) or the CMS Medicare claims public use files
- **NLP/Text Mining:** PubMed abstracts via the NCBI E-utilities API, ClinicalTrials.gov full dataset (free download)
- **Market/Forecasting:** IQVIA OpenData isn't free, but FDA drug approval data + CDC disease burden data + Census demographics gets you surprisingly far
- **Trial Design:** ClinicalTrials.gov (250k+ trials, structured XML/JSON) — this is your richest free source

---

## Revised 10-Week Plan

### Weeks 1–2 — Setup, Learning, and Scoping

Don't start coding. Start with alignment.

**Week 1 goals:**
- Get everyone on the same stack (Python, LangChain or direct Anthropic API, a shared GitHub org with branch protection and PR templates set up *from day one*)
- Each mentee picks one paper to present: one on LLM agents, one on a domain application (clinical NLP, RWE, etc.)
- Collectively choose **one anchor use case** that touches all four domains — e.g., *"Given a disease area (say, Type 2 Diabetes), help a researcher understand the patient landscape, relevant trials, published evidence, and market context"* — this becomes your demo story

**Week 2 goals:**
- Data access confirmed and loaded (ClinicalTrials.gov + PubMed are your week-1 quick wins; MIMIC requires credentialing so start that application immediately — it takes 1–2 weeks)
- Basic repo structure committed: `data/`, `agents/`, `tools/`, `notebooks/`, `eval/`, `docs/`
- Each person has a "hello world" working: one API call, one dataset loaded, one notebook

---

### Weeks 3–4 — Core Agent + NLP Tools

Build the foundation. This is the CS undergrad's primary sandbox.

- Implement the orchestrating agent with tool-use (Claude API with tool definitions works well and is free-tier accessible)
- **Tool 1:** PubMed literature search + summarization — query by disease/drug, return structured summaries with citation
- **Tool 2:** ClinicalTrials.gov search — filter by condition, phase, status, extract eligibility criteria
- Basic entity extraction: drugs, diseases, endpoints from abstract text (use a fine-tuned BioBERT from HuggingFace — `dmis-lab/biobert-base-cased-v1.2` is free)

**DS undergrad:** start EDA notebooks on ClinicalTrials.gov — trial duration by phase, dropout rates, common eligibility patterns. These become the "data insights" layer.

---

### Weeks 5–6 — RWE + Trial Design Modules

This is where the data science undergrad leads.

- With MIMIC-IV (if credentialed) or a synthetic EHR alternative like **Synthea** (fully open, no credentialing): build cohort definition tools, treatment pattern summaries, basic outcome comparisons
- Trial feasibility tool: *"How many patients in our dataset plausibly meet these eligibility criteria?"* — cross-referencing RWE data with ClinicalTrials.gov criteria is genuinely impressive and novel-looking
- Statistical guardrails matter here for the portfolio — show you understand confounding, add confidence intervals, note limitations. Recruiters in pharma/biotech will notice this

---

### Weeks 7–8 — Market Analysis + Forecasting Module

Lighter on data but high visual impact for the portfolio.

- FDA approval timelines + disease prevalence (CDC WONDER database, free) + Census data = a surprisingly functional market sizing tool
- Patient funnel model: diagnosed → treated → on-drug, parameterized by disease area — the agent can walk a user through assumptions
- Visualizations here matter a lot — Plotly or a simple Streamlit front-end makes this demo well

---

### Weeks 8–9 — Integration + Demo App

This is what employers actually look at.

- Wire everything into a single Streamlit or Gradio app: user types a disease area, the agent runs across all four tools, returns a structured "landscape brief"
- Record a **2–3 minute demo video** — this is non-negotiable for a GitHub portfolio project
- Write a `README.md` that would make a recruiter stop scrolling: architecture diagram, example outputs, clear "what it does / what it doesn't do," and one-command setup

---

### Week 10 — Polish, Documentation, and Reflection

- Each mentee writes a `CONTRIBUTIONS.md` or blog post (dev.to or Medium, linked from the repo) — this amplifies the portfolio impact enormously
- Docstrings, type hints, a working `requirements.txt` or `pyproject.toml` — the small stuff signals professionalism
- Add an `eval/` folder with example queries and expected outputs — shows you thought about reliability
- Archive any exploratory notebooks cleanly under `notebooks/` so the main codebase stays clean

---

## Role Allocation Suggestion

| Week Range | CS Undergrad | DS Undergrad | You (Mentor) |
|---|---|---|---|
| 1–2 | Repo setup, API integration | Dataset EDA, Synthea setup | Architecture decisions, unblocking |
| 3–4 | Agent + NLP tools | Trial data analysis | Code review, design feedback |
| 5–6 | RWE tool integration | Cohort/statistical modeling | Cross-domain workflow design |
| 7–8 | Streamlit app shell | Forecasting + market model | Integration guidance |
| 9–10 | Polish + README | Notebooks + blog post | Final review, LinkedIn amplification |

---

## One Strong Recommendation

Resist the urge to make it a general-purpose agent. The most impressive portfolio projects have a **specific, demonstrable workflow** — *"You tell it a disease, it produces a 1-page intelligence brief using four AI-powered tools"* — that's a concrete story. Breadth is shown through the four modules; focus is shown through the unified use case. That combination is what gets the repo starred and the mentees interviews.

Want me to draft the GitHub repo structure and a starter `README.md`?

## User:

> 6/9/2026 16:30:25

Just draft the starter README.md

## Assistant:

> 6/9/2026 16:31:30

> Viewed file
>
> - Check for relevant skills
> - **Done**

That skill is for UI design — not relevant here. Let me write the README directly.

> Created file, presented file
>
> - Starter README.md for the AI agent GitHub portfolio project
> - Presenting file(s)...
> - **Done**

A few things worth noting about the choices made here:

**"MedInsight Agent"** is a placeholder — rename it to whatever your team lands on, but I'd encourage picking something real before the repo goes public. A named project reads more seriously than `ai-pharma-agent`.

**The architecture diagram** uses ASCII art rather than an image file, so it renders correctly on GitHub without any assets committed. Once you have a real diagram, swap it in under `docs/assets/`.

**The Limitations section** is deliberate. Pharma/biotech recruiters and technical reviewers will look for this — its absence signals naivety, its presence signals maturity.

**Three things to customize before publishing:**
1. The demo screenshot/video link (add this in week 9)
2. Team names and LinkedIn URLs
3. The project name in the badges and title

Want me to also draft the `CONTRIBUTIONS.md` template or the `data/README.md` with per-source licensing notes?

> File: [/mnt/user-data/outputs/README.md](https://claude.ai/api/organizations/e83fcade-7e8b-462d-b268-ea31c5b106d9/conversations/43b96121-afe1-4f69-9c38-26b2a95730ac/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2FREADME.md)

Powered by Claude Exporter (https://www.ai-chat-exporter.net)
