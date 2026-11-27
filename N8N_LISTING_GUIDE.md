# n8n.io Official Workflow Listing Guide

## Workflow Title (High-CTR)
**Auto-Catch Angry Competitor Customers on Reddit & Hacker News (B2B Intent Radar -> Slack)**

## Short Summary
Stop wasting hours scrolling Reddit and Hacker News for leads. This zero-code workflow runs daily, scans Hacker News, Reddit, GitHub Issues, and Dev.to for buyers complaining about your competitors (pricing hikes, deliverability drops, account bans, or actively asking for alternatives), scores buying intent 1–5, filters out spam/noise, and sends only 4+ high-intent leads with a ready-to-use `safeReplyAngle` straight to Slack.

## How It Works
1. **Schedule Trigger**: Runs automatically every morning at 9:00 AM.
2. **SignalRadar (Apify Actor)**: Calls `seanxin/b2b-buying-intent-pain-radar` with your competitor names (e.g., `HubSpot`, `Apollo.io`, `Datadog`, `Instantly`). Noise and job posts are filtered out *before* billing ($0.015 per qualified signal).
3. **Intent Filter**: Keeps only urgent switching signals (`intentScore >= 4`).
4. **Slack Alert**: Sends a clean digest containing the verbatim pain quote, direct thread URL, and a non-spam `safeReplyAngle`.

## Setup Steps (2 Minutes)
1. Import `signalradar-n8n-workflow.json` into your n8n workspace.
2. Get your free Apify API token (includes $5 free monthly credit = ~330 clean leads) and visit [SignalRadar on Apify Store](https://apify.com/seanxin/b2b-buying-intent-pain-radar).
3. Set your `APIFY_TOKEN` environment variable (or paste it into the HTTP Request node query parameter) and add your Slack Webhook URL.
4. Edit the `competitors` array in the HTTP Request body to match your rivals and activate the workflow!
