# Credentials

The workflow file contains only placeholder names such as `YOUR_STRIPE_CREDENTIAL`. Create each credential in n8n (Credentials, Create credential), then select it on the nodes listed in `docs/setup.md`. Never put keys in the workflow itself or in this repository.

## Typeform (`typeformApi`)

Used by: Typeform Trigger.

- What it is: access for n8n to read your form and register a webhook on it.
- Easiest route: a personal access token. In Typeform, open your account menu, go to Personal tokens and generate one. Give it read access to forms and responses and read and write access to webhooks.
- In n8n, set Authentication to Access Token and paste the token.
- The OAuth button on the credential can fail with "Forbidden: unknown application". If it does, use the token.

## Google Sheets (`googleSheetsOAuth2Api`)

Used by: Append Score Row, Read Run Log, Read Settings, Read Guidelines, Read Prompts, Log Sent Run, Log Blocked Run, Log Failed Run.

- What it is: permission to read and append rows in your Sheet.
- Create it in n8n with Sign in with Google and approve the Google Sheets access. On n8n Cloud this works without setting up your own Google project.
- The Google account must be able to edit the Sheet.

## Stripe (`stripeApi`)

Used by: Stripe Payment Lookup.

- What it is: a secret key used to search PaymentIntents.
- Create it in the Stripe dashboard under Developers, API keys. A restricted key with read access to PaymentIntents is enough. Start with a test-mode key.
- The lookup reads only the `order_id` metadata value and the payment status.

## OpenAI (`openAiApi`)

Used by: Evaluator (OpenAI), Psychologist (OpenAI), Editor (OpenAI).

- What it is: an API key from platform.openai.com. One key serves all three steps.
- The account needs API billing set up and access to the model named in **Build Context and Rule Check** (`gpt-4o`).

## Microsoft Outlook (`microsoftOutlookOAuth2Api`)

Used by: Send Report Email (Outlook), Alert Owner (Outlook).

- What it is: permission to send mail from your Microsoft account.
- Create it in n8n with Sign in with Microsoft and approve the mail send permission.
- Report emails are sent from this account, so use an address you are happy for customers to see.
