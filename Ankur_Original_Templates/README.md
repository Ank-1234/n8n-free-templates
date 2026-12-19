# Ankur's Original Advanced n8n Templates

Ten n8n workflow templates written **from scratch** for this collection. None of them is
copied from any upstream template set: every workflow, node graph, rule engine and email
composer here is original work, designed around a real daily stack (fintech study,
portfolio checks, personal sites, deadline tracking).

**Design choices baked into all ten:**

- **No API keys to buy.** Every template runs on free, keyless sources (Yahoo chart
  endpoint, arXiv API, Hacker News Algolia, Stooq-style CSV, your own webhooks). The only
  credential you attach is your own Gmail.
- **No `require('crypto')` in Code nodes.** n8n disallows it; hashing where needed is done
  with pure-JS implementations, so imports never break with "Module 'crypto' is disallowed".
- **State without extra databases.** Per-workflow memory (dedupe lists, ledgers, watchdog
  history, queues) lives in n8n's built-in workflow static data. Nothing external to set up.
- **Fail-closed validation.** Every webhook validates input and returns structured errors;
  alerts only fire when a real threshold trips, so you never get alert fatigue.
- **IST-native.** All cron schedules are written for IST working hours and every
  date/day computation uses IST, not server time.

## The collection

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 01 | Inbox Triage + Priority Digest | Every day 8 AM IST, reads your unread mail and sorts it into VIP / money / human / noise | Weighted rule engine, VIP instant alert, one combined HTML digest, run stats in state |
| 02 | AI Research Radar (arXiv + HN) | Weekdays 8 AM IST, pulls fresh arXiv + Hacker News and mails a top-5 brief | Keyword-weighted scoring on your fintech/RE topics, seen-ID dedupe across runs, Atom parsing without XML libs |
| 03 | Portfolio Drift Guard | Weekdays 3:40 PM IST (after NSE close), fetches live quotes and checks weights | Drift in percentage points vs target weights, concrete buy/sell share deltas, 3pp alert threshold, Friday recap even when calm |
| 04 | Expense Logger + Budget Caps | POST an expense to a webhook; get a receipt email with month-to-date totals | Idempotency keys (24 h duplicate guard), per-category caps with 80 % early warning, structured error responses |
| 05 | URL Watchdog + Weekly SLA Report | Probes your sites every 15 min | Consecutive-failure alerting (2 strikes), maintenance-window skip, 7-day uptime report every Friday 6 PM IST |
| 06 | CSV Anomaly Sentinel | POST a CSV; get a statistical anomaly report | Quote-aware CSV parser, dual z-score (2.5) + IQR fence (3x) detection, duplicate-row and missing-cell audit |
| 07 | Worklog Standup Bot + Streak | POST your day anytime; get a standup email 9:15 AM IST weekdays | Yesterday/today/blockers compile, weekday streak counter, 180-day rolling worklog |
| 08 | FAQ Autoresponder (No-Key NLP) | POST a question; get the best FAQ answer auto-emailed | IDF-lite term weighting across the FAQ bank, confidence threshold, escalates to you below threshold, audit trail |
| 09 | Deadline + Subscription Sentinel | Daily 7:30 AM IST deadline check | Tiered alerts (today / 3 / 7 / 14 / 30 days) that fire once per tier, 30-day subscription cost roll-up, Friday full-table view |
| 10 | Weekly Newsletter Editor | Park links all week via webhook; get a draft newsletter Friday 6 PM IST | Tag-grouped HTML draft, link dedupe, 26-week archive, empty-week guard |

## Import (local n8n)

1. In n8n: **Workflows → Import from File**, pick any JSON here.
2. Open each Gmail node and **re-attach your Gmail credential** (the JSON carries a
   placeholder). That is the only credential any template needs.
3. Edit the `EDIT ME` config node in each workflow (holdings, caps, watchlist, FAQ bank,
   deadline list, URL list).
4. Run once with **Execute workflow** to confirm green, then **Activate**.

## Notes

- Webhook paths: `/expense-log`, `/csv-anomaly`, `/worklog`, `/faq-answer`, `/pitch`.
  On a local install they resolve as `http://localhost:5678/webhook/<path>` when active
  (test runs use `/webhook-test/<path>`).
- Yahoo's quote endpoint is rate-limited now and then; template 03 marks such symbols as
  "price fetch failed" in the report instead of crashing the run.
- All templates are written to import cleanly into recent n8n versions (Code node v2,
  Gmail node v2.1, IF node v2.2, Webhook v2).

Original work by Ankur Ranjan. Use freely, attribution appreciated.
