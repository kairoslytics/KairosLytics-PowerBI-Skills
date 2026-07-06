# KairosLytics Power BI Skills

Claude Code skills for building Power BI dashboards end-to-end: dataset + design mockup in, a reviewed PBIP file out. Built for repeated use across KairosLytics dashboard/RFP projects — not tied to any single client engagement.

## What's here

| Skill | Does |
|---|---|
| `powerbi-pipeline` | **Orchestrator.** Runs the full sequence with hard gates: Discovery & Metrics brainstorm → Scaffold → Connect → Data Modelling → Reporting → Visual Self-Verification (screenshots the built report in Desktop and checks it against your mockup) → Validation → Evaluation & Handoff. Stops at a local PBIP for your review — never auto-publishes. |
| `powerbi-scaffold` | Creates a new PBIP folder/file structure from scratch. |
| `powerbi-connect` | Connects to a running Power BI Desktop instance or a Fabric workspace model. |
| `powerbi-datamodelling` | Profiles the connected model, plans and creates DAX measures, requires your explicit approval before applying anything, validates every measure before handoff. |
| `powerbi-reporting` | Builds report pages and visuals — reads real field/measure names from the live model, uses only valid Power BI visual types, never the schema properties that crash Desktop on open. |
| `powerbi-beautify` | Applies visual polish — colour theme, typography, container styling. Can ingest a design reference: either an exact reference PBIP (high confidence) or a screenshot/HTML mockup (estimated, with a mandatory confirmation step before applying anything). |

## Install (personal — available across all your projects)

```bash
git clone https://github.com/kairoslytics/KairosLytics-PowerBI-Skills.git ~/.claude/skills-src/KairosLytics-PowerBI-Skills
cp -r ~/.claude/skills-src/KairosLytics-PowerBI-Skills/powerbi-* ~/.claude/skills/
```

Verify:
```bash
claude skills list
```

Whenever this repo gets updated (a skill fixed or improved), re-pull and re-copy:
```bash
cd ~/.claude/skills-src/KairosLytics-PowerBI-Skills && git pull
cp -r ./powerbi-* ~/.claude/skills/
```

## Typical use

Point a Claude Code session at a project folder containing your dataset and any design mockup screenshots, then:

> "Use powerbi-pipeline to build a dashboard from this dataset. Here's a mockup of the look I want: [screenshots]. Let's start with the metrics discussion before building anything."

The pipeline will not scaffold anything until you've explicitly approved the metrics list and design direction in Stage 0.

## Complementary tooling (not included here, install separately if useful)

- **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** — GPL-3.0 marketplace plugins for PBIP authoring, live Desktop connection with screenshot capability, DAX/model governance hooks, and report/theme tooling. Install selectively (`pbip`, `pbi-desktop`, `semantic-models`, `reports`) — check that repo's README for exact install commands, which may change.
- **[Dashboard-Design/Power-BI-Design-Files](https://github.com/Dashboard-Design/Power-BI-Design-Files)** — MIT-licensed real `.pbix` dashboard examples. Not a skill; a source of exact design references for `powerbi-beautify`'s Step 2A. Convert a chosen `.pbix` to PBIP (Save As → Power BI Project in Desktop) before use.

## Notes

- These skills assume PBIP format throughout — save any Power BI report as a Power BI Project (not `.pbix`) before working with it here.
- `powerbi-pipeline`'s tool references (e.g. `mcp__powerbi-modeling-mcp__...`) assume a specific MCP/CLI naming convention. If you install different underlying tooling (e.g. the data-goblin plugins above), check their actual tool/command names and update the relevant skill files if they don't match.
- Nothing in this skill set publishes or deploys a report anywhere. Every run ends at a local PBIP file for manual review.
