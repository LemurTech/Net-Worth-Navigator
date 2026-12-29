# Bonus-Inclusive 401(k) Match Compensation (`bonus_percent_of_gross`)

**Status:** Proposed (queued — not implemented)
**Date:** 2026-12-28
**Source:** 401(k) plan review session 2026-12-28 — Rogue Credit Union Capital Accumulation Plan payroll observations (Empower ledgers, 2025–2026)
**Related:** `docs/progress.md` 2026-12-28 entry (year-indexed IRS 401(k) limits), `personal-finance-modeling/references/household-parameters.md`

---

## Motivation — what the payroll data shows

The model's employer match is computed from salary only (`gross_income`). The plan's match is computed on
**total eligible compensation, bonus included**. Confirmed from the plan's own payroll ledgers:

| Fact | Evidence |
|---|---|
| Match rate | **5.0% of eligible pay** (every deposit = 5.0% × that check's pay: $250.51 = 5% × $5,010.20; $233.86 = 5% × $4,677.20) |
| Annual true-up | 2025 in-year deposits $4,768.20 + 2/26/2026 deposit $1,637.02 (payroll date 12/31/2025) = **$6,405.22 = exactly 5.0% of 2025 eligible comp $128,104.40**. The 7 pay periods 4/18–7/11/2025 had no deferrals (hence no match then); the year-end deposit filled 5% of those periods' pay (7 × $4,677.20 = $32,740.40 → $1,637.02). |
| Bonus is eligible comp | 2026 eligible comp **$136,746.36** vs regular pay $129,455.40 → bonus $7,290.96. 2025: eligible comp $128,104.40 vs regular $121,217.20 → bonus $6,887.20. Bonus ≈ **5.6–5.7% of regular pay** (paid in February; a small extra on 12/24/2026). |
| Bonus is also in the deferral base | 2/20/2026 check: deferral $1,882.50 = 16% × $11,765.60 (bonus included); 12/24/2026 check: $1,312.79 = 24% × $5,469.96 |
| No match on catch-up deferrals | SPD: "The Plan will not match any catch-up deferrals." Not binding at current deferral levels. |
| Limits (already implemented 2026-12-28) | 2026: $24,500 + $8,000 = $32,500. 2027: $25,500 + $11,750 (ages 60–63) = $37,250. See `src/model.py` `_IRS_401K_LIMITS`. |

**Current gap:** `src/model.py` computes both the employee deferral (`_project_person_401k_percent`) and the
`percent_of_gross` employer match (`_resolve_current_gross_income`, used in
`_person_retirement_contribution_breakdown`) from `gross_income` — salary only. So:

- 2026 modeled match = 5% × $130,266 = **$6,513.30** vs actual **$6,837.32** → understated ≈ $324/yr.
- With `bonus_percent_of_gross` = 0.056: 2027 match ≈ 5% × $136,779 × 1.056 = **$7,222** vs $6,839 today (+$383, growing with salary).

---

## Decision (agreed 2026-12-28)

- New per-person numeric field: **`bonus_percent_of_gross`** — bonus modeled as a flat % of salary (default `0.0`),
  growing with the salary base.
- Use it in the **employer match base only** (`percent_of_gross` mode). Model semantics:
  `match_comp(year) = gross_income × (1 + gross_income_annual_increase_percent)^years × (1 + bonus_percent_of_gross)`.
- Do **not** apply it to the employee deferral base for now (see Open questions — a deferral-base change adds
  ~$1,800/yr of modeled deferral with no take-home offset because `annual_take_home_is_net_of_retirement_contributions = true`).
- Expose a **UI field** in the Setup Panel (Income & Contributions tab), percent scale (typed 5.6 → stored `0.056`).
- Default 0.0 keeps every existing scenario numerically unchanged until a value is entered.

**Suggested local scenario value:** `0.056` for `[person1]` in the 10 gitignored scenario files (2025: 5.7%, 2026: 5.6%).
Leave the git-tracked `sample*` / `starter*` templates unset (their households are fictional).

---

## Implementation plan (for later coding)

### 1. `src/model.py`

- Add a helper, e.g. `_resolve_current_match_compensation(person, year, simulation_start_year)`:
  `_resolve_current_gross_income(person, ...) × (1 + bonus_pct)`, reading `bonus_percent_of_gross`
  defensively (missing/None → 0.0; bad type → 0.0).
- Use it **only** in the `match_mode == "percent_of_gross"` block of
  `_person_retirement_contribution_breakdown` (currently `gross = _resolve_current_gross_income(...)`, around the
  line `employer_match = max(0.0, gross * matched_pct * match_rate)`).
- Do not change `_project_person_401k_percent` (deferral base stays salary-only, by decision).
- Optional (phase 2): allow `bonus_percent_of_gross` in `_apply_contribution_changes` (ContributionChange overrides).
- Update the module docstring / comments where match assumptions are described.

### 2. Config / UI

| File | Change |
|---|---|
| `admin_app.py` | Add `("bonus_percent_of_gross", float)` to `_PERSON_INCOME_FIELDS` (Income & Contributions tab field map). |
| `templates/setup_panel.html` | Per-person input "Bonus % of Gross" (`id="person1_bonus_percent_of_gross"` etc.), alongside "Contribution % of Gross": render from `grabNum`, percent-scale display, include in the save body (`body[personKey + '_bonus_percent_of_gross'] = parseFloat(...) / 100`), and add to the quick-controls descriptor list near `retirement_contribution_percent` (`{ name: 'bonus_percent_of_gross', type: 'number', label: 'Bonus % of Gross', placeholder: '0.056' }`). |
| `src/definitions_page.py` | Add a definitions entry (`[personX].bonus_percent_of_gross` — "optional; share of gross paid as bonus that counts as match-eligible compensation; default 0"). |
| `src/tables.py` | Add the row to the Scenario Parameters diff (mirror the `gross_income` / `gross_income_annual_increase_percent` rows) — optional but matches the existing pattern. |
| `scenarios/sample.toml` (and sample-couples) | Document the field, commented out, in the annotated person block. |
| 10 gitignored scenario files | `[person1]` → `bonus_percent_of_gross = 0.056` when implemented (not before). |

### 3. Tests

- `tests/test_401k_percent.py`
  - match with `bonus_percent_of_gross = 0.056` equals 5% × gross × 1.056 (2026: $6,878 on $130,266);
  - employee deferral unchanged by the field;
  - field absent → identical to today (regression guard).
- `tests/test_income_contributions_ui.py`
  - the new Setup Panel field round-trips through the save endpoint to `[person1].bonus_percent_of_gross`
    with percent scaling and does not write a value when left blank.
- Full suite must remain green (`248 passed, 1 skipped` baseline at 2026-12-28).

### 4. Docs & delivery

- `docs/activeContext.md` (Current Work entry on implementation), `docs/progress.md` (dated entry).
- `docs/guide` Income & Contributions page if it enumerates the per-person fields.
- `run.py --offline` re-render + deploy, commit + push.

### Acceptance criteria

- With `bonus_percent_of_gross = 0.056`, the 2026 default-scenario sidecar shows employer match
  `$6,878.04` (was `$6,513.30`); 2027 shows ≈ `$7,222` (was `$6,839`); employee deferral columns unchanged.
- Every scenario without the field produces numbers identical to the 2026-12-28 baseline.
- Setup Panel: field visible, saves, reloads, percent scaling correct, blank means no TOML write.
- `run.py --offline` clean; test suite green; change committed and pushed.

---

## Open questions

1. **Deferral base:** should `bonus_percent_of_gross` also raise the employee deferral base? Today, no. If yes, take-home
   needs an offsetting adjustment (the model treats 401(k) contributions as prefunded via
   `annual_take_home_is_net_of_retirement_contributions = true`, so extra deferral would otherwise create saving
   without a cash cost). Deferring that decision.
2. **ContributionChange override:** expose `bonus_percent_of_gross` on `ContributionChange` events (rarely needed —
   bonus is a stable % assumption).
3. **Value to encode:** 2025 = 5.7% of regular pay, 2026 = 5.6%. Use `0.056` as the scenario value and note the source.

---

## Impact note

Match-only change: +$324 (2026), ≈ +$383 (2027), growing with salary — a few hundred dollars a year compounding to
a modest five-figure difference at plan end. Low risk; main caveat is treating the bonus as a fixed % of salary
(an assumption, not a fact).
