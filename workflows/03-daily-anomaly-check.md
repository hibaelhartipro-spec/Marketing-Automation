# 3. Daily anomaly check

## Purpose

Catches delivery and tracking problems the morning after they happen, instead of at the end of the month. If something is off, it works out the likely cause and proposes a fix.

## Trigger

A scheduled task that runs every morning with nobody watching. It never asks questions and never changes anything in the ad account.

## Flow

```mermaid
flowchart TD
    S([Every morning]) --> A[Pull yesterday's ad, web analytics and CRM lead data]
    A --> B[Compare with the same-weekday baseline]
    B --> C{Anomaly found?}
    C -->|no| D[One-line Slack message]
    C -->|yes| E[Investigate the cause in a fixed order]
    E --> F[Propose a fix with urgency]
    F --> G[Slack message ordered by urgency]
    G --> H[Add a row to the anomaly log]
    D --> H
```

## How it avoids false alarms

- Compares the same weekday over several weeks, not yesterday vs the day before
- Skips metrics with too little volume and says so instead of flagging them
- Recognises weekends, public holidays and the year-end period as likely seasonal
- Ignores normal day-to-day swings inside the usual range

## How it investigates

It works through a fixed checklist and stops when a cause is confirmed. Recent changes come first, then status and approvals, budget and bidding, search terms, competition, ads and landing pages, tracking, lead flow and external factors. Each cause is labelled **confirmed** or **suspected**, with a confidence level.

One useful rule: if web traffic and CRM leads look normal but ad-platform conversions dropped, it is a tracking problem, not a performance problem.

## The message

A Slack DM with, per anomaly: what moved (numbers vs baseline), the cause, the fix with exact values, and the urgency. Repeated anomalies are shown as "ongoing, day N" instead of re-running the full investigation. If Slack is unavailable, it creates an email draft so nothing fails silently.

## Tools

Claude skill on a schedule, Google Ads and Google Analytics 4, Google Tag Manager, HubSpot CRM, Slack, Google Sheets, Gmail as fallback.

## Outcome

- Problems such as stopped delivery, exhausted budgets or broken tracking are surfaced the next morning.
- Every alert comes with a likely cause and a concrete next step, not just a number.
- Quiet days produce a single line, so the channel stays readable.
<!-- Add a real result here if you can share one, e.g. an issue caught early -->
