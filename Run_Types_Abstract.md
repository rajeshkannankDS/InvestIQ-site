# Run Type Taxonomy — InvestIQ

## Purpose
Define every kind of research run that can be logged in the **Global Run Ledger** (`Developer_file\Ledger.html`). This table is the reference that both the `equity-analyst` and `mutual-fund-analyst` agents will emit when they complete a task. The Ledger’s `kind` column uses the codes below.

---

## 1. Equity Research — Run Types

| Task | Category / Status | Run Type | Description | Ledger kind |
|------|-------------------|----------|-------------|-------------|
| **Task A** | Holding (already invests monthly) | **Build new report** | Create a fresh equity research report from template; score, verdict, journal entry #1; register in hub; wire into holdings flow. | Setup |
| **Task A** | Candidate (under analysis, no position) | **Build new report** | Same as Holding build, but header badge = CANDIDATE; Entry Plan card in tab0; no Position status card. | Setup |
| **Task B** | Any (Holding or Candidate) | **Monthly run (28th→2nd)** | Refresh CMP per stock; re-read news/results; re-affirm or change verdict & score; append dated row to journal; update hub cards; refresh holdings numbers (add month's trades). | Monthly |
| **Task B** | Any | **CMP update only** | Pull latest close/price-date per stock; append CMP row to hub CMP Updates timeline; refresh hub Dashboard + Transactions + tab0 Position cards (P&L recomputes from new CMPS). No score/verdict/news changes. | CMP |
| **Task B** | Any | **Latest news / results** | Pull new quarterly data, concall transcripts, exchange announcements into the report sections (valuation, profits, etc.). Do NOT re-score unless verdict changes. | News |
| **Task B** | Any | **Transaction update** | Add/edit a trade in `Equity\Holding_stocks.xlsx` Sheet1; rebuild Calc sheet with `holdings_calc.py --write-calc`; `write_html.py` recomputes all generated blocks. | Trade |
| **Task B** | Any | **Portfolio-status change** | Holding ↔ Candidate. Update header badge, tab0 card chip, hub option code (3rd pipe field), decision-line wording. Record in journal decision text. Never retro-active. | Status |
| **Task C** | Any | **CMP / P&L / holdings refresh** | Price-only: pull latest CMP + date per stock; update `PRICE_DATE` + `CMPS` in holdings_calc.py; `write_html.py` recomputes current value/P&L on all pages. No score/verdict/news changes. Append CMP row to hub CMP Updates timeline. | CMP |
| **Task C** | Any | **New trade entry** | User reports a trade; enter in `Holding_stocks.xlsx` Sheet1; then `holdings_calc.py --write-calc` + `write_html.py` only if a new stock needs a Calc row. | Trade |
| **Setup** | — | **Config change** | Update `PRICE_DATE`, `CMPS`, `STOCK_MAP`, `HUB_ORDER` in holdings_calc.py; add a new stock to the hub `#stockSel`; add a new fund to MF hub; rename a tab label. | Setup |

---

## 2. Mutual Fund Research — Run Types

| Task | Category / Status | Run Type | Description | Ledger kind |
|------|-------------------|----------|-------------|-------------|
| **Task A** | Holding (already invests via SIP) | **Build new fund report** | Create a fresh MF research report from template; pull NAV/returns/portfolio from Value Research Online; score three verdicts (Fund Quality / SIP Outcome / Investor Action); register in hub; enter opening ledger rows in `MF_Holdings.xlsx`. | Setup |
| **Task A** | Candidate (new fund under analysis) | **Build new fund report** | Same as Holding build, but header badge = CANDIDATE; no Position Status card with live figures; Entry Plan card in tab0. | Setup |
| **Task B** | Any (Holding or Candidate) | **Monthly run (28th→2nd)** | Refresh NAV per fund; re-read news/results; RE-PICK peers; re-score the 9 sections; re-rank tabP/tabR; append a dated journal row to the fund's tab9 journal; update hub cards; refresh SIP ledger figures (NAV, P&L, XIRR) from new NAV. | Monthly |
| **Task B** | Any | **CMP / NAV update only** | Pull latest NAV + date per fund; append NAV row to hub CMP Updates timeline (if the user decided the CMP Updates journal grows on every run); refresh hub Dashboard + Transactions + tab0 Position Status card (P&L recomputes from new NAV). No re-score. | NAV |
| **Task B** | Any | **Latest news / results** | Pull new NAV, exit-load, expense-ratio, AUM, peer data from VRO; inject into the 9-section scorecard and the three verdict cards. May change verdict bands. | News |
| **Task B** | Any | **Transaction / SIP update** | Add a SIP trade / redemption in `MutualFunds\MF_Holdings.xlsx` Sheet1; refresh the ledger workbook; refresh Position Status card figures. | SIP |
| **Task B** | Any | **Portfolio-status change** | Holding ↔ Candidate. Update header badge, tab0 card chip, hub option code (3rd pipe field). Record in journal decision text. Never retro-active. | Status |
| **Task C** | Any | **NAV / P&L / holdings refresh** | Price-only (for MF, NAV-only): pull latest NAV + date per fund from VRO; update config; refresh Position Status card (current value, P&L recompute from new NAV). Append NAV row to hub CMP Updates timeline (if enabled). No re-score, no verdict changes. | NAV |
| **Task C** | Any | **New SIP / redemption** | User reports a SIP contribution or redemption in `MF_Holdings.xlsx`; refresh the ledger workbook; refresh Position Status card. | SIP |
| **Setup** | — | **Config change** | Update fund list, NAV source config, peer indices, benchmark indices; add a new fund to the hub `#fundSel`; add a new stock to equity hub `#stockSel`; rename a tab label. | Setup |

---

## 3. Run-Type Code Guide (for the Ledger `kind` column)

| Code | Meaning |
|------|---------|
| **Setup** | Structure / tooling / config change (new stock/fund, tab rename, script config update). |
| **Monthly** | Full month-end cycle (Task B): scores, verdicts, news, journal row, holdings refresh. |
| **CMP** | Price / NAV only (Task C or Task B sub-step): latest close/NAV date; no score/verdict/news changes. |
| **News** | New data pulled: quarterly results, concall, announcements, VRO pulls — may or may not trigger a re-score. |
| **Trade** | New trade entered: equity trade in `Holding_stocks.xlsx` or MF SIP/trade in `MF_Holdings.xlsx`. |
| **Status** | Portfolio-status change: Holding ↔ Candidate. Affects badges, header chips, option codes. |

---

## 4. How to Log a Run

When any agent finishes a job, it appends **ONE row** to the matching tab in `Ledger.html`. The row format is:

```
dd-Mmm-yyyy | RunType | Description
```

- Keep the `kind` code from the guide above.
- The description is 1–2 factual sentences: what ran, which stocks/funds it touched, and the outcome.
- **Never edit a row once written.** Append-only.

---

## 5. Pending Approvals

- [ ] **Approve the Run Type Taxonomy** (this document + `Developer_file\Run_Types.html`) so the agents can be updated to emit the correct `kind` codes.
- [ ] **Approve the Global Ledger page** (`Developer_file\Ledger.html`) which already has a `26-Nov-2026 | Setup` baseline row per tab.
- [ ] **Approve publishing** the updated `Developer_file\` tree to `APP` once the agent-skill rules are edited.

---

## 6. Step 1 Plan (after approval)

1. **Update `equity-analysis` skill rules** — add a `runType` field to the task-end checklist so every Task A/B/C run emits the correct `Date | kind | Description` line to `Ledger.html` (Equity tab). No user-visible changes to report pages.
2. **Update `mutual-fund-analysis` skill rules** — same: emit a row to the Mutual Funds tab of `Ledger.html` at the end of Task A/B/C.
3. **Run a test Task C (price-only refresh)** on one tracked stock/fund to verify the Ledger appends the correct row.
4. **Run `python Equity\code\qa_check.py`** — target `RESULT: PASS` (the "APP older" warning is expected; do not auto-publish).
5. **Ask the user**: "Publish to APP? Please close any open files there." If yes, run `publish_active.ps1`.

---
*This taxonomy replaces the old per-page journal/decision-log blocks that were removed on 26-Nov-2026. All run history now lives in the single `Ledger.html` page.*