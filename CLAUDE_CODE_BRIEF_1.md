# BRIEF FOR CLAUDE CODE — barrister tax & income tool

You are building the logic layer and frontend for a barrister's tax/income tracker.
An existing Google Sheet models this today **with formulas**; we are moving the brain
out into code. This pack contains the correctness-critical artifacts (spec, dictionary,
fixtures, seed, oracle) that were built and verified separately. **Your job is to make
the code match them — not to redesign the logic.**

## The shape of it

```
        Google Sheet (inputs only)                Cloudflare Worker                Static PWA
   Settings · Receipts(blue) · Expenses   ──read──▶  read inputs                   Astro + Tailwind
   History · Bank                                    compute everything in memory   reads the Sheet's
                                                      ONE batched write back ───────▶ published values
   derived tabs (code-owned, protected) ◀──write──   stamp + Run Log                 (dashboard mirror)
```

**Core invariant (do not violate): the Sheet is never in the computation loop.** Read
the human-owned ranges, compute in memory, write the full derived set back in one batch.
Never read a derived cell to compute anything. This is the whole design — it is why
there is no dual source of truth.

## What's in this pack (read in this order)

1. **`SPEC.md`** — the frozen calculation logic. The single source of truth for what
   every number means: the verified 2026/27 constants, the core functions, all seven
   engine steps, per-receipt derivation, VAT period windowing, dashboard assembly, POA
   schedule chaining, the calendar, the write-boundary contract, the date-injection rule,
   rounding, and the decisions flagged for confirmation (§16).
2. **`DATA_DICTIONARY.md`** — every range as human-owned or code-owned, with the
   Google-level protection editors, the stamp block, and the new append-only Run Log tab.
3. **`fixtures.json`** — golden unit fixtures. One rule each, with independently-derived
   expected values. Several are externally anchored (HMRC worked examples, the reference
   workbook's filed figures).
4. **`seed_inputs.json`** — a synthetic full-year dataset, inputs only, pinned to
   `as_at_date = 2026-10-05`. Safe to commit. Use it to populate the dev Sheet and as the
   end-to-end integration test input.
5. **`seed_expected.json`** — the hand-derived dashboard output for that seed. The
   integration-test target, with working shown for every figure.

## What you own (build this)

- **Scaffolding** — the repo, the Astro/Tailwind PWA, the Worker, TypeScript config, CI.
- **Sheets integration** — service-account JWT signing, reading the human-owned ranges,
  the single batched `batchUpdate` that publishes every derived value + the stamp block +
  one Run Log row. Stable `row_id` UUIDs so the write is idempotent.
- **The engine, implemented fresh from `SPEC.md`** — the functions and the seven steps,
  in TypeScript.
- **Protected-range setup** — a one-off script that makes the service account the sole
  editor of every code-owned range (per `DATA_DICTIONARY.md`) and view/comment for humans.
- **The daily Cron Trigger** that recomputes and republishes.
- **The test harness** wiring `fixtures.json` (unit) and `seed_inputs.json` +
  `seed_expected.json` (integration) into your runner, with the tolerances below.
- **Deployment** and any runtime debugging.

## Hard constraints

- **Secrets never touch the browser.** The Google service-account key lives only in the
  Worker (as a Wrangler secret). The PWA only ever reads the *published* Sheet values; it
  holds no credentials and signs nothing. If you find yourself putting a key in client
  code, stop.
- **Inject the clock.** The engine takes `as_at_date` as a parameter; it must never read
  the system clock. The Cron passes today's date; tests pass a fixed date. This is what
  makes the seed reproducible — do not shortcut it with `new Date()` inside the engine.
- **Test-oracle independence — important.** The expected values in `fixtures.json` and
  `seed_expected.json` were derived by a *different route* than the implementation you are
  about to write (marginal-rate reasoning + HMRC examples + the reference workbook). That
  independence is the safety net against a self-consistent bug. **Implement the logic from
  `SPEC.md` and make the tests pass. Do NOT read these expected numbers into the engine,
  hard-code them, or "fit" the code to them.** If a test fails, fix the logic against the
  spec — or, if you believe the expected value is wrong, flag it; do not paper over it.
- **Constants come from Settings, not from code.** Load the 2026/27 figures from the
  Settings ranges so next year is a data edit. `SPEC.md §1` lists what they must be.
- **Don't recompute History.** Those rows are filed actuals; consume them for the POA base
  and the 3-year average only.

## Tolerances (for the test harness)

Per `SPEC.md §15`:
- Exact arithmetic (per-receipt VAT, sums, the core function fixtures): **£0.01**.
- Annualised / projected / rate-derived figures (anything divided by `fraction_of_year`,
  or a reserve rate × a base): **£1**. The loosened fixtures carry a `tol` field.

## Acceptance criteria

1. Every case in `fixtures.json` passes within tolerance.
2. The integration run — load `seed_inputs.json`, compute at `as_at_date = 2026-10-05` —
   matches `seed_expected.json` within tolerance, including the `variant_zero_pension`
   block (same inputs, `gross_pension = 0`).
3. A full run writes every code-owned range, the stamp block, and exactly one Run Log row,
   in a single batched write, and reads back **no** derived cell during computation.
4. Re-running with unchanged inputs is idempotent (same derived cells, one more Run Log
   row, `inputs_hash` unchanged).
5. Protected ranges match `DATA_DICTIONARY.md`: service account sole editor of code-owned
   ranges; humans view/comment only there and edit the input ranges.
6. The PWA renders the published dashboard values and holds no credentials.
7. The flagged decisions in `SPEC.md §16` (D1 confidence-range asymmetry, D2 Step-5 split)
   are implemented as specified and surfaced in a short note for sign-off — not silently
   changed.

## A note on the seed, so the numbers aren't surprising

The seed deliberately exercises the hard paths in one run: two MTD quarters; a rent
override (rcpt-014 at 10%); an `other_deductions` row (rcpt-013); all three VAT
treatments (standard, zero-rated, exempt/outside-scope); period-windowed VAT (only the
Jul–Sep rows count toward `net_vat_this_period`); the £100k–£125,140 taper zone (working
estimate £113,362, so the pension earns 60% relief, not 40%); a `manual_delta` that pulls
the divergence flag back to OK when the raw run-rate alone would trip CHECK; a **surplus**
(not the workbook's shortfall); a **ballooning** January 2027 payment; and a **refund**
balancing for 2026/27 that triggers the reduce-POA flag. If a figure looks odd, check the
`_working` string next to it in `seed_expected.json` before assuming a bug.
