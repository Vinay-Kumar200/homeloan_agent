# Home Loan Eligibility & Subsidy Assistant

A modular Python web application built to help **first-time home buyers in Tier-2 Indian cities** and **retail branch sales executives** evaluate home loan eligibility across configurable lenders, compute FOIR and reducing-balance EMI breakdowns, check state & central housing subsidies by PIN code and category, extract payslip PDFs/text in memory, simulate co-applicant eligibility, and download a branded PDF readiness certificate.

> **Indicative Eligibility Notice:** Lender rules (`data/lender_rules.json`) and housing subsidy rules (`data/subsidy_database.json`) are configurable policy tables. Calculated eligibility is indicative only and does not constitute loan sanction, financial advice, or confirmation of official government subsidy approval.

---

## Key Features

- **Standard Web App (`app.py`) + Optional Streamlit UI (`streamlit_app.py`):** Runs out of the box as a clean Starlette + Uvicorn web application at `http://localhost:8000` and deploys directly on Vercel via `app:app` (with `streamlit_app.py` also included as an optional Streamlit interface).
- **Dual User Roles:** Switch between **Prospective Home Loan Applicant** and **Retail Branch Sales Executive** views.
- **In-Memory Payslip PDF & Text Extraction:** Extracts monthly net salary, existing EMI obligations, requested loan amount, employment type, city, and PIN code from uploaded PDFs (`pdfplumber` / `pypdf`) or pasted text—never persisting uploaded documents to disk—and flags missing or ambiguous fields for explicit confirmation.
- **FOIR & Reducing-Balance EMI Engine:** Computes FOIR, maximum allowable monthly EMI, reducing-balance EMI, Month-1 principal vs. interest split, total interest payable, eligible loan range across lenders, and tenure sensitivity.
- **All-India PIN Code & State Subsidy Lookup:** Resolves any valid 6-digit Indian PIN code (`100000`–`899999`) to its state and checks state/central housing subsidy schemes, reporting matched conditions, missing details, required documents, and non-match reasons.
- **Co-Applicant Analysis & Suggested Income Combinations:** Compares before/after borrowing capacity across lenders (respecting each lender's `allows_coapplicant` policy) and suggests co-applicant income/EMI combinations when the primary applicant falls short.
- **Branded Downloadable PDF Readiness Certificate:** Generates a multi-section, page-numbered ReportLab PDF (`Home Loan Eligibility & Readiness Report`) directly from `/api/report.pdf`.
- **Live Policy & Rules Manager:** Edit existing lender underwriting rules, add new lenders, and update state housing subsidy rules directly from the browser.

---

## Project Structure

```text
home_loan_assistant/
├── app.py                      # Primary Starlette + Uvicorn ASGI web app (Vercel & localhost:8000)
├── streamlit_app.py            # Optional Streamlit dashboard interface
├── pyproject.toml              # Vercel Python ASGI entrypoint & web runtime dependencies
├── .env.example                # Optional runtime & Vercel CI/CD environment variable template
├── .gitignore                  # Excludes .venv, caches, and local env files from git
├── requirements.txt            # Lightweight web runtime & test dependencies (Vercel-safe)
├── README.md                   # Project documentation and setup guide
├── .streamlit/
│   └── config.toml             # Theme configuration for Streamlit
├── templates/
│   └── index.html              # Single-page HTML dashboard UI
├── static/
│   ├── styles.css              # Navy-blue and white banking theme styles
│   └── app.js                  # Frontend logic, API integration, and SVG charts
├── data/
│   ├── lender_rules.json       # Configurable lender eligibility & FOIR rules
│   └── subsidy_database.json   # Configurable state/central subsidy schemes & Tier-2 city directory
├── services/
│   ├── __init__.py
│   ├── eligibility_engine.py   # Rule-based lender evaluation, loan range & scorecard summary
│   ├── emi_calculator.py       # FOIR, reducing-balance EMI, inverse principal & Month-1 split
│   ├── subsidy_engine.py       # All-India PIN-to-state inference & subsidy matching engine
│   ├── document_parser.py      # In-memory PDF & payslip text extraction with ambiguity detection
│   ├── coapplicant_engine.py   # Co-applicant before/after analysis & income combination suggestions
│   └── pdf_generator.py        # ReportLab PDF readiness certificate generator
├── utils/
│   ├── __init__.py
│   ├── validators.py           # Applicant input validation & Indian 6-digit PIN checks
│   └── formatting.py           # Indian Rupee (₹) and percentage formatting helpers
└── tests/
    ├── __init__.py
    ├── test_emi.py             # EMI, inverse principal & FOIR tests
    ├── test_eligibility.py     # Lender rules, co-applicant & validation tests
    ├── test_subsidy.py         # PIN inference & subsidy matching tests
    ├── test_parsers_and_pdf.py # Payslip parser & ReportLab PDF tests
    └── test_web_app.py         # ASGI integration tests for app.py endpoints
```

---

## Setup & Installation

From the `home_loan_assistant` directory:

```powershell
# 1. Create a virtual environment (Windows Python 3.13+)
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install all dependencies
pip install -r requirements.txt
```

---

## Running the Application

### 1. Standard Localhost Web App (Recommended)

```powershell
.\.venv\Scripts\python.exe app.py
```

Then open **http://localhost:8000** in your browser.

### 2. Optional Streamlit Interface

```powershell
.\.venv\Scripts\python.exe -m streamlit run streamlit_app.py
```

---

## Running Automated Tests

Run the full test suite (`24` unit & ASGI integration tests) from `home_loan_assistant`:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

---

## Key Web API Endpoints (`app.py`)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Serves the web dashboard UI |
| `GET` | `/api/bootstrap` | Returns city directory, lender rules, and subsidy schemes |
| `GET` | `/api/infer-state` | Resolves Indian state from city name and/or 6-digit PIN code |
| `POST` | `/api/parse-payslip` | Extracts payslip fields from uploaded PDF or pasted text in memory |
| `POST` | `/api/assess` | Validates inputs and runs FOIR, lender, subsidy & co-applicant engines |
| `POST` | `/api/coapplicant` | Runs interactive co-applicant income/EMI simulation |
| `POST` | `/api/report.pdf` | Generates and downloads the PDF Readiness Report |
| `POST` | `/api/rules/lenders` | Updates or adds lender rules in `data/lender_rules.json` |
| `POST` | `/api/rules/subsidies` | Updates subsidy rules in `data/subsidy_database.json` |

---

## Deploying to Vercel

- **Runtime Environment Variables:** **None required.** All calculations and lookups run without external API keys. Optional overrides `LENDER_RULES_PATH` and `SUBSIDY_DB_PATH` are supported, and when `VERCEL=1` is present on Vercel, rule edits automatically write to `/tmp`.
- **Entrypoint:** Configured in `pyproject.toml` (`[tool.vercel] entrypoint = "app:app"`) and auto-detected from `app.py` (`app = Starlette(...)`).
- **CI/CD Environment Variables (optional, for GitHub Actions / CLI):** `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` (see `.env.example`).
