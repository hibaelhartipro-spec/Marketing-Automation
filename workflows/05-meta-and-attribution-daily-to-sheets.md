# 5. Daily Meta Ads and attribution data to Google Sheets (Make)

## Purpose

Brings paid social spend and app attribution results into one sheet every day, for iOS and Android. The team gets cost and outcomes side by side without exporting from two platforms and pasting by hand.

## Trigger

A Make scenario that runs daily and reports on the previous day.

## Flow

```mermaid
flowchart LR
    T([Daily schedule]) --> D[Set yesterday's date]
    D --> M[Pull Meta Ads insights: spend, impressions, actions, action values]
    D --> A1[Pull attribution report for Android]
    D --> A2[Pull attribution report for iOS]
    M --> R[Find yesterday's row in the sheet]
    A1 --> R
    A2 --> R
    R --> U[Write all values into that row]
```

## What it collects

- **Meta Ads:** spend, impressions and conversion actions with their values, at campaign level
- **Attribution platform:** installs, revenue and key purchase events, split by operating system and filtered to the Meta channel

## Design choices

- **Platforms split by OS.** Android and iOS are pulled separately, because their attribution behaves differently and the team needs to compare them.
- **One row per day**, found by date, so a rerun updates the day instead of adding a duplicate.
- **Raw values only.** The scenario collects data and the sheet does the calculations, so the logic stays visible to the team.

## Tools

Make, Meta Ads (Marketing API insights), a mobile attribution platform (API reports), Google Sheets.

## Outcome

- Daily cost and outcome data from two platforms land in one place automatically.
- The team can compare Meta-reported results with attribution-platform results without any manual export.
<!-- Add a real result here if you can share one, e.g. hours saved per week -->

> The scenario export is in [`make-blueprints/meta-and-attribution-daily-to-sheets.blueprint.json`](../make-blueprints/meta-and-attribution-daily-to-sheets.blueprint.json). All accounts, IDs and tokens are replaced with `xxxx`, so it shows the structure but can't run until you connect your own accounts and remap the fields.
