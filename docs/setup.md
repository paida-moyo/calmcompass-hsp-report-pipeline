# Setup

Allow about an hour the first time, mostly for creating the credentials.

## 1. Open n8n

Use n8n Cloud (sign up at n8n.io) or a self-hosted instance. I built this on n8n Cloud and have not run it self-hosted.

## 2. Import the workflow

1. Create a new workflow.
2. Open the menu (three dots, top right) and choose **Import from File**.
3. Choose `workflow.json`.

## 3. Create the Google Sheet

1. Create a new Google Sheet and note its ID (the long string in the URL between `/d/` and `/edit`).
2. Create six tabs with exactly these names: `Scores`, `Run Log`, `Guidelines`, `Prompts`, `Settings`, `Test Cases`.
3. For each tab, import the matching file from `sample-data/sheet-tabs/` (File, Import, Upload, then "Replace current sheet"). The files are `scores.csv`, `run-log.csv`, `guidelines.csv`, `prompts.csv`, `settings.csv` and `test-cases.csv`.
4. `scores.csv` and `run-log.csv` contain only the header row, which is correct for a fresh start.

## 4. Build the Typeform form

The workflow reads answers by question ref, not by title. Open each question in Typeform, go to its settings and set the ref to match.

| Question | Ref | Type | What the workflow expects |
| --- | --- | --- | --- |
| Consent to use the answers for the report | `consent` | Multiple choice | The agreeing choice must be labelled exactly `Yes, I agree`. Anything else counts as no consent. |
| First name | `first_name` | Short text | Any text. Curly, square or angle brackets block the run. |
| Email address | `email_address` | Email | A valid email. |
| Age group | `age_group` | Dropdown | The excluded choice must be labelled exactly `Under 18`. The other labels can be anything, for example `18-24`, `25-34`. |
| Country | `country` | Dropdown | Any label. |
| 15 statements | `sensitivity_01` to `sensitivity_15` | Opinion scale or rating, 1 to 5 | Each answer is a whole number from 1 to 5. |

Scoring (set in **Parse Submission**): sensory is statements 1, 4, 7, 10 and 13, emotional is 2, 5, 8, 11 and 14, depth is 3, 6, 9, 12 and 15. Each segment adds up to between 5 and 25.

Then add the order ID field:

1. In Typeform, open the **Workflow** tab and find **Pull data in**.
2. Click the plus sign, then **+ Add new parameter**, name it `order_id` in lowercase, and save.
3. Your form link now ends in `#order_id=xxxxx`. Whatever sells the test must send people to the link with a real order ID in place of `xxxxx`, and the same ID must be stored on the Stripe payment.

Typeform has renamed Hidden Fields to URL parameters, so you may see either name.

## 5. Create and attach credentials

Follow `docs/credentials.md`, then attach each credential to its nodes:

| Credential | Nodes |
| --- | --- |
| Typeform | Typeform Trigger |
| Google Sheets | Append Score Row, Read Run Log, Read Settings, Read Guidelines, Read Prompts, Log Sent Run, Log Blocked Run, Log Failed Run |
| Stripe | Stripe Payment Lookup |
| OpenAI | Evaluator (OpenAI), Psychologist (OpenAI), Editor (OpenAI) |
| Microsoft Outlook | Send Report Email (Outlook), Alert Owner (Outlook) |

## 6. Replace the placeholders

| Placeholder | Where | What to put in |
| --- | --- | --- |
| `YOUR_TYPEFORM_FORM_ID` | Typeform Trigger, Form Name or ID | Pick your form from the list once the credential is attached. |
| `YOUR_GOOGLE_SHEET_ID` | The eight Google Sheets nodes, Document field | Your Sheet ID from step 3. Switch the field to "By ID" if needed. |
| `YOUR_ALERT_EMAIL` | Alert Owner (Outlook), To | The address that should get failure alerts. |

In the Typeform Trigger node, keep **Simplify Answers** and **Only Answers** switched off. **Parse Submission** needs the full payload.

## 7. Prepare a Stripe test payment

1. Use a test-mode secret key in the Stripe credential for now.
2. Create a PaymentIntent in test mode with metadata `order_id` set to `CC-1001`, and complete it so its status is `succeeded`.

## 8. Run it once

1. Open the **Typeform Trigger** node and click **Test this trigger**.
2. Open the form link ending in `#order_id=CC-1001`, answer it and submit. Give consent, choose an age group other than Under 18, and vary the answers.
3. In n8n, check **Parse Submission**: it should show your first name, email, `order_id` and three scores.
4. If the Stripe and OpenAI credentials are attached, the run should continue to the email. Compare your result with `sample-data/output-example.json`. The empathy note will differ, and everything else should follow the same shape.

## 9. Publish and set the error workflow

1. Click **Publish**. The Typeform Trigger then registers its own webhook with Typeform, so you do not paste any URL into Typeform.
2. Open the workflow's settings, find **Error workflow**, and choose this same workflow. Without this, the error branch never runs.
3. Switch the Stripe credential to your live key only when you are ready for real orders.

## Troubleshooting

- **Connecting Typeform with OAuth fails with "Forbidden: unknown application".** Use a Typeform personal access token instead. In the Typeform Trigger node, change Authentication to Access Token. The token needs read access to forms and responses and read and write access to webhooks.
- **The trigger does nothing in test mode.** Click **Test this trigger** before you submit the form. The test listener waits for one submission only.
- **Parse Submission says "No form_response".** Simplify Answers or Only Answers is switched on in the Typeform Trigger node.
- **The run ends at "Stop (no consent or under 18)" for a valid person.** The consent label is not exactly `Yes, I agree`, the age group label does not match, or the question refs do not match the table above.
- **Blocked with "Missing order_id".** The form link does not end in `#order_id=...`, or the URL parameter is not named `order_id`.
- **Blocked as unpaid.** The PaymentIntent has no `order_id` metadata, its status is not `succeeded`, or the Stripe key is for the other mode (test or live). Stripe's search can also lag briefly behind a new payment.
- **Google Sheets says the sheet or tab is not found.** Tab names must match exactly, and the Sheet ID must be in all eight Sheets nodes.
- **"Cleaning check failed".** The Editor changed a word of the source text. Run again, and if it keeps happening, tighten the editor prompt in the Prompts tab.
- **Outlook or Google Sheets stops working after a while.** The OAuth connection has expired. Open the credential and reconnect it.
