# LinkedIn Content Automation (n8n + Claude)

Three n8n workflows that run a company's LinkedIn content routine: weekly company page posts, weekly drafts for an executive's personal profile, and daily alerts with draft comments on relevant posts. Claude does the research and drafting, a Google Sheet is the control panel, and Slack is where the team gets the results.

**Nothing is posted automatically.** Every output is a draft that a person reviews, edits and publishes themselves.

This is a template. All company, product, person and topic names are replaced with placeholders (see [Placeholders](#placeholders-to-replace)), and the company-specific facts and voice guides are replaced with fill-in-the-blank text.

## The problem it solves

A small marketing team needs to post consistently on two channels (company page and an executive's profile) and take part in the conversation around a topic that matters to the business. Doing that by hand means searching, reading, drafting and tracking every week. These workflows handle the research and first drafts, so the team only edits and posts.

## What's in this folder

| File | What it is |
|---|---|
| [`n8n-blueprints/01-company-posts-from-resource-hub.json`](n8n-blueprints/01-company-posts-from-resource-hub.json) | Weekly company page posts from your own articles |
| [`n8n-blueprints/02-executive-posts-from-web-research.json`](n8n-blueprints/02-executive-posts-from-web-research.json) | Weekly executive post drafts from web research |
| [`n8n-blueprints/03-topic-alerts-and-comment-drafts.json`](n8n-blueprints/03-topic-alerts-and-comment-drafts.json) | Daily alerts and comment drafts on relevant LinkedIn posts |
| [`sheet/LinkedIn-Content-Sheet-Template.xlsx`](sheet/LinkedIn-Content-Sheet-Template.xlsx) | The Google Sheet all three workflows read and write |

## How it fits together

```mermaid
flowchart LR
    CFG[(Config tab: facts, voice, links)] --> W1 & W2 & W3
    W1[1. Company posts] --> C[(Content tab)]
    W2[2. Executive posts] --> C
    W3[3. Alerts and comments] --> A[(Alerts tab)]
    C --> S[Slack]
    A --> S
    S --> H([Person reviews, edits and posts])
```

## Workflow 1: Company posts from the resource hub

**Runs:** every Monday morning.

**What it does:**

1. Reads the Config tab for the facts, voice and links to use.
2. Fetches your resource hub page and collects the article links, skipping any matching the excluded patterns.
3. Picks 2 articles that haven't been used before, preferring different categories. If fewer than 2 unused articles remain, it starts over.
4. Fetches each article and asks Claude to write a post (60-120 words) with a hook from the article, a call to action, 3-4 hashtags, a category and a ready-to-use image prompt for Canva.
5. Builds tracked links (UTM) and a first comment containing them.
6. Adds the posts to the Content tab as drafts with suggested dates (Wednesday and Friday) and sends the list to Slack.

**Safeguards:** Claude may only use facts from the article text or the Config facts, and may not invent numbers, customers or prices. If an article can't be fetched it is skipped, and if Claude's answer can't be parsed the row is marked "Needs check".

## Workflow 2: Executive posts from web research

**Runs:** every Monday morning, shortly after workflow 1.

**What it does:** two separate Claude calls, each with web search turned on.

1. **Topic research:** finds what is currently being said about your topic (at least 3 different sources, preferably from the last 30 days) and drafts 2 posts, each with a different angle.
2. **Product research:** searches only your own website for what your product can do and drafts 2 posts, each about one concrete capability.

Posts follow the executive's voice guide and a list of positions they have taken publicly, and can be steered by a one-line weekly note in the Config tab. Each post comes with a first comment containing a tracked link.

**Safeguards:**
- Every factual claim must come with a source URL.
- The workflow checks those URLs against what the search actually returned, and flags the row with a warning if a source doesn't match or no results came back.
- The sources used are saved in the sheet next to each draft.
- The drafts are written to the Content tab as "Draft" and suggested for Tuesday and Thursday.

## Workflow 3: Alerts and comment drafts

**Runs:** every weekday morning, or on demand through a form where you paste a post you found yourself (author, URL, text).

**What it does:**

1. Claude searches LinkedIn (web search limited to linkedin.com) for posts from the last 3 days about your topic, up to 6.
2. For each post it decides: comment or skip. Off-topic posts are skipped with a reason.
3. For relevant posts it drafts a short comment (2-4 sentences, under 70 words) in the executive's voice that responds to the author's actual point.
4. A product mention and link is added only when the post is actually related, worded differently every time, and never repeating the last 10 comments.
5. Results go to the Alerts tab and relevant ones are sent to Slack.

**Safeguards:**
- Post URLs are only kept if they really appeared in the search results, which guards against invented links.
- Posts already in the sheet are never processed twice, and skipped ones are logged so they aren't checked again.
- Web search coverage of LinkedIn is limited. If the daily search finds little, rely on the manual form or add a monitoring tool or alerts feed later.

## The sheet

| Tab | Purpose |
|---|---|
| **Content** | One row per post (workflows 1 and 2). Status: Draft, Approved, Posted, Rejected, Needs check. |
| **Alerts** | One row per LinkedIn post found (workflow 3). Status: To review, Posted, Skipped. |
| **Config** | Facts, voice guides, links and the model name used in every prompt. An empty value falls back to the built-in default in the workflow. |

Don't rename tabs or column headers, and don't insert columns between existing ones. The workflows write by header name.

## Tools used

- **n8n** for the workflows and scheduling
- **Claude API** (Messages API with the web search tool) for research and drafting
- **Google Sheets** as the control panel and content log
- **Slack** for delivery to the team
- **Canva** for the images (the workflow only writes the image prompts)

## Setup

1. Import the three JSON files into n8n.
2. Upload the sheet template to Google Sheets and fill in the Config tab.
3. In each workflow, replace `YOUR_SHEET_ID` and `YOUR_SLACK_CHANNEL_ID`.
4. Create the credentials: Google Sheets, Slack, and an HTTP Header Auth credential for the Claude API (header name `x-api-key`, value = your API key).
5. Make sure web search is enabled for your organization in the Claude API console.
6. Replace the placeholders below, run each workflow once by hand and check the sheet before turning on the schedule.

## Placeholders to replace

The workflows contain these placeholders, mostly inside the prompt text of the Code nodes and in the Config tab. Use find and replace in n8n, and fill the Config tab values.

| Placeholder | Replace with |
|---|---|
| `[COMPANY]` | Your company name |
| `[PRODUCT]` | Your product or service name |
| `[EXEC NAME]`, `[EXEC TITLE]` | The executive whose profile the drafts are for, and their title |
| `[TOPIC]` | The external topic you want to monitor and comment on |
| `[RELATED KEYWORDS]` | Extra search keywords related to the topic |
| `[YOUR INDUSTRY TOPICS]` | The subjects a post must relate to in order to deserve a comment |
| `[YOUR PERSPECTIVE]` | The angle your comments should add (e.g. the customer, supplier or operator side) |
| `[TOPICS THAT JUSTIFY MENTIONING THE PRODUCT]` | When a post is close enough to your product to mention it |
| `[ANGLE 1]`, `[ANGLE 2]`, `[ANGLE 3]` | The angles you want executive posts to take |
| `[LIST WHAT TO LEARN, ...]` | What to research on your own site (capabilities, workflows, integrations) |
| `[YOUR AUDIENCE]` | Who you write for (e.g. engineers, marketers, finance leads) |
| `[TOPIC AREA]`, `[CATEGORY 1-4]` | The categories you sort your articles into |
| `[CONVERSION TOPICS]`, `[CTA ACTION]`, `[CTA TEXT]` | Which articles get a conversion call to action, what it asks readers to do, and its wording |
| `[CTA-PAGE]`, `[PROMO-PAGE]` | URL paths of your call-to-action page and the page you promote |
| `example.com` | Your own domain (hub URL, allowed search domain) |
| `[pattern-1]`, `[pattern-2]`, `[pattern-3]` | URL fragments of articles that should never be posted about |
| Voice, facts and positions blocks | The fill-in text in the Config tab (`facts`, `company_voice`, `image_style`, `voice`, `beliefs`) describing your company, brand voice and the executive's views |
| `YOUR_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID` | Your Google Sheet ID and Slack channel ID |

The voice and positions blocks matter most. The quality of the drafts depends on how specific and honest those are, and the executive should confirm the list of positions before anything goes out.

## Design choices

- **Human in the loop.** Drafts only, reviewed and posted by a person.
- **Config in a sheet, not in the workflow.** Non-technical teammates can change the voice, facts and links without opening n8n.
- **Sourced claims only.** Prompts forbid unsourced facts, and the code checks sources against the real search results.
- **Dedupe everywhere.** Used articles, seen posts and recent comment wording are all tracked in the sheet.

> Template version. The original is a company-specific setup, so names, facts, voice guides and links have been replaced with placeholders.
