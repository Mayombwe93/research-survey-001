# NGO Survey Data Validation & Reporting Automation

**Automating survey data validation, cleaning and reporting for community programmes using n8n and Google Sheets.**

Portfolio project for data-operations automation in NGOs, research teams and community organisations.
Built and tested by Mayombwe David on a self-hosted n8n instance (version 2.33.7) with a Google Form, a Google Sheet, Gmail and a Telegram bot.

> **Data notice.** Every record in this repository is **synthetic** (made-up names, `example.org` e-mails and numbered test phones). No real participant data, credentials, tokens, chat IDs or private links are included. Placeholders such as `YOUR_GOOGLE_SHEET_ID` must be replaced with your own values.

---

## 1. The problem

A community organisation collects survey responses from field participants through Google Forms. The programme team receives dozens to hundreds of responses each week, and the raw data often contains:

- missing phone numbers, consent answers and participant IDs;
- duplicate participant records;
- inconsistent district names;
- invalid ages, phone numbers and dates.

Staff spend several hours each week checking spreadsheets, fixing errors and preparing reports. Duplicates are often missed, reports are delayed, and it is hard to trust the figures used for programme decisions.

## 2. The goal

Turn raw survey intake into a clean, documented reporting dataset, **with a human making the final decision on anything uncertain**. The workflow:

1. collects survey responses automatically on submission;
2. validates each record against documented rules, with a specific reason code for each issue;
3. detects exact and possible duplicates;
4. standardises district names using a defined mapping list;
5. checks consent and participant ID;
6. writes only approved records to a clean reporting dataset;
7. alerts staff when records need review;
8. handles failures safely and does not create duplicates on a re-run.

## 3. Tools used

| Tool | Role |
|---|---|
| **n8n** (self-hosted, 2.33.7) | Orchestration, validation logic, error handling |
| **Google Forms** | Survey intake |
| **Google Sheets** | Raw data, review queue, clean reporting data, audit log, dashboard |
| **Gmail** | Staff alerts and administrator failure alerts |
| **Telegram Bot** | Urgent alerts for high-severity records |
| **GitHub** | Workflow export, documentation, test data and results |

## 4. System design

Original data is never overwritten. The Google Sheet has these tabs:

| Tab | Purpose |
|---|---|
| `Form Responses 1` | Created by Google Forms; the source for the workflow |
| `Raw_Submissions` | Every original submission, exactly as received, with a unique `Record_ID` |
| `Needs_Review` | Records with validation issues, possible duplicates, or missing consent or ID, with reason codes and severity |
| `Clean_Reporting_Data` | Approved, standardised records ready for reporting |
| `Audit_Log` | Validation decisions, run summaries, alerts and failures |
| `Dashboard` | Data-quality and submission summaries (live formulas) |

![Workflow diagram](docs/workflow-diagram.png)

## 5. How the workflow runs

Two workflows are provided in `workflow/`:

- **`research survey 001`** (main) has two entry points that share one pipeline:
  - *Form Response Added* (Google Sheets Trigger, checks every 5 minutes) processes new submissions automatically.
  - *Manual Batch Run* reads every row of `Form Responses 1`, for the first load, re-run safety checks and recovery.
- **`research survey 001 - Error Handler`** starts only when the main workflow fails in an automatic run. It e-mails the administrator first, then logs a `WORKFLOW_ERROR` row in `Audit_Log`.

Pipeline steps:

1. **Intake.** Each submission is saved to `Raw_Submissions` with a deterministic `Record_ID` (timestamp plus a short hash of name, e-mail, phone and participant ID).
2. **Validation.** Six checks, each with its own reason code (see the table below).
3. **Duplicate detection.** Exact duplicates (same normalised phone, e-mail or participant ID) and possible duplicates (same district, similar name, different phone and ID).
4. **Standardisation.** District variants are mapped to a standard name, dates become `YYYY-MM-DD`, phones become `+256XXXXXXXXX`, names are trimmed.
5. **Routing.** Approved records go to `Clean_Reporting_Data`; everything else goes to `Needs_Review`. Possible duplicates stay in review until a human decides. No record is ever deleted.
6. **Alerts.** Staff receive one Gmail summary of records needing review. High-severity records (missing consent, exact or possible duplicates) also trigger a Telegram message. Alerts contain only record IDs, participant IDs and reason codes, never names or phone numbers.
7. **Audit.** One `Audit_Log` row per record decision, plus one run-summary row. The audit entry is written only after alerts succeed, so `Alert_Sent` is truthful.
8. **Re-run safety.** Every write is an upsert keyed on `Record_ID` (or `Log_ID`). A second run creates no new records, no duplicate audit entries and no repeat alerts.

| Check | Rule | Reason code |
|---|---|---|
| Phone number | Present and valid after normalisation | `MISSING_PHONE`, `INVALID_PHONE` |
| Age | Whole number from 15 to 35 | `INVALID_AGE` |
| Date | Valid calendar date (`YYYY-MM-DD` or `DD/MM/YYYY`) | `BAD_DATE_FORMAT` |
| Consent | Present (a "no" answer counts as missing) | `MISSING_CONSENT` |
| Participant ID | Present | `MISSING_PARTICIPANT_ID` |
| District | Matches the mapping list | `DISTRICT_UNMATCHED` |
| Exact duplicate | Later record matches an earlier one on phone, e-mail or participant ID | `DUPLICATE_EXACT` |
| Possible duplicate | Same district, similar name, different phone and ID | `DUPLICATE_POSSIBLE` |

Full details are in [`docs/validation-rules.md`](docs/validation-rules.md).

## 6. Testing

Tested with a synthetic dataset of **200 records**: 173 clean records and 27 seeded test records, plus ten test cases (TC-01 to TC-10). Full results are in [`tests/test-results.md`](tests/test-results.md).

| Metric | Measured result |
|---|---|
| Seeded cases handled as expected | **27 of 27** (25 flagged with the correct reason code, 2 district variants correctly standardised and accepted) |
| Defect-detection rate | **25 of 25** records that should be held were held, each with the correct code |
| False-positive rate | **0 of 173** clean records wrongly flagged |
| Duplicate precision | **5 of 5** duplicate pairs (2 exact, 3 possible) correctly flagged |
| Re-run safety | **0** new rows in `Raw_Submissions`, `Clean_Reporting_Data` and `Needs_Review` after a second run; `Audit_Log` gained 1 summary row and no repeated record entries; no repeat alerts |
| Error recovery | **1 of 1** simulated failures was logged and the administrator alerted; recovery by re-running created no duplicate rows |

> "Tested with 200 synthetic survey records, including 27 seeded validation, duplicate, consent and participant-ID cases. The workflow handled all 27 as expected (25 flagged with the correct reason code, 2 district variants standardised and accepted), produced no false positives among 173 clean records, deleted no submissions, and created no duplicates on a second run."

## 7. Known limitations

- This is a **synthetic test environment**, not a live NGO deployment.
- Possible duplicates require **human confirmation** in `Needs_Review`; the workflow does not process reviewer decisions automatically.
- District standardisation uses a **defined mapping list** (135 districts plus Kampala, with spelling aliases; see `docs/district-list.md`). It was compared with a published list on 5 December 2026 but is not an official gazette, so check it against the current Uganda Bureau of Statistics list before real use. Towns and municipalities inside a district are flagged for review, not guessed.
- Phone validation covers **Uganda numbers** (`+256`) only.
- The failure test (TC-10) used **one new live submission**, not a 200-record batch; three tries are configured on the failing node, but individual attempts were not itemised in the test evidence.
- The system does not yet connect to KoboToolbox, SurveyCTO or ODK.
- The dashboard is Google Sheets-based; Looker Studio is a future improvement.
- While the Google OAuth app is in **Testing** status, sign-ins expire after about 7 days and must be renewed.

## 8. Repository structure

```
/README.md                           this document
/workflow/                           n8n exports (main and error workflows, sanitised)
/data/                               synthetic dataset and seeded-case log
/tests/                              test results (add your screenshots in tests/screenshots/)
/docs/validation-rules.md            rules and reason codes
/docs/district-list.md               district mapping list, source and how to edit it
/docs/workflow-diagram.png           workflow map
/docs/setup.md                       setup instructions
```

## 9. Skills demonstrated

Survey data intake automation, data validation, data quality control, duplicate detection, field standardisation, exception handling, error handling, re-run safety, Google Workspace integration, process documentation, test design.

## 10. Portfolio summary (LinkedIn / CV)

> Built and tested an n8n and Google Sheets workflow that automates survey data intake, validation, duplicate detection, standardisation and alerts for community programmes. Each failed check produces a specific reason code, possible duplicates are held for human review, and workflow failures trigger their own alerts. Tested on 200 synthetic records with 27 seeded cases. Full workflow, tests and documentation are on GitHub.
