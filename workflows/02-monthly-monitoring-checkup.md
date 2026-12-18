# 2. Monthly monitoring check-up

## Purpose

Connects what was spent in Google Ads with what actually happened in the CRM, per campaign. This answers the question the ad platform can't: did this campaign bring leads that turned into qualified leads and customers, and at what cost?

## Trigger

On demand, with the month as the only input. It runs end to end without questions.

## Flow

```mermaid
flowchart TD
    S([Month]) --> A[Pull spend, clicks and impressions per campaign]
    S --> B[Pull leads, qualified leads and customers from the CRM, grouped by campaign]
    A --> C[Match ad campaigns to CRM campaign values]
    B --> C
    C --> D[Build the Google Sheet]
    D --> E[Run verification checks]
    E --> F([Short summary with the link])
```

## The report

| Tab | Content |
|---|---|
| Summary | Totals, cost per lead / qualified lead / customer, stage-to-stage conversion rates |
| Campaigns | One row per campaign with spend, funnel and cost metrics (live formulas) |
| Cohort | Funnel for the leads created in that month, with an as-of date because recent cohorts are still maturing |
| Mapping | How ad campaign names were matched to CRM values, so it can be checked and corrected |
| Checks | Results of the validation below |

Unmatched CRM contacts go into an "unmatched / other sources" row instead of being dropped.

## Verification before replying

- Campaign spend adds up to the account total
- Campaign leads plus unmatched leads equal all contacts created in the month
- The funnel is logically consistent (no stage exceeds the one before it)
- The finished sheet is opened and compared with the raw pulls

Failed checks are reported, not hidden.

## Tools

Claude skill, Google Ads via a read-only connector, HubSpot CRM, Google Sheets.

## Outcome

- A reconciled, formula-driven report replaces a manual export-and-pivot routine.
- The CRM is the source of truth for lead quality, with ad-platform conversions shown only for reference.
- Known data caveats are flagged in the summary whenever they affect a conclusion.
<!-- Add a real result here if you can share one, e.g. hours saved per month -->
