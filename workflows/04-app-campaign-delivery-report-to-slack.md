# 4. App campaign delivery report to Slack (Make)

## Purpose

Gives a client team a daily answer to "are we on track?" for a mobile app install campaign. It pulls yesterday's results from the attribution platform, logs them in the tracking sheet, and posts a short delivery summary to Slack, so nobody has to open a dashboard or build the report by hand.

## Trigger

A Make scenario that runs on a schedule and reports on the previous day.

## Flow

```mermaid
flowchart LR
    T([Schedule]) --> D[Set yesterday's date]
    D --> A[Pull yesterday's report from the attribution platform]
    A --> R[Find yesterday's row in the tracking sheet]
    R --> U[Write the results into that row]
    U --> C[Read planned vs delivered figures from the sheet]
    C --> S[Post formatted summary to Slack]
```

## What the Slack message shows

- Delivery against plan (value and installs)
- Budget spent and remaining budget
- Funnel quality KPIs: first-login rate, enrolment rate and rejection rate

Numbers are formatted for the reader (thousand separators, percentages, currency), so the message can be read at a glance.

## Design choices

- **The sheet is the source of truth.** The scenario writes into the tracking sheet first and builds the message from the sheet, so the Slack numbers always match what the team sees in the spreadsheet.
- **One row per day**, found by date, so reruns update the same row instead of creating duplicates.
- **Rates are calculated in the sheet**, not in Make, so the logic is visible and easy to adjust.

## Tools

Make, a mobile attribution platform (API report), Google Sheets, Slack.

## Outcome

- A manual daily reporting task becomes an automatic message.
- The client team gets the same view of delivery and quality every day.
<!-- Add a real result here if you can share one, e.g. minutes saved per day -->

> The scenario export is in [`make-blueprints/app-campaign-delivery-report-to-slack.blueprint.json`](../make-blueprints/app-campaign-delivery-report-to-slack.blueprint.json). All accounts, IDs and tokens are replaced with `xxxx`, so it shows the structure but can't run until you connect your own accounts and remap the fields.
