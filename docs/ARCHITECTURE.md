# Architecture

How Sima is built and how its parts work together.
Line numbers are for commit `7847e2c`. Paths that start with `services/`, `api/`, `main.py` or `server.py` are inside `backend/app/`.

## Overview

Sima calculates embodied carbon: the CO₂ that is released when building materials such as cement and steel are made. The result is in kg or tonnes of CO₂e.

```mermaid
flowchart LR
    U[User in the browser] --> W[Web app<br/>React + Vite]
    W -->|/api/...| S[Server<br/>FastAPI, one process]
    S --> E[Calculation code<br/>and emission factors]
    S --> D[(Database<br/>one table: documents)]
    S --> G[AI service<br/>Groq]
    E --> F[Factor files<br/>data/ice_db, data/cea_baseline]
```

- One container holds both parts. `server.py` answers `/api/...` and also sends the finished web pages.
- The AI is used to understand text: questions in the chat, swap requests, missing answers in the early estimate, and unknown item codes. Carbon results come from the calculation code.
- Without `DATABASE_URL` the app stores everything as JSON files on the disk.

## Words used in the code

| Word | Meaning |
|---|---|
| BOQ | Bill of quantities: an Excel list of all work items with quantity, unit and price |
| Work order (WO) | The contract with the builder, as a PDF |
| COP, running bill, RA bill | A certificate of payment: the PDF bill for the work done so far |
| Phase 1 | The early estimate from a few answers, before a BOQ exists |
| Phase 2 | Carbon from an uploaded BOQ or work order |
| Phase 3 | The baseline of a project, and its bills over time |
| Phase 4 | Proposals to swap a material, and confirming them |
| Baseline | The planned carbon of a project. Bills are compared with it |
| Beta project, beta twin | A full copy of a project in which a swap was applied |
| Company | The owner of the projects. All data is stored per company |
| Master list | The table that connects the item codes of a company to materials |

## Code map

| Folder or file | What it does |
|---|---|
| `backend/app/server.py` | Entry point. Mounts the API at `/api` and serves the web pages |
| `backend/app/main.py` | The API: list of routers, health check |
| `backend/app/api/` | One file for each group of addresses |
| `backend/app/services/boq_carbon/` | BOQ: read the sheets (`sheets.py`, `parser.py`), find the material (`classifier.py`), calculate (`engine.py`), swaps (`substitution_engine.py`, `swap_sandbox.py`) |
| `backend/app/services/wo_carbon/` | Work order: read the PDF, look up item codes, calculate |
| `backend/app/services/cop_bill_parser.py`, `phase3_cop_engine.py` | Read a bill PDF and calculate it |
| `backend/app/services/phase3.py` | Baselines, bills and the numbers of the project page |
| `backend/app/services/phase4.py` | Swap proposals, confirming them, copies of projects, change log |
| `backend/app/services/chatbot.py` | Understands a question and builds the answer |
| `backend/app/services/calculation_engine.py`, `boq_match.py`, `llm_fallback.py`, `cost_estimation.py`, `benchmark.py` | The early estimate |
| `backend/app/services/onboarding/` | Sort unknown item codes into materials |
| `backend/app/services/doc_store.py`, `company_store.py` | Storage: files or database, and the names of the documents |
| `backend/app/services/job_store.py`, `upload_jobs.py` | Uploads that are calculated in the background |
| `backend/app/data/` | Emission factors and sample files |
| `frontend/src/App.jsx` | List of the pages |
| `frontend/src/context/ProjectContext.jsx` | Loads companies, projects and running uploads for all pages |
| `frontend/src/api/client.js` | All calls to the server |
| `frontend/src/components/` | The pages, one folder for each area |

## Pages

| Address | Page | File in `frontend/src/components/` |
|---|---|---|
| `/` | Start page | `landing/LandingPage.jsx` |
| `/portfolio` | Totals of all projects | `portfolio/PortfolioOverview.jsx` |
| `/projects` | List of projects | `project/ProjectDirectory.jsx` |
| `/projects/:id` | One project: baseline, bills, chat, swaps | `project/ProjectDashboard.jsx` |
| `/projects/:id/swap-sandbox` | Describe a swap in plain words | `project/SwapSandboxPage.jsx` |
| `/conceptual-estimate` | Early estimate | `phase1/ConceptualEstimatePage.jsx` |
| `/analyze-boq` | Upload BOQs and work orders | `phase2/Phase2View.jsx` |
| `/uploads/:jobId` | Result of one upload | `phase2/JobDashboardPage.jsx` |
| `/tracking` | Carbon over time | `tracking/CarbonTrackingPage.jsx` |
| `/reports` | Report and export | `reports/ReportsView.jsx` |
| `/mapping` | Check unknown item codes | `mapping/MaterialMappingQueue.jsx` |
| `/settings` | Emission factors | `factors/FactorsView.jsx` |
| `/operational-emissions` | Fuel and electricity (scope 1 and 2) | `opex/OperationalEmissionsView.jsx` |

## Flow 1: early estimate

```mermaid
sequenceDiagram
    participant P as Page
    participant S as Server
    participant A as AI
    participant D as Database
    P->>S: POST /api/form (0.7 s after the last change)
    S->>S: fill gaps from the nearest reference building
    S->>A: ask for the fields that are still empty
    A-->>S: values, or fixed values if it fails
    S->>D: save the project
    S-->>P: project with the source of each value
    P->>S: POST /api/calculate/{id}
    S->>S: carbon = quantity x factor, for each material
    S-->>P: carbon, cost, comparison
```

Each value has a source label: `user-entered`, `boq-matched`, `own-boq-extracted`, `llm-estimated` or `unset` (`backend/app/schemas/project_schema.py:40`).

## Flow 2: BOQ or work order

```mermaid
flowchart TD
    A[User adds Excel or PDF] --> B[POST /uploads/boq/inspect<br/>lists the sheets]
    B --> C[User checks sheets, area and name]
    C --> D[POST /uploads/combined<br/>creates a job and answers at once]
    D --> E[Background task in the same process]
    E --> F[Read rows and join the headings]
    F --> G[classifier.py: find material and grade]
    G --> H[engine.py: unit to kg or m3, times factor]
    H --> I[(Save result and summary)]
    J[Page asks every 5 s] --> I
    I --> K[Use as Baseline]
```

For a BOQ line the steps are:

1. `parser.py` finds the header row and the columns, and adds the headings above a line to its text.
2. `classifier.py` goes through a list of patterns. The first pattern that fits decides the material.
3. `engine.py` changes the quantity to kg or m³ with the unit, a density or a weight per m², and multiplies it with the factor.
4. `coverage.py` adds up how much of the money was counted, and why the rest was not.

Work orders and bills have item codes. These are looked up in the master list instead of reading the text.

### Emission factors

| Source | Used for |
|---|---|
| ICE database v4.1 | Most materials, and the difference between concrete grades |
| IFC India Construction Materials Database (2017) | Cement types (OPC, PPC, PSC) and reinforcement steel |
| CEA baseline | Adjusts factors to the Indian electricity grid |

`services/emission_factors.py`, `ice_factors.py` and `cea_adjustment.py` combine them. Each result names its source.

## Flow 3: bills against the baseline

```mermaid
sequenceDiagram
    participant P as Project page
    participant S as Server
    participant D as Database
    P->>S: POST /phase3/projects/{id}/bills (PDF or Excel)
    S->>S: read items, look up codes, calculate
    S->>D: save the bill under its period name
    P->>S: GET /phase3/projects/{id}/dashboard
    S->>D: baseline and all bills
    S->>S: percent done = billed value / planned value
    S->>S: projection = carbon so far / percent done
    S-->>P: curve, projection, comparison
```

The projection is misleading while a project is running, see [bug 34](BUGS.md#bug-34).

## Flow 4: swap a material

```mermaid
flowchart TD
    A[Catalogue card on the project page] --> D
    B[Sandbox: free text] -->|AI reads the request| D
    C[Chat] -->|AI or keywords| D
    D[Calculate the affected lines again] --> E[(Pending recommendation)]
    E -->|page or sandbox| F[Confirm as beta:<br/>copy of the project with the swap]
    E -->|chat| G[Confirm:<br/>changes the project and writes the log]
    E --> H[Reject]
```

The catalogue has four fixed swaps: OPC to slag cement, OPC to PPC, brick to AAC block, and steel to recycled steel.

## Flow 5: item codes (Material Mapping)

```mermaid
flowchart LR
    A[Excel list of codes] --> B[Clean and shorten the text]
    B --> C[Compare with known texts<br/>scikit-learn]
    C -->|clear match| D[Sorted]
    C -->|not clear| E[AI makes a proposal]
    E --> F[Person confirms or corrects]
    D --> G[Master list of the company]
    F --> G
```

## Stored data

There is one table, `documents`, with the columns `path`, `data` and `updated_at` (`backend/db/schema.sql`). The path is the name of the document. The lines below are links by name; the database does not check them.

```mermaid
erDiagram
    COMPANY ||--o{ PROJECT : owns
    COMPANY ||--o{ UPLOAD_JOB : has
    COMPANY ||--o| MASTER_LIST : has
    COMPANY ||--o{ REFERENCE : has
    COMPANY ||--|| PROJECT_REGISTRY : has
    PROJECT ||--o| BASELINE : has
    PROJECT ||--o| SOURCE_RESULT : has
    PROJECT ||--o{ BILL : has
    PROJECT ||--o{ RECOMMENDATION : has
    PROJECT ||--o{ AUDIT_ENTRY : has
    BASELINE {
        string source_type
        float total_value
        float floor_area_sqm
        int num_floors
        bool is_estimated
    }
    BILL {
        string period
        string billed_date
        float total_value_to_date
        string quantity_basis
    }
    RECOMMENDATION {
        string label
        float user_pct
        float delta_kg
        string status
    }
    UPLOAD_JOB {
        string job_id
        string status
        string result_summary
    }
```

| Document | Path |
|---|---|
| Early estimate | `companies/<company>/projects/<id>.json` |
| Baseline, full result | `companies/<company>/projects/<id>/phase3_baseline.json`, `phase3_source_result.json` |
| Bill | `companies/<company>/projects/<id>/bills/<period>.json` |
| Proposals, change log | `companies/<company>/projects/<id>/phase4_recommendations.json`, `phase4_audit_log.json` |
| Master list | `companies/<company>/master_item_codes.json` |
| Item code upload | `companies/<company>/onboarding_jobs/<job>.json` |

`company_store.py:70-165` builds all paths. `doc_store.py` has one class for files and one for the database with the same functions.

## API

All addresses start with `/api`.

| Group | Addresses | File |
|---|---|---|
| Health | `GET /health` | `main.py` |
| Companies | `GET, POST /companies`, `GET /companies/{id}` | `api/companies.py` |
| Early estimate | `POST /form`, `GET, PATCH /form/{id}`, `POST /calculate/{id}`, `/substitute/{id}`, `/refine/{id}` | `api/form.py`, `calculate.py`, `substitute.py`, `refine.py` |
| Projects | `POST /projects`, `GET /projects/search`, `PATCH .../name`, `PATCH .../profile`, `DELETE /projects/{id}` | `api/projects.py` |
| Uploads | `POST /uploads/boq/inspect`, `/boq/jobs`, `/wo/jobs`, `/combined`, `GET, DELETE /uploads/jobs/{id}`, `POST .../use-as-baseline` | `api/uploads.py` |
| Direct calculation | `POST /boq-carbon/calculate`, `/boq-carbon/substitute`, `/wo-carbon/calculate` | `api/boq_carbon.py`, `boq_carbon_substitute.py`, `wo_carbon.py` |
| Tracking | `GET /phase3/projects`, `POST .../baseline`, `POST, GET, DELETE .../bills`, `GET .../dashboard`, `POST /phase3/chat` | `api/phase3.py` |
| Swaps | `/phase4/projects/{id}/recommendations`, `.../confirm`, `.../confirm-as-beta`, `.../reject`, `.../audit-log`, `.../catalog-preview` | `api/phase4.py` |
| Sandbox | `POST /swap-sandbox/projects/{id}/evaluate` | `api/swap_sandbox.py` |
| Item codes | `POST /onboarding/{company}/upload`, `GET .../jobs/{id}`, `POST .../confirm` | `api/onboarding.py` |
| Factors | `GET /factors/current`, `GET /factors/{category}/history` | `api/factors.py` |
| Fuel and electricity | `POST, GET /operational-emissions`, `GET, DELETE .../{id}` | `api/operational_emissions.py` |

## Deployment

```mermaid
flowchart LR
    A[Push to main] --> B[GitHub workflow azure.yml]
    B --> C[Build with deploy/Dockerfile]
    C --> D[Container registry]
    D --> E[Azure Container App<br/>0.5 CPU, 1 GiB, 0 to 1 copies]
    E --> F[(Hosted Postgres)]
    E --> G[AI service]
```

- The workflow runs only when the code of the server, the web app or the deploy files change.
- With no visitors the container is switched off. The next visitor waits for the start.
- Uploads are calculated in the same process as the web server, so there can be only one copy of the container.

## Settings

| Name | What for | If missing |
|---|---|---|
| `DATABASE_URL` | Postgres connection | Files on the disk, which are lost at a restart in the cloud |
| `GROQ_API_KEY` | AI service | Keywords and fixed values are used |
| `GROQ_MODEL` | AI model | `openai/gpt-oss-120b` |
| `LLM_PROVIDER` | Must be `groq` | `groq` |
| `CORS_ORIGINS` | Other web addresses that may call the API | Only the built-in list |
| `FRONTEND_DIST` | Folder of the finished web pages | `static` next to the app |

## Run it on your computer

```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

`backend/venv` from the repository only works on Windows with its original path. Delete it before the first step.

```bash
cd frontend
npm install
npm run dev
```

Tests: `pytest` in `backend/`. They always use files, never the database.
