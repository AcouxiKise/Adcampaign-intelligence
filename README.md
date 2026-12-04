# JECO'S Marketing System (v2 — personal)

A simple, personal marketing assistant. Dark purple, Philippine Peso (₱). Works as a static site (GitHub Pages) — no server, no login.

## 1. Ad Reports
Upload a **Meta Ads Manager export** (CSV or Excel) for **any date range** and the app automatically creates:
- **Key numbers (KPIs)** — spend, results, cost per result, CTR, CPC, CPM, frequency, ROAS, hook rate, etc., with % change vs your previous upload.
- **Account health score** and your **#1 bottleneck** (attention, after-the-click, profit, fatigue or scale).
- **What to do now** — prioritized advice (stop wasted spend, scale winners, fix weak hooks, landing page issues, ad fatigue, rising costs…).
- **Scorecard** — every campaign / ad set / ad gets a verdict: SCALE, KEEP, FIX, PAUSE or TOO EARLY.
- **Daily trend charts** (if you export with Breakdown → By time → Day).
- **Game plan** (this week, next 30 days, kill/scale rules) and a **summary** you can copy.

How to export: Ads Manager → Campaigns / Ad sets / Ads tab → pick the date range → (optional) Breakdown → Day → Reports → **Export table data** (.csv or .xlsx).

Tip: enter your average order value, profit margin and/or target cost per result in **Settings** so advice uses your real break-even numbers.

## 2. Creative Optimizer
Decide whether each ad should be **SCALED, KEPT, TURNED OFF, or left to WAIT**.
- Choose **Leads / Chats** (KPI = max cost per lead) or **Ecommerce** (KPI = price − product cost = profit per sale).
- **3× KPI rule:** an ad needs to spend 3× your KPI before a reliable verdict. A readiness bar shows how close it is (and how many days left at your daily budget).
- Each verdict comes with **Do this now** steps, a **Strategy**, and optional **diagnostics** (CTR, hook rate, CPM, click → result, frequency) that explain *why*.
- **Creative tracker:** save creatives or **load all ads from your latest report**. It gives portfolio advice: what to turn off, where to move the budget, and your hit rate.

## 3. Competitor Finder
- Type your niche (e.g. "milk tea Cebu") → one-click searches on Meta Ad Library (sorted by impressions), TikTok, TikTok Top Ads, YouTube (most viewed), Facebook and Instagram.
- **Live ranking by views (YouTube):** add a free YouTube Data API key in Settings and the app lists the most-viewed videos and ranks competitor channels by total views.
- **Viral board:** save top posts from any platform (paste link + views/likes). The app ranks them by views, shows views/day and engagement, flags VIRAL posts, builds a competitor leaderboard and points out repeating patterns.

Note: TikTok, Facebook and Instagram do not provide a public API with view counts for other accounts, so for those platforms the app opens their search pages and you save the winners yourself.

## Data
- Everything is saved in your browser (localStorage). Use **Settings → Download backup** regularly.
- The YouTube key is stored only in your browser and is not included in backups.

## Publish with GitHub Pages
Upload all files to a GitHub repository → **Settings → Pages** → Deploy from branch `main` / root.

## Old version
The previous version (manual entry + Google Sheets bridge) is kept in `legacy/`.
