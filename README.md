# MedInsight Agent 🧬
> An AI-powered research assistant that generates a clinical and commercial landscape brief for any disease area — combining real-world evidence, published literature, clinical trial data, and market context in one place.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## What It Does

You give it a disease area. It gives you a structured intelligence brief.

MedInsight Agent orchestrates four specialized AI tools — each grounded in publicly available datasets — to answer questions that would otherwise require hours of manual research:

- **Real-World Evidence (RWE):** Who are the patients? What treatments are they on, and how long do they stay on them?
- **Literature Mining:** What does the published evidence say? Which endpoints are most commonly studied?
- **Clinical Trial Landscape:** What trials are active or completed? What eligibility patterns emerge across them?
- **Market Context:** How large is the addressable population? Where are the gaps?

**Example query:** `"Give me a landscape brief on Type 2 Diabetes"`

**Example output:** A structured report covering patient demographics and treatment patterns from EHR data, a summary of recent PubMed literature, active trial counts by phase with common eligibility criteria, and a patient funnel model — all generated in under 60 seconds.

## Demo

> 📹 [Watch the 2-minute demo](#) *(link coming soon)*

![Demo screenshot placeholder](docs/assets/demo_screenshot.png)

## Architecture

```
User Query
    │
    ▼
┌─────────────────────────────┐
│     Orchestrating Agent     │  ← Claude API (tool use)
│   (LangChain / Claude API)  │
└──────────┬──────────────────┘
           │  routes to
    ┌──────┴────────────────────────────┐
    │                                   │
    ▼                                   ▼
┌─────────────┐              ┌──────────────────────┐
│  NLP Tools  │              │    RWE Analytics     │
│  ─────────  │              │    ─────────────     │
│ • PubMed    │              │ • Cohort definition  │
│   search +  │              │ • Treatment patterns │
│   summarize │              │ • Outcome summaries  │
│ • Entity    │              │                      │
│   extraction│              │ Data: MIMIC-IV /     │
│             │              │       Synthea        │
│ Data: NCBI  │              └──────────────────────┘
│  E-utilities│
└─────────────┘
    ┌──────────────────────────────────┐
    │                                  │
    ▼                                  ▼
┌───────────────────┐      ┌────────────────────────┐
│  Trial Landscape  │      │   Market & Forecasting │
│  ───────────────  │      │   ──────────────────── │
│ • Trial search    │      │ • Patient funnel model │
│   by condition,   │      │ • Market sizing        │
│   phase, status   │      │ • Approval timelines   │
│ • Eligibility     │      │                        │
│   pattern mining  │      │ Data: FDA, CDC WONDER, │
│ • Feasibility     │      │       US Census        │
│   against RWE     │      └────────────────────────┘
│                   │
│ Data:             │
│  ClinicalTrials   │
│  .gov             │
└───────────────────┘
           │
           ▼
    Streamlit App
  (structured brief UI)
```

## Data Sources

All datasets used are free and publicly available. No proprietary data required.

| Module                   | Dataset | Access |
|--------------------------|---------|--------|
| RWE Analytics            | [MIMIC-IV](https://physionet.org/content/mimiciv/3.1/) (de-identified ICU EHR) | Free, requires credentialing (~1–2 weeks) |
| RWE Analytics (fallback) | [Synthea](https://synthetichealth.github.io/synthea/) (synthetic EHR) | Fully open, no sign-up |
| NLP / Literature         | [PubMed](https://pubmed.ncbi.nlm.nih.gov/) via NCBI E-utilities API | Free, API key optional |
| Trial Landscape          | [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/api) full dataset | Free bulk download + API |
| Market / Forecasting     | [FDA Drug Approvals](https://open.fda.gov/) | Free API |
| Market / Forecasting     | [CDC WONDER](https://wonder.cdc.gov/) disease burden | Free |
| Market / Forecasting     | [US Census Bureau](https://www.census.gov/data/developers/data-sets.html) | Free API |

> **Note on MIMIC-IV:** Access requires completing a short CITI training course and signing a data use agreement. We recommend starting this process in week 1. Synthea can be used as a drop-in replacement for development and demonstration purposes.

## Getting Started

### Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/) (free tier available)
- An [NCBI API key](https://www.ncbi.nlm.nih.gov/account/) (free, increases rate limits)

### Installation

```bash
# Clone the repo
git clone https://github.com/your-org/medinsight-agent.git
cd medinsight-agent

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Add your API keys to .env
```

### Run the App

```bash
streamlit run app/main.py
```

Or run the agent directly from the command line:

```bash
python -m agents.run --query "Type 2 Diabetes" --output brief
```

## Project Structure

```
medinsight-agent/
│
├── agents/                  # Orchestration logic
│   ├── orchestrator.py      # Main agent loop + tool routing
│   └── prompts.py           # System prompts and tool definitions
│
├── tools/                   # One file per capability
│   ├── pubmed.py            # Literature search + summarization
│   ├── clinicaltrials.py    # Trial search + eligibility mining
│   ├── rwe_analytics.py     # Cohort + treatment pattern tools
│   └── market.py            # Patient funnel + market sizing
│
├── data/                    # Data loading and preprocessing
│   ├── loaders/
│   └── processed/           # gitignored; see data/README.md
│
├── app/                     # Streamlit front-end
│   ├── main.py
│   └── components/
│
├── notebooks/               # Exploratory analysis (not production code)
│   ├── 01_clinicaltrials_eda.ipynb
│   ├── 02_mimic_cohort_exploration.ipynb
│   └── 03_market_sizing_model.ipynb
│
├── eval/                    # Evaluation harness
│   ├── golden_queries.json  # Example queries + expected output structure
│   └── run_eval.py
│
├── docs/                    # Architecture diagrams, assets
│
├── .env.example
├── requirements.txt
├── CONTRIBUTIONS.md
└── README.md
```

## Evaluation

We maintain a set of golden queries with expected output structures to track quality across development. To run:

```bash
python eval/run_eval.py
```

Example golden queries are in `eval/golden_queries.json`. We evaluate on: tool routing accuracy, citation presence, appropriate uncertainty flagging, and structured output completeness.

## Limitations and Responsible Use

This tool is a **research and portfolio demonstration project**, not a validated clinical or commercial decision-support system. Specifically:

- RWE analyses do not control for confounding and should not be used for clinical inference
- Market sizing models use simplified patient-funnel assumptions
- Literature summaries may miss recent publications and should not substitute for a systematic review
- The agent will flag when a query falls outside its supported scope

## Team

Built as part of a summer mentorship project.

| Name | Role | LinkedIn |
|---|---|---|
| [Mentor Name] | Project Lead & Mentor | [link] |
| [Mentee 1] | CS Undergrad — Agent & NLP | [link] |
| [Mentee 2] | DS Undergrad — Analytics & Modeling | [link] |

## Roadmap

- [ ] MIMIC-IV integration (pending credentialing)
- [ ] Expanded entity extraction with BioBERT
- [ ] PDF protocol upload support
- [ ] Exportable brief as PDF report
- [ ] Evaluation dashboard in Streamlit

## License

MIT License. See `LICENSE` for details.

Data sources carry their own terms — see `data/README.md` for per-source licensing notes.
