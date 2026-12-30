# Issues and risks

These are not single bugs. They are weak points in how the app is built or run.
Line numbers are for commit `7847e2c`. Paths that start with `services/` or `api/` are inside `backend/app/`.

## Security

This repository is public and the app is live, so security findings are not listed here. They are kept separately by the maintainers.

## Privacy

| # | Issue | Where | What to do |
|---|---|---|---|
| PRIV-1 | Text of BOQ and work-order lines, project details and questions go to an outside AI company | `services/llm_client.py:35-52`, `services/onboarding/llm_classifier.py:63-110`, `services/chatbot.py` | Tell the users. Check the contract with the provider. Leave out names and prices |
| PRIV-2 | There is no rule for how long uploads, results and chat proposals are kept | `services/job_store.py`, `services/phase4.py:376-393` | Decide a period, and delete older data by a job |

## Data and correctness

| # | Issue | Where | What to do |
|---|---|---|---|
| DATA-1 | "Coverage" of the two reference BOQs is 66 % and 70 % of the value. About 23 % of the value is formwork, which is left out on purpose but still lowers the number. A user can't see what is really missing | `services/coverage.py:99-140` | Show three parts: counted, left out on purpose, not understood |
| DATA-2 | Some materials are never counted: natural stone, and uPVC windows (292 lines, 3.4 % of the value in one reference BOQ), because no weight per m² is known | `services/boq_carbon/engine.py` | Add a weight for each, with a source |
| DATA-3 | Three calculations have three different fallback grades and rules for the same material | see [bug 7](BUGS.md#bug-7) | One shared module for fallback values |
| DATA-4 | Money: if a baseline has no price, the carbon number is stored as the price | `services/phase3.py:560-572` | Store "no price", and hide the money cards |
| DATA-5 | Times are stored without a time zone in some files and with one in others, so sorting and "Last updated" can be 5 h 30 min wrong | `services/phase3.py:570`, `services/phase4.py:815`, `services/job_store.py` | Use UTC with zone everywhere |
| DATA-11 | The swap page and the suggestions never show what a swap costs. The field for it is always empty | `services/phase4.py:432` | Take the prices from the BOQ, or hide the field |
| DATA-6 | A later bill with a lower running total is accepted without a warning. The projection then jumps | `services/phase3.py:862-960` | Warn when a cumulative bill goes down |
| DATA-7 | A percentage above 100 is accepted for a swap by the server | `services/phase4.py:454-470`, `services/boq_carbon/substitution_engine.py:228` | Limit it to 0-100 |
| DATA-8 | Renaming a project changes three documents. Errors on the second and third are ignored, so the names can differ | `api/projects.py:88-102` | Store the name in one place |
| DATA-9 | Project names don't have to be unique, so two projects with the same name can't be told apart | `services/project_registry.py:126-166` | Warn when the name exists |
| DATA-10 | Deleting a project leaves its uploads and their results | `api/projects.py:161-188` | Delete them too, or say so in the window |

## Reliability and operations

| # | Issue | Where | What to do |
|---|---|---|---|
| OPS-1 | The health check does not notice a missing database | [bug 1](BUGS.md#bug-1) | Add a second check that asks the database, and an alert |
| OPS-2 | There is no backup of the database outside the hosting company | none found | A daily export to the company's own storage |
| OPS-3 | The first visit after a quiet period takes about 45 seconds (measured), because the container sleeps | platform settings | Keep one container running in working hours, or make the image smaller |
| OPS-4 | The database is in another part of the world than the app, and most pages ask it many times | see [OPTIMIZATIONS.md](OPTIMIZATIONS.md#fewer-questions-to-the-database) | A database in the same region |
| OPS-5 | Packages have no versions, so each build can bring different ones. A new major version can break the app without a code change | `backend/requirements.txt` | Pin the versions |
| OPS-6 | The workflow builds and deploys without running the tests | `.github/workflows/azure.yml` | Run `pytest` and `npm run build` first |
| OPS-7 | If the AI is slow, a request can wait three minutes: one minute, repeated twice by the library | `services/llm_client.py:35-50` | Set `timeout=20, max_retries=1` |
| OPS-8 | Changes made through the page to the master list are kept in a cache by file name, so in file mode the old codes are used until a restart | `services/wo_carbon/wo_carbon_engine.py:126` | Clear the cache after a change |
| OPS-9 | Errors are printed with `print`. There is no request number, so a failure of a user is hard to find | all services | Use `logging`, and give each error a number |
