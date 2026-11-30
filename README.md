# B2B Competitor Churn & Buying Intent Radar (n8n Workflow)

> Stop scrolling Reddit and Hacker News for leads. This n8n workflow does it for you every morning and only pings Slack when someone is genuinely ready to switch.

**SignalRadar** runs on a daily schedule, calls the Apify Actor
[`seanxin/b2b-buying-intent-pain-radar`](https://apify.com/seanxin/b2b-buying-intent-pain-radar)
to harvest competitor complaints from **Reddit** and **Hacker News** (plus GitHub
Issues and Dev.to), scores every thread for buying intent on a 1–5 scale, drops
everything below the threshold, and pushes the remaining high-intent leads to a
Slack alert channel with a verbatim pain quote, a clickable thread URL, and a
non-spam `safeReplyAngle` you can paste into a reply.

- **Nodes:** 5 (Schedule Trigger, Sticky Note, HTTP Request, IF, Slack)
- **Runtime:** ~15–40 s per execution (Actor runs synchronously)
- **Cost:** $0.015 per qualified signal — Apify's $5 monthly free credit covers roughly 330 clean leads
- **Requirements:** none beyond the three prerequisites below. No code, no scraping infra to maintain.

---

## Proof in the Wild: the Public Churn Radar

This exact pipeline produces [`awesome-saas-churn-radar`](https://github.com/seanxin126/awesome-saas-churn-radar) — a weekly, evidence-verified log of real B2B buyers publicly abandoning expensive SaaS tools. Every entry carries the verbatim quote, a 1–5 intent score, a pain category and a source URL; no fake testimonials.

- Latest: [Special Issue 01 — Instantly & Lemlist deliverability collapse & churn intel (5 verified leads)](https://github.com/seanxin126/awesome-saas-churn-radar/blob/main/reports/special_issue_01.md)
- [⚡ Automate That Radar for your own competitors](https://github.com/seanxin126/awesome-saas-churn-radar#automate-this-radar) — point this workflow at your market and the same quality of leads lands in **your** Slack, daily.

---

## Architecture

```
+---------------------+      +--------------------------------+      +----------------------+      +--------------------+
|  Schedule Trigger   |      |   HTTP Request (Apify Radar)   |      | IF (intentScore >= 4)|      |   Slack (Notify)   |
|                     |      |                                |      |                      |      |                    |
| daily @ 09:00 UTC   +----->+ POST /run-sync-get-dataset-    +----->+ true: keep lead -----+----->+ alert channel      |
|                     |      | items                          |      |                      |      | (digest message)   |
| competitors /       |      |                                |      | false: discard ------+      |                    |
| keywords / subs     |      | ?token=$APIFY_TOKEN            |      | (silently dropped)   |      |                    |
+---------------------+      +--------------------------------+      +----------------------+      +--------------------+
                              Reddit + Hacker News
                              + GitHub Issues + Dev.to
                              noise/job-spam filtered,
                              intent scored 1-5
```

| # | Node | Type | Role |
| --- | --- | --- | --- |
| 1 | `Schedule Trigger` | `n8n-nodes-base.scheduleTrigger` | Fires once a day at 09:00 (`triggerAtTime` in the workflow settings timezone, UTC by default). |
| 2 | `Sticky Note` | `n8n-nodes-base.stickyNote` | In-canvas setup checklist so the workflow is self-documenting for teammates. |
| 3 | `HTTP Request (Apify Radar)` | `n8n-nodes-base.httpRequest` | `POST` to `https://api.apify.com/v2/acts/seanxin~b2b-buying-intent-pain-radar/run-sync-get-dataset-items?token={{ $env.APIFY_TOKEN \|\| 'YOUR_APIFY_TOKEN' }}` and returns one item per signal. |
| 4 | `IF (intentScore >= 4)` | `n8n-nodes-base.if` | Keeps only urgent switching signals; everything else never reaches Slack. |
| 5 | `Slack (Notify)` | `n8n-nodes-base.slack` | Posts the formatted alert with score, pain category, source, title, link, and reply angle. |

Node 3 is set to `onError: continueRegularOutput`, so a transient Actor failure logs an empty run instead of marking the whole execution as failed and killing your schedule.

---

## Prerequisites

| Dependency | What you need | Where to get it |
| --- | --- | --- |
| n8n instance | v1.x or newer (self-hosted or n8n Cloud) | [n8n.io](https://n8n.io/) — self-host quickstart: `docker run -it --rm -p 5678:5678 -e N8N_ENCRYPTION_KEY=<random> -v ./data:/home/node/.n8n n8nio/n8n` |
| Apify Token | Personal API token, `apify_api_...` | [console.apify.com/account/integrations](https://console.apify.com/account/integrations) — includes $5 free monthly credit |
| Slack Webhook URL | Incoming webhook for your alert channel (`https://hooks.slack.com/services/...`), **or** a Slack OAuth credential if you prefer the native Slack node | [api.slack.com/messaging/webhooks](https://api.slack.com/messaging/webhooks) |

Optional: export `APIFY_TOKEN` in the n8n environment so the token never lives inside the workflow JSON. The HTTP Request node already reads `$env.APIFY_TOKEN` first and only falls back to the inline placeholder.

---

## One-click import

### 1. Import the workflow

In n8n: **Workflows → ⋯ → Import from File**, then pick
[`signalradar-n8n-workflow.json`](</home/seanxin/intent-radar-mvp/trojan-horses/n8n-template/signalradar-n8n-workflow.json>).

CLI alternative (self-hosted, with the n8n user directory mounted):

```bash
n8n import:workflow --input=n8n-template/signalradar-n8n-workflow.json
```

### 2. Inject the Apify token

Preferred — environment variable, so the exported JSON stays secret-free:

```bash
# docker
docker run -it --rm -p 5678:5678 \
  -e N8N_ENCRYPTION_KEY=<random> \
  -e APIFY_TOKEN=apify_api_xxxxxxxxxxxx \
  -v ./data:/home/node/.n8n n8nio/n8n

# bare metal / systemd
export APIFY_TOKEN=apify_api_xxxxxxxxxxxx
```

n8n Cloud: **Settings → Environment variables → add `APIFY_TOKEN`**.

Or edit in place: open `HTTP Request (Apify Radar)` → **Query Parameters**, and replace
`YOUR_APIFY_TOKEN` in `={{ $env.APIFY_TOKEN || 'YOUR_APIFY_TOKEN' }}`.

### 3. Wire up Slack

Either:
- **Native node (default):** open `Slack (Notify)` → **Create New Credential** → paste the Slack access token (`xoxb-...`), and set **Channel** to your alert channel.
- **Webhook:** delete `Slack (Notify)` and add an `HTTP Request` node instead:

```json
{
  "method": "POST",
  "url": "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXX",
  "contentType": "json",
  "jsonBody": "={\n  \"text\": \"🚨 *High-intent buying signal* (<{{ $json.intentScore }}/5>)\\n• Pain: {{ $json.painCategory }}\\n• Source: {{ $json.source }}\\n• <{{ $json.url }}|{{ $json.title }}>\\n• Safe reply angle: {{ $json.safeReplyAngle }}\"\n}"
}
```

### 4. Tune the radar

Edit the JSON body of `HTTP Request (Apify Radar)`:

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `competitors` | string[] | `Instantly`, `Apollo.io`, `Lemlist`, `Smartlead` | **Required.** The brands you are poaching customers from. |
| `nicheKeywords` | string[] | `cold email`, `cold outreach`, `deliverability` | Catches buyers asking for recommendations without naming a brand. |
| `sources` | string[] | `hackernews`, `reddit_rss`, `github_issues`, `devto` | Subset allowed; drop platforms you do not care about. |
| `subreddits` | string[] | `coldemail`, `sales`, `SaaS` | Only used when `reddit_rss` is enabled. |
| `daysBack` | int 1–90 | `30` | Lower it for a daily digest, raise it for a first backfill run. |
| `minIntentScore` | int 1–5 | `3` | Actor-side pre-filter; the `IF` node applies the stricter alert gate. |
| `maxResults` | int 5–500 | `50` | Billing cap per execution. |

### 5. Test, then activate

1. Click **Execute Workflow** on the canvas. Expect one output item per signal in the
   `HTTP Request (Apify Radar)` node and one Slack message per `intentScore >= 4` item.
2. Nothing in the Slack branch? Temporarily flip `IF (intentScore >= 4)` to `>= 3`, or widen `daysBack` to `90`.
3. Toggle the workflow to **Active**. Alerts now land at 09:00 daily.

---

## Slack alert sample

What lands in your channel per qualified lead:

```text
🚨 High-intent buying signal (5/5)
• Pain: Deliverability collapse
• Source: reddit_rss
• Title: Instantly inbox placement tanked after the December update, looking for alternatives
• Link: https://www.reddit.com/r/coldemail/comments/1ab2c3d/...
• Safe reply angle: Share a deliverability checklist and offer to benchmark their current
  domain warmup — no product links in the first reply.
```

Rendered as Slack mrkdwn, the title line is bold and the URL is clickable when you use
the webhook variant above. Keep the channel read-only for the bot and reply from the thread.

## Output JSON structure

Each item returned by the Actor (`run-sync-get-dataset-items`) has exactly these fields:

```json
{
  "intentScore": 5,
  "source": "reddit_rss",
  "painCategory": "Deliverability collapse",
  "matchedKeywords": ["cold email", "deliverability"],
  "title": "Instantly inbox placement tanked after the December update, looking for alternatives",
  "snippet": "Ever since the update our replies dropped to 0.1%. We are actively evaluating other tools, what are you all using?",
  "url": "https://www.reddit.com/r/coldemail/comments/1ab2c3d/instantly_inbox_placement_tanked/",
  "author": "u/outbound_ops_lead",
  "publishedAt": "2026-11-25T14:02:11Z",
  "safeReplyAngle": "Share a deliverability checklist and offer to benchmark their current domain warmup — no product links in the first reply."
}
```

| Field | Type | Consumed by |
| --- | --- | --- |
| `intentScore` | number 1–5 | `IF (intentScore >= 4)` gate + alert header |
| `source` | string | alert body |
| `painCategory` | string | alert body, useful for routing into per-pain channels |
| `matchedKeywords` | string[] | optional; handy for downstream tagging |
| `title` | string | alert body |
| `snippet` | string | verbatim quote — quote it in your reply, never paraphrase |
| `url` | string | clickable thread link |
| `author` | string | optional; use for dedupe across runs |
| `publishedAt` | string (ISO 8601) | optional; use for freshness checks |
| `safeReplyAngle` | string | the value-first opening line |

Want the same data as a spreadsheet instead of Slack? Append a Google Sheets or Postgres
node after `IF (intentScore >= 4)` — the item shape above maps one column per field.

---

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| HTTP 401 `invalid-token` | `APIFY_TOKEN` is unset or expired. The node then sends the literal `YOUR_APIFY_TOKEN`. |
| `Not found` from the Actor URL | The Actor ID is wrong or unpublished. It must be `seanxin~b2b-buying-intent-pain-radar` in the path (`~` replaces `/`). |
| Zero items every run | `daysBack` too small or `minIntentScore` too high for your niche. |
| Slack error `channel_not_found` | The credential's bot is not a member of the alert channel — invite it first. |
| Duplicate alerts | Add an Edit Fields/Remove Duplicates step keyed on `url`, or store seen `url` values in a Data Store. |

## Related deliverables

- MCP server for the same Actor (use it from Claude, Cursor or Windsurf):
  [`../competitor-pain-mcp/`](/home/seanxin/intent-radar-mvp/trojan-horses/competitor-pain-mcp)
- Copy for the official n8n.io community listing:
  [`N8N_LISTING_GUIDE.md`](/home/seanxin/intent-radar-mvp/trojan-horses/n8n-template/N8N_LISTING_GUIDE.md)

## License

MIT License

Copyright (c) 2026 SignalRadar contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify, merge,
publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons
to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE
FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
