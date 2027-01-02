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

---

# Batch 2: Advanced Business Operations (added 19 Dec 2026)

Nine more original templates, this set aimed at running an actual business end to end:
sales, invoicing, support, cash, competition, client love, meetings, compliance, KPIs.

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 11 | Lead Pipeline CRM | Add leads via POST /lead; move stages via POST /lead-move | Budget + source + domain scoring into HOT/WARM/COLD tiers, stale-lead sweep (7+ days idle), Monday funnel report with win rate |
| 12 | Invoice Generator + Receivables | POST /invoice builds a GST invoice; POST /invoice-paid closes it | Sequential INV-YYYY-NNNN numbering, CGST/SGST vs IGST split, due = +15 days, three-tier reminder cadence (gentle/firm/final) firing once per tier, Monday AR aging buckets |
| 13 | Support Ticket Triage + SLA | POST /ticket auto-classifies and starts the clock | Category SLAs (urgent 4 h / billing 24 h / technical 48 h / general 72 h), 2-hourly breach + pre-breach warning board, Monday backlog with lifetime escalation rate |
| 14 | Cash Runway Tracker | POST /cash-flow records money in/out | 30-day rolling burn, runway in months, alert under the 6-month safety line, month-by-month P&L table, first-of-month full report |
| 15 | Competitor Price Monitor | Daily scrape of competitor pages, keyless | Per-URL price regex config, undercut alert at >3% below you, >5% competitor raise flagged as pricing room, price history per item |
| 16 | NPS + Testimonial Collector | POST /client-rate logs a 0-10 score | Instant detractor alert (score <= 6), monthly NPS computation with promoter/detractor verbatims |
| 17 | Meeting Action Tracker | POST /minutes turns meeting notes into owned actions | Owner extraction from @mentions, natural due dates ("by friday", ISO), 9 AM due-today digest grouped by owner, completion-rate Monday stat |
| 18 | GST Compliance Calendar | Daily check of Indian filing due dates | Correct period labeling (GSTR-1/3B/TDS/PF-ESI for the previous month), 7/3/1/today tiered alerts firing once, late-fee projection per rule, Friday full view |
| 19 | Weekly KPI Business Review | POST /kpi all week; Monday 9 AM review | Week-over-week averaged deltas, target status (on/missing) per metric, new-metric handling |

Same guarantees as batch 1: no API keys beyond your Gmail, no `require('crypto')`,
workflow-state storage, IST-native schedules, fail-closed webhook validation.

## Direct JSON links (click to open, then download / raw-copy for import)

**Batch 1 (10 workflows)**

1. [01 Inbox Triage + Priority Digest](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Email_Automation/01_Inbox_Triage_Priority_Digest.json)
2. [02 AI Research Radar (arXiv + HN)](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/AI_ML/02_AI_Research_Radar.json)
3. [03 Portfolio Drift Guard](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/03_Portfolio_Drift_Guard.json)
4. [04 Expense Logger + Budget Caps](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Misc/04_Expense_Logger_Budget_Caps.json)
5. [05 URL Watchdog + Weekly SLA Report](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/DevOps/05_URL_Watchdog_SLA_Report.json)
6. [06 CSV Anomaly Sentinel](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Data_Analytics/06_CSV_Anomaly_Sentinel.json)
7. [07 Worklog Standup Bot + Streak](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/07_Worklog_Standup_Bot_Streak.json)
8. [08 FAQ Autoresponder (No-Key NLP)](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Misc/08_FAQ_Autoresponder_NoKey_NLP.json)
9. [09 Deadline + Subscription Sentinel](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/09_Deadline_Subscription_Sentinel.json)
10. [10 Weekly Newsletter Editor](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Social_Media/10_Weekly_Newsletter_Editor.json)

**Batch 2 (9 business workflows)**

11. [11 Lead Pipeline CRM](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/11_Lead_Pipeline_CRM.json)
12. [12 Invoice Generator + Receivables Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/12_Invoice_Generator_Receivables.json)
13. [13 Support Ticket Triage + SLA](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Support/13_Support_Ticket_Triage_SLA.json)
14. [14 Cash Runway Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/14_Cash_Runway_Tracker.json)
15. [15 Competitor Price Monitor](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/15_Competitor_Price_Monitor.json)
16. [16 NPS + Testimonial Collector](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/16_NPS_Testimonial_Collector.json)
17. [17 Meeting Action Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/17_Meeting_Action_Tracker.json)
18. [18 GST Compliance Calendar](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/18_GST_Compliance_Calendar.json)
19. [19 Weekly KPI Business Review](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/19_Weekly_KPI_Business_Review.json)

---

# Batch 3 (added 19 Dec 2026, evening)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 20 | Client Onboarding Checklist Bot | POST /onboard {client, services[]} generates the full onboarding checklist | Per-service task maps (compliance audit, GST filing, bookkeeping, web dev, custom) with standard lead times, due dates auto-computed from start date, daily 8:15 AM due/overdue digest grouped by client, POST /onboard-done closes items |
| 21 | Investor Update Composer | POST /investor-metric all month; the 1st at 10 AM IST drafts your investor update | Latest reading per metric with MoM delta, asks section via POST /investor-ask (cleared after use), month archive, lands as a DRAFT in your inbox only, never auto-sent to investors |

[20 Client Onboarding Checklist Bot](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/20_Client_Onboarding_Checklist.json)
[21 Investor Update Composer](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/21_Investor_Update_Composer.json)

---

# Continuing daily additions (19 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 22 | Vendor Payment Tracker | POST /vendor-pay logs a vendor bill; POST /vendor-paid closes it | Sequential V-NNN ids, daily 8:30 AM IST sweep for bills due within 5 days plus overdue alerts with totals, Friday 5 PM IST weekly review with aging buckets (0-7/8-15/16-30/30+/overdue), top-5 vendor exposure table, paid-last-7-days roll-up |
| 23 | Hiring Pipeline Tracker | POST /candidate adds a candidate; POST /candidate-stage moves it through applied/screening/interview/offer/hired/rejected | Full stage-history timeline per candidate, optional next-action dates, daily 9 AM IST digest of follow-ups due (slipping dates flagged red) plus a 7-day stuck-in-stage sweep, Monday 10 AM IST funnel report with stage counts, weekly moves, offers out and hires closed |

[22 Vendor Payment Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/22_Vendor_Payment_Tracker.json)
[23 Hiring Pipeline Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/23_Hiring_Pipeline_Tracker.json)

# Continuing daily additions (20 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 24 | Document Expiry Sentinel | POST /doc-add tracks any document's expiry (licences, insurance, domains, agreements); POST /doc-renewed resets it | Tiered alerts (30/14/7/today/expired) firing once per tier per expiry value, renewal history per document, daily 8:45 AM IST sweep grouped worst-first, monthly 1st 10 AM IST expiry calendar with last-month renewals and portfolio-by-type breakdown |
| 25 | Daily Sales Snapshot | POST /sale logs every sale; the 8:30 PM IST snapshot mails your day | Idempotency keys, day-over-day and same-weekday-last-week deltas, rolling 7-day and month-to-date totals, best channel of the day, target pacing via POST /sale-target with month-end projection and required daily run-rate, 3-day zero-sale streak alert in the subject, Monday 9 AM weekly review by day/channel/top customers |

[24 Document Expiry Sentinel](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/24_Document_Expiry_Sentinel.json)
[25 Daily Sales Snapshot](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/25_Daily_Sales_Snapshot.json)

# Continuing daily additions (21 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 26 | HR Leave Tracker | POST /leave-request files leave (from/to dates, day count computed); POST /leave-action approves or rejects | Per-employee balance with 24-day default quota and over-balance warning at request time, approved leave auto-deducts balance, daily 9 AM IST board (who is out today + approvals pending 24h+), Monday 10 AM IST weekly report with 7-day out-plan by day, pending queue, lowest-first balances and all-time approval rate |
| 27 | Sprint Retro Compiler | POST /retro-item logs went-well / improve / action items all week; Friday 6 PM IST compiles the retro | Naive token-overlap theme clustering groups similar improve items, [recurring] flag when a theme overlaps earlier sprints, open vs closed action split with refs, Monday 9 AM IST aging nudge for open actions with 14-day+ items flagged red, POST /retro-done closes actions |

[26 HR Leave Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/26_HR_Leave_Tracker.json)
[27 Sprint Retro Compiler](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/27_Sprint_Retro_Compiler.json)

# Continuing daily additions (22 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 28 | Content Calendar + Publish Streak | POST /content-add parks content ideas with a channel and publish date; POST /content-state moves them planned/drafted/published/dropped | Publish streak counter (consecutive days with a publish, today never breaks it), daily 8:30 AM IST digest of today's plan + red-flagged overdue items, Monday 9 AM IST weekly review with published-vs-last-week delta, pipeline by status and channel, and empty-day gap detection across the next 14 days |
| 29 | E-comm Order Tracker | POST /order-add logs orders; POST /order-ship, /order-delivered and /order-return move them through the lifecycle | Strict status machine (paid, shipped, delivered, returned) with fail-closed transitions, daily 10 AM IST fulfillment sweep (paid 48h+ unshipped, shipped 5d+ without delivery mark, tracking gaps), Monday 11 AM IST review with revenue, AOV, return rate with 10% red flag, median paid-to-shipped SLA, status breakdown and top customers |

[28 Content Calendar + Publish Streak](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Social_Media/28_Content_Calendar_Streak.json)
[29 E-comm Order Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/29_Ecomm_Order_Tracker.json)

# Continuing daily additions (23 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 30 | Uptime Status Monitor | POST /service-add registers a URL to watch; POST /service-mode flips it active/maintenance/paused | Real daily HTTP pings (7:15 AM IST) through an HTTP Request node with neverError + ordered pass-through, down = no response or 5xx, outage start / still-down / recovery events, flapping detection (4+ state flips in the last 60 checks), rolling uptime percentage, maintenance windows suppress alerts, 4xx services listed separately |
| 31 | Feedback Loop Tracker | POST /feedback-add logs feedback with keyword-based sentiment + category tagging (billing, bug, feature, support); POST /feedback-act closes items | Urgent flag on negative bug/support/billing, daily 10 AM IST sweep for new urgent (24h) + stale unhandled with ages, Friday 5 PM IST weekly review with sentiment trend vs prior week, top negative keyword themes, category split, average rating and a mini-NPS from ratings |

[30 Uptime Status Monitor](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/DevOps/30_Uptime_Status_Monitor.json)
[31 Feedback Loop Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Support/31_Feedback_Loop_Tracker.json)

# Continuing daily additions (24 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 32 | Incident & Breach Response Log | POST /incident-add logs an incident with severity P1/P2/P3; POST /incident-act moves it contain/resolve/report | Regulatory report clock: every incident gets a report-due = detection + 6h, daily 9 AM IST sweep flags clocks due in 3h or overdue (even resolved-but-unreported), P1 open 24h+ escalation, Monday 10 AM IST weekly review with incident count by severity, median MTTR and unreported list |
| 33 | Client Churn Risk Radar | POST /client-add registers clients with plan and MRR; POST /client-touch logs call/meeting/email/issue/usage touches | Daily 9:30 AM IST engagement decay sweep: 14+ idle days = medium risk, 21+ = high, transitions and recoveries (touch after high/medium) detected by state diff, Monday 11 AM IST review with MRR at risk vs total, risk distribution, high-risk clients ranked by MRR and 30+ day untouched list |

[32 Incident & Breach Response Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/32_Incident_Response_Log.json)
[33 Client Churn Risk Radar](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/33_Client_Churn_Risk_Radar.json)

# Continuing daily additions (25 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 34 | Cap Table & ESOP Vesting Tracker | POST /cap-stake-add registers founders/employees/investors with shares (employees get vestMonths + cliffMonths + start); POST /cap-transfer moves shares; POST /cap-exit records an exit | Calendar-month vesting math (month-diff with day adjustment), vested shares recomputed monthly, Monthly 1st 9 AM IST report with newly-vested deltas per holder, cliffs within 2 months, full-vest within 3 months and an ownership table with percentages |
| 35 | Fundraising Pipeline Tracker | POST /fund-add adds investors; POST /fund-stage moves them through researched > contacted > meeting > diligence > term_sheet > closed_won/lost; POST /fund-round sets the raise target | Stage history per deal, daily 9:15 AM IST nudge sweep for deals idle 7+ days in active stages, Monday 10:30 AM IST review with full funnel, stuck-14d+ list, committed vs passed, and raise progress percent |

[34 Cap Table & ESOP Vesting Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/34_Cap_Table_Vesting_Tracker.json)
[35 Fundraising Pipeline Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/35_Fundraising_Pipeline_Tracker.json)

# Continuing daily additions (26 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 36 | AML Transaction Alert Queue | POST /aml-alert logs a transaction-monitoring alert with auto severity (>=10L high, >=1L medium); POST /aml-review closes it cleared/escalated/sar | Every alert gets a 24h review clock, daily 10:30 AM IST sweep flags clocks due in 3h or overdue plus 48h+ open backlog, Friday 4 PM IST weekly review with alerts by rule, outcome split, false-positive rate, avg time-to-review and oldest open age |
| 37 | API Quota & Rate-Limit Watch | POST /quota-add registers an API with a per-day or per-month limit; POST /quota-use records usage so far this period | Daily 6 PM IST sweep: 90%+ red, 80-89% amber, plus pace projection (usage / elapsed window fraction) for services on track to exceed before the period ends, Monday 9 AM IST weekly review ranking services by peak-of-week percent with unused-7-days flags |

[36 AML Transaction Alert Queue](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/36_AML_Alert_Queue.json)
[37 API Quota & Rate-Limit Watch](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/DevOps/37_API_Quota_Watch.json)

# Continuing daily additions (27 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 38 | Privacy Request (DSAR) Tracker | POST /privacy-request logs access/deletion/correction/optout requests with a 30-day response clock; POST /privacy-close closes them fulfilled/rejected/withdrawn | Daily 11 AM IST sweep flags clocks due within 3 days and overdue, Friday 5 PM IST weekly review with requests by type, outcome split, average close time and open-breach count |
| 39 | Settlement Reconciliation Log | POST /settle-expected logs a gateway batch (amount, fees, net); POST /settle-posted records money landing, matches by gateway+date and flags net deltas over Rs 1; money with no expected batch logs as an orphan and attaches when the expected batch arrives later | Daily 9:45 AM IST sweep lists settlements still unposted past T+2 with the net value at risk, Friday 4:30 PM IST weekly review with matched/orphan/late counts, expected vs posted totals, fees booked and the mismatch list |

[38 Privacy Request (DSAR) Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/38_Privacy_DSAR_Tracker.json)
[39 Settlement Reconciliation Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/39_Settlement_Reconciliation_Log.json)

# Continuing daily additions (28 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 40 | Access Review Roster | POST /access-grant records who has access to which system (person+system unique, optional expiry); POST /access-revoke revokes | Daily 9:20 AM IST sweep flags grants expiring within 7 days and expired-but-still-active, quarterly review on the 1st of Jan/Apr/Jul/Oct 12:30 PM IST with privilege-creep flags (5+ systems per person), no-expiry grants older than 90 days, expiry waves and top-systems view |
| 41 | Chargeback & Dispute Log | POST /dispute-add logs a chargeback with a 7-day response deadline (txnRef unique); POST /dispute-evidence marks evidence submitted; POST /dispute-resolve closes won/lost/withdrawn | Daily 10 AM IST sweep flags deadlines due within 24h or passed (with evidence status) plus disputes open 10+ days, Friday 3:30 PM IST weekly review with disputes by reason, win rate over won/lost, open disputed value, evidence-less count and average days to resolve |

[40 Access Review Roster](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/40_Access_Review_Roster.json)
[41 Chargeback & Dispute Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/41_Chargeback_Dispute_Log.json)

# Continuing daily additions (29 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 42 | KYC Verification Queue | POST /kyc-add enqueues a customer (basic/full tier, one active case per customer); POST /kyc-set moves it through submitted > docs_received > verified/rejected/resubmit with transition guards | Verified cases get a 365-day re-KYC due date and time-to-verified recorded, daily 10:15 AM IST sweep flags cases stuck 48h+ without a decision plus re-KYC due within 30 days or overdue, Friday 4 PM IST weekly review with queue by status, median TAT, rejection rate and oldest stuck age |
| 43 | MRR Waterfall Tracker | POST /mrr-set records a customer's current MRR (0 = churned) and derives the movement automatically: new / expansion / contraction / churn with delta | Movement log drives a Friday 5:15 PM IST weekly waterfall (new, expansion, contraction, churn sums with counts, net movement, biggest wins/losses) and a monthly 1st 10:30 AM IST review with month-over-month net, growth percent and monthly churn rate against the stored baseline |

[42 KYC Verification Queue](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/42_KYC_Verification_Queue.json)
[43 MRR Waterfall Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Finance_Accounting/43_MRR_Waterfall_Tracker.json)

# Continuing daily additions (30 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 44 | Vulnerability Remediation Tracker | POST /vuln-add logs a finding on a system with severity critical/high/medium/low and a severity-SLA due date (7/30/90/180 days, same open title+system blocked as duplicate); POST /vuln-update moves it open > investigating > mitigating > fixed/accepted with transition guards | Closed findings record days-to-fix, daily 11:15 AM IST sweep flags findings past SLA and due within 3 days, Friday 5:30 PM IST weekly review: open by severity, fixed-this-week count with percent-fixed-within-SLA, oldest open age and accepted-risk count |
| 45 | Contract Signature Pipeline | POST /contract-add logs an agreement sent for signature (party, type MSA/SOW/NDA/vendor, value, owner, one open contract per party+type); POST /contract-sign closes it with cycle time, POST /contract-void closes it with a reason | Daily 12:30 PM IST chase sweep splits contracts out 7-13 days from those out 14+ days, Friday 6 PM IST weekly review: signed count and value, median signature cycle time, voided count, pending value in play with days-out per party |

[44 Vulnerability Remediation Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/44_Vulnerability_Remediation_Tracker.json)
[45 Contract Signature Pipeline](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Business_Ops/45_Contract_Signature_Pipeline.json)

# Continuing daily additions (31 Dec 2026, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 46 | Feature Request Board | POST /feature-add adds a request to the icebox (duplicate-block on same open title); POST /feature-vote upvotes it with one vote per voter; POST /feature-move walks it icebox > planned > building > shipped/rejected with transition guards | Monday 12 PM IST weekly review: top 5 open requests by votes, shipped-this-week count, board totals by status |
| 47 | Backup Verification Log | POST /backup-ok confirms a backup ran for a system (one per system per day, streaks and lifetime misses tracked); POST /restore-test logs a restore test with pass/fail | Daily 8:15 AM IST sweep flags systems whose last confirmed backup is 24h+ old or never confirmed, Friday 10:15 AM IST weekly review: confirmed backups per system, lifetime misses, and restore tests older than 30 days (a backup is not a backup until a restore passes) |

[46 Feature Request Board](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/46_Feature_Request_Board.json)
[47 Backup Verification Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/DevOps/47_Backup_Verification_Log.json)

# Continuing daily additions (1 Jan 2027, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 48 | Regulatory Change Log | POST /reg-update logs a regulator notification (source, title, area, published/effective dates); POST /reg-assess is a one-shot applicability call (yes/no/monitor) with owner and action due date, and records hours-to-assess | Daily 10:45 AM IST sweep flags updates unassessed 48h+ and yes-actions due in 3 days or overdue, Friday 3 PM IST weekly review: new updates by area, applies split, median time-to-assess, unassessed backlog, overdue action count |
| 49 | Referral Program Tracker | POST /referral-add logs a referral with its commission (one open referral per referrer+lead); POST /referral-stage walks it introduced > trialing > converted/lost with transition guards, conversion stamps a 30-day credit-due date; POST /referral-paid closes the credit | Monday 2 PM IST weekly review: pipeline by status, conversion rate, credits due within 7 days and overdue with amounts, paid-this-week total, top referrers by conversions |

[48 Regulatory Change Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/48_Regulatory_Change_Log.json)
[49 Referral Program Tracker](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Sales_CRM/49_Referral_Program_Tracker.json)

# Continuing daily additions (2 Jan 2027, night)

| # | Template | What it does | Advanced bits |
|---|----------|--------------|---------------|
| 50 | Experiment Log | POST /experiment-add starts an experiment (name, hypothesis, metric, variant, duplicate-block on same running name); POST /experiment-end concludes it winner/loser/inconclusive with lift and run duration | Friday 11 AM IST weekly review: running count with per-experiment age, started vs concluded this week as W/L/inconclusive split, median run length, and 30+ day experiments flagged to kill or call |
| 51 | Vendor Risk Register | POST /vendor-add registers an active vendor (service, risk tier, data access, DPA on file, one active registration per vendor); POST /vendor-review records pass/conditional/fail with review count and date; POST /vendor-retire closes it with a reason | Risk-tiered review cycle (high 180d, medium 365d, low 730d); quarterly 1st Jan/Apr/Jul/Oct 9:30 AM IST sweep flags reviews overdue and due in 30 days, vendors never reviewed (any high-risk or data-access vendor always counts), failures from the last review, and data-access vendors without a DPA on file |

[50 Experiment Log](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Productivity/50_Experiment_Log.json)
[51 Vendor Risk Register](https://github.com/Ank-1234/n8n-free-templates/blob/main/Ankur_Original_Templates/Compliance/51_Vendor_Risk_Register.json)
