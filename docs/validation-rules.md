# Validation rules and reason codes

This document describes exactly what the workflow checks. The logic lives in two Code nodes of the main workflow: **Prepare Records** (builds the record ID) and **Validate and Classify** (rules, duplicates, standardisation). The shared helper functions, including the district list, are at the top of both nodes.

## 1. Record ID

Each submission gets a deterministic ID so that running the workflow again updates the same row instead of creating a new one.

```
Record_ID = REC-<YYYYMMDDHHMMSS from the form timestamp>-<8-character hash>
```

The hash (FNV-1a, 32-bit, shown in hexadecimal capitals) is computed from: full name, e-mail, phone digits and participant ID, each trimmed and lower-cased and joined with `|`. If two submissions produce the same ID in one batch, the later one gets the suffix `-2`, `-3` and so on.

## 2. Field checks

| Check | Rule | Reason code |
|---|---|---|
| Phone: missing | Blank after trimming | `MISSING_PHONE` |
| Phone: invalid | Not a valid Uganda number after normalisation (see 2.1) | `INVALID_PHONE` |
| Age | A whole number from **15 to 35**. Blank, text, decimals and out-of-range values fail | `INVALID_AGE` |
| Survey date | A real calendar date in `YYYY-MM-DD` or `DD/MM/YYYY` (also `-` or `.` as separators), year 2000 to 2100. `31/02/2026` and `next week` fail | `BAD_DATE_FORMAT` |
| Consent | Present. A value starting with *no, n, false, declined, refused* or *disagree* counts as missing | `MISSING_CONSENT` |
| Participant ID | Present after trimming | `MISSING_PARTICIPANT_ID` |
| District | Matches the mapping list (see 2.2) | `DISTRICT_UNMATCHED` |

A record can carry several reason codes at once; they are joined with a comma in `Reason_Codes`.

### 2.1 Phone normalisation

1. Remove spaces, hyphens, dots and brackets.
2. Remove a leading `+` or `00`.
3. If the number starts with `256` and has 12 digits, drop the `256`. If it starts with `0` and has 10 digits, drop the `0`.
4. The remaining 9 digits must match `[347]` followed by 8 digits.
5. The standard form is `+256` followed by those 9 digits, for example `0700000001` becomes `+256700000001`.

`256700000001`, `+256 700 000 001` and `0700000001` all normalise to the same value, which is how duplicates in different formats are found.

### 2.2 District standardisation

A district is compared in a normalised form: lower case, accents removed, anything that is not a letter replaced by a space, extra spaces collapsed. A trailing word `district`, `dist`, `city` or `municipality` is also tried without. Then it is looked up in the mapping list (136 names: the 135 districts plus Kampala, plus aliases for alternative spellings such as `Luwero` and `Luweero`, `Kassanda` and `Kasanda`, and for the city of Fort Portal). The full list and its source are in [`district-list.md`](district-list.md).

| Input | Output |
|---|---|
| `kampala` | `Kampala` |
| `KAMPALA DISTRICT` | `Kampala` |
| `Kmpla Town` | not matched: `DISTRICT_UNMATCHED` |

The list is in the `DISTRICTS` and `DISTRICT_ALIASES` constants at the top of the two Code nodes. Review it against the current official list before real use, and extend it for your region.

## 3. Duplicate detection

Records are ordered by submission timestamp (then `Record_ID`). Each record is compared with **all earlier records** in `Raw_Submissions`. The earliest record stays eligible; later ones are flagged. Nothing is deleted.

| Type | Rule | Reason code |
|---|---|---|
| Exact duplicate | A later record matches an earlier one on the **normalised valid phone**, the **e-mail** (case-insensitive) or the **participant ID** (case-insensitive). Blank values never match | `DUPLICATE_EXACT` |
| Possible duplicate | Not an exact duplicate, but: same **standardised district**; the names have the **same number of words (at least two)**; and after sorting the words, each pair of words is at least **79% similar** (Levenshtein distance); and the **phone and participant ID differ** | `DUPLICATE_POSSIBLE` |

Example: `Sarah Nakato` and `Sara Nakatoo` in the same district, with different phones and IDs, give `DUPLICATE_POSSIBLE` for the later record. Possible duplicates are never written to `Clean_Reporting_Data` until a reviewer decides.

## 4. Severity

| Severity | Reason codes |
|---|---|
| **High** | `MISSING_CONSENT`, `DUPLICATE_EXACT`, `DUPLICATE_POSSIBLE` |
| **Medium** | every other code |

## 5. Standardisation applied to approved records

| Field | Standard form |
|---|---|
| Phone | `+256XXXXXXXXX` |
| Age | whole number |
| District | name from the mapping list |
| Survey date | `YYYY-MM-DD` |
| Full name | trimmed, repeated spaces collapsed |
| Everything else | trimmed |

`Raw_Submissions` always keeps the **original** values. `Needs_Review` also shows the original values, so a reviewer sees exactly what was submitted.

## 6. Missing participant ID

A record without a participant ID is held in `Needs_Review` and receives a **temporary review ID** (`TMP-` followed by the record ID). No permanent ID is ever assigned by the workflow.

## 7. Where each record goes

| Outcome | Written to |
|---|---|
| No reason codes | `Clean_Reporting_Data` (and `Raw_Submissions`) |
| Any reason code | `Needs_Review` (and `Raw_Submissions`) |

Review columns in `Needs_Review` (`Review_Status`, `Reviewer_Decision`, `Reviewed_By`, `Review_Date`, `Notes`) are **never written by the workflow**, so a reviewer's work is not overwritten on a re-run. A blank `Review_Status` means the record is still pending.

## 8. Alerts

| Alert | When | Content |
|---|---|---|
| Staff e-mail (Gmail) | At least one review record that has **not been logged before** | Record IDs, participant IDs, reason codes, severity |
| Urgent message (Telegram) | At least one **high-severity** record not logged before | Record IDs, participant IDs, reason codes (up to 10 lines) |
| Administrator e-mail (error workflow) | The main workflow fails in an automatic run | Workflow name, failed node, error text, recovery instruction |

A record counts as "logged" once its `LOG-<Record_ID>` row exists in `Audit_Log`. Because that row is written after the alerts succeed, a failed run is retried by the next run, and a successful run is never alerted twice.

## 9. Audit log

| Event type | Log_ID | Written |
|---|---|---|
| `VALIDATION_DECISION` | `LOG-<Record_ID>` | once per record, after alerts succeed |
| `RUN_SUMMARY` | `LOG-<run ID>-SUMMARY` | once per run |
| `WORKFLOW_ERROR` | `LOG-ERR-<execution ID>` | by the error workflow |

All writes are upserts on `Log_ID`, so re-runs never duplicate record entries.
