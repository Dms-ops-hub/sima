# Sima documentation

Sima measures the embodied carbon of building projects. It starts with an early estimate, then uses the priced bill of quantities (BOQ) or the work order, and later follows the bills during construction.

| Document | What is in it |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the app works, with diagrams |
| [FILES.md](FILES.md) | What each file does, one line each |
| [BUGS.md](BUGS.md) | Things that behave wrongly, worst first |
| [ISSUES.md](ISSUES.md) | Privacy, data and operations risks |
| [CLEANUP.md](CLEANUP.md) | Dead code, duplicates and leftovers |
| [OPTIMIZATIONS.md](OPTIMIZATIONS.md) | Ways to make it faster |

## Fix these first

1. [The live app can't reach its database](BUGS.md#bug-1). Users see an empty portfolio.
2. [Baselines from the project page always use 25,000 m²](BUGS.md#bug-2), and [portfolio totals count scenario copies](BUGS.md#bug-3).
3. [A project that runs exactly to plan is shown as 74 % over budget](BUGS.md#bug-34), because the projection assumes that carbon grows evenly with cost.
4. [Units such as "Cum." and "m³" count as zero](BUGS.md#bug-5), [lines are sorted into the wrong material](BUGS.md#bug-6), and [the thickness in the text is ignored](BUGS.md#bug-36).
5. [The same concrete counts 16 % higher in bills than in the BOQ](BUGS.md#bug-7).
6. [A new estimate can overwrite an existing project](BUGS.md#bug-9) or [be created twice](BUGS.md#bug-8).
7. [Reading a large BOQ takes ten times longer than needed](OPTIMIZATIONS.md#read-each-workbook-once), and [the whole app stops meanwhile](BUGS.md#bug-11).

## What works well

- Both sample work orders are read completely: 4,372 and 7,910 items, and the sums match the totals printed on the documents.
- Numbers come from the calculation code. The AI only reads text and never supplies a carbon result for a BOQ, work order or bill.
- The emission factors are versioned, and each result names the source of its factor.

## How this was written

- Based on branch `main` at commit `7847e2c`. Line numbers refer to that commit.
- All code of the server in `backend/app` was read, and all pages of the web app that can be opened. The 21 web files that nothing uses, the scripts and the tests were only looked through.
- A second review compared the results of the calculations with the sample files and with each other. It added bugs 34 to 43.
- The calculation code was run on its own with the sample files. Five web pages were run in a browser with invented data. Bugs found that way are marked *tested*.
- The test suite was not run, because its packages were not installed on the test computer.
- On the live service only read requests were made. Nothing was changed there.
- No application code was changed.
