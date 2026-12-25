# Things that aren't cleaned up

None of these change what the app does. They make the code hard to read and slow to download.
Line numbers are for commit `7847e2c`.

## Files that can go

| What | Size | Why |
|---|---|---|
| `backend/venv/` | 9,149 of the 9,400 files, 184 MB | A Python environment that was made on Windows. It works on no other computer, and the server doesn't use it. `.gitignore` has `/venv`, which only covers the main folder. Change it to `venv/` and run `git rm -r --cached backend/venv` |
| 16 files that end in `.bak_pre_...` | 6,738 lines | Old copies of code. Git keeps the history already |
| 21 web files that nothing opens | 6,028 of 18,581 lines | See the list below |
| `frontend/src/assets/video/*.mp4` | 3 MB | Shown on the start page. Move it to file storage, or replace it by a picture |
| `Dockerfile` in the main folder | | A second build file, made for hosting on Render. `deploy/Dockerfile` is the one for Azure. Keep only the one that is used, so that they can't drift apart |
| `backend/scripts/` one-off scripts | 27 files | `migrate_*`, `rename_projects_*`, `reset_and_import_*` and `relock_*` were needed once |

Deleting files does not make the repository smaller, because the history (101 MB) keeps them. That needs a rewrite of the history, which everybody has to agree to.

### Web files that nothing opens

These can't be reached from `main.jsx`:

- `components/hub/TrackingChatHub.jsx`, `components/overview/ProjectsOverview.jsx`, `components/common/Navbar.jsx`, `components/common/PlaceholderView.jsx`
- `components/phase1/Phase1View.jsx`, `Phase1Wizard.jsx`, `WizardProgress.jsx` and the five files in `components/phase1/steps/`
- `components/phase2/JobCalculationDashboard.jsx`, `components/phase3/Phase3View.jsx`, `components/phase4/Phase4View.jsx`, `components/phase5/Phase5View.jsx`
- `components/charts/ZoomableCarbonChart.jsx`, `components/common/charts/LineChartCarbon.jsx`, `CompareBars.jsx`, `components/common/ConfidenceBadge.jsx`, `ThemeToggle.jsx`

`Navbar.jsx` holds the only form to add a company, see [bug 33](BUGS.md#bug-33).

## Unused code

| Where | What |
|---|---|
| `frontend/src/components/project/ProjectDashboard.jsx:998-1004`, `:1287-1300`, `:1371` | `currentState`, `currentStateError`, `isProposing`, `handlePropose`, `activeSub`. The page still loads `current-state` from the server and never shows it |
| `frontend/src/components/phase1/Phase1FormContext.jsx` | The steps of the old wizard (`goNext`, `goBack`, `reviewFields`, `handleApplyPatch`) |
| `backend/requirements.txt` | `pandas` is installed, but no file imports it. It makes the image larger |
| `backend/app/services/` | Functions that nothing calls: `get_category`, `clear_gfa`, `get_reference`, `list_project_ids`, `get_recommendation`, `get_cea_adjustment_summary`, `get_ef_kgco2e_per_kg`, `get_steel_rebar_factor_per_kg_ice_fallback`, `matches_material_abbreviation`, and three weight functions in `onboarding/standard_weight_tables.py` |

## Repeated code

| What | Where |
|---|---|
| Four modules exist twice, with small differences | `backend/scripts/{abbreviation_dictionary,dimension_miner,standard_weight_tables,similarity_triage}.py` and `backend/app/services/onboarding/` |
| Two different BOQ readers with different groups of materials (7 and 17) | `services/boq_extractor.py` and `services/boq_carbon/parser.py`. "Refine with Own BOQ" uses the older one, so it can disagree with "Analyze a BOQ" |
| The code that draws the baseline and projection lines | `ProjectDashboard.jsx:1405-1422` and `CarbonTrackingPage.jsx:149-166` |
| The export of bills | `ProjectDashboard.jsx:1565-1587` and `ReportsView.jsx:112-132` |
| `fetch` with the same 5 lines, about 45 times | `frontend/src/api/client.js` |

## Structure

- `ProjectDashboard.jsx` has 2,611 lines. The charts, the chart builder, the two windows and the swap cards could be files of their own.
- `services/chatbot.py` has 1,722 lines and holds the reading of questions, the answers and the texts.
- Nine files called `test_*.py` are in `backend/scripts/`. They are not run by `pytest`, which only looks in `backend/tests/`.
- Many comments tell the history of a change, with quotes from chats. Such notes belong in the commit message. The comment should only say why the code is as it is.
- The names "phase 1" to "phase 5", "workstream 07" and "part C" appear everywhere. A new developer needs a table for them. There is one in [ARCHITECTURE.md](ARCHITECTURE.md#words-used-in-the-code).
- Company names are written into the code: the default company (`company_store.py`) and the choices in the operational page (`services/operational_emissions.py:68-75`).
