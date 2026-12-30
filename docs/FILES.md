# What each file does

One line for every code file of the project itself. How the parts work together is in [ARCHITECTURE.md](ARCHITECTURE.md). Its section "Words used in the code" explains BOQ, work order, bill and baseline.

**Where to start:** `backend/app/main.py` for the server, `backend/app/services/boq_carbon/engine.py` for the main calculation, and `frontend/src/App.jsx` for the web pages.

Three kinds of files are left out, because they can go ([CLEANUP.md](CLEANUP.md)): the folder `backend/venv/`, the files that end in `.bak_pre_…`, and 21 web files that nothing opens.

## Server: start

| File | What it does |
|---|---|
| `backend/app/server.py` | Entry point: the API under `/api`, and the web pages |
| `backend/app/main.py` | Joins the address groups below, and has the health check |
| `backend/app/core/config.py` | Reads the settings |
| `backend/app/schemas/project_schema.py` | The data of one project, with the source of each value |

## Server: addresses (`backend/app/api/`)

| File | What it is for |
|---|---|
| `form.py` | Create, open and change a project of the early estimate |
| `calculate.py` | Calculate an early estimate: carbon, cost, comparison with a typical building |
| `refine.py` | Improve an early estimate with the project's own BOQ |
| `substitute.py` | Suggest other materials for an early estimate |
| `boq_carbon.py` | Calculate a BOQ file |
| `boq_carbon_substitute.py` | Calculate a BOQ again with other materials |
| `swap_sandbox.py` | Calculate a swap that is described in plain words |
| `wo_carbon.py` | Calculate a work order |
| `uploads.py` | Upload BOQs and work orders that are calculated in the background |
| `projects.py` | Named projects: create, search, rename, delete |
| `phase3.py` | Baselines, bills, the numbers of the project page, and the chat |
| `phase4.py` | Proposals to swap a material, confirming them, the change log |
| `onboarding.py` | Upload a list of item codes and confirm their materials |
| `companies.py` | List and create companies |
| `factors.py` | Show the emission factors and their history |
| `operational_emissions.py` | Fuel and electricity (scope 1 and 2) |

## Server: calculations (`backend/app/services/`)

### Early estimate

| File | What it does |
|---|---|
| `calculation_engine.py` | Quantities times emission factors, for an early estimate |
| `boq_match.py` | Fills in missing values from similar earlier projects |
| `llm_fallback.py` | Lets the AI model estimate what is still missing |
| `company_history.py` | The usual ranges of a company's earlier projects, as help for the AI model |
| `benchmark.py` | Compares a project with a typical building |
| `cost_estimation.py` | Estimates the cost of concrete and steel |
| `cost_adjustment.py` | Brings old prices up to today, with the AI model |
| `substitution.py` | Suggests other materials and calculates the project again for each |
| `project_boq_refinement.py` | Puts the values of a project's own BOQ into its estimate |
| `boq_extractor.py` | Reads quantities from the BOQs of earlier projects |

### BOQ

| File | What it does |
|---|---|
| `boq_carbon/sheets.py` | Finds the sheets in a workbook, and sheets that contain the same work twice |
| `boq_carbon/parser.py` | Finds the headings and reads the items |
| `boq_carbon/classifier.py` | Finds the material of an item by its words |
| `boq_carbon/engine.py` | Calculates the carbon of all items |
| `boq_carbon/substitution_engine.py` | Calculates again with other materials |
| `boq_carbon/swap_sandbox.py` | Understands a swap in plain words |
| `boq_carbon/extra_factors.py`, `substitution_catalog.py` | Old, nothing uses them |

### Work orders and bills

| File | What it does |
|---|---|
| `wo_carbon/wo_pdf_parser.py` | Reads the items from the PDF of a work order |
| `wo_carbon/wo_carbon_engine.py` | Looks up the item codes and calculates the carbon |
| `cop_bill_parser.py` | Reads the quantities from the PDF of a bill |
| `phase3_cop_engine.py` | Calculates a bill and compares it with the baseline |
| `concrete_subtype.py` | Separates concrete with steel from plain concrete |

### Projects over time

| File | What it does |
|---|---|
| `phase3.py` | Stores baselines and bills, and calculates the numbers of the project page |
| `phase4.py` | Proposals, confirmed swaps, copies of projects, change log |
| `chatbot.py` | Understands a question about a project and builds the answer |
| `project_resolver.py` | Finds out which project a chat question names |
| `operational_emissions.py` | Calculates fuel and electricity |
| `coverage.py` | Says how much of a file could be calculated, and why the rest could not |

### Emission factors and materials

| File | What it does |
|---|---|
| `emission_factors.py` | The factors for BOQs and work orders |
| `ice_factors.py` | The factors for the early estimate |
| `cea_adjustment.py` | Adapts factors to the Indian power grid |
| `factor_history.py` | Older values of each factor |
| `supplier_catalog.py` | Materials that can replace others |

### Unknown item codes (`onboarding/`)

| File | What it does |
|---|---|
| `pipeline.py` | All steps for one uploaded list |
| `ingest.py` | Reads the list and removes repeats |
| `classification_pipeline.py` | Finds the material with fixed rules |
| `abbreviation_dictionary.py` | Writes out abbreviations |
| `dimension_miner.py`, `standard_weight_tables.py` | Get the weight from sizes in the text, with the usual tables for steel and pipes |
| `similarity_triage.py` | Finds similar items that are known already |
| `llm_classifier.py` | Lets the AI model suggest a material for the rest |
| `canonical_categories.py` | The list of materials |

### Storage and helpers

| File | What it does |
|---|---|
| `doc_store.py` | Stores documents, either as files or in the database |
| `company_store.py` | Says where the documents of each company are |
| `company_registry.py`, `project_registry.py` | The lists of companies and of named projects |
| `project_store.py` | Early estimates |
| `reference_store.py`, `boq_cache.py` | Earlier projects, and what was read from their BOQs |
| `job_store.py`, `upload_jobs.py` | State of the background calculations, and the calculations themselves |
| `llm_client.py` | Calls the AI model |

## Web pages (`frontend/src`)

| File | What it does |
|---|---|
| `main.jsx`, `App.jsx` | Start, and which address shows which page |
| `api/client.js` | All calls to the server |
| `context/ProjectContext.jsx` | Loads companies, projects and running uploads for all pages |
| `context/ThemeContext.jsx` | Light or dark |
| `components/layout/AppShell.jsx` | The frame with the menu |
| `components/landing/LandingPage.jsx` | Start page |
| `components/portfolio/PortfolioOverview.jsx` | Totals of all projects |
| `components/portfolio/ProjectProfileModal.jsx` | Window for the basic data of a project |
| `components/project/ProjectDirectory.jsx` | List of projects |
| `components/project/ProjectDashboard.jsx` | One project: baseline, bills, chat, swaps |
| `components/project/SwapSandboxPage.jsx` | Describe a swap in plain words |
| `components/phase1/ConceptualEstimatePage.jsx` | The early estimate |
| `components/phase1/Phase1FormContext.jsx` | The values of that form |
| `components/phase1/steps/`, `Phase1View.jsx`, `Phase1Wizard.jsx` | The old form in steps. No page opens it |
| `components/phase2/Phase2View.jsx` | Upload BOQs and work orders |
| `components/phase2/JobDashboardPage.jsx` | The result of one upload |
| `components/phase2/JobResultsCompare.jsx` | Several results side by side |
| `components/tracking/CarbonTrackingPage.jsx` | Carbon over time |
| `components/reports/ReportsView.jsx` | Report and export |
| `components/mapping/MaterialMappingQueue.jsx` | Check unknown item codes |
| `components/factors/FactorsView.jsx` | Emission factors |
| `components/opex/OperationalEmissionsView.jsx` | Fuel and electricity |
| `components/hub/ChatBar.jsx`, `ProjectSwitcher.jsx` | The chat field, and the choice of a project |
| `utils/csvExport.js`, `projectOrigin.js` | CSV export, and the names for where a baseline comes from |

Smaller parts that several pages use:

| File | What it does |
|---|---|
| `components/charts/CarbonDataExplorer.jsx` | A chart whose data and type the user picks |
| `components/common/charts/CategoryBarChart.jsx`, `MaterialBreakdownChart.jsx` | Carbon for each material |
| `components/common/StatCard.jsx`, `RadialGauge.jsx` | One key number, and a round gauge |
| `components/common/MaterialSearchPanel.jsx` | Search in the materials of a result |
| `components/common/materialCategoryLabels.js` | Readable names of the materials |
| `components/common/Toast.jsx` | Short messages |
| `components/shared/SaveProjectNameModal.jsx` | Asks for a name when a project is saved |

## Scripts and tests

| Files | What they are for |
|---|---|
| `backend/scripts/update_emission_factor.py`, `generate_emission_factors_snapshot.py` | The right way to change an emission factor |
| `backend/scripts/register_reference_boq.py`, `run_boq_extraction.py`, `list_references.py` | Add and list earlier projects |
| `backend/scripts/migrate_files_to_database.py` | Copy the local files to the database |
| `backend/scripts/generate_golden_files.py` | Write the expected results for the tests again |
| `backend/scripts/diagnose_coverage_gaps.py` | Shows why items of a BOQ were not calculated |
| `backend/scripts/test_*.py` | Try a calculation by hand. They are not part of the tests |
| The other files in `backend/scripts/` | Were needed once |
| `backend/db/schema.sql` | The database table |
| `backend/tests/` | Tests. `golden/` holds the expected results |

## Other files

| File | What it does |
|---|---|
| `docker-compose.yml` | Starts the app on your own computer, if you like with its own database |
| `Dockerfile`, `deploy/Dockerfile` | Build the image: the first for the former host, the second for Azure |
