# CalmCompass HSP Report Pipeline

An n8n workflow that turns a paid Typeform sensitivity test into a validated, emailed self-reflection report, built as a portfolio project for an Upwork posting on automating a psychological test.

![The n8n canvas for the CalmCompass HSP Report Pipeline](assets/workflow-canvas.png)

## What I built

People who take a short sensitivity test usually wait for someone to score it, write it up and email it. I wanted the whole path to run on its own while staying careful, because the output is a report about a person. The workflow picks up each Typeform submission, scores it, checks that the order was paid for in Stripe, and only then asks the AI steps to help with the report.

The report itself is deliberately not written by the AI. The fixed interpretation text for each score band lives in a Google Sheet. The model only chooses the matching band and block for each of the three segments and writes one short, warm note for the top of the email. Code then checks every part of that output against the Sheet before Outlook sends anything, and each run is written to a Run Log tab.

## How it works

1. **Typeform Trigger** receives the full submission. **Parse Submission** turns the answers into one flat record and adds up the three segment scores (sensory, emotional, depth) from the 15 statements, using the question refs.
2. **Eligible?** stops the run quietly if consent was not given or the age group is "Under 18" or empty.
3. **Append Score Row** saves the scores to the Scores tab.
4. **Stripe Payment Lookup** searches PaymentIntents by the `order_id` metadata value, and **Check Payment** sets `paid` to true only if one has succeeded.
5. **Read Run Log** and **Gate: paid and not a duplicate** block a missing order ID, an unpaid order, or an order that already has a report sent. **Paid and new?** sends blocked runs to **Log Blocked Run**.
6. **Read Settings**, **Read Guidelines** and **Read Prompts** load the limits, the report text blocks and the live prompts from the Sheet. **Build Context and Rule Check** applies fixed rules (score range, consent, completion time, missing fields, odd characters in the name, all-maximum or all-minimum answers) and chooses the expected block for each segment.
7. **Evaluator (OpenAI)** gives a second opinion on the same submission, and **Check Evaluator Result** and **Evaluator passed?** block anything it flags.
8. **Prep Psychologist Request**, **Psychologist (OpenAI)** and **Check Psychologist Output**: the model returns a band and block ID per segment plus an empathy note. Code throws an error if any band or block differs from the Sheet, or if the note is too long, empty, cut off, contains digits, brackets or the person's first name.
9. **Prep Editor Request**, **Editor (OpenAI)** and **Cleaning Check and Assemble Email**: the model fills in the email fields. Code compares the greeting, intro, headings, section bodies and sign-off with their sources and builds the final email text itself.
10. **Send Report Email (Outlook)** sends the email and **Log Sent Run** records the models and prompt versions used.

A separate branch handles failures: **Error Trigger**, **Build Failure Record**, **Log Failed Run** and **Alert Owner (Outlook)**. No customer email is sent from that branch.

```mermaid
flowchart TD
  A["Typeform Trigger"] --> B["Parse Submission"]
  B --> C{"Eligible?"}
  C -- no --> S["Stop (no consent or under 18)"]
  C -- yes --> D["Append Score Row"]
  D --> E["Stripe Payment Lookup"]
  E --> F["Check Payment"]
  F --> G["Read Run Log"]
  G --> H["Gate: paid and not a duplicate"]
  H --> I{"Paid and new?"}
  I -- no --> L["Log Blocked Run"]
  I -- yes --> J["Read Settings, Guidelines, Prompts"]
  J --> K["Build Context and Rule Check"]
  K --> M{"Rule check passed?"}
  M -- no --> L
  M -- yes --> N["Evaluator (OpenAI)"]
  N --> O["Check Evaluator Result"]
  O --> P{"Evaluator passed?"}
  P -- no --> L
  P -- yes --> Q["Prep Psychologist Request"]
  Q --> R["Psychologist (OpenAI)"]
  R --> T["Check Psychologist Output"]
  T --> U["Prep Editor Request"]
  U --> V["Editor (OpenAI)"]
  V --> W["Cleaning Check and Assemble Email"]
  W --> X["Send Report Email (Outlook)"]
  X --> Y["Log Sent Run"]
  Z["Error Trigger"] --> Z1["Build Failure Record"]
  Z1 --> Z2["Log Failed Run"]
  Z2 --> Z3["Alert Owner (Outlook)"]
```

## Key benefits

- No report goes out for an unpaid order, and a second submission for the same order does not trigger a second email.
- The interpretation text comes from the Sheet word for word, so the AI cannot add medical claims or change what a band means.
- Prompts, score limits and report text can be edited in the Sheet without opening the workflow.
- Every run ends as sent, blocked or failed in the Run Log, with the reason and the model and prompt versions used.
- When something breaks, I get an alert and the customer gets nothing partial.

## Tech stack

| Part | Tool |
| --- | --- |
| Automation | n8n (built and run on n8n Cloud) |
| Form | Typeform, using the Typeform Trigger node |
| Payment check | Stripe PaymentIntent search, through the HTTP Request node |
| AI | OpenAI Chat Completions, model `gpt-4o`, used for all three AI steps with structured JSON output |
| Data store | Google Sheets (Scores, Run Log, Guidelines, Prompts, Settings, Test Cases) |
| Email | Microsoft Outlook |

## Setup

1. Import `workflow.json` into n8n.
2. Create the Google Sheet from the CSV files in `sample-data/sheet-tabs/`, one tab per file.
3. Build the Typeform form with the question refs listed in `docs/setup.md` and add an `order_id` URL parameter.
4. Create the Typeform, Google Sheets, Stripe, OpenAI and Outlook credentials described in `docs/credentials.md` and attach them.
5. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_TYPEFORM_FORM_ID` and `YOUR_ALERT_EMAIL`.
6. Test with one submission, then publish. The full steps are in `docs/setup.md`.

## Example

The input is a Typeform submission for order `CC-1001` (made up, see `sample-data/input-example.json`). The segment scores come out as sensory 22, emotional 14 and depth 19, which map to the High, Moderate and High blocks. The result in `sample-data/output-example.json` is one email, one row in Scores and one `sent` row in the Run Log.

The email body looks like this:

```
Dear Ana,

It sounds like you move through the world with real care, noticing a lot and giving things the thought they deserve. Take that as a strength to look after rather than a problem to fix, and give yourself the quiet time you need to recharge.

Sensory Sensitivity
You pick up sensory detail very easily, such as light, sound and texture. Busy settings may tire you faster than they tire others.

Emotional Reactivity
You feel things clearly and can usually recover your balance with a little time.

Depth of Processing
You process things deeply, weighing details and meanings before you act. This care often shows in your work and your relationships.

Warm regards, The CalmCompass team
```

The empathy note at the top is an invented sample, since the real one is written by the model on each run. The three section texts are the ones in `sample-data/sheet-tabs/guidelines.csv`.

![The CalmCompass form in the Typeform builder](assets/typeform-form.png)

## Customizing it

- **Prompts:** edit the text in the Prompts tab and change the `version` value. Only rows with status `live` are used.
- **Report text and score bands:** edit the Guidelines tab. Each row is a block with a segment, a band and a score range.
- **Limits:** the Settings tab holds the score range, the minimum completion time and the empathy note word limit.
- **Model:** change `MODEL` at the top of the **Build Context and Rule Check** code node. All three AI steps read it from there.
- **Sender and alerts:** change the recipient in **Alert Owner (Outlook)**. The report email is sent from the Outlook account attached to **Send Report Email (Outlook)**.

## Limitations

- I have not yet run the full path with Stripe, OpenAI and Outlook all connected, so the later steps are built and validated in n8n but not yet proven by a live run. The Test Cases tab lists 12 cases and 7 stability checks, all marked "Not run".
- The test cases were written when the design read its input from a Sheet, so a few of them, such as a score typed as a word, cannot be produced through the form and need an edited test input.
- The report is a self-reflection tool. It does not diagnose, and nothing in the workflow checks the quality of the Sheet text beyond copying it exactly.
- Forms that fail eligibility (no consent, under 18, empty age group) stop at a no-operation node and are not written to the Run Log.
- A submission is written to the Scores tab before the payment check, so unpaid and duplicate submissions also leave a Scores row.
- The Stripe lookup depends on the order ID being stored in the PaymentIntent metadata as `order_id`.
- The Stripe lookup and the three OpenAI calls retry once on failure. After that, the error branch logs the failure and sends the alert.

## Conclusion

This project shows how I put guardrails around an AI step when the output goes straight to a customer: a payment gate, fixed text, narrow structured outputs and a code check before anything is sent. The next thing I would add is a live run of the 12 test cases and a screenshot of a real report email.

## Author

Paidamoyo, Clarity Desk

- LinkedIn: YOUR_LINKEDIN_URL
- Upwork: YOUR_UPWORK_URL
- Portfolio: YOUR_PORTFOLIO_URL
