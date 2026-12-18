# Lead Generation and Outreach Automation

Two Make scenarios that find prospects and prepare personalised outreach for them, with a human reviewing everything before it is sent.

1. **Lead Generation Agent** finds prospects that match your target profile and adds them to a Google Sheet.
2. **Lead Outreach Agent** reads each new row, writes a personalised email and LinkedIn message with an AI model, and saves them back to the sheet.

| File | What it does |
|---|---|
| [`make-blueprints/lead-generation-agent.blueprint.json`](make-blueprints/lead-generation-agent.blueprint.json) | Runs a lead-finder actor, collects the results and adds the new leads to the sheet |
| [`make-blueprints/lead-outreach-agent.blueprint.json`](make-blueprints/lead-outreach-agent.blueprint.json) | Watches the sheet, writes the email and LinkedIn message for each new lead, creates an email draft and updates the row status |

## How it fits together

```mermaid
flowchart LR
    A[Lead finder actor] --> B[Collect results]
    B --> C[(Lead sheet)]
    C -->|new row| D[AI writes email]
    C -->|new row| E[AI writes LinkedIn message]
    D --> F[Email draft in the inbox]
    D --> G[Draft text and status saved to the sheet]
    E --> H[Message saved to the sheet]
```

## Lead Generation Agent

- **Trigger:** run on demand or on a schedule.
- **Steps:** run a lead-finder actor with your target filters (business model, country, industry, job title, seniority, verified emails only), fetch the results, look the leads up in the sheet and add a row only when the filter conditions pass.
- **Safeguards:** a maximum cost per run and a timeout on the actor. The Google Sheets steps come without a connection or field mapping, so you set up the lookup and the columns yourself.
- **Outcome:** a sheet of qualified prospects with contact and company details, ready for outreach.

## Lead Outreach Agent

- **Trigger:** a new row appears in the lead sheet.
- **Steps:** a router sends each lead down two branches.
  - **Email branch:** the AI model reads the lead's role, company, industry and description, picks the most relevant service from your list and returns a subject and email as JSON. The JSON is parsed, a **draft** is created in your inbox, and the row is updated with the draft text and a "Draft ready" status.
  - **LinkedIn branch:** the same approach for a short LinkedIn message, saved back to the sheet.
- **Safeguards:** emails are only drafted when the lead has a valid email address, and each branch only runs when its output column is still empty, so nothing is written twice.
- **Nothing is sent automatically.** Every email stays a draft, and the LinkedIn message is copied from the sheet by hand.
- **Outcome:** personalised first-touch messages for every lead, in minutes, with the final decision left to you.

## Tools

Make, Apify (lead-finder actor), Google Sheets, OpenAI, Gmail, LinkedIn.

## What to replace before you use them

Everything specific to my setup has been removed. Importing the files gives you the structure only, so connect your own accounts and fill in the placeholders.

| Placeholder | What to put there |
|---|---|
| `xxxx` (connections) | Your own Apify, Google and OpenAI connections |
| `xxxx` (actor) | The lead-finder actor you want to use |
| `xxxx` (spreadsheet and sheet) | Your own lead spreadsheet and sheet name |
| `[BUSINESS MODEL]`, `[COUNTRY]`, `[INDUSTRY]`, `[JOB TITLE]`, `[SENIORITY]` | Your target profile for the actor filters |
| `[YOUR ROLE]`, `[LIST YOUR SERVICES HERE]` | Who the AI writes as and what you offer |
| `[YOUR RULES]`, `[YOUR NAME AND CALL-TO-ACTION]` | Your tone, length limits, phrases to avoid, sign-off and booking link |

The field numbers in the prompts, such as `{{24.`13`}}`, refer to columns of the lead sheet, so keep the column order or update the numbers to match your own sheet.

## Design choices

- **Human in the loop.** Drafts, never auto-sends.
- **One service per message.** The AI is asked to pick the single most relevant service, not to list everything.
- **Structured output.** The AI returns JSON, so the subject, body and reasoning land in separate fields and can be checked.
- **Cost guard.** A maximum spend per actor run.

> Documentation and templates only. No accounts, IDs, tokens, targeting details or prompt wording from the real setup are included.
