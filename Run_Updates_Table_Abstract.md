# Run Trigger Updates Table — InvestIQ

## Purpose
Given a run keyword, this table tells you exactly which updates fire in the system. The agents (`equity-analyst`, `mutual-fund-analyst`) read this table to emit the correct `kind` codes and `write_html.py` / `holdings_calc.py` flags. The Ledger entry format is `dd-Mmm-yyyy | kind | Description`.

---

## 1. Equity — Run Keyword → Updates

| Keyword | Task | Updates That Happen |
|---------|------|---|
| **EQUITY holding monthly run** | Task B | • Refresh CMP per stock from Screener (05-Nov-2026 close or latest)<br>• Re-read news/results into report sections<br>• Re-affirm or change verdict & score (7-section scorecard)<br>• Append dated row (dd-Mmm-yyyy) to journal in tab9 (Equity Forge hub)<br>• Update hub stock cards: CMP, verdict, decision badge<br>• Refresh holdings: `holdings_calc.py --write-calc` adds month's trades; `write_html.py` recomputes tab0 Position status cards, tabT Transactions, hub Dashboard<br>• Append CMP row to hub CMP Updates timeline (one row per stock: Date | CMP | Δ vs prev | Δ% | Day% | Note/Source)<br>• If portfolio-status changed (Holding ↔ Candidate): update header badge, tab0 card chip, hub `#stockSel` option code (3rd pipe field), decision-line wording |
| **EQUITY CMP update only** | Task C | • Pull latest close + price-date per stock from Screener<br>• Update `PRICE_DATE` + `CMPS` in `holdings_calc.py` config<br>• `write_html.py` recomputes current value/P&L on all pages (units/avg cost/invested stay as-is)<br>• Append CMP row to hub CMP Updates timeline (Date | CMP | Δ vs prev row | Δ% | Day% | Note/Source)<br>• Hub stock-card CMP + price date updated; report header CMP/date label updated<br>• Scores, verdicts, decision lines, badges: **STAY untouched**<br>• No news/results re-read, no re-score, no transaction changes |
| **EQUITY new report (Task A)** | Task A | • Create report from template (12-tab shell, glossary, topnav, print CSS, viewbox, KPI cards)<br>• Pull Screener consolidated data; fix price date<br>• Fill all 10 sections + glossary terms (add new jargon once to shared glossary.js)<br>• Score 7 sections → composite → verdict per rubric (8-10 excellent, 6-8 ACCUMULATE, 4-6 WATCHLIST, <4 AVOID)<br>• Write one concrete decision line + next-review date; list VERIFY gaps<br>• Word decision line by status: HOLDING = monthly action (continue SIP / pause / tranche); CANDIDATE = entry action (trigger, "buy only if" conditions, review date)<br>• Report header badge: HOLDING → `<span class="badge buy">Portfolio status: HOLDING - invested monthly</span>`; CANDIDATE → `<span class="badge risk">Portfolio status: CANDIDATE - no position, under analysis</span>`<br>• Tab0 Position status card (HOLDING) or Entry Plan card (CANDIDATE)<br>• Register in `Equity_Forge.html`: add `#stockSel` `<option>` coded `NAME | CAP | STATUS`<br>• Add same option to `#stockSel` in every other report page for cross-navigation<br>• Wire into holdings flow: add to `holdings_calc.py` (`STOCK_MAP`, `HUB_ORDER`, `CMPS` + `PRICE_DATE`); enter trades in `Holding_stocks.xlsx`; run `holdings_calc.py --write-calc`; run `write_html.py`<br>• Append baseline journal row (Entry #1, dated) to that stock's timeline in `Equity_Forge.html`<br>• QA checklist + publish approval-gated to APP |
| **EQUITY new trade entry** | Task B / C | • User reports a trade; enter in `Equity\Holding_stocks.xlsx` Sheet1 (Date · Type · Stock · Buy/Sell · Quantity · Price · Invested)<br>• `holdings_calc.py --write-calc` rebuilds Calc sheet (adds new stock row if needed)<br>• `write_html.py` recomputes all generated blocks: tab0 Position status cards, tabT Transactions panels, hub Dashboard + Transactions<br>• CMP/date labels stay as-is; current value, P&L recompute from new CMPS<br>• If new stock implies a status change (HOLDING ↔ Candidate): stop and confirm with user before touching badges/chips<br>• Append CMP row to hub CMP Updates timeline only if the run also includes a CMP refresh |
| **EQUITY portfolio-status change** | Any task | • Holding ↔ Candidate: update header badge (HOLDING → risk / CANDIDATE → buy badge)<br>• Update tab0 Position status card ↔ Entry Plan card<br>• Update hub stock card chip: `.stb.st-hold` (green) ↔ `.stb.st-cand` (amber)<br>• Update `#stockSel` option code: 3rd pipe field `H` <-> `C`<br>• Update decision-line wording: monthly action vs entry action<br>• Record change in journal decision text (new dated row only — never retro-edit old rows)<br>• Scores, verdicts, CMP/date: **STAY untouched** |
| **EQUITY config change** | Setup | • Update `PRICE_DATE`, `CMPS`, `STOCK_MAP`, `HUB_ORDER` in `holdings_calc.py`<br>• Add a new stock to the hub `#stockSel`<br>• Add a new stock to `holdings_calc.py` config<br>• Rename a tab label (visible text only; `data-t` ids unchanged) |

---

## 2. Mutual Fund — Run Keyword → Updates

| Keyword | Task | Updates That Happen |
|---------|------|---|
| **MF monthly run** | Task B | • Refresh NAV per fund from Value Research Online (NAV as on date)<br>• Re-read news/results into report sections<br>• RE-PICK peers; re-score the 9 sections; re-rank tabP (peers) and tabR (6M momentum)<br>• Re-affirm or change the three verdicts: Fund Quality / SIP Outcome / Investor Action<br>• Append a dated journal row to the fund's tab9 journal (append-only, never edit/reorder past rows)<br>• Update hub fund cards: NAV, verdict, decision badge<br>• Refresh SIP ledger figures: NAV, invested, value, P&L, XIRR from new NAV<br>• Append NAV row to hub CMP Updates timeline (if enabled; one row per fund: Date | NAV | Δ vs prev | Δ% | Note/Source)<br>• If portfolio-status changed (Holding ↔ Candidate): update header badge, tab0 card chip, hub `#fundSel` option code (3rd pipe field), decision-line wording<br>• QA checklist + publish approval-gated to APP |
| **MF NAV / P&L update only (Task C)** | Task C | • Pull latest NAV + date per fund from VRO<br>• Update config; refresh Position Status card (current value, P&L recompute from new NAV)<br>• Append NAV row to hub CMP Updates timeline (if enabled; Date | NAV | Δ vs prev row | Δ% | Note/Source)<br>• Hub fund-card NAV + date updated; report header NAV/date label updated<br>• Scores, verdicts, peer rankings: **STAY untouched** (no re-score, no re-pick)<br>• No news/results re-read, no verdict changes |
| **MF new fund report (Task A)** | Task A | • Create report from template (9-section scorecard, three verdict cards, tabP/tabR, Position Status card, MF_POS_* markers)<br>• Pull NAV/returns/portfolio from Value Research Online; every figure carries source and date<br>• Score the 9 sections → composite /10 (secondary indicator only); three verdict cards (Fund Quality / SIP Outcome / Investor Action) with provisional bands<br>• Write three concrete verdict lines + next-review date (28-Oct-2026)<br>• Header badge: HOLDING → `<span class="badge buy">Portfolio status: HOLDING - invested monthly</span>`; CANDIDATE → `<span class="badge risk">Portfolio status: CANDIDATE - no position, under analysis</span>`<br>• Tab0 Position Status card: live figures generated from `MutualFunds/MF_Holdings.xlsx` Sheet1 (units, invested, value, P&L at NAV date)<br>• Register in `MF_Forge.html`: add `#fundSel` `<option>` coded `NAME | CAT | STATUS` (e.g. `UTI Nifty 50 Index Fund - Direct Plan | L | H`)<br>• Add same option to `#fundSel` in every other MF report page<br>• Enter opening ledger rows in `MF_Holdings.xlsx` Sheet1 (the trade log `Shadow_Buy_sell`)<br>• Build the `Calc` sheet: `SUMIFS`/`COUNTIFS` formulas per stock (Units held, Invested, Avg cost, Transactions, Last transaction, % of total) + TOTAL row<br>• QA checklist + publish approval-gated to APP |
| **MF new SIP / redemption** | Task B / C | • User reports a SIP contribution or redemption in `MutualFunds\MF_Holdings.xlsx` Sheet1<br>• Refresh the ledger workbook (rebuild formulas / XIRR from updated cash-flow rows)<br>• `write_html.py` recomputes Position Status card figures (units, invested, value, P&L)<br>• Append NAV row to hub CMP Updates timeline (if enabled)<br>• CMP/NAV scores, verdicts, peer logic: **STAY untouched** |
| **MF portfolio-status change** | Any task | • Holding ↔ Candidate: update header badge (buy / risk badge)<br>• Update tab0 Position Status card ↔ Entry Plan card<br>• Update hub fund card chip: `.stb.st-hold` (green) ↔ `.stb.st-cand` (amber)<br>• Update `#fundSel` option code: 3rd pipe field `H` <-> `C`<br>• Update decision-line wording: monthly SIP action vs entry-plan conditions<br>• Record change in journal decision text (new dated row only — never retro-active)<br>• Scores, verdicts, NAV/price: **STAY untouched** |
| **MF config change** | Setup | • Update fund list, NAV source config, peer indices, benchmark indices<br>• Add a new fund to the hub `#fundSel`<br>• Add a new fund to `MF_Holdings.xlsx` (opening trade log rows)<br>• Rename a tab label (visible text only; `data-t` ids unchanged) |

---

## 3. How This Table Is Used

When any agent finishes a job:

1. **Read the matching row(s)** above to determine:
   - Which `kind` code to use (Setup / Monthly / CMP / News / Trade / Status — see the [Run Type Code Guide](Run_Types_Abstract.md))
   - Which scripts to run (`holdings_calc.py`, `write_html.py`, etc.) and with which flags
   - Which page elements to update (badges, chips, option codes, generated blocks)
   - What **NOT** to touch (scores, verdicts, CMP/date labels stay as-is unless the task explicitly calls for it)
2. **Append ONE row** to the matching tab in `Ledger.html` (format: `dd-Mmm-yyyy | kind | Description`)
3. **Emit the correct `write_html.py` / `holdings_calc.py` flags** so the generated blocks on every affected page are recomputed faithfully.

The **description** is 1–2 factual sentences: what ran, which stocks/funds it touched, and the outcome. Never edit a row once written.

---

## 4. Step Plan (after approval)

1. **Approve the Run Trigger Updates Table** (this document + `Developer_file\Run_Updates_Table.html`).
2. **Update `equity-analysis` skill rules** — add a `runKeyword` field to the task-end checklist so every Task A/B/C run emits the correct `Date | kind | Description` line to `Ledger.html` (Equity tab) and triggers the correct `write_html.py` / `holdings_calc.py` flags.
3. **Update `mutual-fund-analysis` skill rules** — same: emit a row to the Mutual Funds tab of `Ledger.html` at the end of Task A/B/C, and trigger the correct flags.
4. **Run a test Task C (price-only refresh)** on one tracked stock/fund to verify the Ledger appends the correct row and the right updates fire.
5. **Run `python Equity\code\qa_check.py`** — target `RESULT: PASS` (the "APP older" warning is expected; do not auto-publish).
6. **Ask the user**: "Publish to APP? Please close any open files there." If yes, run `publish_active.ps1`.

---
*This table replaces the old per-page journal/decision-log blocks that were removed on 26-Nov-2026. All run history now lives in the single `Ledger.html` page. The old journal entries were stripped from every report and hub sheet on that date.*