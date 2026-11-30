# n8n.io Official Submission Kit — SignalRadar (B2B Buying-Intent Radar)

> Copy-paste-ready materials for the [creators.n8n.io](https://creators.n8n.io) submission form.
> One block per form field. Workflow file: [`signalradar-n8n-workflow.json`](./signalradar-n8n-workflow.json) · License: **MIT**

---

## 1. Workflow Title

```text
Auto-Catch Angry Competitor Customers on Reddit & Hacker News (B2B Intent Radar → Slack)
```

**Why this title works:** names the outcome (catch angry competitor customers), the source communities (Reddit & Hacker News — high search intent in this niche), and the delivery mechanism (Slack). Specific > generic: "B2B Intent Radar" signals it's a category tool, not a one-off script.

*Fallback variants if the form enforces a shorter length:*
- `Catch Your Competitors' Unhappy Customers Every Morning (Reddit + HN → Slack)`
- `B2B Churn Radar: Daily High-Intent Lead Alerts from Reddit & Hacker News to Slack`

## 2. Categories & Tags

**Categories** (pick all that apply in the form):

- **Marketing** — lead generation and outbound
- **CRM / Sales** — pipeline-adjacent buying-intent signals
- **Productivity / Automation** — scheduled, zero-code pipeline

**Tags** (submit up to the form's limit; in priority order):

`b2b` · `lead-generation` · `competitor-intelligence` · `buying-intent` · `churn` · `reddit` · `hacker-news` · `apify` · `slack` · `outbound`

## 3. Short Description (card blurb)

```text
Stop scrolling Reddit and Hacker News for leads. Runs daily, finds buyers complaining about your competitors (pricing hikes, bans, deliverability drops), scores intent 1–5, and pings Slack only with 4+ leads — each with the verbatim quote, source link, and a safe first-reply angle.
```

## 4. Full Description (Markdown)

Paste this as the workflow's full description (Markdown supported by the template card).

```markdown
## Why this workflow exists

Winning B2B deals today starts when a competitor's customer publicly complains — "renewal just doubled," "inbox placement tanked," "we're actively looking for alternatives." Manual monitoring of Hacker News, Reddit, GitHub Issues and Dev.to is slow, unreliable, and burns hours every week.

**SignalRadar automates the whole loop:** it mines those communities for complaints about *your* named competitors, scores each thread for buying intent (1–5), drops everything below your threshold **before you pay for it**, and delivers only qualified leads to Slack — with the **verbatim quote**, a **clickable source URL**, and a **non-spam `safeReplyAngle`** you can adapt for your first reply.

### Core value
- **Speed to lead:** daily 09:00 digest instead of weekly manual scrolling.
- **Evidence-based outbound:** every alert carries the buyer's own words — quoting them (never paraphrasing) is what makes a reply land as helpful, not spammy.
- **Noise-filtered before billing:** the Apify actor filters job posts and spam *before* you are charged — from $0.015 per qualified signal; Apify's $5 monthly free credit covers ~330 leads.
- **Zero infra:** 5 nodes, no code, no scrapers to maintain. Self-hosted n8n or n8n Cloud both work.

### How it works
1. **Schedule Trigger** — fires daily at 09:00 (workflow timezone, UTC by default).
2. **HTTP Request (Apify Radar)** — POSTs to the `seanxin/b2b-buying-intent-pain-radar` actor (`run-sync-get-dataset-items`) with your competitor list, niche keywords, sources and lookback window. The actor reads Hacker News, Reddit RSS, GitHub Issues and Dev.to, and returns one item per signal with `intentScore`, `painCategory`, `snippet`, `url`, `safeReplyAngle` and more.
3. **IF (intentScore >= 4)** — keeps only urgent switching signals; sub-threshold items never reach your inbox.
4. **Slack (Notify)** — posts a formatted digest: score, pain category, source, title, link and reply angle. (Swap the Slack node for an HTTP Request to any incoming webhook if you prefer.)

### Set up in 2 minutes
1. **Import** — n8n: *Workflows → ⋯ → Import from File* → `signalradar-n8n-workflow.json`.
2. **Apify token** — grab a personal token at [apify.com/account/integrations](https://apify.com/account/integrations) and set it as the `APIFY_TOKEN` environment variable in n8n (the HTTP node reads `$env.APIFY_TOKEN` first; the inline `YOUR_APIFY_TOKEN` is only a fallback).
3. **Slack** — add a Slack credential on the *Slack (Notify)* node, or replace it with an HTTP Request to your incoming-webhook URL.
4. **Point the radar at your market** — edit the JSON body: `competitors` (required), `nicheKeywords`, `sources`, `subreddits`, `daysBack`, `minIntentScore`, `maxResults`.
5. **Execute once**, watch the items flow, then toggle **Active**.

### FAQ
**What does it cost?** From $0.015 per qualified signal on Apify (noise is filtered before billing). Apify's free $5 monthly credit covers roughly 330 leads. n8n self-hosted is free; n8n Cloud from your existing plan.

**Is the outreach spammy?** No — the alert's `safeReplyAngle` field gives a value-first opening line (e.g., share a checklist, offer a benchmark), and the guidance is to quote the buyer's own words and skip product links in the first reply.

**Which competitors / keywords should I set?** Put the 2–5 brands you actually poach customers from in `competitors`; 2–4 category phrases in `nicheKeywords`. Start with `daysBack: 30` and `maxResults: 50`.

**Zero items on the first run?** Widen `daysBack` to 90, or lower the `IF` gate to `>= 3` temporarily; both are one-field edits.

**Do I get the same data as a spreadsheet?** Yes — the item shape is flat (one column per field: `intentScore`, `painCategory`, `title`, `snippet`, `url`, …). Append a Google Sheets or Postgres node after the IF node.

**What if the actor call fails?** The HTTP node runs with `onError: continueRegularOutput`, so a transient failure logs an empty run instead of killing your schedule.
```

## 5. Nodes Used

All first-party `n8n-nodes-base` nodes — no community nodes required, so the template imports cleanly on any n8n v1.x.

| Node (as in the workflow) | Type | Role |
| --- | --- | --- |
| `Schedule Trigger` | `n8n-nodes-base.scheduleTrigger` (v1.2) | Daily trigger at 09:00 |
| `HTTP Request (Apify Radar)` | `n8n-nodes-base.httpRequest` (v4.2) | Calls the Apify actor, sync dataset items |
| `IF (intentScore >= 4)` | `n8n-nodes-base.if` (v2) | Intent gate; drops sub-threshold items |
| `Slack (Notify)` | `n8n-nodes-base.slack` (v2.2) | Posts the digest; swappable for an HTTP webhook node |
| `Sticky Note` | `n8n-nodes-base.stickyNote` (v1) | In-canvas setup checklist (documentation only, not part of the execution graph) |

**Submission checklist before hitting submit:**
- [ ] Attach `signalradar-n8n-workflow.json` (verified: valid JSON, no secrets, all node connections intact).
- [ ] Set license to **MIT**.
- [ ] Confirm the title ≤ the form's character limit (use a fallback variant if needed).
