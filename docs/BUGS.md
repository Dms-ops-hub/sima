# Bugs

Line numbers are for commit `7847e2c`. The table is sorted by how much they matter. Numbers 34 to 43 were found in a second review and are described at the end.

1 critical, 13 high, 18 medium, 11 low.

*Tested* means the bug was reproduced by running the real code on its own computer with stand-ins for the outside services, or by reading the live service.
Paths that start with `services/`, `api/` or `main.py` are inside `backend/app/`. Paths that start with `components/` or `context/` are inside `frontend/src/`.

| # | Severity | Bug |
|---|---|---|
| [1](#bug-1) | Critical | The live app can't reach its database, and shows an empty portfolio instead of an error |
| [2](#bug-2) | High | Baselines recorded on the project page always use 25,000 m² |
| [3](#bug-3) | High | Portfolio totals count scenario copies as real projects |
| [34](#bug-34) | High | A project that runs exactly to plan is shown as 74 % over budget |
| [35](#bug-35) | High | With an early estimate as baseline, the percentage done is almost twice too high |
| [36](#bug-36) | High | The thickness in the text of a line is ignored |
| [4](#bug-4) | High | Item codes confirmed in Material Mapping are never used |
| [5](#bug-5) | High | Common ways to write a unit are not understood, so the line counts as zero |
| [6](#bug-6) | High | Lines are sorted into the wrong material |
| [7](#bug-7) | High | The same concrete counts 16 % higher in bills than in the BOQ |
| [8](#bug-8) | High | The estimate page can create the same project twice |
| [9](#bug-9) | High | A new estimate can overwrite an existing project |
| [10](#bug-10) | High | In keyword mode the chat misreads simple questions, and can apply a change |
| [11](#bug-11) | High | The whole app stops while one file is read |
| [12](#bug-12) | Medium | Uploads stay on "Calculating..." for ever after a restart |
| [13](#bug-13) | Medium | A bill with a slash in its name disappears |
| [14](#bug-14) | Medium | Chat answers about the wrong project when one name contains another |
| [15](#bug-15) | Medium | Problems found while reading a bill or work order are not shown |
| [16](#bug-16) | Medium | A copy of a project without bills gets an invented bill |
| [17](#bug-17) | Medium | The estimate stores its own defaults as answers of the user |
| [18](#bug-18) | Medium | Without the AI, fixed numbers are shown as AI estimates |
| [19](#bug-19) | Medium | Defaults are taken from a reference building of any size or type |
| [20](#bug-20) | Medium | The comparison with a typical building is not like for like |
| [21](#bug-21) | Medium | Two people who save at the same time can delete each other's change |
| [22](#bug-22) | Medium | The "tamper proof" change log stays empty |
| [23](#bug-23) | Medium | The chat changes the project, although the page says that a swap never does |
| [24](#bug-24) | Medium | Reviewed item codes come back as not reviewed |
| [25](#bug-25) | Medium | Old Excel files are accepted but can't be read |
| [37](#bug-37) | Medium | Dense concrete blocks, gypsum plaster and masonry have the wrong weight |
| [38](#bug-38) | Medium | Without the AI, the swap page misreads simple requests |
| [39](#bug-39) | Medium | A deleted project can come back |
| [40](#bug-40) | Medium | The foundation type adds concrete to the whole building |
| [26](#bug-26) | Low | A saving is printed with a plus sign |
| [27](#bug-27) | Low | "Benchmark Status" does not show the benchmark |
| [28](#bug-28) | Low | The tracking page shows 0.0 for projects with monthly bills |
| [29](#bug-29) | Low | The cost says "Inflation Adjusted" but it isn't |
| [30](#bug-30) | Low | The name of an upload is lost when the page is reloaded |
| [31](#bug-31) | Low | The operational page uses an older value for grid electricity |
| [32](#bug-32) | Low | The default bill date is yesterday until 05:30 |
| [33](#bug-33) | Low | No page to add a company |
| [41](#bug-41) | Low | All scenario copies of a project have the same name |
| [42](#bug-42) | Low | After a swap, the charts still show the old material |
| [43](#bug-43) | Low | An upload with a wrong second file leaves a job that never ends |

<a id="bug-1"></a>
## 1. The live app can't reach its database, and shows an empty portfolio instead of an error

**Where:** `services/doc_store.py:140-156`, `main.py:50-51`, `context/ProjectContext.jsx:69-79`, `:90-125`

*Tested on 25 December 2026.* Every address that needs stored data waits 30 seconds and then fails with error 500. The log says that the database host does not know the project any more. The hosted database was probably paused, deleted or renamed.

Nobody notices, for two reasons:

- `/api/health` does not look at the database. It answers "ok", so the sidebar shows "Backend online" and the hosting platform sees a healthy app.
- The web page only writes the error to the browser console. The user sees "0 projects in this workspace" and 0.0 t of carbon.

A user could think that all projects were deleted, and start to enter them again.

**Fix:** Restore the database project, or create a new one, load the backup and update `DATABASE_URL`. Then let a second address such as `/api/ready` run `select 1`, and show a clear error message when projects can't be loaded.

<a id="bug-2"></a>
## 2. Baselines recorded on the project page always use 25,000 m²

**Where:** `components/project/ProjectDashboard.jsx:980-981`, `:1204-1211`, `:2413-2449`

*Tested.* The "Set Project Baseline" window has no field for the floor area. The code still sends one: the starting value `25000`. It also sends `overwrite: true`.

So each work order that is recorded here gets 25,000 m², whatever the size of the building. Carbon per m², the comparison with a typical building and the portfolio average are then wrong. "Update Baseline" replaces a correct area with 25,000. It also drops the building type, the number of floors and the structure, because these are not sent.

**Fix:** Add the field to the window and leave it empty. When a baseline is replaced, keep the old values that the user did not change.

<a id="bug-3"></a>
## 3. Portfolio totals count scenario copies as real projects

**Where:** `components/portfolio/PortfolioOverview.jsx:130-152`, `:202-211`

*Tested.* When a user confirms a material swap, the app makes a full copy of the project (a "Beta" project). The project list page leaves these copies out of its totals. The portfolio page doesn't.

One project of 1,000 t with one copy shows as 2,000 t, 2 projects and double the floor area. Each further swap adds the whole project again.

**Fix:** Filter with `!r.project.is_beta_twin`, as `ProjectDirectory.jsx:136` does.

<a id="bug-4"></a>
## 4. Item codes confirmed in Material Mapping are never used

**Where:** `services/onboarding/pipeline.py:126-138`, `:197-211`, `services/onboarding/canonical_categories.py:117-134`

*Tested with a stand-in for the database.* The rest of the app reads its data through the storage layer, which is the database on the live service. The mapping code writes directly to the disk of the container.

The page reports "codes written", but the calculation finds no master list. The files are also lost at each restart. New categories have the same problem.

**Fix:** Use `company_store.read_json` and `write_json` in these two files, like all other services.

<a id="bug-5"></a>
## 5. Common ways to write a unit are not understood, so the line counts as zero

**Where:** `services/boq_carbon/engine.py:110-126`

*Tested.* These units give no carbon: `Cum.`, `Cu.M.`, `Cu.mt`, `m³`, `Sqm.`, `m²`, `Sq.mt`, `sft`, `Sqft`, `Kg.` and `No's`. A full stop at the end is enough.

`rft` means running **feet**, but it is counted as metres. That result is 3.28 times too high.

**Fix:** Clean the unit first (small letters, no dots or spaces, `³` to `3`), then use one table with a factor for each unit, for example `sqft` = 0.0929 m².

<a id="bug-6"></a>
## 6. Lines are sorted into the wrong material

**Where:** `services/boq_carbon/classifier.py:112-118`, `:351-376`, `:379-430`

*Tested.* The first rule that finds its word wins, so a side remark decides:

| Text of the line | Counted as |
|---|---|
| "RCC M30 for footings **excluding reinforcement**" | reinforcement steel; the unit m³ doesn't fit, so the concrete counts as zero |
| "HYSD bars **Fe500D**" | nothing |
| "Vitrified tile flooring over 50 mm screed" | cement plaster |
| "Painting on plastered surface" | cement plaster |
| "Curing of concrete", "Dewatering for concrete works", "PVC water stopper in concrete joints" | reinforced concrete M30 |

In one of the two reference BOQs, 25 painting lines are counted as cement plaster. They make up about 1 % of the total carbon, twice as much as all correct paint lines.

**Fix:** Look at the start of the text first, and ignore words after "excluding", "over", "before" and "in". Accept `Fe500D` and HYSD. Add the examples above to `tests/test_classifier_regression.py`.

<a id="bug-7"></a>
## 7. The same concrete counts 16 % higher in bills than in the BOQ

**Where:** `services/boq_carbon/classifier.py:425`, `services/wo_carbon/wo_carbon_engine.py:94-111`, `services/ice_factors.py:36-42`, `:82-97`

When a line does not name a grade, the BOQ calculation assumes M30 (173.2 kg CO₂e per m³). Work orders and bills assume M40 (201.3). A project with a BOQ baseline then looks over budget although nothing changed.

*Tested:* grades that are missing in the table (M5, M7, M60) also use the M40 value. Lean M5 concrete gets 201 kg, while the stronger M10 gets 131. M60 gets less than M50 (232).

**Fix:** Use one shared default for all three calculations. For grades outside the table, use the nearest grade and show a note.

<a id="bug-8"></a>
## 8. The estimate page can create the same project twice

**Where:** `components/phase1/Phase1FormContext.jsx:248-272`, `:304-318`

*Tested.* The page saves by itself 0.7 seconds after each change. The first save creates the project and waits several seconds for the AI. If the user fills in the next field in that time, the page still thinks that there is no project, and creates a second one.

Entering the floor area and then the number of floors is enough. The first copy stays in the list with the old values.

**Fix:** Remember that a creation is running, and send later changes only after it has finished.

<a id="bug-9"></a>
## 9. A new estimate can overwrite an existing project

**Where:** `context/ProjectContext.jsx:110-114`, `components/phase1/Phase1FormContext.jsx:171-189`, `:312-334`

*Tested.* The app selects the first project by itself after loading. "Conceptual Estimate" in the menu then opens with the data of that project. Everything typed there is saved over it after 0.7 seconds, without a question.

Only "New Estimate" or the button on the start page begins with an empty form.

**Fix:** Start empty when the page is opened from the menu. Open an existing estimate only from its project page.

<a id="bug-10"></a>
## 10. In keyword mode the chat misreads simple questions, and can apply a change

**Where:** `services/chatbot.py:316-319`, `:362-402`, `:446`

*Tested.* When the AI can't be reached, the chat looks for keywords:

- "How much carbon does steel contribute?" is an example question of the app itself. The chat answers with a proposal to swap the steel.
- "Can you **confirm** the total carbon so far?" counts as "yes" to the last proposed swap. The swap is then applied to the project for good. There is no undo.

**Fix:** Accept only short, clear answers such as "confirm" or "yes, apply it". Raise the minimum score for a swap, and check the breakdown rule first.

<a id="bug-11"></a>
## 11. The whole app stops while one file is read

**Where:** `api/phase3.py:57`, `:192`, `api/wo_carbon.py:84`, `api/uploads.py:88`, `api/boq_carbon.py:56`, `api/onboarding.py:66-97`

These functions are `async def` but do long work directly, so no other request is answered in the meantime.

*Tested:* the two work-order PDFs take 16 and 26 seconds on a fast laptop, and one BOQ takes 50 seconds. The live container has half a processor core, so it will take longer there. All users wait, also those who only open a page.

**Fix:** Write `def` instead of `async def`. FastAPI then runs them in a separate thread. See also [the double reading](OPTIMIZATIONS.md#read-each-workbook-once).

<a id="bug-12"></a>
## 12. Uploads stay on "Calculating..." for ever after a restart

**Where:** `services/job_store.py:105-117`, `:155-177`

A calculation runs inside the web server. If the container restarts or goes to sleep, the job is gone, but its record still says `running`. The comment at `job_store.py:18-24` names the problem. Nothing repairs it.

The container is allowed to go to sleep when nobody uses it, so this can happen when the user closes the page.

**Fix:** At the start, mark old `queued` and `running` jobs as failed with the text "please upload again".

<a id="bug-13"></a>
## 13. A bill with a slash in its name disappears

**Where:** `services/phase3.py:483-546`, `services/doc_store.py:193-200`

*Tested.* The name of the period is part of the storage key. A bill called `RA/12` is saved, but the list leaves out every key with a further slash. The user gets a success message and the bill never appears. It can't be deleted on the page either.

Numbers such as `RA/12` are common on bills.

**Fix:** Replace characters other than letters, digits, `-` and `_` in the key. Keep the original name inside the document.

<a id="bug-14"></a>
## 14. Chat answers about the wrong project when one name contains another

**Where:** `services/project_resolver.py:59-68`

*Tested.* Each project whose name appears in the question gets the same score, and the first one wins. For "How is *Name* Phase 2 doing?" the chat switches to the project "*Name*".

**Fix:** Prefer the longest matching name.

<a id="bug-15"></a>
## 15. Problems found while reading a bill or work order are not shown

**Where:** `services/cop_bill_parser.py:343-350`, `services/phase3_cop_engine.py:125`, `:277`, `services/phase3.py:700-790`

The bill reader compares its sum with the total printed on the document. The result (`parse_checksum_ok`) is not saved with the bill and not shown. Rows that could not be read are not shown either.

Amounts with a minus sign, such as credits, are not read at all, because the number pattern has no sign.

**Fix:** Save the check and the number of unread rows with the bill, and show a warning in the bill table.

<a id="bug-16"></a>
## 16. A copy of a project without bills gets an invented bill

**Where:** `services/phase4.py:741-758`

When a swap is confirmed for a project without bills, the copy gets a bill named "Beta Scenario" that is 100 % complete. The copy then looks like a finished building.

If there are bills, only the last one is recalculated, so the curve drops at the end as if material had been taken out.

**Fix:** Create the copy without a bill, and show the scenario as a second baseline. With bills, recalculate all of them.

<a id="bug-17"></a>
## 17. The estimate stores its own defaults as answers of the user

**Where:** `components/phase1/Phase1FormContext.jsx:47-113`, `:191-220`, `api/form.py:88-91`, `:173-179`

The form starts with 14 floors, one basement, raft foundation, M30, PPC cement and 25 % glazing. All of these are saved as "user-entered" with 100 % confidence, also when the user never looked at them. The text on the page says "estimated if left blank", but most fields can't be blank.

Values that the AI estimated are put into the form when it is opened again. The next change sends them back as "user-entered" too. If the user empties a field, the old value stays.

**Fix:** Send only fields that the user changed. Send `null` for an emptied field, and accept it on the server.

<a id="bug-18"></a>
## 18. Without the AI, fixed numbers are shown as AI estimates

**Where:** `services/llm_fallback.py:291-303`, `:313-324`, `:327-345`

When the AI does not answer, the app fills the gaps with fixed values and gives them the same label as real estimates.

The fixed steel value is 65 kg per m² for 10 floors. The app's own rule for that height is 70 to 100 (`:176-178`), so these estimates look better than a typical building.

**Fix:** Use the label `fallback-default`, which the page already knows, and a value inside the app's own range.

<a id="bug-19"></a>
## 19. Defaults are taken from a reference building of any size or type

**Where:** `services/boq_match.py:29-60`

The app has only a few reference buildings. It takes the one with the closest floor area, without a limit. A house of 500 m² gets the steel ratio of a tower with many thousand m². The building type is not compared.

**Fix:** Use a reference only when the size is within a range, for example half to double, and the type is the same.

<a id="bug-20"></a>
## 20. The comparison with a typical building is not like for like

**Where:** `services/phase3.py:835-900`, `services/calculation_engine.py:180-260`

The total from a BOQ covers 17 groups of materials. The "typical building" covers concrete, steel and glazing only. A normal building therefore looks worse than typical.

In addition, "Use as Baseline" does not send the number of floors, the type or the structure (`components/phase2/JobResultsCompare.jsx:109`), so the app compares with a general value.

**Fix:** Compare only the materials that are in both numbers. Ask for floors and type when a baseline is saved.

<a id="bug-21"></a>
## 21. Two people who save at the same time can delete each other's change

**Where:** `services/project_registry.py:104-160`, `:168-265`, `services/phase4.py:376-393`

All project names of a company are in one document. So are all recommendations and the whole change log of a project. Each change reads the document, edits it and writes it back, without a lock.

If two requests overlap, the first change is lost, for example a new project name.

**Fix:** Use one database row for each project and each log entry, or lock the row while it is changed.

<a id="bug-22"></a>
## 22. The "tamper proof" change log stays empty

**Where:** `components/reports/ReportsView.jsx:375-393`, `components/tracking/CarbonTrackingPage.jsx:351-361`, `services/phase4.py:553-593`, `:788-824`

The reports page shows a "Permanent Audit Trail" with a "Tamper Proof" badge. Swaps that are confirmed on the project page or in the sandbox create a copy and write no entry. Only a swap that is confirmed in the chat gets one.

The log is a normal document that is rewritten at each change, so the badge promises too much.

**Fix:** Add an entry for each confirmed swap. Remove the badge, or store the entries so that they can only be added.

<a id="bug-23"></a>
## 23. The chat changes the project, although the page says that a swap never does

**Where:** `components/hub/ChatBar.jsx:138-159`, `components/project/ProjectDashboard.jsx:2051`, `services/phase4.py:553-600`

The page says: confirming a swap never changes this project's own numbers. "Confirm & Apply" in the chat on the same page does change them. The numbers above the chat are not reloaded, and there is no undo.

If the same 50 % swap is confirmed twice, 75 % of the material is replaced. The second one starts from the reduced number, because the line does not remember the first swap (`services/phase4.py:248-265`).

**Fix:** Let the chat create a copy too, like the rest of the page.

<a id="bug-24"></a>
## 24. Reviewed item codes come back as not reviewed

**Where:** `services/onboarding/pipeline.py:141-211`, `components/mapping/MaterialMappingQueue.jsx:132-160`

After "Confirm", the job is loaded again. The server never removes finished rows from `review_queue`, so the full list appears again with "Needs Review" on its old number. A second person can't see what is done.

**Fix:** Remove the confirmed codes from the queue on the server.

<a id="bug-25"></a>
## 25. Old Excel files are accepted but can't be read

**Where:** `api/uploads.py:83`, `api/phase3.py:120`, `api/refine.py:47`, `api/onboarding.py:63`, `components/phase2/Phase2View.jsx:648`

The pages and the server accept `.xls`. The library openpyxl reads only `.xlsx`, so the user gets a technical error after the upload.

**Fix:** Remove `.xls` from the lists and ask the user to save the file as `.xlsx`.

<a id="bug-26"></a>
## 26. A saving is printed with a plus sign

**Where:** `components/reports/ReportsView.jsx:324`, `:151`, `:411`, `components/tracking/CarbonTrackingPage.jsx:66`, `components/project/ProjectDashboard.jsx:2351`

In the report, "Baseline vs Current" shows a saving of 5 % as "+5.0%". In the tables a minus sign is always printed before the number, so an increase of 5 % appears as "--5.0%".

**Fix:** Write one helper that prints the change with the correct sign, and use it everywhere.

<a id="bug-27"></a>
## 27. "Benchmark Status" does not show the benchmark

**Where:** `components/tracking/CarbonTrackingPage.jsx:298-309`

The card says "On Track" or "Exceeding" by comparing the projection with the project's own baseline. The text below it gives the typical building. A project can be far above typical and still show "On Track / Within".

**Fix:** Compare `projected_carbon_per_sqm` with `typical_carbon_per_sqm`.

<a id="bug-28"></a>
## 28. The tracking page shows 0.0 for projects with monthly bills

**Where:** `components/tracking/CarbonTrackingPage.jsx:259-267`, `components/project/ProjectDashboard.jsx:1774-1790`

If all bills are of the kind "this period only", "Cumulative Incurred" is 0.0 t. The project page shows the last month under "Billed to Date" for the same project. Neither adds up the months.

**Fix:** Add up the monthly bills on the server and show the same number on both pages.

<a id="bug-29"></a>
## 29. The cost says "Inflation Adjusted" but it isn't

**Where:** `components/phase1/ConceptualEstimatePage.jsx:551`, `services/cost_adjustment.py:87-108`, `services/cost_estimation.py:73-80`, `:135`

The adjustment needs the year of the reference prices. The upload pages never ask for it, so the server applies no adjustment. The label is always shown.

When the year is known, the factor comes from a new AI request at each calculation. The same project can then show a different price each time.

**Fix:** Ask for the year when a reference is saved. Use a published price index, and hide the label when no adjustment was made.

<a id="bug-30"></a>
## 30. The name of an upload is lost when the page is reloaded

**Where:** `components/phase2/Phase2View.jsx:38`, `:51`, `:192`, `components/phase2/JobResultsCompare.jsx:140-160`

The project name is a required field, but it is kept only in the memory of the browser tab. After a reload the user has to type it again. The floor area starts with 25,000, so the check for a missing area can never warn.

**Fix:** Save the name with the job on the server. Leave the floor area empty at the start.

<a id="bug-31"></a>
## 31. The operational page uses an older value for grid electricity

**Where:** `services/operational_emissions.py:53-60`, `data/ice_db/ice_db_factors.json`

Operational emissions use 0.727 kg per kWh. The rest of the app uses 0.712 for the same year (FY2024-25), from a newer edition of the same source. The difference is 2 %. The value is written in the code.

**Fix:** Read the factor from the shared data file, and store it with each entry.

<a id="bug-32"></a>
## 32. The default bill date is yesterday until 05:30

**Where:** `components/project/ProjectDashboard.jsx:986`, `:1258`, `:1512`

`toISOString()` gives the date in London time. In India it is still the day before until 05:30 in the morning.

**Fix:** Build the date from the local year, month and day.

<a id="bug-33"></a>
## 33. No page to add a company

**Where:** `context/ProjectContext.jsx:213-224`, `components/common/Navbar.jsx:27`

The server can add companies. The only form for it is in `Navbar.jsx`, which is not used any more.

**Fix:** Add the form to the company menu in `AppShell.jsx`, or remove the function.

<a id="bug-34"></a>
## 34. A project that runs exactly to plan is shown as 74 % over budget

**Where:** `services/phase3.py:975-995`, `components/tracking/CarbonTrackingPage.jsx:141`, `:277-306`

*Tested* with the real code and the first reference BOQ as baseline.

The projected total is "carbon so far, divided by the part of the money that is billed". This assumes that carbon grows evenly with cost. It doesn't: concrete and steel come first, and they hold most of the carbon.

In the reference BOQ, concrete and reinforcement steel are 49 % of the money but 85 % of the carbon. If every quantity is used exactly as planned, the page shows:

| Finished and billed | Part of the money | Carbon so far | Projected total | Shown as |
|---|---|---|---|---|
| Structure | 49.1 % | 42,679 t | 86,959 t | +73.5 %, "Exceeding" |
| Structure, walls and plaster | 57.6 % | 47,761 t | 82,885 t | +65.4 %, "Exceeding" |
| Everything | 100 % | 50,108 t | 50,108 t | 0 %, "On Track" |

So nearly every project looks bad until it is finished, and a real overrun can't be told apart from a normal one.

**Fix:** Compare like with like. The bill and the baseline are both stored by material. Projected total = baseline + (carbon billed so far − carbon that the baseline has for the same quantities). Until then, show "carbon so far" without a projection.

<a id="bug-35"></a>
## 35. With an early estimate as baseline, the percentage done is almost twice too high

**Where:** `services/phase3.py:662-672`, `:977-979`, `services/cost_estimation.py:94-106`

*Tested.* The cost of an early estimate covers concrete and steel only. A bill covers everything: tiles, doors, paint and so on. The two amounts are divided by each other to get the percentage done.

With an estimate for 200,000 m² and bills from the reference BOQ:

| Really billed | Shown as done | Projected total (real total: 50,108 t) |
|---|---|---|
| 25 % | 44.9 % | 27,874 t |
| 50 % | 89.9 % | 27,874 t |
| 100 % | 179.8 % | 27,874 t |

**Fix:** For this kind of baseline, use only the percentage that is written on the bill, or ask the user for it. Don't calculate it from the money.

<a id="bug-36"></a>
## 36. The thickness in the text of a line is ignored

**Where:** `services/boq_carbon/engine.py:374-382`, `:410-413`

*Tested.* For lines in m², every wall counts as 200 mm thick and every plaster as 15 mm. The thickness is written in most lines, but the calculation does not read it.

| Line in the reference BOQs | Written | Counted | Effect in the first / second BOQ |
|---|---|---|---|
| "2 Coats of Coarse Putty thickness up to 4mm" | 4 mm | 15 mm of cement plaster | 845 t / 1,782 t too much (1.7 % / 3.6 % of the project) |
| "Cement Screed Concrete Flooring of 35mm average thickness" | 35 mm | 15 mm | 1,476 t / 1,772 t too little |
| Block walls of 150 mm | 150 mm | 200 mm | a third too much |

In these two files the first two errors nearly cancel each other. That is luck.

**Fix:** Read the first "… mm thick" of the text and use it when it is plausible (for example 3 to 100 mm for plaster, 75 to 400 mm for walls). Show the thickness in the note of the line.

<a id="bug-37"></a>
## 37. Dense concrete blocks, gypsum plaster and masonry have the wrong weight

**Where:** `data/ice_db/emission_factors.json`: `blockwork_dense`, `plaster_gypsum`, `masonry`

| Material | Value in the file | Problem |
|---|---|---|
| Dense concrete blocks | 700 kg per m³ | This is the weight of light AAC blocks. The Indian standard [IS 2185](https://infralens.in/code/IS-2185-Part-1-2005) asks for at least 1,500 for load-bearing hollow blocks, and solid ones are heavier. The carbon is less than half of what it should be |
| Gypsum plaster | 1,900 kg per m³ | This is the weight of cement plaster. Gypsum plaster has roughly 800 to 1,250, for example 9.3 kg per m² at 11 mm in a [data sheet](https://www.gyproc.ie/documents/product-datasheets/pds-gyproc-ireland-hard-coat-25kg.pdf.pdf). Counted about twice too high (797 t and 718 t in the reference BOQs) |
| "Masonry" without a type | 0.246 kg CO₂e per **m²** | A brick wall has 130 and a block wall 22 to 69 in the same file. 0.246 looks like a value per kg |

A swap from dense blocks to AAC therefore shows three times more carbon (242 t become 749 t). With the right weight the difference is small.

**Fix:** Correct the three values and write the source next to each.

<a id="bug-38"></a>
## 38. Without the AI, the swap page misreads simple requests

**Where:** `services/boq_carbon/swap_sandbox.py:146-193`, `:371-423`

*Tested.* When the AI can't be reached, the page looks for keywords:

| Request | Understood as |
|---|---|
| "change concrete from M40 to M30" | change to **M40**, because the first grade is taken |
| "change the blockwork to AAC block" (the example that the page itself gives) | not understood: "blockwork" and "AAC block" are the same material for it |
| "use a popular low carbon option for steel" | plaster of Paris, because "popular" contains "pop" |

**Fix:** Take the material and grade after "to", "with" or "by" as the target. Look for whole words only.

<a id="bug-39"></a>
## 39. A deleted project can come back

**Where:** `api/projects.py:184-186`, `services/project_registry.py:324-346`

*Tested.* Deleting removes the name first and the data afterwards. The list of projects adds every project again that has data but no name. If another user opens a page in between, the name is written back. The project then stays in the list without any data. The database is far away, so the time in between is long enough for this to happen.

**Fix:** Delete the data first and the name last. A list should never write.

<a id="bug-40"></a>
## 40. The foundation type adds concrete to the whole building

**Where:** `services/calculation_engine.py:66-77`, `:228-231`, `:263-266`

*Tested.* In the early estimate a raft foundation adds 20 % and a pile foundation 35 % to **all** concrete of the building, whatever its height. For 50,000 m² a raft adds 4,500 m³ of concrete, both for 4 floors and for 40 floors. But a tower with 40 floors has a tenth of the ground area.

The form starts with "raft", so most estimates have this extra amount.

**Fix:** Calculate the foundation from the ground area (floor area divided by the number of floors) and a thickness.

<a id="bug-41"></a>
## 41. All scenario copies of a project have the same name

**Where:** `services/phase4.py:688-689`

*Tested.* Each confirmed swap makes a copy called "*Name* — Material Change Projects (Beta)". Two swaps give two projects with the same name. A copy of a copy gets the ending twice.

**Fix:** Put the swap into the name, for example "*Name* — 30 % PSC".

<a id="bug-42"></a>
## 42. After a swap, the charts still show the old material

**Where:** `services/phase4.py:266-303`

*Tested.* When brick is swapped for AAC blocks, the lines get the new carbon value but keep the material "brick". The charts of the copy show a lot of brick with a strange value and no AAC. A second swap of the AAC blocks finds nothing.

**Fix:** When only a part is swapped, split the line in two: one with the old material and one with the new.

<a id="bug-43"></a>
## 43. An upload with a wrong second file leaves a job that never ends

**Where:** `api/uploads.py:219-240`

If a BOQ and a work order are sent together and the work order is not a PDF, the server first saves the job for the BOQ and then answers with an error. The job is never started and stays "queued". See also [bug 12](#bug-12).

**Fix:** Check both files before a job is saved.
