---
name: powerbi-pipeline
description: "Use when running a full end-to-end Power BI PBIP build: dataset + mockup intake, collaborative metric/KPI brainstorming, scaffold, connect, data modelling, reporting, visual self-verification against the mockup, validation, and evaluation. All stages are gated. Never skip gates. Use this when the user gives a dataset and (optionally) a design reference and wants the full pipeline run from discovery through a review-ready PBIP."
---

# Power BI Pipeline (End-to-End)

Runs the full PBIP development pipeline in sequence with hard gates between stages. Every stage must pass its gate before the next begins. The goal of this pipeline is for the user's role to be **review and approve** at two points (metrics, and final output) — not to write DAX, position visuals, or debug schema errors by hand.

---

## Stage Status Table

Maintain and display this table throughout the run:

| Stage | Status |
|-------|--------|
| 0. Discovery & Metrics | Not Started |
| 1. Scaffold | Not Started |
| 2. Connect | Not Started |
| 3. Data Modelling | Not Started |
| 4. Reporting | Not Started |
| 5. Visual Self-Verification | Not Started |
| 6. Validation | Not Started |
| 7. Evaluation & Handoff | Not Started |

Update status to `In Progress → Complete / Blocked` in real time.

---

## Stage 0: Discovery & Metrics Brainstorm

**Purpose**: ground the entire build in an explicitly agreed metrics list and design direction *before* anything is scaffolded — so later stages execute against a settled spec instead of guessing mid-build.

### Inputs
- Raw dataset(s) — file path(s) or already-connected source
- Optional: mockup screenshot(s), reference PBIP, or written brief describing the desired look

### Actions

1. **Light dataset profile** (read-only, no PBIP yet):
   - List tables/sheets, column names, data types, approximate row counts
   - Identify likely fact vs. dimension tables, any obvious date column
   - This is reconnaissance for the conversation, not the full profiling done later in Stage 3

2. **Mockup ingestion** (if a screenshot/reference file was provided):
   - Read the image(s)/file(s) directly
   - Produce a Design Reference Summary (colour palette, typography, layout zones — mark every value `(estimated)` if source is image-only, or exact if source is a structured PBIP)
   - Identify anything in the mockup that implies a **custom visual build** (icon-badge cards, toggle/bookmark buttons, embedded image panels, HTML-content visuals) — list these separately as "flagged for confirmation," not silently included or silently dropped

3. **Metrics brainstorm** (conversational, iterative):
   - Ask: business goal, primary audience, must-have KPIs
   - Cross-reference what the mockup visually implies (e.g. a KPI strip with 6 cards implies 6 headline measures) against what the dataset can actually support
   - Propose a candidate metric list: name, plain-language definition, which table/columns it draws from, suggested display folder
   - Iterate with the user — this is a conversation, not a one-shot proposal. Revise based on feedback.
   - Do **not** write any DAX yet. This stage is definitional only.

4. **Present the combined brief** for approval:
   - Final metrics list (name + definition + source columns)
   - Design Reference Summary (if a mockup was provided)
   - List of flagged custom-visual items, with a plain question: "build these, skip these, or simplify to a native-visual equivalent?"
   - Proposed page structure (page names, and which metrics/visuals go on each)

**Gate 0→1**: User has explicitly approved:
- The final metrics list ✅
- The design reference / style direction (or confirmed "no reference, use defaults") ✅
- A decision on every flagged custom-visual item (build / skip / simplify) ✅

Do not scaffold anything until this approval is given. This is the single most important gate in the pipeline — every downstream stage executes against what's approved here rather than re-litigating scope mid-build.

---

## Stage 1: Scaffold

**Skill**: `powerbi-scaffold`

Actions:
- Collect project name, target folder, overwrite policy from user
- Create full PBIP folder and file structure
- Copy `CY25SU12.json` base theme from an existing project
- Write `version.json`, `report.json`, `pages.json`, `definition.pbir`, `definition.pbism`
- Create TMDL stub files (real export happens in Stage 3)

**Gate 1→2**: All required files exist and pass schema checks:
- `<n>.pbip` ✅
- `definition.pbir` pointing to `../<n>.SemanticModel` ✅
- `definition/version.json` with `versionMetadata/1.0.0` ✅
- `definition/report.json` with `themeCollection` + `resourcePackages`, no `name`/`displayName` ✅
- `definition/pages/pages.json` with `pagesMetadata/1.0.0` ✅
- `definition.pbism` ✅

If any file fails → fix before proceeding. Do not move to Stage 2 with broken scaffold.

---

## Stage 2: Connect

**Skill**: `powerbi-connect`

Actions:
- Ask: Local or Fabric Workspace?
- List instances / workspaces with fuzzy resolution
- Confirm selection before connecting
- Verify connection with `GetLastUsed` + `database_operations List`
- Export live model TMDL to `<n>.SemanticModel/definition/` via `ExportToTmdlFolder`

**Gate 2→3**:
- Active connection confirmed via `GetLastUsed` ✅
- `ExportToTmdlFolder` succeeded and `expressions.tmdl` exists ✅

If export fails or `expressions.tmdl` is missing → fix before proceeding. A missing `expressions.tmdl` will cause "The import X matches no exports" on Desktop open.

---

## Stage 3: Data Modelling

**Skill**: `powerbi-datamodelling`

Actions:
- Use the metrics list **already approved in Stage 0** — do not re-run business-context discovery from scratch, only confirm nothing has changed
- Profile all tables, columns, relationships via MCP (full profile this time, not the light Stage 0 pass)
- Run DAX profiling queries for data shape and value ranges
- Build column keep/hide plan with rationales
- Write DAX for every measure in the approved Stage 0 list, with display folders and format strings
- Present the DAX plan for a final technical check (this is a lighter confirmation than Stage 0's approval, since scope was already agreed — flag only if profiling reveals the data doesn't actually support a metric as originally defined)
- Apply approved measures and column changes
- Validate every measure with `dax_query_operations Validate`
- Re-export TMDL after changes

**Gate 3→4**:
- Every measure from the Stage 0 approved list has been created ✅
- All measures validate clean (zero failures) ✅
- Any data-supportability conflicts found during profiling have been resolved with the user ✅
- `ExportToTmdlFolder` run after measure creation ✅

Never proceed to reporting with unvalidated measures, or with measures that silently deviate from what was approved in Stage 0.

---

## Stage 4: Reporting

**Skill**: `powerbi-reporting`

Actions:
- Build the page structure agreed in Stage 0
- Resolve all field and measure names from the live model (never hardcode)
- Build every **native-visual** item using the standard visual type reference and layout zones
- For every item flagged in Stage 0 as "build" (custom visuals — icon cards, toggle buttons, image panels, HTML-content visuals): build them now, but treat each as its own mini-checkpoint — confirm the approach before spending significant effort if it deviates meaningfully from a standard pattern
- Apply the approved design reference (colours, typography, layout proportions) from Stage 0
- Write all `page.json` and `visual.json` files
- Update `pages.json` with all new page IDs

**Gate 4→5**:
- All `page.json` files exist ✅
- All `visual.json` files exist ✅
- Every visual references only fields that exist in the live model ✅
- `pages.json` updated with all new page IDs ✅
- No `filters` property used inside any `visual` block ✅
- No invalid `visualType` values used ✅
- Every metric from the Stage 0 approved list appears in at least one visual ✅

---

## Stage 5: Visual Self-Verification

**Purpose**: this is the stage that closes the loop the rest of this pipeline can't close on its own — comparing what was actually built against what was asked for, visually, not just structurally.

### Step 5A — Capture

This pipeline verifies against **Power BI Desktop only**. The report is never published, deployed, or shared to a workspace/web view as part of this pipeline — see the Publishing Boundary note at the end of this stage.

1. Close the PBIP **without saving** and reopen it (standard convention after any Claude Code/MCP edit — Desktop's in-memory view goes stale otherwise).
2. Refresh any calculated objects/visuals that prompt for it.
3. Navigate to each report page in sequence.
4. Use a local screenshot utility available in the current environment (e.g. a PowerShell script calling into the Windows API, or a Python script using a screen-capture library) to capture the active Power BI Desktop window for each page. Save each capture alongside the project, e.g. `<n>.SemanticModel/../verification/<pageId>.png`.
5. **If no screenshot utility is available or permitted in this environment**: state this plainly — "I don't have a way to capture a screenshot of Power BI Desktop in this environment. Stage 5 will be skipped; please compare each page to the mockup manually before treating this as final." Do not fabricate or assume a visual check happened, and do not mark Gate 5→6 as passed on the comparison sub-checks — mark it passed only on the explicit-skip condition.

> **Publishing Boundary**: this pipeline's output is always a **local PBIP file for your review** — never a published report. Publishing to a Power BI service workspace, a Fabric "publish to web" link, or any other shared/hosted destination is a distinct, separate action that this pipeline never performs on its own, regardless of how clean the Stage 7 evaluation result is. If the user wants to publish afterward, that is a new, explicitly requested action taken after they've reviewed and approved the local file — never bundled into this pipeline's automatic scope.

### Step 5B — Compare

For each page with an approved mockup/design reference from Stage 0:
- Compare the captured screenshot against the reference on: layout zone placement, colour palette adherence, presence of all approved KPIs/charts, and any flagged custom visuals (did they render as intended, or fall back to something broken/default?)
- Note this comparison is **judgment-based, not pixel-diffing** — treat findings as "likely matches" or "likely diverges," not exact measurements

### Step 5C — Remediate or Report

- For discrepancies fixable within existing skills (wrong colour applied, visual in wrong position, missing title) → fix via `powerbi-beautify` or a direct `visual.json` edit, then re-capture and re-compare
- For discrepancies **not** fixable this way (a custom visual didn't render as intended, a chart type doesn't match the reference) → do not attempt an increasingly elaborate workaround. Log it plainly as a discrepancy for the user to review.

**Gate 5→6**:
- Screenshot comparison attempted for every page with a design reference, OR explicitly stated as skipped with reason ✅
- All fixable discrepancies addressed ✅
- All non-fixable discrepancies documented in a Discrepancy Log (see Output Contract) ✅

---

## Stage 6: Validation

Actions (inline — no separate skill):

### 6A — DAX measure re-validation
Run `mcp__powerbi-modeling-mcp__dax_query_operations` with `operation: "Validate"` for every measure used in visuals.

### 6B — Schema scan
Grep all `visual.json` files for forbidden properties:
- `"filters"` inside visual block → P0: remove immediately
- Invalid `visualType` values (e.g. `barChart`, `pivotTable`) → P0: replace with correct type
- Missing `$schema` property → P0: add correct schema URI

### 6C — Field binding check
For every visual, confirm `Entity` and `Property` values exist in the live model.

### 6D — File structure check
Confirm:
- All pages in `pageOrder` have a corresponding `page.json` ✅
- All visual directories have a `visual.json` ✅
- `CY25SU12.json` exists in `StaticResources/SharedResources/BaseThemes/` ✅

**Issue severity:**

| Severity | Description | Action |
|----------|-------------|--------|
| P0 | Schema violation, invalid visual type, missing required file | Block — fix before Stage 7 |
| P1 | Missing title/border, wrong format string, unsorted axis | Fix in place, note in report |
| P2 | Cosmetic, suboptimal layout | Note for user review |

**Gate 6→7**: Zero P0 issues. All P1 issues fixed or acknowledged.

---

## Stage 7: Evaluation & Handoff

Actions (inline):

Assess the completed report against the original Stage 0 brief:

| Dimension | Questions |
|-----------|-----------|
| Metric coverage | Does every approved Stage 0 metric have a visual? |
| Design fidelity | Per Stage 5's comparison — does the report visually match the approved reference? |
| Audience fit | Does visual density match the stated audience? |
| Data accuracy | Do DAX results match profiling queries from Stage 3? |
| Completeness | Are all requested pages built? |
| Reliability | Will the report open cleanly in Desktop? |

Produce a readiness decision:

| Status | Condition |
|--------|-----------|
| ✅ Ready | All gates passed, all metrics covered, no P0/P1 issues, no unresolved visual discrepancies |
| ⚠️ Ready with Conditions | Minor gaps, P2 issues, or documented visual discrepancies acceptable for review |
| ❌ Not Ready | Any P0 issue open, metric coverage incomplete |

**Gate 7 output**: Status must be `Ready` or `Ready with Conditions` before handoff.

---

## Output Contract

After all stages complete, return:

```
✅ Pipeline Complete — Ready for Your Review

Project     : <n>
Location    : <TargetFolder>/<n>.pbip

Stage Summary:
  0. Discovery & Metrics       ✅  <N> metrics approved, design reference: <Yes/No/Estimated>
  1. Scaffold                  ✅  <N> files created
  2. Connect                   ✅  <model name> @ localhost:<port>
  3. Data Modelling            ✅  <N> measures created, all validated
  4. Reporting                 ✅  <N> pages, <N> visuals
  5. Visual Self-Verification  ✅  <N> pages compared / Skipped: <reason>
  6. Validation                ✅  0 P0, <N> P1 resolved
  7. Evaluation                ✅  Status: Ready / Ready with Conditions

Discrepancy Log (from Stage 5):
  - <page/visual> : <what doesn't match the mockup and why it wasn't auto-fixed>
  - (none if empty)

Custom visuals built vs. deferred (from Stage 0/4):
  - <item> : Built / Deferred — <reason>

Open <n>.pbip in Power BI Desktop to review.
Your review checklist:
  - Check items in the Discrepancy Log above against the original mockup
  - Confirm any deferred custom visuals meet your expectations as native-visual substitutes
  - TopN filters on [chart names] must be set manually via Filters pane
  - Data sources require files at: <paths from expressions.tmdl>

This file has not been published anywhere. It's local, on disk, for your review only.
When you're ready to publish, tell me explicitly and I'll treat that as a new,
separate action — it does not happen automatically from this pipeline.
```

---

## Hard Rules — Never Break

| Rule | Detail |
|------|--------|
| No stage skipping | Every gate must be passed in order |
| No scaffolding before Stage 0 approval | Metrics list and design direction must be explicitly approved before any PBIP file is created |
| No re-litigating scope mid-build | Stages 1–4 execute against the Stage 0 approved brief; if something must change, flag it explicitly rather than silently deviating |
| No fuzzy name connect | Always confirm workspace/model with user before connecting |
| No unvalidated measures in visuals | All measures must pass `Validate` before Stage 4 |
| No fabricated visual verification | If screenshot capture isn't available, say so explicitly — never claim a visual check occurred if it didn't |
| Never publish without separate explicit request | This pipeline stops at a local PBIP for the user's review. Publishing/deploying to a workspace, service, or web link is never automatic — even after a `✅ Ready` Stage 7 result — and only happens if the user asks for it as a distinct next action |
| No silent custom-visual handling | Every custom-visual item flagged in Stage 0 must have an explicit build/skip/simplify decision, never assumed |
| No P0 to evaluation | Fix all P0 schema/type issues before Stage 7 |
| No hardcoded field names | Always resolve from live model |
| No `filters` in visual.json | Property is not in schema — causes Desktop crash |
| Always export TMDL | Run `ExportToTmdlFolder` after Stage 2 and after Stage 3 |
