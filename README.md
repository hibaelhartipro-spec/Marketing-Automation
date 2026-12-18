# Paid Ads Automation Workflows

Three AI-assisted workflows I built to run Google Ads reporting, monitoring and optimisation for a B2B company. They take the manual work out of the monthly report, the daily "is anything broken?" check and the optimisation cycle, and keep a human in control of every change.

This is a simplified overview. The real setups contain company-specific settings, data and logic, so those are left out. What you see here is the purpose, the flow, the tools and the design thinking.

## The three workflows

| Workflow | When it runs | What it does | Output |
|---|---|---|---|
| [1. Optimisation analysis](workflows/01-optimisation-analysis.md) | On demand | Reviews past changes, finds what to optimise, and logs every decision | Prioritised recommendations and a decision log |
| [2. Monthly monitoring check-up](workflows/02-monthly-monitoring-checkup.md) | Monthly | Joins ad spend with CRM lead quality, per campaign | A verified Google Sheet report |
| [3. Daily anomaly check](workflows/03-daily-anomaly-check.md) | Every morning, unattended | Spots delivery problems, investigates the cause, proposes a fix | A Slack message and a log entry |

## How they fit together

```mermaid
flowchart LR
    D[Daily anomaly check] -->|flags issues| A[Optimisation analysis]
    A -->|accepted changes are logged| L[(Optimisation log)]
    L -->|due reviews| A
    M[Monthly check-up] -->|funnel and cost per customer| A
```

## Design principles

- **Human in the loop.** The workflows are read-only on the ad account. They recommend, I decide, and I make the changes.
- **CRM as the source of truth.** Ad-platform conversions are only an early signal. Lead quality (lead to qualified lead to customer) comes from the CRM, because cheap leads that never qualify are not a good result.
- **Everything is logged and reviewed.** Each accepted change gets a baseline, a review date and a revert plan, then a keep or revert verdict on the real numbers.
- **Guardrails against noise.** Same-weekday baselines, minimum data volumes, and holiday awareness, so a quiet Sunday doesn't raise a false alarm.
- **Verify before reporting.** Totals are reconciled against the source and funnel logic is checked, and any failed check is shown rather than hidden.

## Tools

Claude (custom skills and scheduled tasks), Google Ads and Google Analytics 4 via a read-only analytics connector, Google Tag Manager, HubSpot CRM, Google Sheets and Drive, Slack, and Gmail as a fallback.

## About

Built by Hiba, a performance marketing and AI automation specialist based in Berlin.

Licensed for viewing only, see [LICENSE](LICENSE).
