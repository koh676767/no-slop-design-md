# no-slop-design-md

Opinionated, copy-paste `DESIGN.md` blueprints and `SKILL.md` anti-slop UI guardrails designed for AI coding agents (Claude Code, Codex, Cursor, Gemini). Drop a `DESIGN.md` into your repo root so your coding agent stops generating generic purple-gradient SaaS clones.

## Why This Exists
In 2026, coding agents ship working code in minutes—but default UI output still suffers from "AI slop": neon purple-blue gradients, redundant glassmorphic cards inside cards, fake KPI counters, and walls of emoji bullets. A plain-text `DESIGN.md` at your repo root fixes this at the source.

## Anti-Slop Guardrails (`SKILL.md` Rules)
1. **Ban default SaaS cliches:** No purple-to-cyan hero gradients, no floating decorative blobs, no fake 99.99% testimonial badges.
2. **Enforce strict color budgets:** Maximum 1 neutral surface ramp + 1 primary accent + 1 semantic status color.
3. **Typography over boxes:** Use font weight, size contrast, and generous whitespace before adding borders or drop shadows.
4. **Real states only:** Every button, filter, and tab must mutate real state—zero dead placeholder controls.
5. **Mobile-first density:** Never hide core actions behind hover-only tooltips or fixed pixel widths.

## Included Archetype Blueprints
### 1. Swiss Editorial (`swiss-editorial.DESIGN.md`)
- **Surface:** `#F8F7F4` warm paper / `#111111` ink / `#D9381E` vermilion accent
- **Typography:** High-contrast serif display + grotesque body (`16px` floor, `1.6` line-height)
- **Layout:** Strict 12-column grid, hairline `1px` dividers, zero drop shadows

### 2. Scientific Instrument (`instrument.DESIGN.md`)
- **Surface:** `#0B0F14` obsidian / `#E6EDF3` crisp telemetry / `#2DD4BF` signal teal
- **Typography:** Tabular monospace for numbers, compact sans for labels
- **Layout:** Fixed-height telemetry panels, crisp `1px` borders, zero decorative blur

### 3. Quiet E-Ink Reader (`eink.DESIGN.md`)
- **Surface:** `#F4F1EA` / `#1C1917` / `#57534E` muted secondary
- **Layout:** Single `65ch` reading column, zero animations, keyboard-first navigation

## Related Experiments
- **PRIMORDIA** (Zero-dependency neuroevolution & artificial life): https://github.com/koh676767/primordia
- **Devlogs & Discussions:** https://dev.to/koh676767

Contributions and new non-slop `DESIGN.md` archetypes are welcome via Issues & PRs!
