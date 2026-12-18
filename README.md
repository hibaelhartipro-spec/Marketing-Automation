# Marketing Automation Workflows

Five automation workflows I built for paid marketing: three AI-assisted Google Ads workflows for reporting, monitoring and optimisation, and two Make scenarios that automate daily campaign reporting. They remove repetitive manual work and keep a human in control of every decision.

**See the workflows in action:** [hiba-marketingautomations.netlify.app](https://hiba-marketingautomations.netlify.app/)

The Google Ads workflows are simplified overviews, and the two Make scenarios also include sanitized exports in [`make-blueprints/`](make-blueprints/) with all accounts, IDs and tokens replaced by `xxxx`. The real setups contain company and client-specific settings, accounts and data, so those are left out. What you see here is the purpose, the flow, the tools and the design thinking.

## AI-assisted Google Ads workflows

| Workflow | When it runs | What it does | Output |
|---|---|---|---|
| [1. Optimisation analysis](workflows/01-optimisation-analysis.md) | On demand | Reviews past changes, finds what to optimise, and logs every decision | Prioritised recommendations and a decision log |
| [2. Monthly monitoring check-up](workflows/02-monthly-monitoring-checkup.md) | Monthly | Joins ad spend with CRM lead quality, per campaign | A verified Google Sheet report |
| [3. Daily anomaly check](workflows/03-daily-anomaly-check.md) | Every morning, unattended | Spots delivery problems, investigates the cause, proposes a fix | A Slack message and a log entry |

## Make scenarios for daily campaign reporting

| Workflow | When it runs | What it does | Output |
|---|---|---|---|
| [4. App campaign delivery report](workflows/04-app-campaign-delivery-report-to-slack.md) | Scheduled, reports on yesterday | Pulls app install results, logs them in the tracking sheet and summarises delivery | A formatted Slack message |
| [5. Meta and attribution data to Sheets](workflows/05-meta-and-attribution-daily-to-sheets.md) | Daily | Combines Meta Ads spend with attribution results for iOS and Android | One row per day in a Google Sheet |

## How the Google Ads workflows fit together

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

Make, Claude (custom skills and scheduled tasks), Meta Ads, a mobile attribution platform, Google Ads and Google Analytics 4 via a read-only analytics connector, Google Tag Manager, HubSpot CRM, Google Sheets and Drive, Slack, and Gmail as a fallback.

## About

Built by Hiba, a performance marketing and AI automation specialist based in Berlin.

Licensed for viewing only, see [LICENSE](LICENSE).
