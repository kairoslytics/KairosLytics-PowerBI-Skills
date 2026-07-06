---
name: powerbi-beautify
description: "Use when applying visual polish to an existing PBIP report — canvas resize, brand colour palette, consistent chart formatting, container styling, typography, and background treatment. Can ingest a design reference (a reference PBIP report, an HTML/image mockup, or both) and derive the palette/typography/layout from it. Run after powerbi-reporting to elevate raw visuals to presentation-ready quality. Can target all pages or a selected set."
---

# Power BI Beautify

Applies consistent visual polish across all pages of an existing `.pbip` report. Upgrades raw visuals to presentation-ready quality without changing any data bindings or measures.

---

## Step 1: Collect Polish Inputs

Before modifying any file, confirm:

1. **Report folder path** — where is `<n>.Report/definition/pages/`?
2. **Pages to beautify** — All pages, or a specific subset? (list page IDs)
3. **Canvas size** — keep `1280×720` (landscape / default) or resize to `1080×1920` (portrait / mobile)?
4. **Design source** — one of:
   - `Default` — use the built-in palette/typography in Step 3
   - `Custom values` — user supplies hex codes / font directions directly
   - `Reference file(s)` — user supplies a reference PBIP, an HTML/image mockup, or both → go to **Step 2**
5. **Background style** — `Dark` (near-black canvas) | `Light` (white/off-white) | `Brand` (primary colour wash)?
6. **Logo/image** — path to a logo PNG to embed, or skip?

If inputs are not provided, use the defaults defined in Step 3.

---

## Step 2: Design Reference Ingestion (Optional)

Only run this step if the user supplied a reference file in Step 1. There are two reference types, handled very differently — **do not treat them as equivalent**. A reference PBIP gives exact ground-truth values. An HTML/image mockup gives an approximation that must be confirmed before use.

### 2A — Reference is a PBIP report (highest reliability)

If the reference is a `.pbix`, ask the user to open it in Power BI Desktop and re-save as a Power BI Project (PBIP) first — this step requires the text/JSON structure, not a binary file.

Once a reference PBIP folder is available:

1. Read `<RefReport>.Report/definition/report.json` directly. Extract:
   - `themeCollection.baseTheme.name` and, if present, the full theme file at `StaticResources/SharedResources/BaseThemes/<name>.json`
   - `objects.dataColors` — the exact 8-slot data colour sequence
   - `objects.page.properties.background` — canvas background colour
2. Read 2–4 representative `visual.json` files from the reference (one `card`, one chart, one `slicer` if present). Extract from each `visualContainerObjects`:
   - `title` block: `fontColor`, `fontSize`, `fontFamily`, `bold`
   - `border` block: `show`, `color`
   - `background` block: `show`, `color`, `transparency`
3. Read 1–2 `page.json` files. Extract canvas `width`/`height` and note the relative position/size of major visual zones (header strip, KPI row, chart areas) as proportions of the canvas, so they can be rescaled if the target canvas size differs.
4. Compile a **Design Reference Summary** table (see format below) and present it to the user for confirmation before applying anything.

Because these values are read directly from structured JSON — not inferred from an image — they can be applied with high confidence and do **not** require the same visual-fidelity caveat as Step 2B. Treat this as equivalent to "Custom values" in Step 1, just sourced from a file instead of typed by the user.

### 2B — Reference is an HTML mockup or image (lower reliability — requires confirmation)

This path is interpretive: an HTML file or screenshot describes intended layout and style, but it is not machine-readable in the same structured sense as a PBIP, and — critically — once applied, there is no way to visually compare the finished PBIP visuals back against the reference. Errors here will not self-correct.

1. Read the HTML/CSS directly if provided as a file (do not guess from a description). Extract:
   - Colour values from CSS (`background-color`, `color`, `border-color`, gradient stops)
   - Font family and approximate size ratios between title / body / KPI text
   - Layout structure: header, filter strip, KPI row, chart zones — note the *relative* proportions (e.g., "KPI row is ~12% of page height," "two charts side by side at roughly 50/50 width")
2. If given only an image (no HTML/CSS source), describe explicitly what is being read from it — do not silently assume details that aren't visually clear (e.g., exact hex values from a screenshot are estimates, not exact matches).
3. Compile the same **Design Reference Summary** table as 2A, but mark every row sourced this way as `(estimated)`.
4. **Mandatory confirmation gate:**
   > "Here is what I extracted from the reference. Estimated values are marked — I cannot guarantee pixel-exact fidelity from an HTML/image reference, since I cannot visually compare the finished Power BI report back against it. Reply **approve** to proceed, or correct any values below."
5. Do not proceed to Step 4 (theme application) until the user approves or corrects the summary.
6. After applying, explicitly remind the user in the final report (Step 8) that a manual visual comparison against the original mockup is recommended — this reference type has no closed-loop verification.

### Design Reference Summary (format for both 2A and 2B)

```
📎 Design Reference Summary — Source: <Reference PBIP | HTML file | Image>

Colour Palette
  Primary    : #XXXXXX  (estimated)
  Secondary  : #XXXXXX
  Accent 1   : #XXXXXX  (estimated)
  Accent 2   : #XXXXXX  (estimated)
  Background : #XXXXXX
  Card BG    : #XXXXXX
  Text       : #XXXXXX

Typography
  Title font   : <family>, <size>, <weight>
  Body font    : <family>, <size>, <weight>
  KPI value    : <family>, <size>, <weight>  (estimated)

Layout
  Canvas       : <W>×<H>
  Header zone  : ~<%> of height
  KPI row      : ~<%> of height, <N> cards
  Chart zones  : <description of split, e.g. "2 charts, 50/50 left-right">

Confidence: High (PBIP source) | Estimated (HTML/image source)
```

---

## Step 3: Default Brand & Style Specifications

Use these only if Step 1 selected `Default`, or as a fallback for any value not resolved in Step 2.

### 3A — Colour Palette (Default)

| Role | Hex | Use for |
|------|-----|---------|
| Primary | `#1A73E8` | Main bar/column charts, key line |
| Secondary | `#34A853` | Comparison series, positive indicators |
| Accent 1 | `#FBBC04` | Highlights, warning KPIs |
| Accent 2 | `#EA4335` | Negative indicators, outliers |
| Neutral Dark | `#202124` | Canvas background (dark mode) |
| Neutral Mid | `#3C4043` | Card backgrounds, header bar |
| Neutral Light | `#F8F9FA` | Canvas background (light mode) |
| Text Primary | `#FFFFFF` | Labels on dark backgrounds |
| Text Secondary | `#9AA0A6` | Axis labels, subtitles |
| Border | `#5F6368` | Visual borders |

### 3B — Canvas Sizes

| Mode | Width | Height | `displayOption` |
|------|-------|--------|-----------------|
| Landscape (default) | 1280 | 720 | `FitToPage` |
| Portrait (mobile) | 1080 | 1920 | `FitToPage` |
| Custom | user-defined | user-defined | `FitToPage` |

### 3C — Typography

| Element | Font | Size | Weight |
|---------|------|------|--------|
| Page title | Segoe UI | 18px | Bold |
| Section header | Segoe UI | 13px | Semibold |
| Visual title | Segoe UI | 11px | Semibold |
| Axis labels | Segoe UI | 9px | Regular |
| KPI value | DIN / Segoe UI | 28px | Bold |
| KPI label | Segoe UI | 10px | Regular |

### 3D — Visual Container Defaults

Every visual should have:
```json
"visualContainerObjects": {
  "title": [{ "properties": {
    "show":       { "expr": { "Literal": { "Value": "true" } } },
    "text":       { "expr": { "Literal": { "Value": "'<Chart Title>'" } } },
    "fontColor":  { "expr": { "Literal": { "Value": "'#FFFFFF'" } } },
    "fontSize":   { "expr": { "Literal": { "Value": "11" } } },
    "fontFamily": { "expr": { "Literal": { "Value": "'Segoe UI'" } } },
    "bold":       { "expr": { "Literal": { "Value": "true" } } }
  }}],
  "border": [{ "properties": {
    "show":  { "expr": { "Literal": { "Value": "true" } } },
    "color": { "expr": { "Literal": { "Value": "'#5F6368'" } } }
  }}],
  "background": [{ "properties": {
    "show":         { "expr": { "Literal": { "Value": "true" } } },
    "color":        { "expr": { "Literal": { "Value": "'#3C4043'" } } },
    "transparency": { "expr": { "Literal": { "Value": "0" } } }
  }}]
}
```

### 3E — KPI Card Style

```json
"visualContainerObjects": {
  "title": [{ "properties": {
    "show": { "expr": { "Literal": { "Value": "false" } } }
  }}],
  "background": [{ "properties": {
    "show":         { "expr": { "Literal": { "Value": "true" } } },
    "color":        { "expr": { "Literal": { "Value": "'#1A73E8'" } } },
    "transparency": { "expr": { "Literal": { "Value": "15" } } }
  }}],
  "border": [{ "properties": {
    "show":  { "expr": { "Literal": { "Value": "true" } } },
    "color": { "expr": { "Literal": { "Value": "'#1A73E8'" } } }
  }}]
}
```

### 3F — Header / Title Bar Shape (if using a title visual)

Use a `textbox` visual spanning full page width (y=0, height=42):
```json
"visual": {
  "visualType": "textbox",
  "objects": {
    "general": [{ "properties": {
      "paragraphs": [{ "textRuns": [{
        "value": "<Report Title>",
        "textRunStyle": {
          "fontFamily": "Segoe UI",
          "fontSize": "18",
          "bold": true,
          "color": { "solid": { "color": "#FFFFFF" } }
        }
      }],
      "horizontalTextAlignment": "Left"
      }]
    }}]
  },
  "visualContainerObjects": {
    "background": [{ "properties": {
      "show":  { "expr": { "Literal": { "Value": "true" } } },
      "color": { "expr": { "Literal": { "Value": "'#1A73E8'" } } }
    }}],
    "border": [{ "properties": {
      "show": { "expr": { "Literal": { "Value": "false" } } }
    }}]
  }
}
```

---

## Step 4: Resize Canvas (if requested)

For each target page, update `page.json`:

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/report/definition/page/2.1.0/schema.json",
  "name": "<pageId>",
  "displayName": "<Page Display Name>",
  "displayOption": "FitToPage",
  "height": 1920,
  "width": 1080
}
```

> ⚠️ If resizing from 1280×720 to 1080×1920, all existing visual positions will need recalculating. Reflow visuals to portrait zones — see Step 5. If a design reference (Step 2) specified layout proportions, rescale those proportions to the new canvas rather than reusing the default zone table.

### Portrait layout zones (1080×1920)

| Zone | x | y | width | height | Use for |
|------|---|---|-------|--------|---------|
| Header | 0 | 0 | 1080 | 60 | Title bar |
| KPI row 1 | 0 | 70 | 1080 | 130 | Top 3 KPI cards |
| KPI row 2 | 0 | 210 | 1080 | 130 | Next 3 KPI cards |
| Main chart | 0 | 355 | 1080 | 380 | Full-width primary |
| Chart 2 | 0 | 750 | 1080 | 380 | Full-width secondary |
| Chart 3 | 0 | 1145 | 1080 | 380 | Full-width tertiary |
| Table / detail | 0 | 1540 | 1080 | 360 | Detail table |

---

## Step 5: Apply Colour Theme to `report.json`

Update `<n>.Report/definition/report.json` to embed the resolved data colour sequence — from Step 2 (design reference) if provided, otherwise Step 3A (default):

```json
"objects": {
  "dataColors": [{
    "properties": {
      "dataColor1":  { "expr": { "Literal": { "Value": "'#1A73E8'" } } },
      "dataColor2":  { "expr": { "Literal": { "Value": "'#34A853'" } } },
      "dataColor3":  { "expr": { "Literal": { "Value": "'#FBBC04'" } } },
      "dataColor4":  { "expr": { "Literal": { "Value": "'#EA4335'" } } },
      "dataColor5":  { "expr": { "Literal": { "Value": "'#4285F4'" } } },
      "dataColor6":  { "expr": { "Literal": { "Value": "'#0F9D58'" } } },
      "dataColor7":  { "expr": { "Literal": { "Value": "'#F4B400'" } } },
      "dataColor8":  { "expr": { "Literal": { "Value": "'#DB4437'" } } }
    }
  }],
  "page": [{
    "properties": {
      "background": { "expr": { "Literal": { "Value": "'#202124'" } } }
    }
  }]
}
```

---

## Step 6: Apply Visual-Level Styling

For each `visual.json` in the target pages:

1. **Detect visual type** from `visual.visualType`
2. **Apply matching container style**, using resolved values from Step 2 if a design reference was supplied, otherwise Step 3:
   - `card` / `multiRowCard` → KPI Card style (Step 3E)
   - `slicer` → minimal border, no background
   - `textbox` → header bar style if in header zone
   - All others → standard container style (Step 3D)
3. **Update title font colour** to the resolved text colour
4. **Ensure border is enabled** with the resolved border colour
5. **Ensure `drillFilterOtherVisuals: true`** is set

Do NOT modify:
- `visual.query` (data bindings)
- `visual.visualType`
- `position.x`, `position.y`, `position.width`, `position.height` (unless resizing canvas)

---

## Step 7: Slicer Styling

For each `slicer` visual:

```json
"visualContainerObjects": {
  "title": [{ "properties": {
    "show":       { "expr": { "Literal": { "Value": "true" } } },
    "fontColor":  { "expr": { "Literal": { "Value": "'#9AA0A6'" } } },
    "fontSize":   { "expr": { "Literal": { "Value": "10" } } }
  }}],
  "background": [{ "properties": {
    "show":         { "expr": { "Literal": { "Value": "true" } } },
    "color":        { "expr": { "Literal": { "Value": "'#3C4043'" } } },
    "transparency": { "expr": { "Literal": { "Value": "0" } } }
  }}],
  "border": [{ "properties": {
    "show":  { "expr": { "Literal": { "Value": "true" } } },
    "color": { "expr": { "Literal": { "Value": "'#5F6368'" } } }
  }}]
}
```

---

## Step 8: Verify and Report

After all files are updated:

```
✅ Beautify Complete

Design source : Default | Custom values | Reference PBIP | Reference HTML/image (estimated)
Pages updated : <N>
  📄 page001overview     → <N> visuals styled
  📄 page002timeanalysis → <N> visuals styled
  📄 page003outliers     → <N> visuals styled
  📄 page004executive    → <N> visuals styled

Canvas size   : <W>×<H> (landscape / portrait)
Colour palette: Default Google-inspired | Custom | From reference
report.json   : dataColors updated ✅

ℹ️  Reload <n>.pbip in Power BI Desktop to see changes.
ℹ️  Some formatting (axis colours, data label colours) may need fine-tuning in Desktop Format pane.
```

If the design source was an HTML/image reference (Step 2B), always append:
```
⚠️  Design source was an HTML/image reference, not a structured PBIP file.
    I cannot visually compare the finished report back against your mockup —
    please open the report in Desktop and manually check it against the
    reference before treating this as final.
```

---

## Rules

- Never modify data bindings (`query`, `queryState`, projections) — only modify `visualContainerObjects` and `position`.
- Never change `visualType`.
- Never remove existing `title` text — only update its style properties.
- Always preserve `drillFilterOtherVisuals: true`.
- If canvas is resized, recalculate ALL visual positions for the new canvas size.
- If custom hex codes are provided, replace default palette values but keep the same structural JSON.
- Always update `report.json` with the colour palette when running a full beautify pass.
- Do not add the `filters` property anywhere in `visual.json` — even during styling.
- When ingesting a reference PBIP (Step 2A), read values directly from its JSON/TMDL — never re-derive them from a screenshot of that same reference if the file itself is available.
- When ingesting an HTML/image reference (Step 2B), always mark estimated values as such and get explicit user approval before applying — never silently treat an estimate as exact.
- Never skip the Design Reference Summary confirmation gate (Step 2) when a reference file was supplied, regardless of how confident the extraction seems.
