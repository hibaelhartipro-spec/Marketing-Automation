# HubSpot Sales and Lifecycle Automations

Nine HubSpot workflows that keep CRM data consistent between marketing and sales: deal stages drive contact and company lifecycle stages, inbound forms are routed and followed up automatically, and deal data feeds email segmentation.

This page documents the reasoning and the outcome of each one. Names of pipelines, forms, emails, people, properties and internal IDs are left out on purpose.

## How they fit together

```mermaid
flowchart LR
    D[Deal moves through the pipeline] --> L1[1. Quoting: contact to SQL]
    D --> L2[2. Ordered: contact to Customer]
    D --> L3[3. Ordered: company to Customer]
    D --> L4[4. Lost reason: move to Lost]
    D --> L5[5. Draft: timestamp]
    D --> T[6. Deal technology to contact interest]
    T --> E[7. Segmented content email]
    F[Inbound forms] --> R[8. Call-back form routing]
    F --> C[9. Campaign form: owner and task]
```

## Lifecycle stage workflows

### 1. Quoting stage: contact to Sales Qualified Lead

- **Trigger:** a deal reaches a quoting or negotiation stage and has an associated contact. Each deal enrols once.
- **Logic:** a first check on the lifecycle stage ends the workflow early when the stage was already set. Otherwise the contact's current stage decides the path:

| Contact is currently | Steps taken |
|---|---|
| Unknown | Lead, MQL, SAL, SQL |
| MQL | SAL, SQL |
| SAL | SQL |
| SQL | No change |
| Any other value | No change (workflow ends) |

- **Reasoning:** the stages are set one at a time instead of jumping, so HubSpot records the date for every stage on the way. That keeps stage-to-stage conversion reports accurate. Contacts are never moved backwards.
- **Outcome:** lifecycle stages follow what sales is actually doing, with no manual updates.

### 2. Ordered stage: contact to Customer

- **Trigger:** a deal reaches the ordered stage. Each deal enrols once.
- **Logic:** short delay, then a check. Customers and returning customers are left alone. For everyone else, a second short delay, then the contact is stepped up through each remaining stage until it reaches **Customer**.

```mermaid
flowchart TD
    T([Deal ordered]) --> W1[Wait 1 minute]
    W1 --> C{Already Customer or Returning?}
    C -->|yes| E1([End])
    C -->|no| W2[Wait 2 minutes]
    W2 --> S{Current stage}
    S -->|Unknown| A[Lead, MQL, SAL, SQL, Customer]
    S -->|Lead| B[MQL, SAL, SQL, Customer]
    S -->|MQL| M[SAL, SQL, Customer]
    S -->|SAL| N[SQL, Customer]
    S -->|SQL| O[Customer]
    S -->|None met| E2([End])
```

- **Reasoning:** the short waits give HubSpot time to finish associations and updates before the workflow reads the contact's stage. Stepping through every stage records each stage date, and excluding existing and returning customers protects data that is already correct.
- **Outcome:** a won deal always results in a Customer contact with a complete stage history.

### 3. Ordered stage: company to Customer

- **Trigger:** a deal reaches the ordered stage.
- **Logic:** the same pattern as workflow 2, applied to the **company** record. A 3-minute wait, an exit for companies that are already customers, then the company is stepped up through each remaining stage to Customer.
- **Reasoning:** contact and company lifecycle stages are separate in HubSpot, so both need their own update. Companies are used for account-level reporting.
- **Outcome:** account-level and contact-level customer data stay in sync.

## Deal housekeeping workflows

### 4. Move deals to Lost once a lost reason is chosen

- **Trigger:** deals in the open pre-order stages.
- **Logic:** if a specific "discard" lost reason is chosen, the deal is moved to a separate holding stage. For any other lost reason, the deal is set to Lost.
- **Reasoning:** reps should only have to pick a reason. The stage change follows automatically, and discarded deals are kept apart from real losses so they don't distort loss reporting.
- **Outcome:** consistent deal stages and cleaner win/loss reports.

### 5. Timestamp when a deal turns Draft

- **Trigger:** a deal enters the Draft stage.
- **Logic:** one action stamps a "turned Draft" date property with the date the action ran.
- **Reasoning:** HubSpot doesn't give a dedicated entry date for every stage, so a custom date is needed to measure how long deals take to move on from Draft.
- **Outcome:** reporting on time spent in Draft and on when drafts begin.

### 6. Copy deal technology to the contact

- **Trigger:** a contact has an associated deal where the technology field is filled in.
- **Logic:** a 2-minute wait, then the contact's "tech interest" property is set from the technology on the most recently associated deal.
- **Reasoning:** the wait lets the association settle first. Using the most recent deal keeps the contact's interest current.
- **Outcome:** contact-level interest data is always up to date and ready for segmentation (see workflow 7).

## Marketing and lead routing workflows

### 7. Segmented content email

- **Trigger:** contacts who have not been contacted for more than 20 days, are not currently in a sales sequence, and meet further audience conditions.
- **Logic:** wait until a fixed send time, then branch on the delay status. Contacts who arrive on the date continue, and anyone arriving after it exits. Continuing contacts are set as marketing contacts, then receive the email matching their tech interest. Contacts with no matching interest get the default version.

```mermaid
flowchart TD
    T([Enrolled contact]) --> D[Wait until send date]
    D --> S{On the date?}
    S -->|after| E([End])
    S -->|on the date| M[Set as marketing contact]
    M --> I{Tech interest}
    I -->|Topic A| A[Send email A]
    I -->|Topic B| B[Send email B]
    I -->|Other| A
```

- **Reasoning:** the 20-day rule and the sequence exclusion avoid contacting people who sales is already working. Setting the contact as a marketing contact makes them eligible to receive marketing email. The date check stops late enrolments from getting an out-of-date send.
- **Outcome:** a targeted content send to cold contacts that doesn't interfere with active sales outreach.

### 8. Call-back form routing

- **Trigger:** someone submits the call-back form.
- **Logic:** if the company and contact already exist, nothing changes. If it's a new lead, the marketing lead source is set to **Organic** and the contact is assigned to a designated owner.
- **Reasoning:** existing records should not be overwritten, and a new inbound request needs both a source and an owner immediately.
- **Outcome:** new inbound requests are tagged correctly and assigned right away.

### 9. Campaign form: owner assignment and follow-up task

- **Trigger:** someone submits a campaign contact form.
- **Logic:** if the contact or company already has an owner, a follow-up task is created for that owner. If not, a second check looks at the contact owner, and the workflow simply ends when one is found. When there is no owner at all, a default owner is assigned, the workflow waits a minute, and then the task is created for them.
- **Reasoning:** the wait lets the owner assignment save before the task refers to it, and the default owner means a lead without an owner is not left unassigned.
- **Outcome:** leads with no owner get a default owner and a task, and leads that already have an owner get a task assigned to them, with no manual triage.

## Blueprint files

- [`hubspot-workflows.blueprint.json`](hubspot-workflows.blueprint.json): all nine workflows in one file.
- [`json/`](json/): the same workflows, one file each.

Every pipeline, stage, form, email, owner and property is a `[PLACEHOLDER]` to replace with your own. HubSpot has no import for workflows, so these are a structured description to rebuild from, not files you can import.

## Tools

HubSpot workflows (contact, company and deal-based) with branches, delays, edit-record actions, task creation and email sends.

<!-- Add a real result here if you can share one, e.g. share of deals with complete stage history -->

> Documentation only: written overviews of how the workflows behave. Names, IDs and metrics are removed, and no screenshots are included.
