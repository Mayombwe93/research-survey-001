# Synthetic test data

All data here is made up. Names, e-mails (`example.org`) and phone numbers are fictional; phones run in sequence from `0700000001` to `0700000200` (one per row), except where a case deliberately changes them.

| File | Content |
|---|---|
| `synthetic-dataset-200.csv` | 200 survey records with the same columns as the Google Form response sheet: Timestamp, Participant ID, Full Name, Phone Number, Email, Age, District, Survey Date, Consent |
| `seeded-case-log.csv` | The 27 seeded cases: dataset row number, participant ID, case, test case, expected reason code and expected destination |

Rows 1 to 173 (participants P3001 to P3173) are clean. Rows 174 to 200 (P3174 to P3200) are the 27 seeded cases.

## Loading the data into Google Sheets (important)

When you import the CSV, **untick "Convert text to numbers, dates, and formulas"**. If it stays ticked, Google Sheets turns `0700000001` into the number `700000001` and drops the leading zero. Format the Phone Number column as **Plain text** before pasting if you copy and paste instead.
