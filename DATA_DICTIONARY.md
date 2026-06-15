# DATA DICTIONARY — ownership & protection

Every range in the workbook is either **human-owned** (a person types it; the engine
treats it as read-only input) or **code-owned** (the engine writes it exclusively; a
human treats it as read-only output). There is no shared/ambiguous category — that is
the whole point. Enforce the boundary at Google's level with protected ranges whose
sole editor is the service account, so the contract is real and not just convention.

## Ownership rule

| | Human-owned (input) | Code-owned (output) |
|---|---|---|
| Who edits | Martha / whoever maintains the practice | The Worker (service account) only |
| Google protection | editable by the human account(s); service account also editable | **service account is the only editor**; humans have view/comment |
| Engine treats it as | read-only source | the thing it writes |
| If the other party "needs" to change it | fine — it's theirs | **stop** — change the input or the code, never the output cell |

## Human-owned ranges

### Settings (scalars)
`tax_year`, `tax_year_start`, `tax_year_end`, `personal_allowance`,
`basic_rate_band_width`, `additional_rate_threshold`, `taper_start`, `basic_rate`,
`higher_rate`, `additional_rate`, `class4_lpl`, `class4_upl`, `class4_main_rate`,
`class4_upper_rate`, `vat_rate`, `vat_scheme`, `vat_period_start`, `vat_period_end`,
`default_rent_pct`, `other_taxable_income`, `manual_delta`, `savings_pot`,
`expenses_float_pct`, `gross_pension`, `divergence_flag_threshold`, `poa_threshold`.

> The statutory constants live in Settings (not in code) so rolling to 2027/28 is a
> data edit. The engine reads them; it must not hard-code them.

### Receipts — blue columns only
`row_id` (UUID, see note), `date_received`, `reference`, `fee_ex_vat`, `rent_ex_vat`
(pre-filled to `fee_ex_vat × default_rent_pct`, overridable per row),
`other_deductions_ex_vat`.

### Expenses
`row_id` (UUID), `date`, `description`, `net_ex_vat`, `vat`.

### History — filed actuals
`tax_year`, `turnover`, `chambers_fees`, `other_expenses`, `taxable_profit`,
`income_tax_plus_class4`. Entered from each year's filed tax computation, under that
year's own rates. **Read-only to the engine; never recomputed.**

### Bank (reconciliation source)
`date`, `amount`, `description`, `matched_receipt_id` (the human links a bank line to a
receipt `row_id`; unmatched lines surface as "no receipt logged").

## Code-owned ranges

### Receipts — derived columns (per §4 of SPEC)
`fee_vat`, `rent_vat`, `other_vat`, `gross_fee_incl_vat`, `net_expected_to_land`,
`output_vat`, `input_vat_reclaim`, `net_vat_this_receipt`, `taxable_profit`,
`mtd_quarter`.

### Tax Engine (the full §6–§10 trace)
Every intermediate is written out so the Sheet remains a complete audit surface:
`historical_avg`, `live_projection`, `working_estimate`, `sanity_check`,
`divergence_flag`, `income_tax_attrib`, `class4_charge`, `total_tax_ni`,
`reserve_rate`, `confidence_lower`, `confidence_upper`, `tax_ni_to_hold_now`, the Step-5
split percentages, `projected_net_landed_year`, `take_home_before_pension`,
`typical_fees_per_month`, `net_cost`, `income_tax_no_pension`, `higher_rate_relief`,
`basic_rate_at_source`, `total_relief`, `spendable_after_pension`,
`sustainable_monthly_draw`.

### Dashboard (the mirror)
`hold_now_total`, `of_which_income_tax_ni`, `of_which_vat_this_period`,
`surplus_or_shortfall`, the at-a-glance split, the projection headlines, and the
"what's due, and when" calendar with highlighted next item.

### MTD tab
Per-quarter and cumulative turnover / allowable expenses / profit for the four quarters
of the tax year.

### Stamp block (written beside the Dashboard every run)
`computed_at` (the injected `as_at_date` plus a real wall-clock run timestamp),
`inputs_hash` (hash over all human-owned ranges), `code_version`, `status`
(`ok` | `error`). A reader compares `inputs_hash` to the live inputs to detect staleness.

### Run Log (NEW tab — append-only)
One row appended per successful run: `run_timestamp`, `as_at_date`, `inputs_hash`,
`code_version`, `working_estimate`, `reserve_rate`, `hold_now_total`,
`surplus_or_shortfall`. Never overwritten — it is the reproducibility trail.

## Notes

- **UUIDs.** Each Receipts/Expenses row gets a stable `row_id` so the batched write is
  idempotent: a re-run overwrites the same row's derived cells instead of appending or
  shifting. New rows typed by the human get a UUID on first run.
- **Protected-range script.** A one-off Apps Script (or Sheets API call) sets the
  service account as sole editor of every code-owned range and view/comment for humans.
  This belongs to Claude Code (it runs in the environment); the *map above* is the spec
  it implements.
- **One writer, one direction.** Inputs → memory → one batch write → outputs + stamp +
  Run Log. The engine never reads a code-owned cell back.
