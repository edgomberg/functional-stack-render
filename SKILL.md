---
name: functional-stack-render
description: >
  Renders optimizer output (pill-tray layout JSON) to Markdown pill-tray week file
  (Obsidian-compatible tappable checkboxes) + HTML dashboard widget + events.jsonl entry.
  Composes after functional-stack-optimizer. Use when user has an optimization JSON and
  asks "render my tray", "build my pill schedule file", "create my Obsidian tray",
  "update my dashboard pill widget", "make the pill tray file". Use even when user just
  says "show me the result" after running optimizer.
reads_lessons: []
composes_with:
  - functional-stack-optimizer
input_path: state/<user_id>-optimization.json
output_paths:
  - about-me/health/pill-tray-week-<YYYY-MM-DD>.md
  - wiki/widgets/pill-tray.html
  - tasks/events.jsonl (appended)
agentic_pattern_ref: "internal:karpathy-llm-wiki-render-from-canonical"
version: 0.1.0
license: MIT
---

# Functional Stack Render

Single-purpose: optimizer JSON → markdown pill tray + HTML widget + event log.

## When to fire

- "/functional-stack-render"
- "render my tray"
- "build my pill schedule file"
- "make the pill tray file"
- "update my dashboard pill widget"
- After `functional-stack-optimizer` completes

## When NOT to fire

- No optimization JSON yet (run survey → optimizer first)
- User wants different output format than the 3 targets

## Inputs

Reads `state/<user_id>-optimization.json` (output of `functional-stack-optimizer`).

## Outputs

3 destinations:

1. **Markdown pill tray** — `about-me/health/pill-tray-week-<YYYY-MM-DD>.md`
   - YAML frontmatter per findability-frontmatter
   - Tray 1 (AM) + Tray 2 (PM) tappable checkboxes
   - Loose schedule table
   - Removed-from-active section
   - Interaction warnings callout
   - Wiki-link back to `[[health/health-hub]]`

2. **HTML dashboard widget** — `wiki/widgets/pill-tray.html`
   - Compact card: today's tray count + next dose time + escalation flags
   - Embeddable in dashboard.html

3. **events.jsonl entry** — appended:
   ```json
   {"ts": "...", "source": "functional-stack-render", "kind": "health.supplement_protocol_week",
    "payload": {"week_start": "...", "protocol_phase": "...", "tray_pill_count": N}}
   ```

## How to run

```bash
python3 scripts/render.py --input state/ed-optimization.json --markdown-out about-me/health/pill-tray-week-2026-05-31.md --html-out wiki/widgets/pill-tray.html
```

## Composes with

- `functional-stack-survey` → `functional-stack-optimizer` → `functional-stack-render`

## License

MIT
