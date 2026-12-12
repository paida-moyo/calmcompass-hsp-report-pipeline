# Architecture

## Design in one paragraph

The AI is kept on a short lead. Fixed code decides who is eligible, whether the order is paid and whether the report was already sent. The report text itself sits in a Google Sheet. The model chooses a band and a block ID for each of the three segments and writes one short note, and code compares every piece of its output with the Sheet before the email string is built and sent. All three AI steps use the same model (`gpt-4o`), set once in the **Build Context and Rule Check** node.

## Flow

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

## Node by node

| # | Node | Type | What it does |
| --- | --- | --- | --- |
| 1 | Typeform Trigger | Typeform Trigger | Starts the run for each submission. Simplify Answers and Only Answers are off so the full payload, including hidden values, comes through. |
| 2 | Parse Submission | Code | Maps answers by question ref, reads `order_id` from the hidden values (keeping only letters, digits, underscore and hyphen), works out the completion time from `landed_at` and `submitted_at`, and adds up the three segment scores. Sets `eligible`. |
| 3 | Eligible? | If | True only for consent `yes` and an age group that is neither empty nor `Under 18`. |
| 4 | Stop (no consent or under 18) | No operation | End of the line for ineligible submissions. |
| 5 | Append Score Row | Google Sheets | Appends the record to the Scores tab. |
| 6 | Stripe Payment Lookup | HTTP Request | Searches PaymentIntents with `metadata['order_id']:'<id>'`. Retries once. |
| 7 | Check Payment | Code | `paid` is true if any returned PaymentIntent has status `succeeded`. |
| 8 | Read Run Log | Google Sheets | Reads Run Log rows for this `order_id`. Still outputs an item when there are none. |
| 9 | Gate: paid and not a duplicate | Code | Builds a log entry for a missing order ID, an unpaid order or a duplicate (a `sent` row already exists). |
| 10 | Paid and new? | If | True continues. False goes to Log Blocked Run. |
| 11 | Read Settings, Read Guidelines, Read Prompts | Google Sheets | Load the limits, the report blocks and the prompts. Each runs once per execution. |
| 12 | Build Context and Rule Check | Code | Sets the model, picks the live prompt for each role, runs the fixed rules, finds the expected block and band for each segment from the score ranges, and builds the Evaluator request. |
| 13 | Rule check passed? | If | False goes to Log Blocked Run with the list of failed rules. |
| 14 | Evaluator (OpenAI) | HTTP Request | Calls Chat Completions at temperature 0 with a strict JSON schema (`valid`, `extreme_pattern`, `issues`). Retries once. |
| 15 | Check Evaluator Result | Code | Parses the answer and builds a log entry if anything is flagged. |
| 16 | Evaluator passed? | If | False goes to Log Blocked Run. |
| 17 | Prep Psychologist Request | Code | Builds the request with the three scores and the guideline table (no text, only IDs and ranges), asking for `bands`, `block_ids` and `empathy_note`. |
| 18 | Psychologist (OpenAI) | HTTP Request | Calls Chat Completions with a strict schema and a 400 token limit. Retries once. |
| 19 | Check Psychologist Output | Code | Throws an error if a band or block ID differs from what the Sheet expects, or if the note is empty, too long, cut off, contains digits, brackets, code fences or the first name. Looks up the section text from the Sheet by block ID. |
| 20 | Prep Editor Request | Code | Builds the request with the first name, the three section texts and the note. |
| 21 | Editor (OpenAI) | HTTP Request | Returns `subject`, `greeting`, `intro`, `sections` and `closing` as strict JSON. Retries once. |
| 22 | Cleaning Check and Assemble Email | Code | Compares greeting, intro, closing, headings and bodies with their sources, checks the subject, then builds the email text and rejects braces, brackets, tags, markdown, placeholder words and cut-off sections. |
| 23 | Send Report Email (Outlook) | Microsoft Outlook | Sends the plain-text email. |
| 24 | Log Sent Run | Google Sheets | Appends a `sent` row with the model names and prompt versions. |
| 25 | Log Blocked Run | Google Sheets | Appends the blocked status, stage and reason from any of the three blocked branches. |
| 26 | Error Trigger | Error Trigger | Starts the failure branch when the workflow is set as its own error workflow. |
| 27 | Build Failure Record | Code | Collects the run ID, the last node and a short error message. |
| 28 | Log Failed Run | Google Sheets | Appends a `failed` row. |
| 29 | Alert Owner (Outlook) | Microsoft Outlook | Emails the owner that the run stopped and that nothing was sent to the customer. |

The workflow also has one sticky note with the setup steps, and the nodes are grouped on the canvas as Payment and duplicate gate, Context and rule check, Psychologist, Editor send and log, and Error handling.

## Decisions worth knowing

- **Code before AI.** The rule check runs first and costs nothing. The Evaluator only sees submissions that already passed it, and acts as a second opinion.
- **The model never writes report text.** It selects blocks by ID. The email body sections are copied from the Sheet, and the Editor output is compared to them word for word.
- **One model for all AI steps.** The model is a single constant, so a retired model name is a one-line fix.
- **Strict schemas and temperature 0.** All three AI calls use structured output so the next node always gets the same fields.
- **Settings live in the Sheet.** The score range, minimum time and note length are read on every run.
- **Blocked is not failed.** Expected stops (unpaid, duplicate, invalid) are logged as blocked. Unexpected errors go through the error branch and trigger an alert.
