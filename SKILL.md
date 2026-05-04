---
name: ai-sales-chat-analysis
description: >
  Generate a comprehensive monthly analysis memo for edrone AI Sales Chat clients (PL or BR market, or both).
  Use this skill whenever the user asks to "zrób analizę AI Sales Chat", "memo AI Sales Chat",
  "raport AI Sales Chat", "analiza klientów AI Chat", "podsumowanie AI Sales Chat",
  "stan klientów AI Chat", or mentions monthly review of AI Sales Chat performance for PL/BR markets.
  Also trigger for support memos, target realization reports, or executive summaries about AI Sales Chat.
  Produces a structured Polish memo with: target realization, billing status, chat-as-save analysis,
  traffic/engagement insights, lifetime distribution, trial pipeline, and prioritized action points.
---

# AI Sales Chat — Monthly Analysis

Pull data from multiple sources, compute funnel/lifetime/engagement metrics, and produce a structured Polish memo for the edrone Customer Success / Support team about AI Sales Chat performance.

## When to use

- Monthly review of AI Sales Chat clients (PL, BR, or combined)
- Target realization status report (MRR vs targets)
- Support memo with action points for CSM/Sales
- Executive summary for leadership
- Cross-market comparison (PL vs BR GTM model)
- Investigation of paying customers, trial pipeline, or churn risk

## Data sources (in priority order)

1. **Hermes Paying Customers Details** — authoritative source for paying clients per market.
   - File location: usually `~/Downloads/Paying Customers Details_<YYYY-MM-DD>.csv` (user provides)
   - Columns include: `country_code`, `tracker_id`, `tracker_name`, `csm`, `onsite_status`,
     `conversation_count_last_30_days`, `messages_count_last_30_days`, `escalation_to_support_count_last_30_days`,
     `product_recommendation_count_last_30_days`, `product_click_count_last_30_days`,
     `add_to_cart_from_chat_count_last_30_days`, `products_bought_last_30_days`,
     `estimated_cost_usd_last_30_days`, `estimated_revenue_usd`, `traffic_last_30_days`,
     `subscription_status`, `percentage_chat_to_sessions_7_days`, etc.

2. **Hermes Trial Customers** — source for trial pipeline.
   - File location: usually `~/Downloads/<id>-wbzthj3 *.csv`
   - Columns: `country_code`, `is_paying_edrone`, `tracker_id`, `tracker_name`, `csm`,
     `creation_date_readable`, `expiration_timestamp`, `conversations_used`, `source`, `onsite_status`,
     `conversation_count_trial`, `product_recommendation_count_trial`, `add_to_cart_from_chat_count_trial`,
     `products_bought_trial`, `conversion_convo_to_order_trial`, `traffic_trial`, etc.

3. **Stripe AI Sales Chat sheets** (per market):
   - PL: `~/Downloads/AI sales chat dashboard - list of clients stripe PL.csv` (March/April PLN payments)
   - BR: `~/Downloads/AI sales chat dashboard - List of Customer BRL.csv` (March/April BRL payments)
   - Use to identify chat-as-save clients (0 PLN/BRL but generating conversations).

4. **Slack notifications sheet** — for plan/limit distribution.
   - Google Sheet ID: `1iJPRbbZOBa6OsZ4w-r-q9eEBg-Y8zj2_cZTQSVxAgNM`, worksheet `claude`
   - Use for `Conversation Limit` distribution per client.

5. **Support targets sheet** — for target realization status (user provides screenshot or values).
   - Per-market: USD exchange rate, March/April MRR, MRR Support, New MRR, targets, # clients.
   - Common rates: PLN→USD ≈ 3.66, BRL→USD ≈ 5.35–5.66.

6. **Intercom MCP** (`mcp__afeb4f37-...__list_companies`):
   - Use `company_id = tracker_id` to fetch per-client metadata.
   - Key fields: `TRACKER_PLATFORM`, `TRACKER_INDUSTRY_TYPE`, `DATABASE_SIZE`, `TRACKER_BILLING_AMOUNT`,
     `TRACKER_BILLING_PLAN`, `TRACKER_LEAVING`, `TRACKER_CHURN_RATING`, `TRACKER_IS_HEALTHY`,
     `HAS_PAID_AI_AGENT`, `IS_AI_AGENT`, `AI_CHAT_CONVERSATIONS_LAST_30_DAYS`,
     `TRAFFIC_LAST_7_DAYS`, `TRAFFIC_ENGAGED_LAST_30_DAYS`, `ROI_LAST_MONTH`,
     `TRACKER_REVENUE_LAST_30_DAYS`, `TRACKER_EDRONE_IMPACTED_REVENUE_LAST_7_DAYS`.
   - For >5 trackers: spawn a **general-purpose agent** to batch-fetch in parallel and write JSON to `/tmp/`.

7. **HubSpot MCP** (`mcp__f3b64613-...__search_crm_objects`):
   - Use to enrich with `createdate`, `ecommerce_platform`, `mrr_amount_in_usd`,
     `edrone_account_database_size`, `industry`, `lifecyclestage`.
   - Filter by `domain` IN (...). Note: BR coverage is poor; prefer Redshift via Hermes for BR lifetime.

8. **Redshift via Hermes Analytics MCP** (`mcp__edrone_Hermes__hermes_query_analytics`):
   - Best source for lifetime/staż w edrone (TRACKER_CREATION_DATE_AT).
   - Example prompt: "For these N tracker_ids, give me their creation_date in edrone and days_in_edrone (today - creation_date). Sort by creation_date ascending."

9. **AI Sales Chat dashboard CSVs** — historical traffic/onsite/pricing visits:
   - `Data Table - AI Sales Chat Agent -_ Visits on onsites and pricing plan.csv` (Mixpanel export)
   - `Sprzedaż AI Sales Chat - aktywny chat.csv` (publish dates, conv 7d)
   - Note these may be stale (March 2026 snapshot) — use cautiously.

## Key data caveats — communicate honestly to user

- **Trial order data (`products_bought_trial`) is unreliable.** Hermes attribution doesn't always match Mission Control. Always note: "rzeczywista wartość prawdopodobnie wyższa niż raportowana." Check MC for top performers.
- **Intercom `TRACKER_LEAVING` flags can be stale** — verify against current paying status (chat-as-save success cases may still show `leaving=true`).
- **Hermes paying export and Stripe sheet may diverge** — typical mismatch is 6–9 clients per market. Flag this for sync.
- **Mixpanel pricing/onsite visits CSV is a snapshot** (often weeks old). Don't use as live funnel data.

## Memo structure (always use this skeleton)

The memo should be **Polish**, structured with markdown sections. Adapt sections per market scope:

### Section 1: Executive Summary / Status realizacji targetów
- Total paying clients per market, MRR USD, % of target, m/m growth
- Always show both markets side-by-side if both available
- USD conversions: PLN ÷ 3.66, BRL ÷ ~5.35 (use rate from support sheet if provided)

### Section 2: Bug billingowy (only PL / if applicable)
- Use exact phrasing: "Mieliśmy błąd z płatnościami (faktury wystawiane przed pełnym domknięciem cyklu rozliczeniowego). Bug został już naprawiony — przesunięty okres fakturowania, kolejne cykle pójdą poprawnie. Pozostaje kwestia przesuniętych płatności."

### Section 3: Chat-as-save (PL only — BR doesn't use mechanism)
- Use exact framing: "5 klientów dostało chat za darmo, by ich utrzymać (~30% portfela konwersacji). Ci klienci nie kupili AI Chat — dostali go w ramach ratowania, gdy byli już w procesie leaving. Sukces tych deali to 'klient został', nie 'klient zapłacił'. Wynik dotychczas: 4 udane save'y na 6 zamkniętych przypadków = 67% skuteczności."

### Section 4: Traffic — skala portfela
- Bucket by traffic 7d: <1k, 1k–5k, 5k–20k, 20k–100k, 100k+
- Identify top sales-converting clients (cr/1k engaged)
- Flag clients with high traffic + low conversations (waste)

### Section 5: Funnel AI Sales Chat (Hermes 30d)
- Sessions → Conversations → AI responses → Escalations → Product recos → Clicks → ATC → Bought
- Compute: sess→convo %, click-through %, click→cart %, convo→order %
- Surface "AI rozwiązuje X% spraw" (1 - escalations/ai_responses)

### Section 6: % chat/sessions (engagement)
- Median, average, max from `percentage_chat_to_sessions_7_days`
- Bucket: 0%, <0.5%, 0.5-1%, 1-2%, 2-3%, 3%+
- Identify top bucket clients as benchmark for replication

### Section 7: Lifetime — staż w edrone (use Redshift via Hermes)
- Query: `creation_date` per tracker_id
- Bucket: <3mc, 3–6mc, 6–12mc, 1–2 lata, 2–3 lata, 3–4 lata, 4+ lat
- Note PL vs BR difference: PL = veteran cross-sell (median 4 lat), BR = startup package (median 0.4 lat)

### Section 8: Onsite Not Active = Upsell opportunity
- List clients with `onsite_status='Not Active'` but paying
- For PL: usually secondary shops of existing customers (sklep.X, fabrykaY) — easy CSM win
- For BR: usually integration bugs or new clients not yet wired

### Section 9: Trial pipeline
- Split into Segment A (`is_paying_edrone=1`, cross-sell) vs Segment B (`is_paying_edrone=0`, acquisition)
- Activation buckets by `conversation_count_trial`
- Top must-convert (top 5–10) wygasające w 7 dni
- Note "Segment B in BR is acquisition channel, not in PL"

### Section 10: Critical issues (P0)
- Integration bugs, billing legacy, attribution mismatches
- Always include attribution audit if Mission Control vs Hermes shows discrepancies

### Section 11: Action points
Categorize by:
- **A. Sales / pitch** — leverage AI quality metric ("AI rozwiązuje 99% spraw")
- **B. Konwersja klientów** (revenue uplift bez akwizycji)
- **C. Upsell w bazie** — secondary shops, young customer cohort
- **D. Procesy / billing** — invoice catch-up, revenue reclassification
- **E. Chat-as-save** (PL only) — formalize playbook, deadlines, monthly reporting
- **F. Trial conversion** — hot trials in 6 days, automation for new prospects
- **G. AI quality monitoring** — weekly/biweekly conversation analysis with Claude

## Workflow

### Step 1: Gather inputs
Ask user to confirm/provide:
- Which markets (PL, BR, or both)?
- Paying CSV path (or use latest in `~/Downloads/Paying Customers Details_*.csv`)
- Trial CSV path
- Stripe per-market sheets
- Target realization screenshot/values (March/April MRR, targets, exchange rates)
- Date of analysis

### Step 2: Parse paying + trial CSVs

```python
import csv
from collections import Counter
import statistics

# Always handle UTF-8 BOM
with open(path, encoding='utf-8-sig') as fh:
    rows = list(csv.DictReader(fh))

def f(x, d=0):
    try: return float(x) if x else d
    except: return d
def i(x, d=0):
    try: return int(float(x)) if x else d
    except: return d

# Filter per country
pl = [r for r in rows if r['country_code']=='PL']
br = [r for r in rows if r['country_code']=='BR']
```

### Step 3: Compute funnel + key metrics per market

```python
totals = {
    'traffic_30d': sum(i(r['traffic_last_30_days']) for r in market),
    'convs': sum(i(r['conversation_count_last_30_days']) for r in market),
    'ai_responses': sum(i(r['ai_response_count_last_30_days']) for r in market),
    'escalations': sum(i(r['escalation_to_support_count_last_30_days']) for r in market),
    'product_reco': sum(i(r['product_recommendation_count_last_30_days']) for r in market),
    'product_click': sum(i(r['product_click_count_last_30_days']) for r in market),
    'add_to_cart': sum(i(r['add_to_cart_from_chat_count_last_30_days']) for r in market),
    'products_bought': sum(i(r['products_bought_last_30_days']) for r in market),
    'rev_usd': sum(f(r['estimated_revenue_usd']) for r in market),
    'cost_usd': sum(f(r['estimated_cost_usd_last_30_days']) for r in market),
}
ai_resolution_rate = (1 - totals['escalations']/totals['ai_responses']) * 100
roi = totals['rev_usd'] / totals['cost_usd']
```

### Step 4: Pull lifetime from Redshift via Hermes

Use `mcp__edrone_Hermes__hermes_query_analytics` with prompt:
```
For these N tracker_ids, give me their creation_date in edrone (when they became edrone customers)
and days_in_edrone (today - creation_date). Sort by creation_date ascending. Tracker IDs: <list>.
```

### Step 5: Pull Intercom data for platform/industry/health

If <10 clients, fetch directly via MCP. If >10, **spawn general-purpose agent** with batch instructions:
- Run `mcp__afeb4f37-...__list_companies` per company_id in parallel batches of 6-7
- Extract listed fields, write JSON array to `/tmp/intercom_<market>.json`
- Reply only with summary (count fetched, paths)

### Step 6: Identify chat-as-save clients (PL)

Cross-reference Stripe sheet (0 PLN April) with Hermes paying (active conversations).
Categorize each: chat-as-save, plan-included, case study, billing bug victim.

### Step 7: Compute trial segmentation

```python
seg_a = [r for r in trials if r['is_paying_edrone']=='1']  # cross-sell in base
seg_b = [r for r in trials if r['is_paying_edrone']=='0']  # acquisition
expiring_soon = [r for r in trials if days_until(r['expiration_timestamp']) <= 7]
top_must_convert = sorted([r for r in expiring_soon if r['is_paying_edrone']=='1'],
                          key=lambda x: -i(x['conversation_count_trial']))[:6]
```

### Step 8: Compose memo

Use the structure from "Memo structure" section. Include:
- Numbers in **bold** for KPIs
- Tables for distributions (always with row totals)
- Emojis sparingly: 🚨 for critical, ✅ for resolved, 🔥 for hot, 📊 📅 🛒 🆓 for section headers
- USD conversions where source is local currency
- "Rzeczywista wartość prawdopodobnie wyższa" caveat for trial order metrics

## User clarifications & corrections — common feedback patterns

When user gives corrections, **always update the memo to reflect them**:
- "Klient X dostał chat za darmo w ramach Y" → reclassify from "free rider" to chat-as-save with reason
- "Bug zidentyfikowany na trackerach A, B, C" → list specific trackers in billing section
- "Klient X save się powiódł" → mark as ✅ SAVED even if Intercom shows leaving=true (data lag)
- "Plan Unlimited to dobry plan" → don't critique, frame as linear scaling
- "Te bez opiekunów to free trial" → segment B (acquisition), not "missing CSM" problem
- "Lifetime to staż w edrone" → use HubSpot/Redshift `createdate`, not chat publish date

## Output format

- **Always Polish** unless user says otherwise.
- **Markdown** with section headers, tables, bullet lists.
- For executive summary: keep under 1 page (no tables, just bullets + key numbers).
- For full memo: 10–15 sections, ~3–5 pages markdown rendered.
- Include data source attribution per section (e.g., "źródło: Hermes Analytics", "źródło: HubSpot createdate").
- Convert local currency to USD using current rate (PLN÷3.66, BRL÷5.35 typical).

## Quick reference — common metric names

| Metric | Formula | Source |
|---|---|---|
| AI resolution rate | (1 - escalations/ai_responses) × 100% | Hermes paying CSV |
| ROI | revenue_usd / cost_usd | Hermes paying CSV |
| sess→convo | conversations / traffic_30d × 100% | Hermes paying CSV |
| click-through | product_click / product_reco × 100% | Hermes paying CSV |
| cart conversion | add_to_cart / product_click × 100% | Hermes paying CSV |
| convo→order | products_bought / conversations × 100% | Hermes paying CSV (caveat: trial unreliable) |
| chat/session 7d | percentage_chat_to_sessions_7_days | Hermes paying CSV |
| lifetime (years) | (today - creation_date) / 365.25 | Redshift via Hermes |
| save success rate | saved_clients / closed_save_attempts × 100% | manual tracking |

## Notes on tone

- **Direct and analytical** — no fluff, no hedging unless data is uncertain.
- **Honest about data quality** — if attribution is broken, say so prominently.
- **Action-oriented** — every section ends with implication or recommendation.
- **Reframe negatives positively where accurate**: free riders = chat-as-save; chat off in secondary shop = upsell opportunity; high escalation rate = trend to monitor (not yet critical).
- **Differentiate PL vs BR explicitly** — they have different GTM models and require different actions.
