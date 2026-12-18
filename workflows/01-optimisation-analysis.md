# 1. Optimisation analysis

## Purpose

Turns "what should I change in the account?" into a repeatable cycle: review what was changed before, find the next best improvements, decide on each one, and log everything so nothing is forgotten or repeated.

## Trigger

On demand. One word starts it, and I can optionally add a campaign or a time window.

## Flow

```mermaid
flowchart TD
    S([Start]) --> A{Past changes due for review?}
    A -->|yes| B[Compare before vs after window on the same KPIs]
    B --> C[Verdict: keep, revert, or extend monitoring]
    C --> D[I confirm each verdict, the log is updated]
    A -->|no| E
    D --> E[Pull ad data and CRM lead quality]
    E --> F[Find optimisation areas per campaign]
    F --> G[Rank by impact, max ~12 recommendations]
    G --> H{I accept or reject each one}
    H --> I[Write all decisions to the log]
    I --> J[Checklist of accepted changes with exact values]
    J --> K([I apply them, review dates are set])
```

## What it looks at

- Search terms: negatives to add, winning terms to promote, overlap between campaigns
- Keywords: spend without quality leads, quality score, match types, gaps
- Competition: auction insights, and whether lost impression share is a budget or a ranking problem
- Ads and landing pages
- Structure, bid strategy and budget moves (budget-neutral by default)

## Each recommendation includes

The exact change (current value to new value), the evidence and date window, expected impact with a confidence level, risk, the metrics to monitor with their baseline, a review date, and a revert plan.

## Tools

Claude skill, Google Ads and CRM data through connectors (read-only), Google Sheets for the decision log.

## Outcome

- Every change has a documented reason, a baseline and a review date, so results can be checked instead of assumed.
- Rejected ideas are logged, so they aren't proposed again unless the data changes.
- Recommendations carry the sample size behind them, so thin evidence is marked as low confidence.
<!-- Add a real result here if you can share one, e.g. time saved per cycle -->
