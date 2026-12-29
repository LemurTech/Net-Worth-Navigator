# Progress — Net Worth Navigator

All notable shipped changes and decisions are logged here. Newest at top.
Entries belong under a `## YYYY-MM-DD` date header. The `## [Unreleased]` pattern is retired.

## 2026-12-28 (Year-indexed IRS 401(k) limits + age 60–63 catch-up band)

### Fixed

- **401(k) limits were hardcoded to 2025 values for every projection year.** `src/model.py` now uses a year-indexed `_IRS_401K_LIMITS` table — 2025: $23,500 base / $7,500 catch-up / $11,250 super catch-up / $70,000 415(c); 2026: $24,500 / $8,000 / $11,250 / $72,000; 2027: $25,500 / $8,500 / $11,750 / $75,000 — clamping to the latest published year for 2028+. Added `_irs_401k_catchup_amount()` (age 50+ catch-up, larger band at ages 60–63) and made the 415(c) total per-person/year (`limits["total"] + catch-up`, since catch-up is excluded from 415(c)). Removed `_IRS_401K_LIMIT_BASE`, `_IRS_401K_CATCHUP_EXTRA`, `_IRS_401K_TOTAL_LIMIT`.

### Tests

- Updated `tests/test_401k_percent.py` expectations for the year-indexed limits (2026 → $24,500; 2028 → clamped $25,500; 415(c) 2026 → $72,000) and added `test_irs_401k_limit_year_and_age_bands` covering 2025/2026/2027/2028/2035 for a 1967-born person. Full suite: 248 passed, 1 skipped.

### Notes

- Local (gitignored) scenario configs: `annual_401k_employer_match_max_percent` 0.06 → 0.05 (observed employer match is 5.0% of eligible pay with an annual true-up). Git-tracked `sample*` / `starter*` templates left unchanged.
- Re-rendered with `run.py --offline` (all scenarios) and deployed to `/srv/web-projects/finances/`.

## 2026-08-27 (Raw TOML social security paste lost on Save)

### Fixed

- **Raw-pasted `social_security_benefits` was silently deleted on Save.** `saveEverything()` posted `api/save-social-security` on every Save with each person's SS benefit-row form data; when the rows were empty (a table pasted into Raw TOML was new, so the form had nothing to load), the server's whole-table-replace popped the `social_security_benefits` table — the quick-controls step had written the paste, then the SS step deleted it, and the textarea refresh made it look like it never saved. The Setup Panel now tracks per-person SS form dirtiness (`ssFormDirty` / `markSsFormDirty`, wired to row add/remove and age/amount edits) and submits a person's SS data only when their form was actually touched, skipping the SS request entirely when neither person was. Server untouched: an absent person key already leaves the table alone. Clearing every row in the form still removes the table.

### Tests

- Added 3 tests to `tests/test_social_security_ui.py`: absent person key leaves an existing table untouched; a person2-only payload leaves person1's table intact; Setup Panel template asserts the dirty-tracking wiring. Full suite 241 passed, 1 skipped.

## 2026-08-11 (CI test-gate hermiticity fix)

### Fixed

- **Setup Panel UI tests now resolve every scenario lookup to a temp file.** Tests in `test_advanced_settings_ui`, `test_income_contributions_ui`, `test_liabilities_crud_ui`, `test_social_security_ui`, and `test_simulation_montecarlo_ui` patched only `_config_path`, leaving the read-only guard and backup-dir lookups to resolve the *default* scenario — which in CI (no personal scenarios in the checkout) is a bundled sample, so guarded endpoints returned 403/`ok: false` and the CI test gate failed on the v2.0.0 main push. Fixed by patching `_current_scenario` (the single resolution choke point) via a shared `_patch_scenario()` helper. Verified hermetic: full suite 238 passed, 1 skipped with personal scenarios absent (CI-like) and present (local).

## 2026-08-10 (Migrate script --strip-comments fixes)

### Fixed

- **`--strip-comments` now skips bundled scenario files.** The flag is for the user's own production files only: any scenario whose name starts with `sample` or `starter` is reported as `SKIP ... (bundled scenario - comments preserved)` and left untouched (samples carry up to ~300 documentation lines; templates are shipped as-is).
- **The action report now reflects comment stripping.** Previously a run that stripped comments reported "0 action(s)" because the strip work was never counted. The script now reports per-file `comments stripped` (or `formatting normalized` when only formatting changed) and the summary counts those — including in `--dry-run`, which shows what would happen without writing.
- **Windows-safe output.** Replaced `→` with ASCII `->` in script messages (Unicode in `print()` can crash on Windows consoles).

### Tests

- Added `tests/test_migrate_v2.py` (5 tests): strip reports + removes, sample skip, starter skip, dry-run reports without writing, clean file claims nothing. Full suite 238 passed, 1 skipped.

## 2026-08-10 (Migration banner + user guide migration steps)

### Added

- **Migration banner in Scenario Setup** — A scenario still using the v1 per-person timeline fields (`retirement_year`, `ss_start_age`, `life_expectancy`) now shows an amber banner at the top of the Setup Panel: "This scenario uses the older v1 format", listing the missing items (for example "Person 1 — Social Security"), with a link to the migration steps in the User Guide. Detection logic was extracted from `GET /api/events` into a shared `_migration_status()` helper (human-facing labels) and surfaced through a new `GET /api/migration-status` endpoint consumed on page load.
- **User Guide: "Migrating Scenarios from v1 to v2"** — New `guides/migrating-to-v2` page: what changed, why migrate, backup-first numbered steps with platform tabs (dry-run → apply → verify), optional `--strip-comments` for production files, and post-migration verification. Sidebar entry added in `astro.config.mjs`. The README's existing "Setup Panel's migration guidance" reference now holds true.

### Tests

- Added `tests/test_migration_banner.py` (10 tests): helper detection (full/partial/none, person2 skipped), endpoint behavior (v1 → flagged, migrated → clean), `/api/events` flag regression, and Setup Panel template assertions (banner markup, CSS, JS init, guide link). Full suite 233 passed, 1 skipped. Live-verified with a scratch v1 scenario: banner visible with the three missing items and the guide link; clean scenarios leave it hidden; no console errors.

### Plan

- `docs/plans/2026-08-10-migrate-banner.md`

## 2026-08-09 (README v2 announcement)

### Added

- **Returning-user announcement** — Added a prominent v2.0 callout near the README opening that highlights the event-driven timeline, expanded six-tab Setup Panel, complete supported UI settings coverage (no normal TOML editing required), legacy migration path, and links to the updated guide/reference.

## 2026-08-09 (User Guide v2 alignment)

### Changed

- **Setup and onboarding guide** — Replaced the obsolete three-tab editor description with the six current tabs: Metadata, Social Security, Income & Contributions, Accounts, Events, and Raw TOML. Added the sample-scenario read-only/clone rule and made the quick-start workflow match those tabs.
- **Events and configuration reference** — Made `Retire`, `SocialSecurity`, and `EndOfPlan` explicitly event-driven; documented live Social Security benefit lookup and `ContributionChange`; removed stale synthesized-event and stored-benefit guidance; and corrected BuyHome financing and Education scope.

### Tests

- Restored locked guide dependencies and built the Astro/Starlight site successfully (29 pages).

## 2026-08-09 (Definitions reference alignment)

### Changed

- **Definitions page** — Aligned the generated glossary with the current six-part Setup Panel and v2 event-driven timeline. Added the Setup Panel map, `csv_import`, household type, Roth ownership, survivor controls, debt-service handling, and `EndOfPlan`; corrected Social Security benefit derivation, retired-field guidance, wage-tax UI availability, BuyHome scope, and Education's household scope.
- **Reference readability** — Rendered inline TOML/event references as code in descriptions and removed the internal author-guidance footer from the public HTML page.

### Tests

- Added regression coverage for the current timeline, derived Social Security behavior, CSV import, and Setup map. Rebuilt all four static demo samples; full suite passed (224 tests).

## 2026-08-09 (Read-only demo Setup polish)

### Changed

- **Demo Setup experience** — Added a clearer static-snapshot orientation panel, local-only interaction cues, and collapsible Advanced sections so the public page better conveys the live product without suggesting it can save changes.
- **Help and events** — Added targeted help for income, contribution routing, cash targets, market assumptions, taxes/RMDs, simulations, Social Security, accounts, liabilities, and event behavior. Event cards now use the live Setup Panel's type-icon vocabulary and richer status treatment.

### Tests

- Extended static-page coverage for the polished notice, advanced disclosures, and event icons. Rebuilt all sample pages; full suite passed (224 tests).

## 2026-08-09 (Read-only demo Setup alignment)

### Changed

- **Static Scenario Setup** — Replaced the three-tab demo facsimile with the live panel's six-tab information architecture. The generated public pages now expose Metadata, Social Security, Income & Contributions, Accounts, Events, and Raw TOML, while retaining a clear no-write/no-API contract.
- **Demo configuration coverage** — Added static display of advanced withdrawal/spending/tax/RMD/simulation settings; Social Security benefit tables; person-specific pay, contribution, employer-match, routing, and ownership settings; synthetic balances/properties/liabilities; and all event properties. Retirement, claiming, and plan-boundary values are derived from v2 timeline events.

### Tests

- Added static-page generator coverage for the complete tab surface, representative sample values, and the absence of API calls and mutation controls. Verified a real four-sample preview build; full suite passed (224 tests).

## 2026-08-09 (Isolated demo builds)

### Changed

- **Demo builder** — `scripts/build_demo.py` now renders sample scenarios into an isolated work directory, copies only sample artifacts into a selected static output directory, and no longer deletes or rewrites normal `output/scenarios` content. Added `--output-dir` and `--work-dir` for branch-local preview builds, plus Windows virtual-environment Python selection and UTF-8 sample-TOML reading.
- **Renderer** — `run.py` accepts `--output-root` for isolated artifacts and `--no-deploy` for static-build use; ordinary runs retain their existing default output and deployment behavior.
- **GitHub Pages and docs** — The Pages workflow invokes the explicit isolated build path. README documents serving an unmerged branch's demo locally with Python's HTTP server.

### Tests

- Added isolation coverage for `scenario_output_dir` and the demo-build subprocess/copy contract. Verified a real four-sample local build without changing the normal scenario manifest; full suite passed (223 tests).

## 2026-08-09 (Sample scenario write protection)

### Fixed

- **Income & Contributions and Social Security** — Added clear above/below dividers for each person's section in couple households and normalized percentage input display to suppress binary floating-point artifacts (for example, `0.035` now shows as `3.5`, not `3.5000000000000004`).
- **Projection table headers** — Removed the scroll-offset solid shadow behind the pinned first header cell. It rendered as a dark rectangular artifact that moved across the header row during horizontal table scrolling.

### Changed

- **Projection subtitle** — Replaced the Monarch-specific balance reference with data-source-neutral wording, so live, synthetic, and imported scenarios are all described accurately.
- **Single-professional sample timeline** — Expanded `sample.toml` with post-mortgage property tax and homeowners-insurance expenses, staged Medicare-era health coverage, and a bounded parent-care/death sequence that includes estate costs and a tax-free small inheritance.
- **Couples sample timeline** — Expanded `sample-couples.toml` with post-mortgage property tax and homeowners-insurance expenses, staged joint and survivor health coverage, and a bounded parent-care/death sequence that includes estate costs and a tax-free small inheritance.

### Fixed

- **Setup Panel sample scenarios** — Scenarios with slugs beginning `sample` are now read-only. Save attempts produce one toast explaining that the scenario must be cloned before editing; server-side guards reject every TOML write endpoint, raw-TOML save/render action, rename, delete, and default-scenario change with HTTP 403.
- **Regression coverage** — Added editor tests for direct write attempts against `sample-a` and case-insensitive sample detection.
- **Single-person Setup Panel saves** — Person 2 form values no longer leak from hidden controls into single-person TOML. Quick-controls and Social Security writes now omit/ignore Person 2 and preserve an absent `[person2]` table; new regression tests cover both endpoints.
- **Roth ownership share controls** — Added help text explaining that `personX.roth_share` is a fallback for pooled/unnamed Roth ownership and is overridden by account-level owner metadata.
- **Percent-of-gross contribution controls** — Added in-context explanations for gross-income growth, the starting rate, and annual percentage-point contribution-rate increases.
- **Cash targets** — Added phase guidance with standard help-text spacing and made the survivor target couple-only in the Setup Panel; single-person saves now ignore the survivor target server-side as well.
- **Social Security** — Made Survivor Claiming Age couple-only in the Setup Panel and ignored it on single-person saves.
- **Sample rendering** — Allowed bundled sample scenarios to rebuild projection output without saving editor content or creating backups; configuration write protection remains in place.

## 2026-08-08 (Social Security live benefit derivation + dead-code cleanup)

**Branch:** `dev` (not yet merged to main)

### Added

- **`resolve_social_security_monthly_benefit()`** in `model.py` — resolves a SocialSecurity event's benefit live from `[personX].social_security_benefits` on every read (age from event `age` → `ss_start_age` → `year - birth_year`), instead of trusting a stored `monthly_benefit` snapshot. Raises `ValueError` if unresolvable.
- **`validate_scenario()`** now checks every enabled `SocialSecurity` event resolves to a benefit, catching incomplete tables in hand-edited TOML before a run.
- **`tests/test_social_security_resolution.py`** — 15 new tests covering the resolver, live derivation through `run_projection`, and the new validation checks.

### Changed

- `_person_income_components()` and `_planned_social_security_monthly_benefit()` call the new resolver instead of reading `event["monthly_benefit"]` directly.
- `admin_app.py`'s add/update-event no longer persists `monthly_benefit`; `GET /api/events` resolves it live for display instead of echoing a stale stored value.
- `tables.py` / `demo_setup_page.py` read SS start age from the person's `SocialSecurity` event (v2) with a fallback to legacy `ss_start_age` (v1), instead of only ever reading the legacy field.
- Fixed two `test_tax_model.py` fixtures that relied on the old stored-value behavior.
- Docs updated: `systemPatterns.md`, `survivor-phase-modeling.md`, the social-security guide, `definitions_page.py`.

### Removed — dead code from the v2.0 event-driven timeline refactor

`resolve_runtime_config()` stopped calling the person-settings synthesis path on 2026-08-07, leaving it unreachable. Deleted outright:

- `_resolve_retirement_events()`, `_synthesize_retire_event()`
- `_resolve_social_security_events()`, `_synthesize_social_security_event()`
- `_person_event_age()` (never wired in; its year→age fallback was also buggy)
- `_person_event_initial()`, `_person_end_of_plan_year()`, `_person_event_is_posthumous()` — orphaned helpers used only by the functions above

Full test suite still 143/143 passing (excluding one pre-existing, unrelated `pytest`-dependency gap in `test_401k_percent.py`).

### Plan

- `docs/plans/2026-08-08-social-security-live-benefit-derivation.md`

## 2026-08-07 (v2.0 — Event-driven timeline + Phase 3c edit/delete/sort)

**Branch:** `dev` (not yet merged to main)

### Added — v2.0 Architecture

- **Event-driven timeline** — `retirement_year`, `ss_start_age`, and `life_expectancy` moved from `[personX]` config into `[[events]]` blocks. Three new helpers: `_person_event_year()`, `_person_event_age()`. Income zeroing, NewJob guard, validation, and Gantt chart now read events instead of person config.
- **Age-entry forms** — Retire, SocialSecurity, and EndOfPlan event forms accept an Age field. Server computes `year = birth_year + age` from `person.dob`.
- **SS benefit auto-lookup** — SocialSecurity form sends an age; server looks up `monthly_benefit` from `person.social_security_benefits[age]`. No manual benefit entry needed.
- **`scripts/migrate_v2.py`** — Migrates scenario TOML files from v1 person fields to v2 event blocks. Dry-run support. Idempotent.
- **Migration detection** — `GET /api/events` returns `migration_needed: true` when v1 fields exist without corresponding events.

### Added — Phase 3c

- **Sort dropdown** — "Chronological" (by year) and "By Type" modes. Disabled events always to bottom. `localStorage` persistence.
- **Edit event** — Edit button on each card opens pre-populated form. Age-entry types compute `age = year - birth_year` from API-provided `birth_years`. `POST /api/update-event` with validation + age→year computation.
- **Delete event** — × button with `confirm()` dialog. `POST /api/delete-event` with tomlkit backup.
- **`birth_years` in API response** — `GET /api/events` includes per-person birth years for edit-form age computation.

### Changed

- **Model** — `_person_event_year()` and `_person_event_age()` helpers added. `_person_income_components()` reads Retire event instead of `person.retirement_year`. `_sync_end_of_plan_years()` supports `age` field. Synthesis functions removed from `resolve_runtime_config()` pipeline. Validation re-pointed to events.
- **Setup Panel** — Retires-year input + age slider removed from People section. Retirement fields removed from `_QUICK_CONTROL_MAP` and `collectQuickControls()`. Event forms for three types use Age. Checkbox labels fixed (inline, no duplicate). SYSTEM badges removed.
- **API** — `GET /api/events` returns flat optional fields for edit form population. `POST /api/add-event` computes year from age with SS benefit lookup. `POST /api/update-event` and `POST /api/delete-event` added.
- **Favicon** — Setup Panel now uses same bar-chart favicon as projection page.

### Migration

- 13 scenario files migrated (6 tracked + 7 personal). 55 events created from person fields.

### Tests

- 161 passed, 1 skipped. 7 tests updated for v2 event pass-through behavior. 2 withdrawal policy tests updated for event-based retirement checks.

### Fixes (continued 2026-08-07)

- **Validation:** `retirement_year` and `life_expectancy` removed from `required_person_fields` in `validate_scenario()`. Contribution processing (`_compute_contribution_breakdown`) updated to use event-based retirement check with `_person_event_year()` plus `person.get()` fallback.
- **TOML cleanup pipeline:** `scripts/migrate_v2.py --strip-comments` for production files. `_rewrite_events_section()` strips all `#` lines from header and events when the flag is set. `_normalize_toml_blank_lines()` adds blank lines between ALL TOML sections. `scripts/clean_toml.py` strips decorative section headers. `scripts/fix_data_source.py` repositions the data_source section.
- **Release notes:** Breaking change warning in `docs/plans/2026-08-07-v2-event-driven-timeline.md` documents comment-stripping, migration instructions, and backup safety net.

### Plans

- `docs/plans/2026-08-06-event-management-setup-panel.md` — 4-phase event management plan
- `docs/plans/2026-08-07-v2-event-driven-timeline.md` — v2.0 architectural shift design

## 2026-08-07 (Phase 3a — Events Tab in Setup Panel)

**Branch:** `dev` (not yet merged to main)

### Added

- **Events tab in Setup Panel** — 4th tab between Accounts and Raw TOML. Lazy-loads event data from `GET /api/events` and renders each `[[events]]` block as a summary card with type icon (💸💰🏠 etc.), label, year range, amount, and recurring info.
- **Enable/disable toggle per event** — Each card has an On/Off checkbox. Calls `POST /api/toggle-event` to flip `enabled` in the TOML file via tomlkit, updates the raw TOML textarea, and applies disabled opacity styling. Optimistic UI with rollback on failure.
- **`GET /api/events` endpoint** — Parses scenario TOML via tomlkit and returns all `[[events]]` blocks as JSON with type, label, year, amount, person, recurring controls. Handles both `year` and `start_year` anchor fields.
- **`POST /api/toggle-event` endpoint** — Accepts `{index, enabled}`, reads TOML via tomlkit, flips the event's `enabled` flag, writes via `_backup_and_write_toml()`, returns updated `toml_content`.
- **Event card CSS** — Dark-themed cards with type icon, body, and toggle switch. `.disabled` class reduces opacity. Uses existing design tokens.
- **Comprehensive plan** — `docs/plans/2026-08-06-event-management-setup-panel.md` covering all 4 phases with file lists, API specs, risk catalog, and testing strategy.

### Changed

- **`admin_app.py`** — +78 lines: two new API endpoints added after `api_save_quick_controls`.
- **`templates/setup_panel.html`** — +155 lines: tab button, tab-content div, event card CSS, JS for lazy load, card rendering, toggle with optimistic UI.

### Verified

- `GET /api/events?scenario=sample` returns 11 parsed events with correct types, amounts, years
- `POST /api/toggle-event` correctly flips `enabled` both ways (tested on sample scenario)
- HTML assertions pass: tab button, CSS rules, JS functions all present in rendered page
- admin_app.py passes Python compile check

### Next

- Phase 3b: Add Event form (type selector + type-specific fields → `POST /api/add-event`)

## 2026-07-15 (v1.8.0 — Real-dollar JS toggle, Phase 2)

**Branch:** `feat/real-dollar-toggle` (18 commits, not yet merged to main)

### Added

- **Real-dollar JS toggle** — When `[simulation].real_dollar_basis = true`, a segmented pill (`💰 Real | 📊 Nominal`) appears in the value-basis badge bar. Toggling switches all monetary values (charts, KPI, tables, summaries) between inflation-adjusted and nominal dollars without re-rendering.
- **`nominal_yearly_df` on `ProjectionResult`** — Captures pre-deflation DataFrame in both deterministic and stochastic paths. Stored alongside the deflated `yearly_df`.
- **Lazy chart initialization pattern** — Main chart stores nominal figure as JSON (`fig.to_plotly_json()`); subsidiary charts strip and store `Plotly.newPlot()` scripts as JS string variables. All nominal charts created via `Plotly.newPlot()` or `eval()` on first toggle to avoid Plotly's `display:none` 0×0 initialization bug.
- **`data-nominal` table cell attributes** — `_fmt()` and `_data_row()` extended with optional `nominal_val`. All 5 table builders accept `nominal_df` and pass nominal values through. Toggle JS swaps `innerHTML` ↔ `data-nominal`.
- **Dual KPI spans** — Monetary KPI values wrapped in `<span class='nwn-view-real'>/<span class='nwn-view-nominal'>` pairs.
- **Dual summary values** — Cash reserve minimum cash and tax cumulative totals use dual spans.
- **Zoom clamping on both charts** — `_addZoomClamp()` attached to both `#nwn-chart` and `#nwn-chart-nominal`. Zoom preset buttons use `_visibleNwnChartId()` to target the active chart. X-axis range synced on toggle.
- **localStorage persistence** — User's mode preference (`nwn-value-basis`) survives page reloads.

### Changed

- **`build_chart()`** — Wires `nominal_df` to KPI, all table builders, and subsidiary chart wrappers. Dual-view rendering for portfolio, liabilities, and cash reserve applied at the call site via wrapper divs.
- **`build_tax_table()`** — Accepts `nominal_df`; cumulative summary uses dual currency values.
- **`_build_cash_reserve_summary()`** — Accepts `nominal_df`; minimum cash values use dual spans.
- **Value-basis badge** — Replaced static server-rendered badge with interactive flex row containing dual-span description text and segmented pill toggle.

### Fixed

- **Chart compression in nominal mode** — `Plotly.Plots.resize()` with `requestAnimationFrame` after toggle.
- **No initial pill highlight** — `applyMode()` now always runs on load, setting body class.
- **Zoom empty-space beyond data** — Clamping added to nominal chart.
- **ScrollHeight +498px regression** — Hidden nominal chart wrapper uses zero-size positioning; lazy init avoids Plotly inline script overhead.

### Decisions

- **Lazy init over `display:none` render** — Plotly charts initialized inside `display:none` containers get 0×0 dimensions and cannot recover via `resize()` or `react()`. Only `newPlot()` with proper container dimensions produces correct SVGs. Adopted 2026-07-15.
- **Script extraction for subsidiary charts** — Extracting `Plotly.newPlot()` calls from `fig.to_html()` output and `eval()`'ing them is less clean than JSON serialization but avoids refactoring 200+ line chart-builder functions. Accepted as pragmatic trade-off. 2026-07-15.
- **CSS body-class visibility over JS iteration** — `body.nwn-nominal .nwn-view-real { display: none }` handles all element visibility in one cascade. Only table cell `innerHTML` swap needs JS. Adopted 2026-07-15.

## 2026-07-15 (v1.6.0–v1.7.0 — Starlight User Guide restoration + Docker sample + Monarch MCP mounts)

### Added

- **Social Security Benefits page** (`key-concepts/social-security.mdx`) in Starlight guide — SSA.gov walkthrough, age 62–70 benefit entry syntax, model semantics, what the model does NOT do
- **Sample `docker-compose.yml`** at repo root — nginx + config-editor services with commented-out Monarch MCP mounts and platform-specific Linux/Windows instructions
- **Sample `nginx-default.conf`** — companion nginx config for the Docker setup, proxies `/api` and `/setup` to config-editor container
- **Docker "All-in-One" section** in `home-server.mdx` with Monarch Money in Docker subsection
- **ImagePreview lightbox** component (`src/components/ImagePreview.astro`) recreated and wired into 6 guide pages

### Changed

- **Massive Starlight guide restoration** — all 28 content pages audited and repaired after the nested `docs/guide/` repo was accidentally deleted and source was reconstructed from live rendered HTML:
  - 139 malformed headings fixed across 22 files (Starlight screen-reader "Section titled …" text concatenated into markdown)
  - 5 files with injected `<starlight-tabs>` JS code blocks rewritten using proper MDX `<Tabs>/<TabItem>` components
  - 4 broken image references repaired (missing `](path)` portion)
  - 15+ flat key-value lists converted to proper Markdown tables across 10 pages
  - `index.mdx` restored from Starlight default template to real NWN landing page
  - `projection.mdx` reconstructed from 7 lines to full content with KPI strip, chart controls, tabbed panels, and more
  - `render-modes.mdx` expanded from Deterministic-only to full Historical + Monte Carlo + Success Metrics + Configuration
  - 23 guide images recovered from gh-pages branch into `docs/guide/public/`
  - NWN favicon restored (chart sparkline SVG replaces Starlight default compass)
  - 2 dead Starlight default `example.md` pages removed
- **Content improvements across the guide:**
  - `installation.mdx`: "Get the Code" rewritten with directory guidance, Git clone + ZIP download paths, platform-specific `cd` targets, expanded Linux tab content
  - `home-server.mdx`: platform-specific Python server commands, IP-finding instructions for all three platforms
  - `monarch-money.mdx`: "Automating Updates" expanded from 2 bullets to full platform tabs with actual cron syntax and 10-step Windows Task Scheduler walkthrough; "Option 2 … fallback" → "alternative"
  - `quick-start.mdx`: list indentation fixed under Web UI section
  - `license.mdx`: section ordering (Security first, License last)
- **Monarch MCP detection** (`admin_app.py`, `src/monarch_bridge.py`): error messages now mention `MONARCH_MCP_PATH` env var with platform-specific examples
- **Docker Compose** (`/opt/hal-pages/docker-compose.yml`): added mounts for `/opt/monarch-mcp-server` (ro), `/root/.local/share/uv` (ro), `/root/.monarch-mcp-server` (token)

### Fixed

- **"Refresh from Monarch" returning 503** — `nwn-config-editor` Docker container couldn't reach Monarch MCP server. Fixed by adding bind mounts to docker-compose.
- **Guide heading corruption** — 139 instances of `## HeadingSection titled "Heading"` fixed across 22 .mdx files
- **JS-injected code blocks** — `<starlight-tabs>` component JS removed from 5 .mdx files
- **Broken image references** — 4 missing `](path)` closures on image markdown
- **15+ broken tables** converted to proper Markdown across CSV Import, Manual Entry, Event Types, Comparing Scenarios, Understanding Monte Carlo, Troubleshooting, Setup Panel, Project Structure, What Is a Scenario, and Updating pages

## 2026-07-15 (v1.6.1 — Landing page restoration)

### Fixed

- **index.mdx was the default Starlight template** — "Welcome to Starlight" instead of "Welcome to Net Worth Navigator." Recovered original content from historic gh-pages commit `7a108fdc`.

## 2026-07-13 (v1.4.4 — Real-dollar inflation-adjusted display, Phase 1)

**Branch:** `feature/real-dollar-display` (not yet merged to main)

### Added

- **`[simulation].real_dollar_basis` config field** — When `true`, all chart and table monetary values are deflated to start-year purchasing power using the configured inflation rate. Default is `false` (nominal display).
- **`_apply_real_dollar_basis()` in `model.py`** — Applies cumulative deflation `(1+inflation)^{-(year-start)}` to 76 whitelisted monetary columns plus liability-balance and percentile-suffixed columns via pattern matching. Non-monetary columns (ratios, tax rates, flags, enum strings) are left untouched.
- **Definitions page entry** — Documented at `[simulation].real_dollar_basis` on the shared definitions page.
- **Sample scenario documentation** — Commented example in all sample TOML files.

### Changed

- **Deterministic and stochastic render paths** — Both now apply deflation after the yearly model runs, before summary computation and chart generation. All downstream consumers (charts, tables, KPI strip, sidecar CSVs, simulation summary) automatically render in the configured basis.

### Technical

- Deflation is applied per-run-frame in stochastic modes before median/band/outcome computation, so all summary statistics (terminal values, percentiles, success rates) are in real-dollar terms.
- Zero overhead when `real_dollar_basis = false` (the default) — the deflation pass is skipped entirely.
- 147 existing tests pass; 6 pre-existing failures unchanged.

### Plans

- **Phase 2:** Client-side JS toggle to switch nominal/real-dollar views in the same rendered page. This would embed both datasets in the HTML and let the user toggle without re-rendering.

## 2026-07-14 (v1.5.0 — Real-dollar inflation-adjusted display, Phase 1)

**Branch:** `feature/real-dollar-display` → merged to main

### Added

- **`[simulation].real_dollar_basis` config field** — When `true`, all chart and table monetary values are deflated to start-year purchasing power using the configured inflation rate. Default is `false` (nominal display).
- **`_apply_real_dollar_basis()` in `model.py`** — Applies cumulative deflation `(1+inflation)^{-(year-start)}` to 76 whitelisted monetary columns plus liability-balance and percentile-suffixed columns via pattern matching. Non-monetary columns (ratios, tax rates, flags, enum strings) are left untouched.
- **Real-dollar indicators** — Chart subtitle shows "(in YYYY dollars)" and page shows a value-basis note when mode is active. No indicators in nominal mode (clean default).
- **Definitions page entry** — Documented at `[simulation].real_dollar_basis` on the shared definitions page.
- **Sample scenario default** — All four sample scenarios set `real_dollar_basis = true` by default.

### Fixed

- **Raw TOML edits lost on Save** — `saveEverything()` only collected form-field data. The server returned correct `toml_content` in the response but skipped the file write when no form fields had changed, even when `_raw_toml_content` was provided. Server now always persists when raw content is present.
- **Browser caching of setup page** — Cache-control headers were set on the injected `Response` parameter but lost because the function returned a different `TemplateResponse` object. Fixed by setting headers on the `TemplateResponse` before returning.
- **HTML entity corruption in raw TOML** — `{{ content }}` in Jinja2 auto-escaped `&` to `&amp;`, which broke tomlkit parsing when the content was sent back. Fixed with `{{ content | safe }}`.
- **Bind mount propagation delay** — Docker volume writes weren't immediately visible from the host. Added `os.fsync()` after every scenario file write in both `_backup_and_write_toml()` and `_backup_and_write()`.
- **Tab row vertical scrollbar** — `overflow-x: auto` on `.tabs` forced `overflow-y: auto`. Added `overflow-y: hidden`.

### Changed

- **Deterministic and stochastic render paths** — Both now apply deflation after the yearly model runs, before summary computation and chart generation. All downstream consumers (charts, tables, KPI strip, sidecar CSVs, simulation summary) automatically render in the configured basis.
- **Personal scenarios** — All personal scenario TOML files updated with `real_dollar_basis = true`.

### Documentation

- **Starlight Config Reference** — Added `real_dollar_basis` to the `[simulation]` TOML example with a description paragraph.
- **Starlight FAQ** — Replaced the "Current limitation: nominal only" note with a description of the new real-dollar display feature.

### Plans

- **Phase 2:** Client-side JS toggle to switch nominal/real-dollar views in the same rendered page (both datasets embedded).
- **Demo deploy:** Before next gh-pages deploy, re-render only sample scenarios and filter personal scenarios from the manifest.

### Technical

- Deflation is applied per-run-frame in stochastic modes before median/band/outcome computation, so all summary statistics (terminal values, percentiles, success rates) are in real-dollar terms.
- Zero overhead when `real_dollar_basis = false` (the default) — the deflation pass is skipped entirely.
- 147 existing tests pass; 6 pre-existing failures unchanged.

## 2026-07-14 — Starlight source restoration + gh-pages cleanup

### Fixed

- **Starlight source lost during gh-pages deploy** — `docs/guide/` was a nested git repo with no remote. When the working tree was cleaned out during a `gh-pages` branch swap, all `.mdx` source files were deleted. Recovered by extracting content from the live gh-pages HTML output and reconstructing all 30 content pages. `docs/guide/.git` removed; files now tracked directly by the main NWN repo.
- **Welcome page demo link** — The `/getting-started/` landing page said "Jump straight to the live demo" but the link pointed to the Guide home page instead of `https://lemurtech.github.io/Net-Worth-Navigator/demo/projection.html`. Fixed by creating a proper `getting-started/index.mdx` source page.

### Changed

- **Starlight source now in main repo** — `docs/guide/` is no longer a standalone git repo. All source files (content, config, assets) are committed to `main` and pushed to GitHub. Future gh-pages deploys should use `git worktree add` from `main` after building.
- **`astro.config.mjs` restored** — Full sidebar configuration with all sections, correct `base` path for GitHub Pages, edit links, and social link.

## 2026-07-12 (v1.4.2 — Shell page JS syntax error fix)

### Fixed

- **Shell page SyntaxError at line 602** — The no-mode guard message string used `\"` inside a Python f-string (`f"""..."""`), where `\"` is consumed as a Python quote escape, producing bare `""` in the JS output instead of the intended `\"`. This caused `SyntaxError: Unexpected string` at line 602, preventing the entire script from executing — the `fetch()` for the scenario manifest never ran, leaving the page stuck at "Reading scenario manifest…". Replaced outer JS quotes with single quotes to avoid the escaping issue entirely.

## 2026-07-12 (v1.4.1 — Shell iframe recursion fix for missing scenario modes)

### Fixed

- **Shell page iframe recursion** — When `scenarios/index.json` contained scenarios with zero rendered modes (e.g., after an incomplete deploy), `projectionUrlFor()` returned `"#"` as a fallback. Setting `frame.src = "#"` loaded the shell page inside its own iframe, creating infinite iframe nesting and filling the browser with scrollbars. Changed fallback to `""` (empty string — safe, no load).
- **No-mode guard added** — `activateScenario()` now checks whether the selected scenario has any rendered mode entries. If none exist, it shows an actionable empty-state message ("No projection available — use Save + Re-render") with a link to the editor, instead of silently loading a bad URL.

## 2026-07-10 (v1.4.0 — Start-year auto-alignment with balance data as-of date)

### Added

- **Auto-clamp start_year at render time** — If balance data has a known as-of date newer than the configured `start_year`, the projection start is automatically shifted forward to match the data's year. Covers all three data source paths:
  - **Manual entry**: today's date is recorded when balances are entered
  - **CSV import**: `last_import` date from the upload timestamp
  - **Monarch live/cache**: fetch date (live) or `cache_timestamp` (offline)
  - **Synthetic mode**: no `data_as_of` — no clamp (opt-in by design)
- **Event scan on clamp** — Lists enabled events that fall before the clamped start year in the CLI/console warning message.
- **`last_csv_data_date()` helper** in `csv_importer.py` — returns the latest date across all CSV entries, zero-tuple-impact on existing callers.
- **`clamped_start_year` field** on `ProjectionResult` — downstream consumers can read whether a clamp occurred and to what year.
- **Yellow clamp notice CSS** in render overlay — fires when `job.detail` contains the clamp message.
- **`[simulation].clamp_start_year`** config option (default `true`) — undocumented in user-facing README; exists as a safety valve. Flagged in Memory Bank as a streamlining candidate.

### Fixed

- **`load_cache()` timestamp key** — wrongly read `"timestamp"` instead of `"cache_timestamp"` (with `"generated_at"` fallback).

### Changed

- **README callouts** — All three "How balance updates work" sections (Manual Entry, CSV Import, Monarch) rewritten to describe the auto-clamp behavior instead of telling users to manually keep `start_year` aligned.
- **Definitions page** — Added `[simulation].clamp_start_year` entry.

## 2026-07-10 (v1.3.1 — Setup Panel clone/delete fixes, nightly backup, git hooks)

### Added

- **Nightly scenario backup** — Cron job (`4d0e4e6f1a35`) backs up gitignored personal .toml files to `/home/lemurtech/.nwn-backups/` every midnight with 30-day rolling retention.
- **Git hooks** — `post-checkout` warns if personal scenarios go missing; `pre-rebase` + `post-rewrite` auto-snapshot and restore; `pre-commit` blocks committing personal scenarios.

### Fixed

- **Clone via Setup Panel silently failed** — `initCloneScenario()` sent `FormData` (multipart) but backend `_parse_form()` only decodes URL-encoded form bodies. Form fields were lost; redirect showed "scenarios/ directory is empty". Switched to `URLSearchParams` with correct `Content-Type`.
- **Clone Monarch warning false positive** — `_accountsData.source_mode` only populated after Accounts tab load. Now parses `data_source.mode` directly from TOML textarea content.
- **Clone auto-render delay** — Removed `_render_projection_offline()` from clone flow. Instant clone; render on demand.
- **Delete modal stuck** — Replaced `_render_projection_offline(None)` (re-projects all scenarios) with lightweight shell rebuild (`write_scenarios_index` + shell builders).

### Changed

- **Scenario file safeguards** — Both nightly backups and git hooks now protect personal (gitignored) scenario files from accidental destruction during git operations.

### Added

- **Full projection shell on gh-pages** — `projection.html` shell page with all 4 sample scenarios (sample, sample-couples, sample-a, sample-b) × 3 render modes (deterministic, historical, monte_carlo). Landing page CTA updated to launch the shell.
- **Definitions page** — `definitions.html` rebuilt with Pages-appropriate URLs.
- **Compare page** — `compare.html` included for side-by-side scenario comparison.

### Changed

- **Landing page** — Demo link now points to `./projection.html?scenario=sample` instead of the deterministic-only sample page.

## 2026-07-08 (v1.3.0 — README rewrite, sample projection, GitHub Pages)

### Added

- **Pre-rendered sample projection** — `docs/samples/sample-projection.html` committed. Viewable in-repo or via GitHub Pages at `https://lemurtech.github.io/Net-Worth-Navigator/docs/samples/sample-projection.html`.
- **GitHub Pages branch** — orphan `gh-pages` branch with `index.html` landing page (dark card with badges, demo link, repo links) and `docs/samples/sample-projection.html`. Serves from branch root.
- **README banner image** — projection chart screenshot (`docs/assets/projection-chart.png`) below badge row.

### Changed

- **README badges** — Replaced CI and Docs shields (no pipeline/docs site) with last-commit and GPL license badges.
- **"How It Started"** — Rewritten with personal backstory.
- **README Option A** — Added pre-rendered sample link as the quickest intro (no setup). Renumbered B→B, C→C.
- **Donation link** — Buy Me a Coffee placeholder replaced with live `buymeacoffee.com/lemurtech` link.

### Fixed

- **Sample projection link** — Changed from raw.githubusercontent.com (serves as plain text) to GitHub Pages URL.

### Decisions

- **gh-pages branch** — Public sample content served from an orphan branch, separate from main's `docs/` (Memory Bank stays private within main). Adopted 2026-07-08.

## 2026-07-07 (v1.3.0 — Windows Unicode fix + Accounts tab loading)

### Fixed

- **Windows UnicodeEncodeError on scenario render** — Non-ASCII characters (`→`, `–`, `❌`, `—`, `─`) in `print()` calls and validation error strings replaced with ASCII-safe equivalents (`=>`, `-`, `ERROR`, `--`). Python on Windows (cp1252 code page) cannot encode these characters, crashing `run.py` before the render completes. Files: `run.py` (8 sites), `src/monarch_bridge.py` (2 sites), `src/model.py` (1 site).
- **Accounts tab fields empty for Manual Entry scenarios** — `loadSyntheticTab()` was never called when the Accounts tab was first clicked for a synthetic-mode scenario. Only the radio-change handler triggered it, but no `change` event fires on initial page load. Added `loadSyntheticTab()` call in `initAccountsTab()` after `applyAccountsTabModeState()`.

### Commits

- `ed26b23` — fix: replace non-ASCII print characters with ASCII-safe equivalents
- `232cc5b` — chore: README badges, sample-couples household_type, remove plan file from .hermes

## 2026-07-06 (v1.2.1 — Render error overlay improvements + Household Type selector)

### Added

- **Household Type radio** in Metadata tab — Single/Couple selector. Person 2 name/birth/retirement fields are hidden when Single is selected. `[scenario].household_type` written to TOML via save-quick-controls.
- **Failed-scenario metadata** in render-all jobs — `failed_scenarios` array (`{slug, name, error}`) exposed via job payload, listing which scenarios failed and why.

### Changed

- **Render error overlay** — Now shows actual stderr/stdout output in a scrollable `<pre>` block when a render fails. Spinner is hidden on failure. Card width increased from 560px to 620px to prevent `====` separator line wrapping.
- **Dismiss button** — Replaced inline `onclick` attribute with a pre-existing DOM button wired via `addEventListener` for reliable dismissal.
- **Render-all error reporting** — `details` field now only includes failed scenarios' stderr (not all scenarios), clearly labeled per scenario. `status_message` names the failed scenarios, e.g. "Rendered 8 scenarios, 2 failed: Comfortable Plan, Restrictive Plan".
- **`validate_scenario()` in `model.py`** — Skips person2 validation when `household_type = "single"`, preventing false required-field errors for single-person scenarios that still have a `[person2]` section.
- **`_QUICK_CONTROL_MAP`** — Added `household_type` → `scenario.household_type`.

### Fixed

- Spinner remained spinning on render failure — now hidden via `.render-card.failed .spinner` CSS class.
- Dismiss button in render overlay was non-functional — replaced `innerHTML` inline onclick with pre-rendered button + `addEventListener`.
- Long `====` lines in validation error output wrapped awkwardly in 560px card — widened to 620px.

## 2026-07-06 (v1.2.0 — CSV account import)

### Added

- **`src/csv_importer.py`** — New module with `parse_csv()` (Monarch-format CSV parsing),
  `merge_accounts()` (incremental update with new/updated/removed detection), and
  `build_csv_starting_inputs()` (builds the same 6-tuple as `_synthetic_inputs_from_config()`
  by reusing `monarch_bridge` classification functions via a virtual raw-account list).
- **3 API endpoints** in `admin_app.py`: `GET /api/csv-source` (current CSV source +
  per-account status), `POST /api/csv-upload` (multipart CSV upload with merge preview),
  `POST /api/save-csv-source` (writes `[csv_source]` + `[accounts]` + sets
  `data_source.mode="csv_import"`).
- **Setup Panel UI for CSV import** — Source selector (Monarch Money), file upload,
  preview table with inline category/owner dropdowns, merge diff summary, Import & Save.
- **24 tests** in `tests/test_csv_importer.py` covering parsing, merging, and
  build-inputs integration.

### Changed

- **Setup Panel refactored** from two-row layout (Quick Controls above + tabs below)
  into a single tabbed interface: **Metadata** | **Accounts** | **Raw TOML**.
  - Metadata tab: name, description, people, cash targets, assumptions, withdrawal/surplus
    priorities (formerly the Quick Controls panel).
  - Accounts tab: Data Source selector (Monarch / Manual entry / CSV import) with
    contextual content — Monarch accounts table, CSV upload+preview, or synthetic inputs.
  - Raw TOML tab: textarea (unchanged).
  - Global action bar below tabs: Save | Render | Render All | New Template.
  - Save auto-saves metadata + accounts data based on active mode.
  - Render/Render All auto-save before rendering.
- **`data_source.mode = "csv_import"`** — new data source mode alongside `monarch` and `synthetic`.
  Reads account balances from `[csv_source.accounts]` + classification from `[accounts]`.
- **`[csv_source]` TOML section** — stores last import date and per-account balances
  (`[csv_source.accounts]`), separate from classification in `[accounts]`.
- **Source column** in accounts table now shows "CSV" (blue dot) for CSV-imported accounts.
- **Cache-control headers** added to Setup Panel (HTTP + meta tags) to prevent stale JS.
- **Nginx** `client_max_body_size` set to 20m for CSV upload support.
- **`python-multipart`** added to `requirements.txt` for FastAPI form parsing.
- **`data_source` mode** accepted in `save-quick-controls` (`monarch`, `synthetic`, `csv_import`).
- All per-tab save/validate/render buttons removed in favor of the unified action bar.

### Fixed

- `initQuickEdit` regex for reading `data_source.mode` from TOML now matches `csv_import`
  (was only matching `monarch|synthetic`, causing radio to revert on page reload).
- Stale `initSaveQuick()` / `initSaveRenderQuick()` / `initSaveClassification()` calls
  removed from `init()` — were throwing ReferenceError and preventing all subsequent init.
- `loadSyntheticTab()` no longer overrides the data source radio (was resetting to the
  saved TOML mode, undoing user selection when switching modes without saving).
- Accounts toolbar (cache info + Refresh from Monarch) hidden by default; only shown
  in Monarch mode.
- "Loading accounts…" hidden immediately in csv_import mode (no flash).
- `showToast` wrapped in try/catch with alert() fallback for browser diagnostic.
- Inline SVG favicon added to stop 404 requests to `/favicon.ico`.
- Favicon 404 resolved.

## 2026-07-05 (v1.1.0 — Single-person household support)

### Added

- **Household type inference** — `_resolve_household_type()` infers `"single"`/`"couple"`
  from `[person2]` presence or explicit `[scenario].household_type`. Optional override
  `household_type = "single"` ignores person2 for projections while preserving data in
  the file.
- **`scenarios/starter-couple.toml`** — Blank couples starter template, cloned from the
  original starter. Marked `is_template = true`, hidden from shell dropdown.
- **`scenarios/sample-couples.toml`** — Couples reference scenario, cloned from the
  original sample. Title: "Sample Couples Plan".
- **Household-type radio modal** — "New from Template" button in the Setup Panel now
  shows a modal to choose Single or Couple before creating a scenario.
- **`is_template` filtering in `discover_scenarios()`** — Templates (starter, starter-couple)
  excluded from projection shell dropdown and setup panel selector.
- **Sample scenarios sorted to bottom** — Both the setup panel and shell dropdown group
  user scenarios first, then sample scenarios with a `─────` visual separator.

### Changed

- **`src/model.py`** — ~30+ sites adapted for single-person: crash point fixed (`person2`
  resolved via `_resolve_person2()`), all `RETIREMENT_OWNER_KEYS` loops use dynamic
  `owner_keys`, RMD/share/survivor functions accept `person2=None` or `household_type`
  param, DataFrame rows use `.get("person2", ...)`.
- **`src/tax_model.py`** — `_tax_phase()` never returns `"survivor"` for singles.
  `resolve_tax_system()` defaults filing status to `"single"` for singles.
- **`scenarios/starter.toml`** — Converted to single-person template. No `[person2]`
  section, no survivor-related fields, updated comments.
- **`scenarios/sample.toml`** — Converted to single-person demo. Alex (b. 1972), single
  professional, 70/30 401k split, reduced balances. No `[person2]`, no survivor fields,
  single filing status.
- **`admin_app.py`** — `api_new_scenario()` selects template by `household_type` param.
  `_build_context()` splits scenarios into user + sample groups.
- **`src/scenarios.py`** — `write_scenarios_index()` sorts samples to end of manifest.
- **`src/scenario_shell.py`** — `populateShell()` inserts separator before first sample.
- **`templates/setup_panel.html`** — Scenario picker renders user scenarios first, then
  samples with separator. Template-type modal replaces text prompt.
- **`src/charts.py`** — "About This Sample" card content updated for single-person demo.
- **`.gitignore`** — Added exceptions for `starter-couple.toml` and `sample-couples.toml`.
- **Version bumped to 1.1.0** (MINOR — backward-compatible new feature).

### Decisions

- **Household type is inferred, not purely explicit.** When `[scenario].household_type` is
  absent, the engine infers from `[person2]` presence. Explicit `household_type = "single"`
  acts as an override, ignoring person2 for projection purposes.
- **No validation error when `household_type = "single"` but person2 exists** — the engine
  tolerates it and silently skips person2. This lets users keep second-person data in the
  file without losing it.
- **Starter templates hidden from shell dropdown** via `is_template` metadata flag.
  Sample/demo scenarios remain visible but sorted to the bottom with a visual separator.

## 2026-07-05 (Open-source readiness: license, versioning, branching, contributing)

### Added

- **`LICENSE`** — GPL v3.0 full text. Protects against closed-source SaaS forks while preserving copyright holder's ability to dual-license or run private instances. Chosen over MIT to avoid the relicensing trap with future contributors.
- **`CONTRIBUTING.md`** — Fork/PR workflow targeting `main`, code of conduct, testing guidelines, code style, data privacy rules (use "Alex" and "Sam", don't commit real financial data), and contributor agreement to GPL v3.0.
- **`src/version.py`** — Single source of truth (`__version__ = "1.0.0"`). SemVer MAJOR.MINOR.PATCH.
- **`docs/references/project-governance-and-licensing.md`** — Full rationale document covering license decision, branching strategy analysis, versioning scheme, and the repo-visibility lesson.
- **`run.py --version` / `run.py -V`** — Prints `Net Worth Navigator v1.0.0`.
- **Version tag in shell page and compare page** — Small muted version string (e.g. `v1.0.0`) next to the page title in both `projection.html` and `compare.html`.

### Changed

- **`src/scenario_shell.py`** — Both `build_scenario_shell()` and `build_compare_page()` import and display the version from `src.version.__version__`. Each has independent CSS for `.version-tag`.
- **`docs/systemPatterns.md`** — Added Key Technical Decisions entries for GPL v3.0, trunk-based branching (no `dev` branch), and SemVer versioning. Updated Last Review date.

### Decisions

- **Branching strategy: trunk-based, no `dev` branch.** Feature branches target `main` directly. PR review + local testing before merge provides the same safety as a `dev` branch without the infrastructure cost of a second running instance (separate nginx route, Docker container, cron job). Squash-merge to keep history clean. Tags mark releases. See `docs/references/project-governance-and-licensing.md` for the full analysis.
- **SemVer versioning.** MAJOR = breaking TOML schema or output, MINOR = backward-compatible new features, PATCH = bug fixes/docs. Started at `v1.0.0`. No `-dev` suffix. No release branches.

## 2026-07-04 (Setup Panel follow-ups, tooltip fix, docs reorg, feature-gap plans)

### Fixed

- **Help tooltip stuck open across tab switches**: `switchTab()` in `src/charts.py` never
  cleared a pinned (tap-toggled) `.tooltip-open` tooltip when switching to a different tab.
  Since tab-label tooltips are `position: fixed` (viewport-anchored, not scoped to the
  panel), the stale tooltip stayed floating on screen after switching tabs. Fixed by
  sweeping `.tooltip-open` at the top of `switchTab()`. Verified via Playwright against the
  live deployment (DOM state + screenshots); regression-checked hover, tap-toggle, and
  KPI-box tooltip behavior unaffected.

### Changed

- **Setup Panel — Manual Setup / Data Sources & Accounts tab mutual visibility**: added
  `setManualSetupTabVisibility()` alongside the existing `setAccountsTabVisibility()`.
  Monarch mode now hides "Manual Setup" (renamed from "Synthetic Setup" — see below);
  Manual entry mode hides "Data Sources & Accounts". Wired at both the radio-change handler
  and the initial page-load fill.
- **"Synthetic Setup" renamed to "Manual Setup"** (tab label + "Save Manual Settings"
  button) — "synthetic" was found confusing to non-technical users. Internal identifiers
  (`data-tab="synthetic"`, API routes, TOML section, JS variable names) intentionally left
  unchanged to keep the diff minimal.
- **People section — single-row layout**: each person's Name / Birth Year / Retires (year)
  / or-age-slider now render in one flex row instead of two stacked rows, for better desktop
  space usage. Relies on existing `.inline-row` flex-wrap to degrade gracefully on mobile —
  verified via Playwright screenshots at 1440px/768px/375px.
- **`scenarios/starter.toml`**: corrected a misleading comment claiming `[person2]` could
  be deleted for single-person households — deleting it crashes the engine
  (`KeyError: 'person2'`). See the new single-person-household plan below.

### Docs

- **Reorganized `docs/` — moved 7 non-Memory-Bank docs into `docs/plans/`**:
  `admin-config-editor-deployment.md`, `historical-return-sequences.md`,
  `ignidash-comparative-analysis.md`, `ignidash-feature-port-plan.md`,
  `scenario-transition-plan.md`, `ui-ideas.md`, `windows-compatibility.md`. `docs/` root now
  holds only the six core Memory Bank files. Updated the one live cross-reference
  (`README.md`'s Windows setup pointer) and one code comment (`src/tables.py`) to the new
  paths.
- **Added two design plans** (both Proposed, not started) for feature gaps blocking
  wider-audience readiness, identified during this session's troubleshooting:
  - `docs/plans/2026-07-04-single-person-household-support.md` — the engine hard-requires
    `[person2]` (~80+ references in `src/model.py`, plus the entire survivor-phase tax/
    spending machinery); proposes an explicit `[scenario].household_type` config field
    with real single-person code paths (not a zeroed-stub person2).
  - `docs/plans/2026-07-04-state-tax-schedule-support.md` — state tax is hardcoded to
    Oregon only; any other state name silently produces $0 state tax with no warning.
    Proposes reusing the existing generic `calculate_progressive_tax()` bracket engine
    (already used for federal) for most states, keeping Oregon's OR-40-table special case
    behind a named-engine registry, and adding validation so an unsupported state name
    fails loudly.

## 2026-07-04 (Setup Panel — mobile responsive pass)

### Added

- **Default scenario checkbox**: Replaced the static DEFAULT badge next to the slug with a toggleable `[✔] Default` checkbox. Checking/unchecking calls `POST /api/set-default-scenario` which sets `is_default = true` in the target scenario's TOML and clears it from the previously-default scenario. New API endpoint in `admin_app.py`.
- **`POST /api/set-default-scenario` endpoint**: Reads the target scenario slug from the request body, sets `is_default` in the TOML, removes it from the current default, and writes backups for both.

### Changed

- **Header button layout**: Clone Scenario and Delete Scenario moved from the action bar to the top header `.links` bar, matching the visual style of Definitions and Open Projection. Added `.linkbtn-danger` CSS class. Top buttons use `flex: 1 1 45%` at ≤900px to break into two rows of two.
- **Top buttons font size**: `.linkbtn` set to `font-size: 13px` (was inheriting 16px on `<a>` tags and 14px on `<button>` tags). "Open projection" capitalized to "Open Projection".
- **Action bar equal widths**: At ≤600px, all action bar buttons (`Save Quick Controls`, `Validate`, `Save + Re-render`, `Save + Render All`, `New from Template`) share equal width via `flex: 1 1 0`. At ≤480px, they stack one per row via `flex: 1 1 100%`.
- **Raw TOML tab buttons equal width**: At ≤600px, all four buttons (`Validate`, `Save`, `Save + Re-render`, `Save + Render All`) share equal width.
- **Data source radio groups**: Both the quick-edit panel radios and the Synthetic Setup tab radios now use `flex: 1 1 0` on `.radio-group .radio-card` to stretch equally across the row. At ≤360px, they stack vertically via `flex-direction: column`.
- **Radio card text**: Added `white-space: nowrap` to `.radio-card` to prevent text wrapping inside cards at tight widths.
- **People section restructured**: Each person now uses two horizontal rows — Name + Birth Year on the first row, Retires (year) + Age slider on the second row. The name input and slider use `flex: 1; width: 100%` to fill available space; birth year and retires year use `width: 100px` for consistency. "or age" label moved inline with the slider in a single flex row.
- **Year field widths unified**: All six year inputs (person1/2 birth year, person1/2 retires year, simulation start year, simulation end year) use `width: 100px`. Stock Return, Bond Return, Inflation, and Equity Alloc inputs also set to `100px` for consistent sizing.
- **`@media (max-width: 600px)` breakpoint**: Removed `inline-row { flex-direction: column }` so People rows stay horizontal on mobile. Removed `radio-group { flex-direction: column }` (moved to 360px breakpoint).
- **`templates/setup_panel.html` and `admin_app.py`**: Multiple CSS rules, HTML structure changes, and JS handler for default checkbox. Container restarted after every change set.

### Fixed

- **Duplicate `@media (max-width: 900px)` block**: A prior patch created a duplicate block; merged correctly into one block.

### Verified

- All template changes confirmed via `curl` against the live `/finances/config/setup` endpoint: correct CSS rules, HTML elements, and JS function references present.
- API endpoint tested with `curl -X POST` — returns `{"ok": true}`.
- Config editor container restarted and serving 200 OK.

## 2026-07-04 (Plotly graph interaction controls)

### Added

- **Y-axis locked (`fixedrange=True`)** on all Plotly charts — main net worth, cash flow, portfolio (Monte Carlo + deterministic), liabilities, cash reserve, gantt, simulation outcomes, and compare page (net worth, portfolio, cash flow). Users can no longer drag the y-axis up/down into irrelevant ranges.
- **Scroll-wheel zoom enabled** (`config=dict(scrollZoom=True)`) on every Plotly chart. With y-axis locked, scroll-zoom operates only on the x-axis (years). Double-click resets to full range.
- **Preset zoom buttons** (Full / 10yr / 25yr / 50yr) on the main chart. Each button calls `Plotly.relayout()` to set specific x-axis ranges. Active button highlights in blue. Located below the event-label controls in the chart wrap.

### Changed

- **`src/charts.py`**: All 8 chart builder functions updated — every `yaxis` dict gained `fixedrange=True`; every `fig.to_html()` call gained `config=dict(scrollZoom=True)`. CSS, HTML template, and JS handler added for preset zoom buttons.
- **`src/scenario_shell.py`**: Compare page's three charts (net worth, portfolio, cash flow) gained `fixedrange: true` on y-axis and `scrollZoom: true` in their `Plotly.newPlot()` config.
- **`docs/activeContext.md`**: Updated status to reflect completed graph interaction work and next steps.

### Verified

- Syntax check: both `charts.py` and `scenario_shell.py` compile cleanly.
- Offline render (`run.py --offline` on default scenario) completes successfully across all three render modes (deterministic, historical, monte_carlo).
- Rendered HTML verified: 7 `fixedrange` occurrences in each projection page, `scrollZoom` in all chart configs, `zoom-preset-btn` and `zoomToYears()` function present in projection page output.
- Compare page rendered with 3 `fixedrange: true` occurrences and `scrollZoom` in each chart config.

## 2026-07-04 (tab tooltip polish — stuck-open + scroll-detach)

### Fixed

- **A tab tooltip would stay open while the next one opened, then close only once you moved past it.** Root cause: the fixed-position tooltip box (260px wide) can visually overlap the *next* tab's button, since tabs sit close together. Moving the mouse into that overlap still counted as hovering the *previous* tab's `.help-tooltip` wrapper (CSS `:hover` follows the DOM ancestor under the cursor, not what's visually on top), so its tooltip stayed lit even after the neighboring tab's own tooltip had already opened. Fixed with `pointer-events: none` on `.tab-btn .tooltip-content` — the tooltip box itself no longer participates in hover/hit-testing, so hovering the visual space it occupies always reaches the *actual* tab underneath.
- **Tab tooltips floated in place while the page scrolled underneath them.** `position: fixed` tooltips are pinned to viewport coordinates computed once when they open (see the 2026-07-04 tab-tooltip feature note above) — nothing recalculated that position as the page moved. Added scroll/resize listeners (capture phase, so scrollable ancestors are caught too) that reposition whichever fixed tab tooltip is currently visible (`:hover` on desktop, `.tooltip-open` tap-toggle on mobile) so it tracks its anchor tab during scroll instead of visually detaching.

### Verified

Confirmed via headless-Chromium Playwright: hovering tab A then tab B closes A's tooltip and opens B's cleanly (previously A stayed open); tab tooltips move in exact lockstep with their anchor tab during scroll (measured pixel-for-pixel, desktop hover and mobile tap-toggle both confirmed); reproduced identically in the shell/iframe embedded context. Full test suite: same 6 pre-existing unrelated failures, no new regressions.

## 2026-07-04 (tab-label help tooltips)

### Added

- **Help tooltips extended to every tab label** on the projection page (Accounts, Cash Flow, Tax, Simulation, Portfolio, Gantt, Liabilities, Cash Reserve, Assumptions, Scenario Parameters) — same info-icon + hover/tap pattern as the KPI strip, so enabling help mode now explains what each tab shows, not just the summary numbers. Shared the existing inline-SVG icon by promoting it from a `_build_kpi_summary()`-local variable to a module-level `_INFO_ICON_SVG` constant so both call sites use one definition.

### Fixed

- **Tab tooltips needed `position: fixed` instead of the KPI-strip's `position: absolute` pattern.** `.tabs` has `overflow-x: auto` (added earlier for mobile horizontal scrolling) — CSS forces `overflow-y` to also compute as `auto`/clipping on the same box once *any* overflow axis is non-`visible`, even if `overflow-y` is never explicitly set. A normal absolutely-positioned tooltip anchored inside `.tabs` would therefore always get clipped, the same class of bug the KPI-strip tooltip had before its `overflow: hidden` was removed — except `.tabs`' `overflow-x: auto` can't simply be removed (it's needed for mobile scroll). Fixed by giving `.tab-btn .tooltip-content` `position: fixed` and computing exact viewport pixel coordinates in JS (`positionTooltip()` branches on `getComputedStyle(content).position === 'fixed'`), escaping the container's clipping entirely.
- **Clicking the info icon on a tab would also switch tabs**, since the icon lives inside the same clickable `<button onclick="switchTab(...)">`. Fixed by passing the click `event` into `switchTab(id, evt)` and returning early when `evt.target.closest('.help-info-icon')` — the tap-to-toggle tooltip handler still fires normally, but the tab no longer switches underneath it.

### Verified

Confirmed via headless-Chromium Playwright: info icons render on all tab labels; hover (desktop) and tap-toggle (mobile, 390px) both show the tooltip fully visible with correct explanatory text; last-tab (Scenario Parameters) tooltip clamps within the right viewport edge; first-tab (Accounts) tooltip renders correctly when embedded in the shell's iframe — the exact scenario that broke KPI tooltips before this fix pattern existed; clicking the info icon does not trigger a tab switch. Full test suite re-run (one stale assertion in `test_tax_model.py` updated to match the new tab-button markup) — same 6 pre-existing unrelated failures, no new regressions.

## 2026-07-04 (compare page crash fix — pre-existing bug, not from responsive pass)

### Fixed

- **`compare.html` failed to load its scenario selector chips or any chart data**, silently (no visible error to the user, just an empty/loading page). Root cause: `build_compare_page()`'s `DOMContentLoaded` boot handler unconditionally called `document.getElementById('help-mode-toggle').classList.add(...)` and `.addEventListener(...)` — but the compare page has **no** `#help-mode-toggle` button and no help-mode/tooltip UI at all (it was copy-pasted wholesale from `build_scenario_shell()`'s boot script in commit `9232437`, 2026-07-02, and never actually used on this page). The `null.classList`/`null.addEventListener` TypeError aborted the rest of the `DOMContentLoaded` handler, so `resolveAvailableModes()`, `renderChips()`, and `refresh()` — all listed *after* the dead help-mode block in the same handler — never ran. This bug predates the 2026-07-03/07-04 shell header work; it was only discovered now because nothing had reloaded/tested the compare page directly since it was introduced. **Fix**: removed the entire dead help-mode block from `build_compare_page()`'s boot script (14 lines); the page has never had help-mode/tooltip functionality and doesn't need it.

### Verified

Confirmed via headless-Chromium Playwright with console/pageerror capture: zero JS errors on load, 11 scenario chips render (previously 0), chart populated (previously empty `#compare-chart`), KPI table has rows. Full test suite re-run — same 6 pre-existing unrelated failures, no new regressions.

## 2026-07-04 (iframe shell header — mobile/foldable responsive pass)

### Fixed

- **Plan Name / Plan Type selects wrapped onto separate lines far too early** — on tablets and foldable phones (e.g. Samsung Z-Fold 3 unfolded), not just true narrow phones. Root cause was a single coarse `@media (max-width: 980px)` breakpoint that forced the *entire* control row (selects + buttons) into one vertical stack, and a follow-up `600px` breakpoint attempt was still too conservative for the real device width. Final fix: gave the two `<select>`s `text-overflow: ellipsis` so they never need to wrap or grow — long scenario/plan names truncate with "…" instead. The vertical-stack fallback for the pair now only triggers below `359px` (narrower than any current production phone), so selects stay side-by-side at effectively all realistic screen widths, foldables included.
- **Mobile button row was disorganized (7 buttons crammed at various widths).** Removed "Definitions" (from both the shell header and the standalone projection page's own toolbar — link still lives on the Setup Panel where it's actually used) and "Refresh Frame" (redundant; other ways to refresh exist in both standalone and embedded contexts) entirely, along with their now-dead JS (`hardRefreshFrame`, `currentSelectedScenario`, `currentSelectedMode`, `refreshButton` — all only referenced by the removed button). Left 4 buttons: Open Scenario Page, Compare Scenarios, Help (?), Scenario Setup.
- **Help toggle button ("?") was a small fixed 42×42px square while its siblings were full-width buttons** — visually inconsistent and cramped on mobile. Switched all 4 buttons (including `#help-mode-toggle`) to `flex: 1 1 0` so they share the row equally at the mobile breakpoint; the button row fits on one line down to ~320px.
- **`.control-actions` had a stale fixed pixel width (`362px`) left over from an earlier layout** — this silently capped how much room the mobile button row had to shrink into, no matter how much padding/font-size tuning was applied. Fixed by giving it `width: 100%; flex-basis: 100%` at the mobile breakpoint so it uses the full available row width.
- **Button labels needed to shorten on mobile without losing the desktop wording.** Used a dual-span pattern (`<span class="linkbtn-full">`/`<span class="linkbtn-short">`) toggled via CSS visibility at the `720px` breakpoint — no JS or duplicated DOM elements needed. Desktop keeps "Open Scenario Page" / "Compare Scenarios" / "Scenario Setup"; mobile shows "Open" / "Compare" / "Setup".

### Verified

All changes confirmed via headless-Chromium Playwright sessions across a wide width sweep (320px through 1400px, with explicit checks at 360px, 390px, 500px, 600px, 673–717px for Z-Fold-unfolded range, and desktop) — selector one-line behavior, button one-line behavior with equal widths, label switching, and ellipsis truncation with a synthetic long scenario name all checked with no regressions to prior tooltip/modal fixes. Full test suite run after each change; the same 6 pre-existing unrelated failures persisted throughout (confirmed via `git stash` comparison against the base commit) with no new failures introduced. Two tests updated to match the new reality: `tests/test_scenario_shell.py` (removed stale `editor_url`/`definitions_url` kwargs and assertions for the deleted Definitions/Refresh Frame buttons) and `tests/test_tax_model.py` (updated Definitions-link assertion to `assertNotIn`).

## 2026-07-03 (iframe/help-mode bug fix pass)

### Fixed

- **Help-mode toggle was completely unwired in the deployed shell page.** `build_scenario_shell()` in `src/scenario_shell.py` rendered a `#help-mode-toggle` button with no click listener at all — the working implementation only existed in the separate `build_compare_page()` function. Ported the click handler + `localStorage` persistence + bidirectional `postMessage` sync (shell → iframe on click, shell → iframe on iframe `load`) into `build_scenario_shell()`.
- **Welcome modal rendered off-screen when embedded in the shell's iframe.** `position: fixed` inside the iframe centers against the iframe's own (`195vh`) box, not the visible browser viewport. The embedded page now detects iframe context and `postMessage`s the parent shell to render its own copy of the overlay (duplicated markup/CSS/JS in `scenario_shell.py`, since shell and iframe are separate documents).
- **Welcome modal too narrow when rendered in the shell.** The shell has a global `box-sizing: border-box` reset that the standalone page lacks; an identical `max-width: 620px` rule produced a visually narrower content area in the shell. Bumped the shell's copy to `max-width: 704px` to match rendered content width exactly (620 + padding/border accounted for).
- **Info icon (`ℹ️` emoji) rendered as a fallback glyph indistinguishable from "?"** on the user's Windows Brave/Edge setup (missing emoji font). Replaced with an inline SVG icon (stroke circle + dot + bar, `currentColor`) with no font dependency.
- **Tooltip `overflow: hidden` on `.kpi-strip` clipped the popup** since it renders above the icon (`bottom: 100%`) but outside the parent's own box. Removed the clip; moved corner-rounding to `:first-child`/`:last-child`.
- **Tooltips unreachable on touch devices** — CSS `:hover` never fires on touch. Added a tap-to-toggle `.tooltip-open` class via delegated click handler; tapping elsewhere closes it.
- **Tooltip text overflowed off-screen on mobile instead of wrapping.** A fixed `@media (max-width: 480px)` breakpoint failed at other real mobile viewport widths (confirmed failing at 600px in testing). Replaced with unconditional `white-space: normal`, `box-sizing: border-box`, and `max-width: min(260px, calc(100vw - 32px))` so wrapping is guaranteed regardless of viewport width.
- **A single unbounded `.tabs` flex row (9 buttons, `flex-wrap: nowrap`, no `overflow-x`) forced the whole page to overflow horizontally on mobile**, which in turn pushed the `position: fixed` help toggle off-screen relative to the visible viewport — the true root cause of "tooltip icons not clickable on mobile" (the button was unreachable, not un-clickable). Gave `.tabs` its own `overflow-x: auto` and added `max-width: 100vw; overflow-x: hidden` on `body` as a backstop.
- **Tooltip appeared "off-stage" above KPI boxes near the top of the viewport, and was occluded near the top of the shell's iframe.** Root cause was two-fold: (1) the tooltip was unconditionally positioned above its icon with no fallback; (2) an iframe clips its own painted content to its own local coordinate space regardless of how much room the *parent* page has — measuring "is there room above" against the parent viewport (frame-compensated) gave wrong answers. Added JS `positionTooltip()` that measures plain, uncompensated `getBoundingClientRect()` in whichever document is running (iframe-local when embedded) and toggles `.tooltip-below` / `.tooltip-clamp-left` / `.tooltip-clamp-right` classes to flip/clamp the popup so it always stays on-screen. A mid-implementation bug (measuring the icon's rect instead of the `.help-tooltip` wrapper's rect, which is the actual CSS positioning anchor) was caught and fixed before shipping.

### Verified

All fixes confirmed via headless-Chromium Playwright sessions (not just code review) across: standalone page, shell/iframe-embedded page, and mobile (iPhone 13 viewport, touch emulation) — hover, tap-toggle, vertical flip, and horizontal clamp all checked in each context with no regressions to existing tab-switching or data-table horizontal scroll behavior.

## 2026-07-02 (Phase 3 — COMPLETE: Validation, Help Mode, Sample Guidance)

### Added

#### **Task 1: Preflight Validation (Complete)**

- **Scenario validation function** (`src/model.py:validate_scenario`): Comprehensive pre-flight check for scenario configuration before projection runs. Validates required fields (scenario name/slug, simulation years, assumptions, spending, person data, income specs), data formats (DOB as YYYY-MM-DD, birth year 1900-2100), reasonable ranges (life expectancy <120, retirement age warnings), simulation logic (start <= end year, projection doesn't exceed life expectancy by >10 years), and synthetic-mode liability consistency (all liabilities must have matching balance entries).

- **CLI integration** (`run.py`): Validation runs automatically before every projection. On failure: clean numbered error list with actionable fixes, exits with code 1 (no Python traceback). On success: continues silently to projection.

- **API endpoint** (`admin_app.py:/api/validate-scenario`): POST endpoint for Setup Panel validation. Returns JSON with `is_valid` boolean, `errors` array, and `config_path`.

- **Setup Panel UI enhancement** (`templates/setup_panel.html`): Existing "Validate" button upgraded from TOML-syntax-only check to full semantic validation. Shows loading state during validation. On success: green toast. On failure: modal with numbered error list, config path, and "Edit Raw TOML" button.

#### **Task 2: Optional Help Mode (Complete)**

- **Help Mode toggle button** (`src/charts.py`): New `?` button in projection page toolbar (bottom-right, next to "Edit Config" and "Definitions"). Toggles help mode on/off. State persists in localStorage (`nwn-help-mode`). Button shows active state (blue background) when help mode is on.

- **Help Mode CSS** (`src/charts.py:_TABS_CSS`): Styling for help button, info icons, and tooltips. Info icons (ℹ️) are hidden by default, only visible when `body.help-mode-active` class is present. Tooltips appear on hover over info icons.

- **Help Mode JavaScript** (`src/charts.py:_TABS_JS`): Toggle logic restores state from localStorage on page load, adds/removes `help-mode-active` class on body element, persists preference across sessions.

- **KPI tooltips** (`src/charts.py:_build_kpi_summary`): Each KPI box now includes help icon + tooltip with explanation. Tooltips explain "Starting Net Worth", "Net Worth at Retirement", "Retirement Age", and "Net Worth at End" in plain language. Only visible when help mode is active.

- **First-time welcome overlay** (`src/charts.py:_TABS_JS`): One-time modal that appears when user first opens a projection. Highlights key features: chart hover, year-column highlighting, tab navigation, and help mode button. Two action buttons: "Remind me later" (dismisses without marking seen) and "Got it, don't show again" (sets localStorage flag `nwn-welcome-seen`). Styled with gradient background, border glow, and fade-in animation.

#### **Task 3: Guided Sample Exploration (Complete)** ✨

- **"About This Sample" information card** (`src/charts.py:build_chart`): Appears only when `scenario.slug == "sample"`. Displays above KPI boxes in projection output. Explains what the sample scenario demonstrates: dual-income household (Alex & Sam), retirement planning, mortgage/auto loan paydown, recurring events (travel, maintenance, vehicle replacements), and later-life planning. Includes tip about year-column highlighting and projection mode switching. Two action buttons: "View Sample Config" (opens editor) and "Create Your Own" (opens Setup Panel).

- **Sample guide CSS** (`src/charts.py:_TABS_CSS`): Teal gradient background, teal border accent, arrow bullets (▸), blue tip callout box with left border accent, two-button action bar with hover states.

### Design Decisions

- **Opt-in by default:** Help mode starts OFF (clean interface), user must click `?` to enable it.
- **Persistent preference:** LocalStorage remembers help mode state across page loads.
- **Visual feedback:** Active button gets blue background, info icons appear when active.
- **Contextual tooltips:** Tooltips are positioned above their target, with arrow pointer.
- **Non-intrusive welcome:** One-time orientation overlay, easily dismissed, never blocks workflow.
- **Remind-later option:** Users can defer the welcome without permanently dismissing it.
- **Sample-specific guidance:** "About This Sample" card only shows for the sample scenario, not for real user scenarios (preserves clean UX for production use).
- **Action-oriented CTA:** Sample guide includes direct links to view config or create new scenario, reducing friction for new users.

### Outcome

Phase 3 delivers a **complete onboarding and exploration experience** for new users:

1. **Preflight validation** catches configuration errors before they become confusing projection failures
2. **Optional help mode** provides contextual guidance without cluttering the default interface
3. **First-time welcome** orients new users to key interactions
4. **Sample guidance** explains the demo scenario and provides clear next steps

All three tasks integrated, tested, and working in production. New users can now:
- Load the sample scenario and understand what they're seeing
- Enable help mode to learn about KPI metrics
- Create their own scenario with validation feedback
- Understand configuration errors with actionable fixes

---

## 2026-07-02 (Phase 2 — Onboarding Improvements)
### Added

- **Installation verification script** (`scripts/verify_install.py`): Health check that verifies Python version (3.11+), dependencies, TOML parsing, model imports, and output directory. On success, shows clear next steps (try sample, create scenario, use web UI). Exit code 0 on pass, 1 on fail for CI/CD integration.

- **First-run welcome message** (`run.py`): Detects first run via `.initialized` marker in `output/` directory. Shows a welcome banner with numbered tips: try sample first, create your own scenario, use the web UI, run verify_install. Runs once per installation, not per scenario.

- **Setup status warning** (`src/charts.py`): Orange warning banner in projection HTML output when using placeholder/sample data. Detects: scenario slug is "starter" or "sample", person names are "Person 1"/"Person 2"/"Alex"/"Sam", scenario name is "Your Household Name", or description starts with "A household scenario". Links directly to the Edit Config page and Setup Panel. Warning disappears when user replaces placeholder values.

- **Quick Start section** (`README.md`): Moved to top of README (before "What It Does"). Three-step flow: 1) Install and Verify (with `verify_install.py`), 2) Try the Sample Scenario (recommended first step), 3) Create Your Own Scenario (copy starter or use web UI). Replaces separate "Getting Started Without Monarch" and "Quick Start (with Monarch)" sections.

### Changed

- **README structure**: "Getting Started" moved above feature descriptions for better onboarding flow. "Quick Start (with Monarch)" renamed to "Advanced: Using Monarch Money (Live Balance Sync)" and moved below the basic Quick Start. Reduced duplication between sections.

- **Project Structure listing** (`README.md`): Added `scripts/verify_install.py` to the file tree with description.

### Fixed

- **F-string syntax error** (`src/charts.py:1914`): Replaced inline conditional with escaped quotes (`switchTab(\\'simulation\\')`) with a pre-built `simulation_tab_html` variable to avoid backslash-in-f-string Python syntax error.

## 2026-07-02 (Windows Compatibility)

### Added

- **Cross-platform venv detection** (`src/monarch_bridge.py`): New `_mcp_python_binary()` function detects `sys.platform` and returns the correct Python binary path for Windows (`.venv\Scripts\python.exe`) vs Unix/macOS (`.venv/bin/python3`). Monarch users on Windows can now use the MCP integration by setting `MONARCH_MCP_PATH` to their Windows-style installation directory.

- **Windows compatibility guide** (`docs/windows-compatibility.md`): Comprehensive guide covering installation, synthetic mode setup, Monarch configuration on Windows, path handling, common issues, WSL2 option, and troubleshooting. Includes side-by-side command examples for PowerShell vs bash.

### Changed

- **README.md**: "Getting Started Without Monarch" and "Quick Start (with Monarch)" sections now split into Linux/macOS and Windows subsections with platform-specific commands (`cp` vs `copy`, `.venv/bin/python` vs `.venv\Scripts\python.exe`, etc.). Added explicit `MONARCH_MCP_PATH` setup instructions for Windows Monarch users.

- **`scenarios/starter.toml`**: Header comments updated to show both Linux/macOS and Windows commands for copying the template and running projections. Windows users now have clear guidance without needing to translate Unix commands.

- **`docs/ui-ideas.md`**: Windows Compatibility section marked as ✅ DONE with summary of what was fixed. Remaining work (optional enhancements like `--serve` flag) moved to "Summary of remaining work" subsection.

## 2026-07-01 (Phase 4 — New-scenario workflow)

### Added

- **`POST /api/new-scenario` endpoint** (`admin_app.py`): Creates a new scenario by reading `scenarios/starter.toml` as the source template and passing it through `create_scenario_from_content()` with the user-supplied name, slug, and description. Falls back to an inline minimal synthetic TOML if `starter.toml` is missing. Returns `{ok, slug, name}` on success; `409` on duplicate slug; `400` on missing fields.

- **"New from Template" button** (`templates/setup_panel.html`): Added to the action bar to the left of Clone Scenario. `initNewScenario()` prompts for name and slug, calls `api/new-scenario`, and redirects to the new scenario in the Setup Panel. Backend errors (duplicate slug, etc.) surface via `showError()`.

- **Clone-source warning** (`templates/setup_panel.html`): `initCloneScenario()` now checks `_accountsData.source_mode` before submitting the clone form. When the source scenario is Monarch-mode, a `confirm()` dialog warns the user that the clone will also require Monarch and suggests "New from Template" as the non-Monarch alternative. Clone proceeds or aborts based on the user's choice.

## 2026-07-01 (Phase 3 — Starter template and README)

### Added

- **`scenarios/starter.toml`**: Blank-slate household template for users without Monarch. `[data_source].mode = "synthetic"`, all balances at zero, every required field annotated with `← YOUR VALUE`. Correct TOML ordering (bare keys before sub-tables within each person block). Runs cleanly with zero balances out of the box. Versioned in git (excluded from the `scenarios/*.toml` gitignore via an explicit exception in `.gitignore`).

- **README "Getting Started Without Monarch" section**: Placed before the existing "Quick Start (with Monarch)" section. Covers: copy starter, fill in values, update slug, run projection, use the Synthetic Setup tab in the web UI, keep balances current manually, optionally connect Monarch later.

### Changed

- **`.gitignore`**: Added explicit `!scenarios/starter.toml`, `!scenarios/sample.toml`, `!scenarios/sample-a.toml`, `!scenarios/sample-b.toml` exceptions so shareable scenarios are tracked in git alongside personal scenarios that remain excluded.

- **`README.md`**: Opening description updated to note Monarch is optional. Project Structure section updated to list `starter.toml` and `sample.toml` with descriptions.

## 2026-07-01 (Phase 2 — Monarch-optional Setup Panel UI)

### Changed

- **`api/refresh-monarch` endpoint** (`admin_app.py`): Returns `503` with a clean JSON error message when the Monarch MCP binary is not present (uses the same `MCP_PYTHON.exists()` pre-flight check from Phase 1). No stack trace, no subprocess failure propagated to the browser.

- **Accounts tab mode-aware banner** (`templates/setup_panel.html`): After `initAccountsTab()` resolves, `applyAccountsTabModeState(source_mode)` is called. When `source_mode === "synthetic"`, a blue info banner is inserted above the account toolbar explaining the tab is inactive in synthetic mode. The "Refresh from Monarch" button is disabled (`opacity: 0.38`, `cursor: not-allowed`). When mode is `"monarch"`, the button stays enabled and no banner appears.

- **Two-way radio sync** (`templates/setup_panel.html`): `installSynthRadioHandlers()` now installs `change` listeners on both the quick-edit strip `ds_mode` radios and the Synthetic Setup tab `synth_ds_mode` radios. Any change to either group syncs the other, updates `toggleSynthInputs()`, and — if the Accounts tab is already loaded — calls `applyAccountsTabModeState()` to update the banner live without a page reload.

## 2026-07-01 (Phase 1 — Monarch-optional error handling)

### Added

- **Monarch-optional plan** (`docs/plans/2026-07-01-monarch-optional.md`): 5-phase implementation plan for making NWN fully usable without Monarch Money. Assessment of current gaps, phased task breakdown, dependency map, acceptance criteria, and pitfalls section. Phase 1 shipped in the same session; Phases 2–5 are documented and ready for handoff.

- **Pre-flight check in `fetch_raw_accounts()`** (`src/monarch_bridge.py`): If the MCP Python binary doesn't exist at its expected path, raises a clean `RuntimeError` with a plain-English explanation pointing to `data_source.mode = "synthetic"` as the fix, and the `MONARCH_MCP_PATH` env var as the path override. No subprocess is attempted. No Person 1-specific re-auth advice is shown.

- **`MONARCH_MCP_PATH` env var support** (`src/monarch_bridge.py`): `_mcp_root()` function reads `MONARCH_MCP_PATH` from the environment and uses it as the MCP server root, falling back to the hardcoded default `/opt/monarch-mcp-server`. `MCP_PYTHON` and `MCP_SRC` module-level constants are derived from this function so any user can point to their own install without modifying source code.

- **Clean error exit in `run.py`** (`run.py`): `fetch_raw_accounts()` call in `main()` is now wrapped in `try/except RuntimeError`. On failure: prints each line of the error message cleanly, lists the two alternatives (offline cache, synthetic mode), and calls `sys.exit(1)`. No Python traceback is shown to the user.

### Decisions

- **Monarch integration is now cleanly optional at the error-handling layer.** A user on a machine without Monarch, or with Monarch installed at a non-default path, receives an actionable message instead of a confusing subprocess failure. Status: Adopted.

## 2026-07-01

### Added

- **Config backup deduplication** (`admin_app.py`): Both `_backup_and_write()` and `_backup_and_write_toml()` now compare the current config content against the most recent backup before creating a new one. If unchanged, the backup write is skipped — preventing redundant backups from repeated no-op saves.

### Changed

- **Backup retention policy** (`admin_app.py`): `_prune_backups()` changed from count-based (`keep=10`) to time-based (`keep_days=14`, `keep_min=5`). Backups older than 14 days are pruned, but the 5 most recent are always protected regardless of age. Fixes issue where 10 saves in a single editing session would wipe out all historical backups for a scenario.

- **Scenario Setup Panel** (`templates/setup_panel.html`, `admin_app.py`): New structured config editor at `/finances/config/setup` with three sub-tabs:
  - **Quick-edit strip**: Data source radio, cash targets, returns, retirement years, drag-reorder withdrawal/surplus order chips, Save + Re-render.
  - **Data Sources & Accounts**: Account table from cache with category dropdowns, disabled checkbox, unmatched accounts section, explicit Refresh from Monarch button, Save Classification.
  - **Synthetic Setup**: Structured form for investable balances, non-investable assets, property values (add/remove), auto-detected liability balances from `[[liabilities]]`, Save Synthetic Settings.
- **7 new API endpoints** (`admin_app.py`): `GET /api/accounts`, `POST /api/save-classification`, `GET /api/synthetic-start`, `POST /api/save-synthetic-start`, `POST /api/save-quick-controls`, `POST /api/refresh-monarch`, `GET /api/data-source-status` — all backed by `tomlkit` for comment-preserving TOML writes.
- **`tomlkit` dependency** to `requirements.txt` and Docker image.

### Changed

- **Nginx config** (`/opt/hal-pages/default.conf`): `/finances/config` redirects to `/finances/config/setup`. Old raw editor stays at `/finances/config/` (trailing slash). Separate `/finances/config/api/` and `/finances/config/setup` location blocks for clean routing.
- **Docker image** rebuilt with tomlkit.
- **Setup panel fixes** (`templates/setup_panel.html`):
  - Status panel moved from bottom to top of page.
  - Source cell uses `display: inline-flex` on inner `<span>` (not `<td>`) for vertical alignment with other cells.
  - Unmatched rows produce 5 cells matching 5-column header (was 6 cells from duplicate source cell).
  - Added guidelines card explaining `ignore` vs `disabled` checkbox in the Data Sources tab.
  - Person retirement labels ("Person 1 Retires" / "Person 2 Retires") update dynamically from `person1.name`/`person2.name` in the TOML config.
- **Projection shell page** (`src/scenario_shell.py`): "Scenario Setup" primary button added to toolbar, linked to `/finances/config/setup?scenario=<slug>`. `run.py` passes `setup_url` parameter.
- **Quick-edit refinements** (`templates/setup_panel.html`, `admin_app.py`):
  - **Metadata section** at top with editable Plan Name, Description, read-only Slug + Rename Slug button, DEFAULT badge.
  - **People section** with name inputs, birth-year inputs, retires-year inputs, and age sliders (40-80) synced bidirectionally from birth year.
  - **Cash Target phase labels** changed to "Accumulation Phase", "Retirement Phase", "Survivor Phase" (25px wider inputs).
  - **Start/end year** inputs added to Assumptions & Years section.
  - Person names and retirement years moved to dedicated People section above Data Source.
- **Synthetic Setup tab UX** (`templates/setup_panel.html`): Balance inputs disabled (greyed) when data source is Monarch, enabled when Manual entry. Liability balances help text explains names are auto-detected from `[[liabilities]]` and match Monarch accounts by convention.
- **Grouped accounts display** (`templates/setup_panel.html`): Data Sources & Accounts tab groups matched accounts by category with section headers (── Cash (4) ──) in order: Cash → Taxable → Roth → Trad IRA → Real Estate → Vehicle → Liability → Ignore. Alphabetical sort within groups. Changing a category dropdown moves the row live to the correct group; empty groups collapse; group counts update automatically.
- **Owner column** (`templates/setup_panel.html`, `admin_app.py`): New Owner column between Category and Disabled with dropdown showing person names from Metadata + "n/a". Values stored as "person1"/"person2" matching TOML convention; API writes inline dicts when owner is set, plain strings otherwise. Dict-classified accounts (401k Person 1, OregonSaves) correctly show their owner pre-selected.
- **Selector brightness lowered** (`templates/setup_panel.html`): `.acct-category select` and `.acct-owner select` background changed to `#0d1524`.
- **All old-editor functions ported** (`templates/setup_panel.html`): Quick-panel action bar now has Validate, Save + Render All, Clone Scenario (prompt-based), and Delete Scenario (confirmation dialog with slug-typing). Delete disabled for default scenario.
- **Edit Scenarios button removed** (`src/scenario_shell.py`, `run.py`): Projection shell toolbar cleaned up — only "Scenario Setup" remains. `editor_url` parameter removed from `build_scenario_shell()`.
- **Definitions page link fixed** (`src/definitions_page.py`, `run.py`): "Open Config Editor" now points to `/finances/config/setup` instead of `/finances/config/`.
- **Cash Reserve tab** (`src/charts.py`): New projection tab between Liabilities and Assumptions. Plotly chart shows cash balance trace (blue), stepped phase-aware cash target (amber dashed), and below-target highlight (red, connectgaps=False) with phase-boundary vlines. Summary card below with per-phase target, minimum, years below, and status emoji.

## 2026-06-30

### Added

- **Deselect-all for column highlights** (`src/charts.py`): Double-click/double-tap any highlighted year header, click the "Account" rowlabel header, or press Escape to clear all column highlights.

- **`.data-col` attributes on all header and body cells** (`src/tables.py`): `_header_row()` emits `data-col='N'` and `data-year='Y'` on each `<th>`. `_data_row()` injects `data-col='N'` into each `<td>`. Required for cross-table column highlighting via `document.querySelectorAll('[data-col="N"]')`.

- **Mobile touch support for year highlighting** (`src/charts.py`): Event delegation on `document` with `e.target.closest('th[data-year]')` — works on both desktop and mobile regardless of DOM timing or scroll container nesting.

- **UI Engineering Lessons section in systemPatterns.md**: 8 hard-won lessons documented: sticky headers & overflow containers, header rowlabel pinning, overscroll dead space, dual-scroll sync, Plotly chart height matching, `overflow: clip` vs `hidden`, event delegation, `data-col` attribute requirements, and Tabulator.js evaluation.

### Changed

- **Surplus bar visualization removed** (`src/tables.py`): `_surplus_bar_cell()` function deleted. "Total Surplus Routed" row now uses standard `_data_row()` — simple bold numeric row like every other total row. The per-bucket breakdown is already visible in the individual Surplus Routing rows above it.

- **Cash Flow chart layout** (`src/charts.py`): Matched Portfolio chart exactly — height 420px (was 340px), margins `l=76,r=24,t=78,b=48` (was `l=80,r=24,t=72,b=48`), legend `bgcolor=rgba(0,0,0,0)` in Python layout, `Plotly.Plots.resize()` added after responsive relayout. Fixes legend-over-xaxis-title overlap and missing window-resize responsiveness on mobile.

- **Overscroll fix** (`src/charts.py`): `overflow: hidden` on `.datatable` clips cell content at the table boundary, preventing `scrollWidth` inflation from overflowing inline elements. Year column width increased 110→130px to prevent number clipping. JS scrollLeft clamping added as safety net.

- **Header rowlabel pinning** (`src/charts.py`): `syncHeaderScroll()` now applies `transform: translateX(scrollX)` to `th.rowlabel` and `boxShadow: scrollX + 'px 0 0 0 #182233'` to fill the translation gap.

- **Year-highlight handler** (`src/charts.py`): Switched from per-element listeners to event delegation on `document` — more reliable across DOM timing and scroll containers.

### Reverted

- **Tabulator.js migration** (commits `a035716` through `70d2119`): Evaluated Tabulator 6.3 for frozen columns and sticky headers. Rejected because Tabulator's `frozenColumns` and `headerVisible` require Tabulator's own internal scroll container, incompatible with full-height page-scrolled tables. Custom split-table approach restored from `a1e901c`.

### Decisions

- **Tabulator.js is a poor fit for full-height tables with page-level scrolling.** Context: Tabulator's sticky/frozen features need the table to be inside a Tabulator-managed viewport with internal scroll. NWN tables show all rows (no internal vertical scroll). Use native CSS/JS for page-scrolled tables; Tabulator is excellent for fixed-height viewport tables. Status: Adopted.

---

### Added

- **Liabilities Payoff Calendar** (`src/model.py`, `src/tables.py`, `src/charts.py`): New Liabilities tab between Gantt and Assumptions. Per-liability year-end balance columns (`liability_<slug>_balance`) stored in the DataFrame. Debt payoff Plotly trajectory chart (lines that stop at payoff via null insertion, payoff-year annotations, area fill). Amortization table with uniform column widths, payoff-year callout (✓), and type-colored row labels. Config-driven — works with any `[[liabilities]]` in the scenario TOML.

- **Hover tooltip cleanup** (`src/charts.py`): Removed redundant `<b>%{x}</b><br>` from every hovertemplate in all `hovermode="x unified"` charts (main net worth, cash flow, portfolio, liabilities, simulation). The shared x unified header already shows the year — repeating it per trace was clutter.

- **Main chart age-labels-as-annotations** (`src/charts.py`): Age labels separated from x-axis ticktext to fix hover tooltip inconsistency. Ages now rendered as independent Plotly annotations below the x-axis (y=-0.085 paper coords) at each 2-year tick. Ticktext shows just the year. Hover tooltip headers stay clean. Responsive JS hides age annotations below 1000px by toggling `annotations[N].visible`.

- **x-axis title standoff** (`src/charts.py`): Changed xaxis title from flat string to `dict(text="Year", standoff=28)` so the "Year" label can be independently positioned below tick labels and age annotations. Bottom margin bumped 88→100px (normal), 92→104px (compact).

### Changed

- **Debt payoff chart trace capping** (`src/charts.py`): After each liability's payoff year, subsequent balance values replaced with `None` so Plotly draws a gap instead of a flat zero line.

## 2026-06-29

### Added

- **Sticky table headers** (`src/charts.py`): Build-time table splitting via `_wrap_table_with_sticky_header()`. Each `<table class='datatable'>` is split into a `.sticky-header-wrap` (sticky header, no overflow ancestor → `position: sticky; top: 0` works) + `.table-scroll` (horizontal scroll container). Both tables use `table-layout: fixed` with explicit `<colgroup>` pixel widths (label=210px, each year=110px) so column alignment is guaranteed identical — no runtime measurement or clone-syncing needed.

- **Horizontal overscroll fix** (`src/charts.py`): Fixed by `table-layout: fixed` + explicit total width on both tables. `scrollWidth` now exactly matches sum of column widths — no overshoot past the last column. The `.table-scroll` wrapper handles all scroll/wheel/drag behavior.

### Changed

- **CSS** (`src/charts.py`): `.table-panel` loses `overflow-x: auto; cursor: grab` and gains `position: relative`. New `.sticky-header-wrap` (sticky, top:0, z-index:10, background/border-bottom) and `.table-scroll` (overflow-x:auto, cursor:grab, drag states). Split tables use `border-radius: 6px 6px 0 0` (header) and `border-radius: 0 0 6px 6px` (body) for continuous visual.

- **JS** (`src/charts.py`): Scroll/wheel/drag handlers now target `.table-scroll` instead of `.table-panel`. `syncLabels()` scoped to each `.table-scroll`'s child rowlabels. Year-highlight click handler unchanged — works across both tables via shared `data-col` attributes.

- **All datatable call sites** (`src/charts.py`): `accounts_html`, `cashflow_html`, `tax_html`, `portfolio_table_html` (×2), `table_html` (simulation) all pass through `_wrap_table_with_sticky_header()` in their respective build functions.

### Added

- **Favicon** (`src/charts.py`): Inline SVG favicon data URI in HTML `<head>` — dark rounded square with blue trend line over bar columns, matching the dark theme.

- **Mobile event-label defaults** (`src/charts.py`): On screens narrower than 768px, the chart now defaults to showing only key events (Show all unchecked, Keep key labels checked) on first load. User can toggle back manually.

- **Employee-only contribution columns** (`src/model.py`): New DataFrame columns `contribution_employee_trad_ira`, `contribution_employee_roth`, `contribution_employee_trad_ira_person1/2`, `contribution_employee_roth_person1/2` — employee-only retirement contributions excluding employer match.

### Changed

- **Cash Flow table** (`src/tables.py`): Per-person contribution rows now use employee-only columns and are labelled `Employee 401k/IRA — Person 1` / `Person 2`. Aggregate rows (`Traditional IRA / 401k contributions`, `Roth contributions`) also use employee-only totals so they match the sum of per-person rows. Employer match rows are shown separately. Per-person employer match rows now appear independently when non-zero (previously required both people to have non-zero match).

- **Household scenario TOMLs**: All 6 scenarios (default, comfortable, optimistic, restrictive, early-death-person1, early-death-person2) updated:
  - `retirement_contribution_percent` → 0.24 (hits $31K IRS cap from year 1)
  - `annual_401k_contribution_split` → 70/30 (trad/Roth)
  - Cash targets → $40K accumulation, $50K retirement, $30K survivor
  - Comments updated to match

- **Default scenario**: Stale comment on line 67 (`# 16%` → `# 24% of gross income ($31K IRS cap)`). Withdrawal policy comments updated.

### Fixed

- **Freed payment calculation** (`src/model.py`): All four sites where freed payments are computed (amortization payoff loop, SellHome liability payoff, auto_reduce active P&I) now use `monthly_base` (contractual P&I) instead of `monthly_total` (which included voluntary `monthly_extra`). Voluntary extra principal is no longer treated as permanently freed cash flow. Also added `monthly_base` to the liability state dict.

- **Event vlines hidden with annotations** (`src/charts.py`): `applyEventLabelVisibility()` JS now also toggles corresponding vline shapes when annotations are hidden. Previously only annotation text visibility was toggled, leaving vertical lines visible.

- **Cash Flow Roth contribution mismatch**: Total `Roth contributions` row was including employer-match Roth portions (5% of match via 95/5 split), creating a gap vs per-person rows. Fixed by making all aggregate contribution rows employee-only. The employer-match Roth portion ($391 in 2026) is now correctly contained within the `Employer match` row.

### Removed

- **Three early-mortgage scenario files**: `default-early-mortgage.toml`, `comfortable-early-mortgage.toml`, `optimistic-early-mortgage.toml` deleted. The early-mortgage scenario's `monthly_base` was also corrected to use `monthly_extra = 1000` before deletion.

### Added

- **Ordered-priority surplus routing** (`src/model.py`): `_apply_surplus_with_reserve_target` now distributes surplus as a strict priority chain via `*_surplus_order` instead of proportional-by-balance. Default order changed from `["taxable", "roth", "trad_ira"]` to `["roth", "taxable"]`. First non-excluded bucket receives ALL remaining surplus; if empty or excluded, falls through to the next. Cash remains the final backstop when no bucket in the order is available. Removed `_surplus_fallback_bucket` (no longer needed).

- **Roth IRA contribution caps on surplus routing** (`src/model.py`): New `_IRS_ROTH_IRA_LIMIT_*` constants, `_roth_ira_limit()` function (returns $7K under 50, $8K 50+ per person), and `_person_ira_contribution_to_roth()` helper. Household Roth surplus cap computed yearly: sum of per-person limits minus planned IRA contributions going to Roth. Applied via new `step_caps` parameter on `_apply_surplus_with_reserve_target`. Cap only active during accumulation (at least one person working); removed after both retire. Excess above cap spills to the next bucket in surplus_order.

- **SellHome reinvestment timing fix** (`src/model.py`): Pending reinvestments (e.g. `reinvest_to="taxable"`) are now processed inside the tax iteration loop, BEFORE the surplus sweep, so reinvestment proceeds reach their target bucket before the ordered priority applies. Previously ran after the loop, leaving no cash for reinvestment after the sweep.

- **Surplus Routing section in Cash Flow table** (`src/tables.py`): Dedicated rows for `Surplus to Roth`, `Surplus to taxable brokerage`, `Surplus to traditional IRA / 401k`. Data already tracked via `surplus_to_*` DataFrame columns.

### Changed

- **Scenario TOML surplus orders**: All 9 personal scenario files updated from `["taxable", "roth", "trad_ira"]` to `["roth", "taxable"]` for all three phases (accumulation, retirement, survivor). `restrictive.toml` kept its differentiated retirement/survivor `["taxable"]` orders unchanged. Sample scenarios left as-is.

### Fixed

- **Zero-surplus deficit branch owner-balance sync** (`src/model.py`): When a deficit is covered from cash and remaining excess cash is swept to a retirement bucket, `owner_balances` are now updated alongside the portfolio. Previously `_sync_retirement_bucket_totals` would overwrite the sweep with stale owner balances, causing Roth/trad_ira surplus additions to disappear during deficit years.

## 2026-06-24

### Fixed

- **Compare page — portfolio chart drop-to-zero bug.** Caused by JS `parseCSV()` using naive `line.split(',')` which split on commas inside quoted CSV fields. The `events_active` column contains comma-separated event labels (e.g. `🎉 Retirement (M), 🏛️ SS Begins (M)`), and 6 of 41 rows had those internal commas treated as field delimiters, shifting `taxable`/`trad_ira`/`roth` into wrong columns. Replaced with a state-machine `parseCSVLine()` parser in `src/scenario_shell.py` that tracks `inQuotes` and handles escaped quotes.
- **Compare page — delta chart bottom-left label overlap.** Y-axis `+$X.XXM` labels (wider due to `+` prefix) encroached on x-axis year labels in the corner. Increased `margin.l` (80→100), `margin.b` (56→72), `xaxis.ticklabelstandoff` (12→16), and `xaxis.title.standoff` (10→20) on the delta chart layout in `src/scenario_shell.py`.

## 2026-06-23

### Added

- **Phase 4 — Employer match and IRS 401(k) cap enforcement** (`src/model.py`, `src/tables.py`):
  - IRS employee elective deferral limits enforced at runtime: $23,500 base + $7,500 catch-up at age ≥ 50 (2025 values). Update `_IRS_401K_LIMIT_BASE` / `_IRS_401K_CATCHUP_EXTRA` in `src/model.py` annually.
  - New per-person config field `annual_401k_employer_match` (flat annual $). Always prefunded; routes through same `annual_401k_contribution_split` as employee. Person 1's household value: $5,688/yr, set in all 9 household scenario TOMLs.
  - New projection DataFrame / sidecar columns: `employer_match_total`, `employer_match_person1`, `employer_match_person2`, `person1_401k_over_irs_cap`, `person2_401k_over_irs_cap`.
  - Cash Flow tab: dedicated employer match row; amber ⚠ cap-exceeded warning banner.
  - Scenario Parameters: `401k employer match (annual)` diff row per person.
- **Scenario comparison page** (`src/scenario_shell.py`):
  - `compare.html` deployed at `/finances/compare.html` — reads sidecar CSVs and `simulation_summary.json` at runtime.
  - Scenario chip toggles (stable colour per slug, min 2 active), mode selector (deterministic / historical / monte_carlo).
  - Three Plotly charts: Total Net Worth trajectory, Investable Portfolio trajectory, Net Worth Delta (scenario − default).
  - KPI table with delta highlighting vs default; MC mode adds probability of success, worst-decile terminal NW, P10/P90, median first failure year, peak pressure rate.
  - Deep-linking via `?a=slug&b=slug` URL params; shell "Compare Scenarios" button pre-scopes to active vs default.
- **Scenario rename** (`admin_app.py`, `templates/config_editor.html`): `POST /rename-scenario` rewrites `[scenario]` block, moves TOML if slug changes, triggers offline render, redirects. Rename fields + button in config editor (disabled on default scenario).
- **Scenario deletion** (`admin_app.py`, `templates/config_editor.html`): `POST /delete-scenario` with slug-confirmation dialog; blocks deletion of default scenario; removes TOML + rendered output; triggers manifest refresh.
- **Two share-safe synthetic demo scenarios**: `sample-a.toml` (moderate: 7% equity, retirement 2038/2043, $82K/yr spending) and `sample-b.toml` (growth: 8.5% equity, retirement 2035/2037, $98K/yr, delayed SS to 70, $6K employer match). Both use Alex & Sam personas.

### Fixed

- Simulation tab legend responsive fix: `nwn-simulation` block added to `applyResponsiveChartLayout()` — legend moves below chart at ≤900px.
- Shell page: "Refresh Frame" button hidden on screens ≤980px; bracketed `[Mode]` suffix removed from scenario description text.
- Compare page: mode selector CSS background shorthand was malformed (missing comma between gradient layers), causing white fallback. Fixed to match shell page pattern.
- Compare page: y-axis title overlap fixed — `automargin: true` + `margin.l = 80` required alongside `standoff`; `standoff` alone is insufficient when left margin is too narrow.

---

## 2026-06-19 to 2026-06-22

### Added

- Monte Carlo simulation mode: seeded multi-run engine, `num_runs`, `seed`, `portfolio_return_volatility`; probability-band charts; stochastic KPI strip; Simulation tab with outcome-timing chart and yearly outcomes table.
- Historical-sequence simulation mode via `simulation.historical_returns_path` CSV; bundled starter dataset at `config/return_sequences/us_balanced_returns.csv`; turnkey without a user-supplied file.
- Configurable stochastic success/failure via `[monte_carlo.success]`: `failure_mode`, spending-funded threshold, home-equity/debt allowances, grace-period months.
- Normalized `ProjectionResult` contract in `src/model.py` shared by deterministic, Monte Carlo, and historical modes.
- Richer stochastic summary metrics: probability of success, spending shortfall, liquid depletion, net worth below zero, home-equity rescue; median/worst-decile terminal NW; first-failure distribution.
- Stochastic outcomes sidecar: `simulation_outcomes_yearly.csv` per run.
- Tax engine refactor: explicit yearly `YearlyTaxInputs` / `YearlyTaxOutputs` contracts in `src/tax_model.py`; `tax_breakdown_yearly.csv` sidecar; dedicated `Tax` tab in projection page.
- Federal bracket-based ordinary-income tax + Oregon state tax layer; SS provisional-income banding; configurable filing status per lifecycle phase; shared tax tables in `config/tax_tables/`.
- RMD modeling via `[taxes.rmd]`: forced traditional-account withdrawals from IRS life-expectancy factors.
- Richer account mechanics: taxable brokerage tracks cost basis vs. unrealized gains; Roth tracks contribution basis vs. earnings; optional basis seeding via `taxable_cost_basis`, `roth_contribution_basis`.
- Owner-level retirement bucket split: `trad_ira_person1/person2`, `roth_person1/person2` through projection pipeline; Accounts and Portfolio show per-person split; labels use configured person display names.
- Per-person `annual_401k_contribution_split` for routing employer-plan contributions proportionally between traditional and Roth.
- Account-level `owner` and `opening_balance_split` metadata in `[accounts]` inline tables for Monarch reclassification.
- `Expense` event `funding = "cash_reserve_first"` override; `expense_kind = "mandatory" | "discretionary"` categorisation.
- `SpendingShift` event type (`mode = "replace"`) for baseline spending regime changes.
- Survivor modeling improvements: survivor phase starts immediately after death; widow/er SS step-up via `survivor_ss_start_age`.
- Pre-retirement spending explicit precedence chain; `spending_basis = "real" | "nominal"` CPI indexing.
- `annual_take_home_is_net_of_retirement_contributions` payroll-prefunded flag.
- Phase-specific withdrawal policy (`[withdrawal_policy]`): per-phase cash targets, configurable withdrawal and surplus order.
- `SellHome` / `BuyHome` event improvements: proceeds preserved in cash; optional `reinvest_to`; real-estate property state tracking; `real_estate_appreciation` separate from CPI.
- Recurring events via `repeat_every_years` / `repeat_until_year` / `repeat_count`; `chart_first_occurrence_only` flag.
- Scenario comparison infrastructure: `compare.html`, deep-linking, delta chart (shipped 2026-06-23; listed here for completeness).
- Static definitions/reference page (`definitions.html`) linked from shell, projection pages, and config editor.
- Config editor: scenario clone, delete, rename; async render jobs with progress overlay; `Save + Render All`; timestamped backups; scenario-scoped projection/editor URL propagation.
- Public shell page: two-dimensional scenario + mode selector; iframe with version nonce; `Refresh Frame` control.
- Share-safe sample scenario (`scenarios/sample.toml`) with synthetic balances.
- `ignidash-comparative-analysis.md` and `ignidash-feature-port-plan.md` added to `docs/`.

### Fixed / Changed

- Main chart: 2-year x-axis ticks; age labels below year ticks; configurable chart title via `[display].projection_title`; event-label wrap and control strip.
- Gantt: denser row pitch, milestone vs span semantics, liability payoff milestones from projection output, survivor-period band, centered legend.
- Scenario Parameters: baseline-diff emphasis, `Show only differences` toggle, `Retirement ownership snapshots` card, `Tax output snapshot` card.
- Assumptions tab: baseline-diff support and `Show only differences` toggle.
- Horizontal table UX: JS `translateX(scrollLeft)` frozen first column + section bands, grab-to-pan, wheel-to-horizontal scroll.
- Portfolio tab: investable-only chart, projected-balances table, zero-taxable display cue, no cash bucket.
- KPI strip above main chart: Net Worth (EOY), Net Worth at Retirement, Retirement Age, Net Worth at End.
- `cash_return` separate from blended investable return; `wages.wage_tax_treatment` config.
- Cohesive dark theme across chrome, tables, and all Plotly charts.

## 2026-07-07 (State tax system — full 50-state coverage + Setup Panel selector)

### Added

- **State tax engine generalization** (`src/tax_model.py`): Replaced hardcoded `if name == "oregon"` with four-path dispatch. Added `STATE_TAX_ENGINES` registry, `KNOWN_NO_INCOME_TAX_STATES` set (9 states), and bracket-based state support via `calculate_progressive_tax()`. Oregon output verified byte-identical.
- **43 combined federal+state TOML files** under `config/tax_tables/` covering all 50 US states:
  - 9 no-income-tax: AK, FL, NV, NH, SD, TN, TX, WA, WY
  - 17 flat-rate: AR, AZ, CO, GA, IA, ID, IL, IN, KY, MA, MI, MS, NC, OH, PA, RI, UT
  - 21 progressive: AL, CA, CT, DE, HI, KS, LA, ME, MD, MN, MO, MT, ND, NE, NJ, NM, NY, OK, SC, VA, VT, WI, WV
  - 1 special engine: OR
- **State tax source registry** (`docs/references/state-tax-data-sources.md`): Tracks source URLs, access dates, standard deduction amounts, and notes per state. Quick reference for annual bracket updates.
- **`GET /api/tax-states` endpoint** (`admin_app.py`): Returns all 50 states with slug, name, file, enabled, tax_ss flag, bracket count.
- **State Tax dropdown** in Setup Panel Metadata tab (`templates/setup_panel.html`): Selector in Assumptions & Years section. Populates from API on load. Saves `table_set` to `[taxes].table_set`. States taxing SS marked with ⚠.

### Changed

- **`src/tax_model.py`** — `StateTaxSystem` dataclass gained `mode` and `brackets` fields. `resolve_state_tax_system()` uses engine registry + bracket detection. `estimate_state_taxes()` dispatches by mode.
- **`admin_app.py`** — `table_set` added to `_QUICK_CONTROL_MAP` and `TAX_TABLES_DIR` imported.
- **`templates/setup_panel.html`** — State dropdown, `populateStateDropdown()`, `selectStateInDropdown()`, and save wiring added.

### Docs

- **`docs/references/state-tax-data-sources.md`** — Created with source URLs, access dates, update workflow, and 50-state quick-reference table. Updated after each batch of states added.
- **`README.md`** — Rewritten with GUI-first onboarding, creator's note, novice Python install guide, feature tables, sample scenario descriptions, data source comparison, security notes, and donation links.

### Notes

- Maryland's county-level income tax (1.75%-3.2%) is not modeled — state-only brackets provided.
- Montana and Alabama are the only states with `tax_social_security = true` (they tax Social Security benefits).
- Several states' bracket thresholds were estimated from public sources and should be verified against the respective DOR publications before relying on exact figures.

