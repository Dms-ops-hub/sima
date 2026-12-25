# Optimizations

Sorted by benefit. Line numbers are for commit `7847e2c`. Times were measured on a fast laptop. The live container has half a processor core, so it needs longer.

| # | Change | Benefit | Effort |
|---|---|---|---|
| 1 | [Read each workbook once](#read-each-workbook-once) | Large BOQ: 107 s to about 6 s | Small |
| 2 | [Don't upload and inspect the same file twice](#dont-inspect-the-same-file-twice) | Half of the waiting time before "Calculate" | Small |
| 3 | [Move long work out of the web server's main loop](#move-long-work-out-of-the-main-loop) | The app stays usable during an upload | Small |
| 4 | [Fewer questions to the database](#fewer-questions-to-the-database) | 92 requests to about 4 for a list of 24 projects | Medium |
| 5 | [Ask less often for news](#ask-less-often-for-news) | The container can sleep, less traffic | Small |
| 6 | [Load a project with one request](#load-a-project-with-one-request) | 8 requests to 1 or 2 | Medium |
| 7 | [Smaller download and faster start](#smaller-download-and-faster-start) | Start after sleep, build time | Small |
| 8 | [Fewer AI requests](#fewer-ai-requests) | Faster answers, lower cost | Small |

## Read each workbook once

**Where:** `services/boq_carbon/sheets.py:52-91`, `services/boq_carbon/parser.py:351-352`, `services/boq_carbon/engine.py`

`inspect_workbook` opens the Excel file. Then it calls `extract_billable_items` for each sheet, and that function opens the file again. In a workbook with many sheets the opening costs 4.5 seconds each time. The calculation starts with the same inspection once more.

| Reference BOQ | Inspect | Calculate | With the file opened once |
|---|---|---|---|
| Few sheets | 0.8 s | 1.3 s | not measured |
| Many sheets | 50.5 s | 56.5 s | 5.2 s for the calculation, same total |

Give `extract_billable_items` the open workbook as a parameter. Hand the result of the inspection to the calculation instead of doing it again.

## Don't inspect the same file twice

**Where:** `frontend/src/components/phase2/Phase2View.jsx:110-144`

*Tested:* adding one file sends it to the server twice. The effect depends on the selected sheets, and it sets them itself when the first answer arrives. Each tick of a sheet sends all files again.

Inspect only when the list of files changes. The totals for the chosen sheets can be added up in the page, because the answer already has the numbers for each sheet. Only the check for overlapping sheets needs the server.

## Move long work out of the main loop

**Where:** the functions in [bug 11](BUGS.md#bug-11)

Changing `async def` to `def` is enough to keep the app responsive. FastAPI then uses a thread. In these functions, replace `await file.read()` by `file.file.read()`.

For the PDF of a baseline or a bill, use the background jobs that already exist for `/uploads/wo/jobs`. The user then sees a progress message instead of a page that waits 30 seconds.

## Fewer questions to the database

**Where:** `services/phase3.py:300-425`, `services/project_registry.py`, `api/companies.py`

*Measured:* the list of 24 projects makes 92 database requests, about four for each project. Each one travels to another region of the world and back.

- `doc_store.py:209` already has `read_many`, which reads all documents below a path in one request. Read all documents of a company once and sort them in memory.
- Leave out the large ones (`phase3_source_result.json`).
- Keep a short summary with each project, and update it when a bill is saved.

The pages then ask again for the bills of each project, one request per project (`PortfolioOverview.jsx`, `ProjectDirectory.jsx`). The summary can carry the few numbers they need.

## Ask less often for news

**Where:** `frontend/src/context/ProjectContext.jsx:131`, `:193`

Every open page asks for the health of the server each 15 seconds and for running uploads each 5 seconds. It also does so in tabs that are in the background, and when there is no upload. The container never goes to sleep while one tab is open anywhere, and each question about uploads reads the database.

- Ask for uploads only while one is running.
- Stop when `document.hidden` is true.
- Ask for the health only after a request has failed.

## Load a project with one request

**Where:** `frontend/src/components/project/ProjectDashboard.jsx`

Opening a project sends 8 requests. Several of them read the same baseline and the full result, which has thousands of lines. One answer with dashboard, bills and swap cards would do. The current state is loaded and never shown, so it can simply be removed.

## Smaller download and faster start

- `backend/venv` makes each clone 184 MB larger. See [CLEANUP.md](CLEANUP.md#files-that-can-go).
- `pandas` is installed and not used. `scikit-learn` is only needed for the item-code page, so import it inside that function.
- The reference files (14 MB with the video) are part of each image.

## Fewer AI requests

- `services/cost_estimation.py:135` asks the AI for price changes at each calculation. Save the answer for each material and year.
- A free question in the chat needs two AI requests: one to choose the tool, one for the answer. Simple questions such as "total carbon" can be answered by the keyword rules first, once [bug 10](BUGS.md#bug-10) is repaired.
