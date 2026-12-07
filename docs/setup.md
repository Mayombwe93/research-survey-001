# Setup instructions

Estimated time: 1.5 to 2 hours the first time. Tested on **self-hosted n8n 2.33.7**. You need:

- an n8n instance reachable over **HTTPS** (Google sends the sign-in back to it);
- a Google account that owns the Form and Sheet;
- a Telegram account;
- a text editor.

> **Security first.** Client IDs, Client Secrets, bot tokens, chat IDs and e-mail addresses are entered **only inside n8n** (or in your local copy of the files). Never commit them to GitHub. Exports from your own n8n contain your e-mail address and chat ID, so sanitise them before sharing.

## 1. Create the Google Form

Create a form with these questions. The **question titles become the column headers**, so they must match exactly.

| Question title | Notes |
|---|---|
| Participant ID | short answer |
| Full Name | short answer |
| Phone Number | short answer (text, so leading zeros are kept) |
| Email | short answer |
| Age | short answer |
| District | short answer |
| Survey Date | short answer (`YYYY-MM-DD`) |
| Consent | required; the agree answer, for example `Yes, I agree to take part in this survey` |

In the form, open **Responses → Link to Sheets → Create a new spreadsheet**. This creates the tab **`Form Responses 1`** with the headers `Timestamp, Participant ID, Full Name, Phone Number, Email, Age, District, Survey Date, Consent`.

## 2. Add the other tabs and headers

In the same spreadsheet add five tabs with **exactly** these names and header rows (row 1):

| Tab | Headers |
|---|---|
| `Raw_Submissions` | Record_ID, Timestamp, Participant_ID, Full_Name, Phone, Email, Age, District, Survey_Date, Consent |
| `Needs_Review` | Record_ID, Timestamp, Participant_ID, Full_Name, Phone, Email, Age, District, Survey_Date, Consent, Reason_Codes, Severity, Temporary_Review_ID, Review_Status, Reviewer_Decision, Reviewed_By, Review_Date, Notes |
| `Clean_Reporting_Data` | Record_ID, Participant_ID, Full_Name, Phone, Email, Age, District, Survey_Date, Consent, Processed_At |
| `Audit_Log` | Log_ID, Timestamp, Workflow_Run_ID, Record_ID, Event_Type, Decision, Reason_Codes, Alert_Sent, Details |
| `Dashboard` | see below |

**Dashboard** (cells and formulas):

| Cell | Content |
|---|---|
| A1 | `Data-quality summary` |
| A3 / B3 | `Metric` / `Value` |
| A4 / B4 | `Total submissions received` / `=COUNTA(Raw_Submissions!A2:A)` |
| A5 / B5 | `Records in Clean_Reporting_Data` / `=COUNTA(Clean_Reporting_Data!A2:A)` |
| A6 / B6 | `Records in Needs_Review` / `=COUNTA(Needs_Review!A2:A)` |
| A7 / B7 | `High-severity records in Needs_Review` / `=COUNTIF(Needs_Review!L2:L,"High")` |
| A8 / B8 | `Share of submissions in clean data` / `=IF(B4=0,0,B5/B4)` (format as percentage) |
| A9 / B9 | `Workflow failures logged` / `=COUNTIF(Audit_Log!E2:E,"WORKFLOW_ERROR")` |
| A12 / B12 | `Reason code` / `Records in Needs_Review` |
| A13 to A21 | `MISSING_PHONE`, `INVALID_PHONE`, `INVALID_AGE`, `BAD_DATE_FORMAT`, `MISSING_CONSENT`, `MISSING_PARTICIPANT_ID`, `DISTRICT_UNMATCHED`, `DUPLICATE_EXACT`, `DUPLICATE_POSSIBLE` |
| B13 to B21 | in B13: `=COUNTIF(Needs_Review!$K$2:$K,"*"&A13&"*")`, then fill down to B21 |

Copy the spreadsheet ID from its address (the long code between `/d/` and `/edit`).

## 3. Google Cloud: APIs, consent screen and OAuth clients

1. In [Google Cloud Console](https://console.cloud.google.com) create a project.
2. **APIs & Services → Library**: enable **Google Sheets API**, **Google Drive API** and **Gmail API**. (n8n's Sheets nodes need the Drive API as well.)
3. **Google Auth Platform → Get started**: app name of your choice, your e-mail as support and contact, audience **External**.
4. **Audience**: leave the status on **Testing** and add **your own Google account as a test user**. In Testing status, sign-ins expire after about **7 days**. That is fine for a short portfolio project; renew by clicking **Sign in with Google** again in the credential.
5. **Clients → Create client → Web application**, once for each of the three credentials below. Add this **Authorized redirect URI** to each: `https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback`. You can copy the exact address from the OAuth Redirect URL field of any Google credential in n8n.
6. **Google shows each Client Secret only once.** Paste the Client ID and Client Secret straight into n8n before closing the window. This is why each credential gets its own client.

Create these credentials in n8n (**Create credential**), name them as shown, paste the Client ID and Secret, click **Save**, then **Sign in with Google**:

| Credential type | Name |
|---|---|
| Google Sheets OAuth2 API | `servey-Outh-001 Google Sheets` |
| Google Sheets Trigger OAuth2 API | `servey-Outh-001 Google Sheets Trigger` |
| Gmail OAuth2 | `servey-Outh-001 Gmail` |

You will see an "unverified app" screen. For a test user, continue with **Continue** (or **Advanced → Go to ...**) and approve the permissions. **Open n8n at the same web address that is in the redirect URI**, otherwise the sign-in ends with `Error: Unauthorized`.

## 4. Telegram bot

1. In Telegram, open **@BotFather** (blue tick), send `/newbot`, choose a name and a username ending in `bot`.
2. Copy the token BotFather gives you straight into a new n8n credential **Telegram API** named `servey-Outh-001 Telegram`, and save.
3. Open your new bot, press **Start**, and send `hello`.
4. To read **your own chat ID**, open `https://api.telegram.org/botYOUR_TOKEN/getUpdates` in a browser (one line, no spaces). Take the number after `"chat":{"id":` where `"is_bot":false`. Close the tab afterwards, because the address contains your token. Do **not** use the ID returned by `getMe`; that is the bot's own ID and causes `Forbidden: bot can't send messages to the bot`.

## 5. Prepare the workflow files before importing

The files in `workflow/` contain placeholders. **Edit the files in a text editor before importing**, so you never have to change the Document or Sheet fields inside n8n (changing them there clears the column mapping; see Troubleshooting).

| Placeholder | Replace with | Where it appears |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | your spreadsheet ID (use find and replace, all occurrences, in **both** files) | every Google Sheets node and the alert code |
| `REPLACE_WITH_STAFF_EMAIL` | the staff alert address | main workflow, Gmail node |
| `REPLACE_WITH_PROJECT_MANAGER_CHAT_ID` | your Telegram chat ID | main workflow, Telegram node |
| `REPLACE_WITH_ADMIN_EMAIL` | the administrator address | error workflow, Gmail node |

You may also set the e-mail addresses and chat ID inside n8n after importing; those fields do not affect the column mapping. Tabs are addressed **by name**, so your tab names must match section 2 exactly.

## 6. Import and connect

1. **Error handler first.** In n8n, **Create workflow → ⋯ menu → Import from file** and choose `research-survey-001_error-handler.json`.
   - Alert Administrator (Gmail): credential `servey-Outh-001 Gmail`.
   - Log Failure to Audit_Log: credential `servey-Outh-001 Google Sheets`.
   - Click **Publish** (n8n 2.x uses Publish in place of the old Active switch).
2. **Main workflow.** Import `research-survey-001_main-workflow.json` and set **only the credentials**:

| Node | Credential |
|---|---|
| Form Response Added | `servey-Outh-001 Google Sheets Trigger` |
| Read All Form Responses, Save to Raw_Submissions, Read Raw_Submissions, Read Audit_Log, Write Clean_Reporting_Data, Write Needs_Review, Write Audit_Log | `servey-Outh-001 Google Sheets` |
| Send Staff Alert (Gmail) | `servey-Outh-001 Gmail` |
| Send Urgent Alert (Telegram) | `servey-Outh-001 Telegram` |

3. **Link the error workflow.** In the main workflow: **⋯ menu → Settings → Error workflow**, choose `research survey 001 - Error Handler`, **Save**. A known n8n 2.x issue can make this setting silently not save, so press **F5**, reopen **Settings** and check that it still shows the error workflow.
4. Keep **TC-10 Simulated Failure** deactivated.
5. **Do not publish the main workflow yet.**

## 7. First run

1. Load the test data into `Form Responses 1` (see `data/README.md`).
2. Hover over **Manual Batch Run** and click **▶ Execute workflow** once.
3. Expected result for the 200-record dataset:

| Where | Expected |
|---|---|
| `Raw_Submissions` | 200 rows |
| `Clean_Reporting_Data` | 175 rows |
| `Needs_Review` | 25 rows |
| `Audit_Log` | 201 rows (200 decisions and 1 run summary) |
| Gmail | one staff e-mail listing 25 records |
| Telegram | one message listing the 7 high-severity records |

4. Run it a second time to check re-run safety (no new rows, no alerts, one extra audit summary row). The test procedures are in `tests/test-results.md`.
5. When you are satisfied, **Publish** the main workflow so new form submissions are processed automatically. Unpublish it when you finish testing, because Google sign-ins in Testing status expire after about 7 days.

## 8. Troubleshooting

| Message | Cause and fix |
|---|---|
| `Error: Unauthorized` after Google sign-in | The n8n editor was open on a different web address from the redirect URI. Open n8n at the exact address used in the redirect URI and sign in again |
| Google: `access_denied` | Your account is not listed as a test user (Audience page) |
| `Sheet with ID gid=... not found` | A tab was typed as `gid=` in a file. Use the files in this repository (tabs addressed by name) or pick the tab from the dropdown |
| `columns.matchingColumns is required for the Append or Update Row operation` | The column mapping was cleared, which happens when the Document or Sheet field is changed inside n8n. Re-import the file, or re-create the mapping with the table in section 9 |
| Telegram `Bad Request: can't parse entities` | The Telegram node was using Markdown, where underscores in reason codes break parsing. Set **Additional Fields → Parse Mode** to **HTML** (already set in the provided file) |
| Telegram `Forbidden: the bot can't send messages to the bot` | The Chat ID is the bot's own ID. Use the `chat` id from `getUpdates` where `is_bot` is `false` |
| Telegram `404 Not Found` in the browser | The `getUpdates` address was typed wrongly (spaces, placeholder text left in, missing `bot` before the token) |
| Error workflow does not appear in the dropdown | It is not published yet |
| Error workflow did not run | Error workflows run only for automatic (published) executions, not manual test runs |
| Phone numbers lose the leading zero in the sheet | The Google Sheets node must write with **Cell Format: Use format from n8n (RAW)**, set in the provided files; also import test data as plain text |

## 9. Fallback: re-creating the column mapping

Use this only if the mapping was cleared. In each node set **Operation: Append or Update Row**, **Mapping Column Mode: Map Each Column Below**, choose the **Column to match on**, map the fields below with expressions, and under **Options** add **Cell Format = Use format from n8n**.

| Node (tab) | Match on | Column ← expression |
|---|---|---|
| Save to Raw_Submissions (`Raw_Submissions`) | `Record_ID` | each of `Record_ID, Timestamp, Participant_ID, Full_Name, Phone, Email, Age, District, Survey_Date, Consent` ← `{{ $json.<same name> }}` |
| Write Clean_Reporting_Data (`Clean_Reporting_Data`) | `Record_ID` | `Record_ID` ← `Record_ID`; `Participant_ID` ← `Clean_Participant_ID`; `Full_Name` ← `Clean_Full_Name`; `Phone` ← `Clean_Phone`; `Email` ← `Clean_Email`; `Age` ← `Clean_Age`; `District` ← `Clean_District`; `Survey_Date` ← `Clean_Survey_Date`; `Consent` ← `Clean_Consent`; `Processed_At` ← `Processed_At` |
| Write Needs_Review (`Needs_Review`) | `Record_ID` | `Record_ID, Timestamp, Participant_ID, Full_Name, Phone, Email, Age, District, Survey_Date, Consent, Reason_Codes, Severity, Temporary_Review_ID` ← `{{ $json.<same name> }}` (leave the review columns unmapped) |
| Write Audit_Log (`Audit_Log`) | `Log_ID` | `Log_ID, Timestamp, Workflow_Run_ID, Record_ID, Event_Type, Decision, Reason_Codes, Alert_Sent, Details` ← `{{ $json.<same name> }}` |
| Log Failure to Audit_Log, error workflow (`Audit_Log`) | `Log_ID` | the same nine columns ← `{{ $('Format Error').first().json.<same name> }}`, except `Alert_Sent` ← `{{ $json.error ? 'No - administrator alert failed' : 'Yes - Gmail to administrator' }}` |
