# AI Assistant for Investment: Agri-Tech Company Screening

An AI-assisted screening tool for investment analysts. It ingests a mixed corpus of company factsheets, sector reports, news digests, and financial and funding tables. On top of that corpus it builds a local **RAG (Retrieval-Augmented Generation)** index, then uses it to **score, monitor and document** agri-tech companies from a single Streamlit app.

> Built as a business case for an AI internship. The dataset is synthetic and covers six fictional agri-tech companies.

---

## Features

| View | What it does |
|---|---|
| **Company Scoring Dashboard** | Ranks every company with a 0–100 composite score (Financial, Technology, Market, ESG) and a `PRIORITY` / `WATCH` / `LOW` flag |
| **Analyst Chat** | Answers questions using only the retrieved source chunks and always shows its sources. Uses OpenAI when a key is set, with a local extractive fallback otherwise |
| **Monitoring Alerts** | Rule-based alerts (runway, revenue decline, ESG, governance, fundraising, M&A), each backed by an evidence excerpt and a recommended action |
| **Company Notes** | Auto-generated structured Markdown investment notes, one per company |

**Key design principles**

- **Grounded:** answers are constrained to retrieved documents, and an explicit "insufficient corpus" response is returned when retrieval is weak.
- **Runs offline:** retrieval is local, and the app works fully without an API key.
- **Reproducible:** scoring is deterministic and computed from raw data, not copied analyst flags.

---

## Architecture

```mermaid
flowchart LR
    A[TXT factsheets / reports / news<br/>CSV financials / funding] --> B[ingestion.py<br/>chunking + metadata]
    B --> C[rag.py<br/>MiniLM + FAISS<br/>or TF-IDF fallback]
    A --> D[scoring.py<br/>0–100 composite score]
    C --> E[monitoring.py<br/>alert rules + evidence]
    C --> F[notes.py<br/>company notes]
    D --> E
    D --> F
    C --> G[Analyst Chat<br/>OpenAI or extractive]
    D & E & F & G --> H[app.py<br/>Streamlit UI]
```

| Module | Role |
|---|---|
| `src/ingestion.py` | Loads TXT and CSV sources, chunks text (900 chars, 180 overlap), turns CSV rows into text chunks, and attaches metadata (file, document type, company, date, chunk id) |
| `src/rag.py` | Local vector index using `all-MiniLM-L6-v2` embeddings with FAISS, falling back to scikit-learn TF-IDF. Company-aware retrieval and LLM / extractive answering |
| `src/scoring.py` | Deterministic 4 × 25-point scoring |
| `src/monitoring.py` | Alert rules plus supporting-evidence retrieval |
| `src/notes.py` | Markdown company note generation |
| `src/bootstrap.py` | Assembles the index, scores, alerts and notes |
| `app.py` | Streamlit interface (4 views) |
| `generate_outputs.py` | Batch export of every output to `outputs/` |

---

## Tech Stack

Python · Streamlit · sentence-transformers · FAISS · scikit-learn · OpenAI Responses API · pandas · python-dotenv

---

## Getting Started

### 1. Install

```bash
git clone https://github.com/i710M3D/AI-Assistant-for-Investment.git
cd AI-Assistant-for-Investment/agri_screening_ai_app

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

`sentence-transformers` and FAISS are optional. If they are unavailable, or the embedding model isn't cached locally, the app switches to TF-IDF retrieval automatically.

### 2. Add the dataset

The business-case dataset is **not included** in this repository. Place it under `agri_screening_ai_app/data/dataset/` with this layout:

```
data/dataset/
├── companies/      # <company_slug>_factsheet.txt
├── reports/        # sector reports (.txt)
├── news/           # news digests (.txt)
└── market_data/
    ├── companies_financials_2023_2025.csv
    └── funding_rounds.csv
```

### 3. (Optional) Enable OpenAI answers

Create `agri_screening_ai_app/.env`:

```bash
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-4o-mini
```

Without a key, or if the API call fails, the chat uses the local extractive fallback and still cites its sources.

### 4. Run

```bash
streamlit run app.py
```

To export every output without the UI:

```bash
python generate_outputs.py
```

This writes `outputs/company_scores.csv`, `outputs/monitoring_alerts.csv`, `outputs/sample_rag_answers.md` and one Markdown note per company.

---

## Scoring Model

Each company gets a **0–100 composite score** made of four 25-point dimensions:

| Dimension | Signals |
|---|---|
| **Financial** | Revenue CAGR 2023–25 (35%), gross margin (25%), runway months (25%), burn efficiency (15%) |
| **Technology** | Patents / IP, differentiation, data moat, integrations, validated performance claims |
| **Market** | TAM and tailwinds, revenue scale, geographic footprint, competitive position, partnerships |
| **ESG** | Factsheet ESG baseline, adjusted for verification, certification and governance weaknesses found in the corpus |

**Flags:** `PRIORITY` ≥ 70 · `WATCH` 50–69 · `LOW` < 50

## Alert Rules

| Alert | Trigger |
|---|---|
| `RUNWAY_CRITICAL` | Runway < 12 months |
| `REVENUE_DECLINE` | Latest revenue growth < 0 |
| `ESG_ALERT` | ESG score < 15/25 |
| `GOVERNANCE_FLAG` | CEO/CFO departure, vacancy or key-person risk in text |
| `FUNDRAISE_ACTIVE` | Active or planned Series A/B/C detected |
| `STRATEGIC_EXIT` | M&A, acquisition talks or strategic sale detected |
| `SCORE_PRIORITY` | Composite score ≥ 70 |

Each alert includes the trigger value, source file, evidence excerpt and a recommended action.

---

## Project Structure

```
AI-Assistant-for-Investment/
└── agri_screening_ai_app/
    ├── app.py
    ├── generate_outputs.py
    ├── requirements.txt
    ├── README.md          # detailed technical notes
    └── src/
        ├── ingestion.py
        ├── rag.py
        ├── scoring.py
        ├── monitoring.py
        ├── notes.py
        └── bootstrap.py
```

---

## Limitations & Next Steps

**Current limitations**

- Answer quality depends on retrieval, and citations point to chunks rather than individual paragraphs.
- Some scoring features are keyword-based because the dataset is small and semi-structured.
- The index is rebuilt in memory at startup, with no persisted vector store.

**Planned improvements**

- Persistent vector store with incremental ingestion.
- Typed LLM extraction with validation tests to replace the keyword features.
- Analyst feedback loop for score overrides and alert resolution.
- Paragraph-level source highlighting.

---

<p align="center">Made by ClosedAI</p>
