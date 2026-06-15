# SPEC — Barrister tax & income engine (2026/27)

This is the frozen specification of the calculation logic. It is the single source
of truth for *what the numbers mean*. The Google Sheet is a published, auditable
**rendering** of these calculations — it holds inputs and every worked step, but it
holds **no formulas**. Code is the only brain.

## 0. Core invariant

> **The Sheet is never in the computation loop.**

The logic layer reads **inputs only** (the human-owned ranges in §3), computes
everything in memory, and writes the full derived set back in one batch. It must
**never read its own derived cells** to compute anything. If a derived value is
needed twice, it is held in memory, not re-read from the Sheet. This is what
dissolves the dual-source-of-truth problem: there is exactly one writer and exactly
one direction of flow.

## 1. Verified statutory constants — 2026/27, England/Wales/NI

Confirmed against the House of Commons Library briefing *Direct taxes: rates and
allowances 2026/27* (CBP-10618) and HMRC self-employment guidance, June 2026. **Do
not hard-code these in logic** — load them from the Settings ranges (§3) so a future
year is a data edit, not a code change. The values below are what Settings must hold
for 2026/27 and are used to generate the fixtures in `fixtures.json`.

| Constant | Value | Notes |
|---|---|---|
| Personal allowance (`PA0`) | £12,570 | Frozen to April 2031 |
| Basic-rate band width (`BASIC_W`) | £37,700 | 20% band above PA → higher-rate threshold £50,270 |
| Additional-rate threshold (`ART`) | £125,140 | 45% above this |
| Taper start | £100,000 | PA withdrawn £1 per £2 of ANI above this |
| Basic / higher / additional rate | 20% / 40% / 45% | |
| PA taper → 60% effective band | £100,000–£125,140 | Emergent, not a stored rate |
| Class 4 NI lower profits limit (`C4_LPL`) | £12,570 | |
| Class 4 NI upper profits limit (`C4_UPL`) | £50,270 | |
| Class 4 NI main / upper rate | 6% / 2% | Main rate cut from 9%→6% in April 2024 |
| Class 2 NI | £0 charge | Treated as paid above Small Profits Threshold £7,105 (2026/27) |
| VAT standard rate | 20% | Cash accounting scheme |
| VAT scheme | cash | Output VAT owed when **paid**; input VAT reclaimed when **paid** |
| POA threshold | £1,000 | Below prior-year liability of £1,000 → no payments on account |
| Pension relief | relief at source | See §9 |

## 2. Core functions

All monetary maths is done at full precision. Rounding happens only at the display
boundary (§12).

```
tapered_pa(ani):
    if ani <= TAPER_START:  return PA0
    if ani >= ART:          return 0
    return max(0, PA0 - (ani - TAPER_START) / 2)

# total_income = the taxpayer's total taxable income (practice profit + any other
#                income that uses the same person's bands).
# gross_pension = grossed-up personal pension contribution (net paid / 0.8).
income_tax(total_income, gross_pension):
    ani         = total_income - gross_pension          # adjusted net income
    pa          = tapered_pa(ani)
    taxable     = max(0, total_income - pa)
    basic_limit = BASIC_W + gross_pension               # relief at source widens the 20% band
    add_limit   = (ART - pa) + gross_pension             # 45% threshold in taxable-income terms
    tax  = 0.20 * min(taxable, basic_limit)
    tax += 0.40 * min(max(taxable - basic_limit, 0), max(add_limit - basic_limit, 0))
    tax += 0.45 * max(taxable - add_limit, 0)
    return tax

class4(profit):
    if profit <= C4_LPL: return 0
    return 0.06 * (min(profit, C4_UPL) - C4_LPL) + 0.02 * max(profit - C4_UPL, 0)
```

Two derived combinators:

```
# Profit stacks on top of any other income; isolate the tax caused by the profit.
income_tax_attributable_to_profit(other_income, profit, gross_pension):
    return income_tax(other_income + profit, gross_pension) - income_tax(other_income, 0)

total_tax_and_ni(other_income, profit, gross_pension):
    return income_tax_attributable_to_profit(other_income, profit, gross_pension)
         + class4(profit)
```

**Class 4 NI is charged on the full profit and is *not* reduced by the pension
contribution** (a pension cuts income tax, not NI). This is deliberate; see §13.

These functions are pinned by `fixtures.json`. They reproduce HMRC's own worked
examples (Class 4 on £35,000 = £1,345.80; on £45,000 = £1,945.80) and the reference
workbook's filed History figures for 2024/25 (£27,749) and 2025/26 (£55,140) exactly.

## 3. Input model (human-owned ranges)

The only values a human ever types. Full range-by-range map and protection rules are
in `DATA_DICTIONARY.md`.

- **Settings (scalars):** the constants in §1, plus `other_taxable_income`,
  `manual_delta`, `savings_pot`, `expenses_float_pct`, `default_rent_pct`,
  `gross_pension`, `divergence_flag_threshold`, the VAT period dates, and the tax-year
  start/end.
- **Receipts (one row per fee), blue columns only:** `date_received`, `reference`,
  `fee_ex_vat`, `rent_ex_vat` (defaults to `fee_ex_vat × default_rent_pct`, overridable
  per row), `other_deductions_ex_vat`.
- **Expenses:** `date`, `description`, `net_ex_vat`, `vat`.
- **History (one row per filed year):** `tax_year`, `turnover`, `chambers_fees`,
  `other_expenses`, `taxable_profit`, `income_tax_plus_class4`. These are **filed
  actuals** (each year computed under that year's own rates). The engine **never
  recomputes History** — it consumes it (§8, §10, §13).

## 4. Per-receipt derivation (code-owned columns)

For each receipt row, with `vat_rate` from Settings:

```
fee_vat            = fee_ex_vat            × vat_rate
rent_vat           = rent_ex_vat           × vat_rate
other_vat          = other_deductions_ex_vat × vat_rate
gross_fee_incl_vat = fee_ex_vat × (1 + vat_rate)
net_expected_to_land = gross_fee_incl_vat
                       - (rent_ex_vat + rent_vat)
                       - (other_deductions_ex_vat + other_vat)
output_vat         = fee_vat
input_vat_reclaim  = rent_vat + other_vat
net_vat_this_receipt = output_vat - input_vat_reclaim
taxable_profit     = fee_ex_vat - rent_ex_vat - other_deductions_ex_vat
mtd_quarter        = quarter_of(date_received)        # §11
```

Worked examples pinned in `fixtures.json` (`receipt_mensah`, `receipt_avery_override`).

## 5. Year-to-date aggregates

Over all receipts/expenses with dates in the current tax year, up to and including
`as_at_date`:

```
turnover_to_date       = Σ fee_ex_vat
chambers_fees_to_date  = Σ (rent_ex_vat + other_deductions_ex_vat)
own_expenses_to_date   = Σ expense.net_ex_vat
taxable_profit_to_date = turnover_to_date - chambers_fees_to_date - own_expenses_to_date
net_landed_to_date     = Σ net_expected_to_land
```

Date arithmetic (the clock is injected — see §12):

```
days_elapsed   = (as_at_date - tax_year_start).days + 1     # INCLUSIVE
fraction_of_year = days_elapsed / 365
```

`days_elapsed` is inclusive: 15 Jun 2026 → 71; 5 Oct 2026 → 183. Pinned by
`fixtures.json` (`days_15jun`, `days_5oct`).

## 6. STEP 1 — working profit estimate

```
historical_avg   = mean(taxable_profit over the last 3 History rows)
live_projection  = taxable_profit_to_date / fraction_of_year
working_estimate = live_projection + manual_delta
sanity_check     = (working_estimate - historical_avg) / historical_avg
divergence_flag  = "CHECK" if |sanity_check| > divergence_flag_threshold else "OK"
```

`historical_avg` is a **sanity benchmark only**; it never feeds the reserve. The
`manual_delta` is the lever for known future lumpiness (a big brief landing later, or
a quiet patch). See the seed for why this matters: the raw run-rate alone trips the
flag, the delta brings it back in line.

## 7. STEP 2 — tax + NI on the working estimate

```
income_tax_attrib = income_tax_attributable_to_profit(other_taxable_income,
                                                       working_estimate, gross_pension)
class4_charge     = class4(working_estimate)
total_tax_ni      = income_tax_attrib + class4_charge
reserve_rate      = total_tax_ni / working_estimate
```

## 8. STEP 3 — confidence range

```
lower_bound = reserve_rate                              # this year's projection, WITH pension
upper_bound = (income_tax(historical_avg, 0) + class4(historical_avg)) / historical_avg
```

**⚠ Flagged decision (D1).** The bounds are deliberately asymmetric: the lower bound
is this year's projection *including* the pension relief; the upper bound is the
historical average computed *without* pension (a conservative "if the year lands big
and you skip the pension" worst case). This reproduces the reference workbook
(30.1%–37.0% on the seed). Confirm this framing is intended before shipping; if not,
make both legs treat the pension consistently.

## 9. STEP 7 — pension (relief at source)

```
net_cost              = gross_pension × 0.8             # what leaves the bank
income_tax_no_pension = income_tax(other_taxable_income + working_estimate, 0)
                        - income_tax(other_taxable_income, 0)
higher_rate_relief    = income_tax_no_pension - income_tax_attrib   # claimed via SA return
basic_rate_at_source  = 0.20 × gross_pension            # added to the pot by the provider
total_relief          = higher_rate_relief + basic_rate_at_source
```

In the basic/higher band, `total_relief = 40% × gross`. In the £100k–£125,140 taper
zone the gross contribution also **restores personal allowance** (£1 back per £2
contributed), pushing `total_relief` to **60% × gross** — pinned by `fixtures.json`
(`hr_relief_taper`) and visible in the seed.

## 10. STEP 4–6 — apply, split, project

```
# Step 4: hold against profit already earned
tax_ni_to_hold_now = reserve_rate × taxable_profit_to_date

# Step 5: per-£1-received split — SMOOTHING HEURISTIC, not the precise ledger (D2)
ex_vat_portion        = 1 / (1 + vat_rate)
vat_set_aside         = vat_rate / (1 + vat_rate)        # = 1/6; conservative, ignores input-VAT reclaim
expenses_float        = ex_vat_portion × expenses_float_pct
taxable_profit_portion = ex_vat_portion - expenses_float
income_tax_ni_portion = reserve_rate × taxable_profit_portion
take_home_portion     = ex_vat_portion - expenses_float - income_tax_ni_portion

# Step 6: full-year projections
projected_net_landed_year = net_landed_to_date / fraction_of_year
take_home_before_pension  = working_estimate - total_tax_ni
typical_fees_per_month    = projected_net_landed_year / 12
spendable_after_pension   = take_home_before_pension - net_cost          # from §9
sustainable_monthly_draw  = spendable_after_pension / 12
```

**⚠ Flagged decision (D2).** Step 5 is an at-a-glance "when a payment lands, carve it
up roughly like this" rule, not a reconciliation. The VAT set-aside is a flat 1/6 of
the gross fee (it does not net the input VAT you reclaim on rent/expenses — slightly
conservative on purpose), and the float is defined here as `expenses_float_pct` of the
ex-VAT portion. The reference workbook shows a ~4.4% float / 78.9% profit portion from
a slightly informal derivation; expect small differences against the workbook **here
only**. This is immaterial because every figure that drives a real decision (what to
hold, what's due) comes from the precise YTD ledger (§5, §11), not from this split.

## 11. VAT — period windowing (cash basis)

MTD quarters within the tax year:

```
Q1: 6 Apr – 5 Jul     Q2: 6 Jul – 5 Oct     Q3: 6 Oct – 5 Jan     Q4: 6 Jan – 5 Apr
```

Net VAT due for the **current open VAT period** `[vat_period_start, vat_period_end]`,
cash basis (everything keyed on payment date, which here = the row date):

```
output_in_period = Σ output_vat        over receipts with date in the period
input_in_period  = Σ input_vat_reclaim over receipts with date in the period
                 + Σ expense.vat        over expenses with date in the period
net_vat_this_period = output_in_period - input_in_period
```

Year-to-date output/input VAT are reported the same way without the period filter.
Pinned by `fixtures.json` (`vat_period_window`).

## 12. Dashboard assembly

```
hold_now_total      = tax_ni_to_hold_now + net_vat_this_period
surplus_or_shortfall = savings_pot - hold_now_total      # positive = surplus
```

The dashboard is a code-written **mirror** of the figures above — the glance the user
already knows. It carries no logic of its own.

## 13. Payments on account — schedule chaining

POAs cover **income tax + Class 4 NI only — never VAT**. Each payment on account is
50% of the prior year's (income tax + Class 4 NI) liability, provided that prior-year
liability ≥ `poa_threshold`.

For a year `Y` with prior-year liability `P` (= the filed/estimated liability of `Y-1`)
and own liability `L`:

```
poa_1(Y)  = 0.5 × P            # due 31 Jan within Y      (skip if P < poa_threshold)
poa_2(Y)  = 0.5 × P            # due 31 Jul within Y
balancing(Y) = L - poa_1(Y) - poa_2(Y)     # due 31 Jan in Y+1 (can be negative = refund)

# the 31 Jan payment in Y+1 bundles the balancing for Y with the first POA for Y+1:
jan_payment(Y+1) = balancing(Y) + poa_1(Y+1)
                 = (L - poa_1(Y) - poa_2(Y)) + 0.5 × L
```

The schedule chains across years using **History actuals** for past years and the
**working estimate** for the current year. `L` for past years comes straight from the
History `income_tax_plus_class4` column (do not recompute). `L` for the current year =
`total_tax_ni` from §7.

Two flags on the schedule:
- **Balloon flag** — when `L(Y) > P(Y)` (this year bigger than the year that sized the
  POAs), the January balancing is large. Surface it.
- **Reduce-POA flag** — when the current-year estimate is below the prior year, the
  POAs over-collect; surface "you may apply to reduce your payments on account."

Pinned by `fixtures.json` (`poa_jan_balancing_plus_next`, `poa_refund_balancing`,
`poa_below_threshold`).

### Calendar dates

- POA dates are **31 Jan** and **31 Jul**.
- A VAT return is due **1 month and 7 days after the period end** (period ending
  30 Sep → due 7 Nov).
- The "what's due, and when" list shows every statutory date with its amount; the
  dashboard highlights the **next item with date ≥ `as_at_date`**. Because the calendar
  is relative to the injected `as_at_date`, the highlighted "next" item moves as that
  date moves — this is correct behaviour, not a bug.

## 14. The write boundary (contract)

Single writer (the Worker/service account). One batched write per run. Idempotent:
each receipt/expense row carries a stable UUID so re-runs overwrite the same derived
cells rather than appending. Alongside the Dashboard the run writes a **stamp block**
(`computed_at`, `inputs_hash`, `code_version`, `status`) and appends one row to an
append-only **Run Log** tab. A reader can therefore tell at a glance whether the
rendering is stale (does `inputs_hash` match the current inputs?) and can reproduce any
past run. Exact ranges, ownership and Google-level protection editors are in
`DATA_DICTIONARY.md`.

## 15. Time, rounding, tolerances

- **The clock is an injected input.** The engine takes `as_at_date` as a parameter and
  never reads the system clock. The daily Cron passes today's date; tests pass a fixed
  date. This is what makes the seed reproducible.
- **Rounding:** carry full precision through every step; round to the nearest penny
  (round-half-up) only when writing a monetary value out. Rates are stored as ratios and
  shown to one decimal place as a percentage.
- **Test tolerances:** assert per-receipt and exact-arithmetic figures to **£0.01**;
  assert annualised / projected / rate-derived figures (anything divided by
  `fraction_of_year`, or a reserve rate times a base) to **£1**. `fixtures.json` marks
  the loosened ones with `tol`.

## 16. Decisions to confirm (collected)

- **D1 (§8):** confidence-range asymmetry — projection-with-pension vs historical-
  without-pension. Matches the workbook; confirm intended.
- **D2 (§10):** Step-5 split is a heuristic; VAT set-aside is a flat 1/6; the float
  definition is `expenses_float_pct × ex_vat_portion`. Small drift vs the workbook here
  is expected and harmless.
- **History = filed actuals.** Never recomputed; most recent year sizes the POA base,
  the 3-year mean feeds only the sanity check.
- **Class 4 on full profit**, never reduced by the pension.
- **VAT never enters a POA.**
