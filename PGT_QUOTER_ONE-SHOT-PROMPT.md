# ONE-SHOT BUILD PROMPT — "WindowForge" PGT Instant Quoter

Copy everything below this line into a Claude Code session.

---

## MISSION

Build a production-grade, real-time window quoting application for a Florida PGT Windows dealer (Lansing Building Products). The app replaces the slow manual workflow in PGT's ClearQuote web software with a Tesla-configurator / GTA-garage style build experience: the user picks a window series, size, glass, frame color, grid, and options, and the price updates **instantly** on every change — no page reloads, no waiting on ClearQuote.

The app must ship as:
1. A responsive **web app** (primary deliverable, fully working by end of this session).
2. A **mobile app scaffold** for iOS and Android from the same codebase (Capacitor wrap of the web build, with store-ready config; actual store submission is out of scope but everything up to signing must be ready).

## CORE ARCHITECTURAL REQUIREMENT — READ FIRST

Real-time pricing is impossible if every slider tick hits ClearQuote. Therefore build **two cooperating systems**:

### System A — The Harvester (Playwright automation)
A Node.js + Playwright service that logs into ClearQuote, systematically enumerates the option space (series × window type × size grid × glass × frame × options), records the price for each combination, and writes results into a normalized local **price matrix** (SQLite via Prisma, or better if you judge so). It must:
- Read credentials from `.env` (`CLEARQUOTE_USER`, `CLEARQUOTE_PASS`, `CLEARQUOTE_URL`). NEVER hardcode credentials anywhere in the repo. Create `.env.example` and gitignore `.env`.
- Start in **exploration mode**: crawl the ClearQuote UI, dump the DOM structure of the configuration forms, and generate a machine-readable map (`option-schema.json`) of every field, dropdown, dependency, and constraint it finds. Save annotated screenshots to `/harvester/recon/` for human review.
- Then run **sampling mode**: rather than brute-forcing every combination (combinatorially explosive), sample intelligently — harvest prices along each option axis independently, plus a grid of size points (width × height in the increments ClearQuote allows), plus targeted interaction pairs (e.g., impact glass × size, since laminated glass cost scales with area). Fit the pricing model from samples: base price by type/series + per-square-foot or per-united-inch curves + option adders/multipliers. Validate the fitted model against a held-out set of freshly scraped quotes; report max/mean error. Target: within $1 or 0.5% on holdout, whichever is larger. If pricing turns out to be lookup-table-like rather than formula-like, fall back to denser sampling + interpolation and flag which cells are interpolated vs. exact.
- Be **polite**: throttle requests (configurable delay, default ≥2s between quote actions), run during a single authenticated session, retry with backoff, and stop cleanly on repeated errors. Never parallelize sessions against ClearQuote.
- Support **re-sync**: a CLI command (`npm run harvest -- --refresh`) re-samples a spot-check set, detects price drift, and triggers a fuller re-harvest only when drift is found. Store harvest date; the app UI must display "Prices synced: <date>" and warn if stale >30 days.
- **Verification mode**: given a completed quote from the app, replay it in ClearQuote and diff the price line-by-line. Expose as `npm run verify -- --quote <id>`. This is the trust anchor — the UI must offer a "Verify against ClearQuote" button per quote that queues this job.

### System B — The Configurator App
- **Stack**: Vite + React + TypeScript, Tailwind, Zustand for state, and Capacitor for iOS/Android wrapping. Pricing engine runs **client-side** from the exported price matrix/model (bundled JSON + fetched updates), so price updates are literally instant (<16ms) as options change.
- **Monorepo** (pnpm workspaces or turborepo):
  ```
  /packages/pricing-engine   ← pure TS, zero UI deps, fully unit-tested
  /packages/vendor-adapters  ← adapter interface + PGTClearQuoteAdapter
  /apps/harvester            ← Playwright service (System A)
  /apps/web                  ← configurator UI
  /apps/mobile               ← Capacitor project wrapping /apps/web build
  ```

### Modularity contract (MANDATORY — future Simonton support)
Define a `VendorAdapter` interface in `/packages/vendor-adapters` that both the harvester and the pricing engine consume. Nothing in the UI or engine may reference "PGT" or "ClearQuote" directly — only through the adapter. The interface must cover:
- `discoverSchema(page): OptionSchema` — Playwright-driven UI exploration of an unknown bidding tool.
- `enumerateOptions(schema): SamplingPlan`
- `fetchPrice(page, configuration): PriceResult`
- `mapToCanonical(vendorConfig): CanonicalWindowConfig` and the reverse.
Design `CanonicalWindowConfig` (type, operation, width, height, glassPackage, impactRating, frameMaterial, frameColor, grids, screens, complianceFlags, etc.) so a `SimontonAdapter` can be added later against a totally unknown software structure using the same Playwright-exploration approach. Document the adapter authoring process in `/docs/adding-a-vendor.md`.

## DOMAIN KNOWLEDGE — FLORIDA REQUIREMENTS (research these before coding the rules engine)

Before building the compliance layer, do web research and encode the following as first-class data in the app (a `compliance` module in the pricing engine):

1. **HVHZ (High-Velocity Hurricane Zone)** — Miami-Dade and Broward counties. Products there need Miami-Dade **NOA** approval. Per dealer practice below: aluminum is the Miami-Dade choice.
2. **Florida Product Approval (FL / FLPA numbers)** — every window config shown must surface its FLPA/product approval number when available; the harvester should capture it from ClearQuote if displayed.
3. **Wind-borne debris regions & design pressure (DP)** — Florida Building Code wind zones; impact glazing or shutters required in wind-borne debris regions. App should ask for the project's county/ZIP and flag non-compliant selections rather than hiding them.
4. **Turtle glass** — coastal counties with sea-turtle lighting ordinances require tinted glass on seaward-facing openings. Encode the dealer rule below (L4 vs E6 Low-E).
5. **Energy code** — FBC Energy Conservation; note U-factor/SHGC where ClearQuote exposes them.

Build compliance as **data-driven rules** (JSON rule files with county lists), not hardcoded ifs, so updates don't require code changes.

## DEALER RULES (from the dealer's ClearQuote training notes — encode ALL of these as defaults/validations in the adapter and UI; treat as authoritative dealer practice, and leave TODO comments where a rule is ambiguous so the dealer can confirm)

- Picture windows: use frame/series code **5440** when the picture window is mulled next to a casement; use **5420** for all other picture windows. (Encode as: picture-window frame code depends on adjacent-unit type.)
- Non-impact + mull bar (mulled/multi-unit) windows: navigate to the **multi-part** product path in ClearQuote. The harvester must handle this branch.
- Pricing: **ignore "Total List Price"** — capture and display the *other* price field shown in ClearQuote (identify it during recon; likely a net/dealer price). Flag both during recon screenshots so the dealer can confirm which one.
- Quote output: reports should be generated as **"Customer Copy"** and **"No Price"** variants — replicate these as the app's two PDF export types.
- **"GPA non-HVA"** — appears to reference a glass/product approval category distinct from HVHZ; capture the exact field during recon and encode. TODO: confirm meaning with dealer.
- **Laminated insulating glass = impact-rated.** Map glass packages accordingly in the canonical model.
- Low-E default: **always E6**, EXCEPT turtle-glass requirements → use **L4**.
- **Aluminum = Miami-Dade**: aluminum product line carries Miami-Dade approval; auto-select/require aluminum when the project county is Miami-Dade (or Broward/HVHZ). Series mapping: **ClassicVue 600 = aluminum**, **EnergyVue = vinyl**, **ignore Series 200 entirely** (exclude from harvest and UI).
- **NS** = upgrade tier of sliding glass doors — include as an option on SGD products.
- **Brand "Estate" = doors** — door products live under the Estate brand in ClearQuote.
- **FLPA** = Florida Product Approval number — display it on quotes.

## UI/UX SPEC — "Tesla / GTA garage" configurator

- Dark, cinematic stage: a large center canvas showing the window being built, options in a right-hand (desktop) / bottom-sheet (mobile) panel, and a **persistent live price** that animates (odometer-style rolling digits) on every change.
- Render the window itself as **parametric SVG/Canvas** (not stock photos): frame material/color, glass tint (E6 vs L4 turtle tint vs clear), impact-glass visual cue (subtle lamination sheen/badge), grid patterns (colonial, prairie, none) drawn live, mull bars for multi-unit configs, and correct aspect ratio as width/height sliders move. Smooth 200ms transitions. Use the frontend-design skill if available in this environment.
- Option flow (left-to-right progress like Tesla): Series/Material → Window Type → Size (sliders + numeric inputs, snapped to ClearQuote's allowed increments) → Glass (impact/non-impact, Low-E, turtle) → Color → Grids → Extras (screens, NS upgrade for SGDs) → Compliance check (county/ZIP) → Summary.
- Multi-unit builder: drag windows side-by-side to create mulled units (triggers 5440 rule and multi-part pricing path).
- Quote cart: multiple line items per project, project metadata (customer, address, county auto-detected from ZIP), PDF export in Customer Copy and No-Price formats, quote history persisted locally (IndexedDB) with optional export/import JSON.
- Show FLPA number, impact rating, HVHZ badge, and "Prices synced <date>" on the summary.
- 60fps interactions; price calc must never block the main thread (it won't — it's a lookup/formula).

## EXECUTION PLAN (follow in order, commit after each phase)

1. **Recon**: Playwright headed run against ClearQuote using `.env` creds. Map login flow, product tree (brands: WinGuard/EnergyVue/ClassicVue 600/Estate, per notes), configuration form fields, and both price fields. Output `option-schema.json` + annotated screenshots. Pause and summarize findings before proceeding; list any ambiguities (especially which price field is the "other price").
2. **Canonical model + adapter interface**: types, `PGTClearQuoteAdapter` skeleton, dealer-rules module, compliance data files (research Florida counties/HVHZ/turtle counties now).
3. **Harvester sampling + model fitting**: implement, run a scoped pilot (one series, one window type) end-to-end, validate error, then expand coverage. Persist matrix + fitted model; export `pricing-data.json` for the app.
4. **Pricing engine**: pure TS, consumes exported data, full unit tests including every dealer rule above.
5. **Configurator UI**: build to the spec above; wire engine; PDF exports; quote cart.
6. **Verification loop**: implement quote replay/diff against ClearQuote.
7. **Capacitor**: init iOS/Android projects, icons/splash, build instructions in `/docs/mobile-release.md` (store accounts/signing left to the dealer).
8. **Docs**: README with architecture diagram, harvest/re-sync runbook, `/docs/adding-a-vendor.md` for the future Simonton adapter.

## GUARDRAILS

- Throttle all ClearQuote automation; single session; no parallel scraping; abort on captcha/lockout signals and report to the user instead of retrying.
- Every displayed price must carry provenance: `exact (harvested)`, `fitted`, or `interpolated`, with a subtle indicator. Quotes exported to customers should recommend running verification first until the dealer trusts the model.
- Credentials only via `.env`; scrub them from logs and screenshots.
- If ClearQuote's UI differs materially from the notes (fields missing, different names), stop and present findings rather than guessing.

Begin with Phase 1 recon now.