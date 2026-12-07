# Test results

**Date of testing:** 5 December 2026 (UTC)
**Environment:** self-hosted n8n 2.33.7; Google Form, Google Sheet, Gmail and Telegram bot; Google OAuth app in Testing status
**Dataset:** `data/synthetic-dataset-200.csv` (200 synthetic records: 173 clean and 27 seeded) with the case list in `data/seeded-case-log.csv`
**Method:** the dataset was loaded into `Form Responses 1`; the main workflow was run once with **Manual Batch Run** and the result tabs were checked row by row against the seeded-case log. TC-09 was a second identical run. TC-10 used a real Google Form submission and the published workflow.

## Results

| ID | Expected result | Actual result | Pass/Fail | Issues found | Notes |
|---|---|---|---|---|---|
| TC-01 | Clean records enter the clean dataset | 175 rows in `Clean_Reporting_Data`: the 173 clean records plus the 2 accepted district variants. No `Needs_Review` row for any of the 173 | **Pass** | 0 | |
| TC-02 | Missing phone flagged (4) | 4 of 4 held with `MISSING_PHONE` (P3174 to P3177); none in the clean tab | **Pass** | 0 | |
| TC-03 | Invalid age, phone, date flagged (11) | 11 of 11 held with the correct code: 4 `INVALID_AGE` (P3178 to P3181), 4 `INVALID_PHONE` (P3182 to P3185), 3 `BAD_DATE_FORMAT` (P3186 to P3188); none in the clean tab | **Pass** | 0 | |
| TC-04 | Exact duplicate held, first kept (2) | 2 of 2 held with `DUPLICATE_EXACT` (P3189, P3190). The first records (P3010, P3011) stayed in `Clean_Reporting_Data`. Both rows of each pair remain in `Raw_Submissions` | **Pass** | 0 | Matched on a phone written as `+256…` against the same number written as `07…` |
| TC-05 | Possible duplicate held for review (3) | 3 of 3 held with `DUPLICATE_POSSIBLE` (P3191 to P3193); none auto-removed; none in the clean tab | **Pass** | 0 | Severity High |
| TC-06 | District standardised or unknown flagged | `kampala` (P3194) and `KAMPALA DISTRICT` (P3195) written as `Kampala` in the clean tab; `Kmpla Town` (P3196) held with `DISTRICT_UNMATCHED` | **Pass** | 0 | Only 1 of the 3 variants is flagged by design |
| TC-07 | Missing consent flagged, high alert (2) | 2 of 2 held with `MISSING_CONSENT` (P3197, P3198), severity High; both appeared in the Telegram high-severity message (7 records in total); neither in the clean tab | **Pass** | 0 | |
| TC-08 | Missing participant ID flagged (2) | 2 of 2 held with `MISSING_PARTICIPANT_ID`, each with a `TMP-…` temporary review ID; no permanent ID assigned; neither in the clean tab | **Pass** | 0 | |
| TC-09 | Re-run creates no new records | After the second run `Raw_Submissions` had 200 rows, `Clean_Reporting_Data` 175 and `Needs_Review` 25 (all unchanged). `Audit_Log` gained exactly 1 row (the run summary, "200 already logged earlier"). No e-mail and no Telegram message were sent | **Pass** | 0 | |
| TC-10 | Failure retried, logged, alerted, recoverable | A real form submission (P3201) started an automatic run that failed at the **TC-10 Simulated Failure** node after the record was saved to `Raw_Submissions`. The administrator received an e-mail (workflow name, failed node, error text, recovery instruction). `Audit_Log` got a `WORKFLOW_ERROR` row with `Alert_Sent` = "Yes - Gmail to administrator". `Clean_Reporting_Data` was untouched (175). After the node was disabled and **Manual Batch Run** was executed, P3201 appeared **once** in `Raw_Submissions` (201 rows) and once in `Clean_Reporting_Data` (176 rows); `Needs_Review` stayed at 25; `Audit_Log` gained the record's decision and one run summary | **Pass, with limits** | 0 | The failed run lasted about 31 seconds. Retry is configured (3 tries, 2 seconds apart) but individual attempts were not itemised, so retries are not claimed as observed. The test used one new submission, not a 200-record batch |

## Pass criteria for the whole run

| Criterion | Result |
|---|---|
| All seeded records that should be held carry the correct reason code | 25 of 25 |
| The 2 mapped district variants are standardised and accepted | 2 of 2 |
| No false positives among the 173 clean records | 0 of 173 |
| No record is deleted from `Raw_Submissions` | Met (200 rows after the first run; 201 after the TC-10 record) |
| Only approved, standardised records enter `Clean_Reporting_Data` | Met |
| Possible duplicates stay in `Needs_Review` until a human decides | Met (3 of 3) |
| The second run creates no new records | Met |
| A simulated failure is logged and alerted, with no duplicate processing after recovery | Met |

## Metrics

| Metric | Formula | Result |
|---|---|---|
| Seeded cases handled as expected | handled as expected / 27 | **27 / 27** |
| Defect-detection rate | correctly flagged / seeded cases that should be flagged | **25 / 25 (100%)** |
| False-positive rate | clean records wrongly flagged / 173 | **0 / 173 (0%)** |
| Duplicate precision | correct duplicate flags / 5 duplicate pairs | **5 / 5** |
| Re-run safety | new rows after the second run | **0** (plus 1 audit summary row) |
| Error-recovery success | failures logged and alerted / simulated failures | **1 / 1** |

The Dashboard tab agreed with these figures after the TC-10 record was added: 201 submissions, 176 in clean data (87.6%), 25 in review, 7 high severity, 1 workflow failure logged.

## Notes on the test plan

- The plan counts **27 seeded cases**, but only **25** should be held. In TC-06 two of the three district variants are meant to be standardised and accepted, so the correct statement is "27 of 27 handled as expected, 25 flagged and 2 accepted".
- The TC-10 record (P3201) is a 201st record. Results for the original 200 are reported above; the extra record is included in the Dashboard figures.

## Issues found while commissioning (set-up and integration, not test failures)

These appeared before the final runs and were fixed; they are listed for transparency and are documented in `docs/setup.md`.

| Issue | Fix |
|---|---|
| A tab reference written as `gid=<number>` in the exported file could not be resolved | Tabs are now addressed by name |
| Re-selecting the Sheet dropdown in a write node cleared the column mapping (`columns.matchingColumns is required`) | Edit the files before importing; a re-creation table is in the setup guide |
| Telegram rejected the alert text (`can't parse entities`) because Markdown treats the underscores in reason codes as formatting | Parse Mode set to HTML |
| The first Telegram Chat ID was the bot's own ID (`Forbidden: the bot can't send messages to the bot`) | Use the personal chat ID from `getUpdates` |
| Google sign-in ended with `Error: Unauthorized` | Open n8n at the same address as the OAuth redirect URI |

## Evidence

Add screenshots to `tests/screenshots/`; the file `tests/screenshots/README.md` lists what to capture and how to hide private details.
