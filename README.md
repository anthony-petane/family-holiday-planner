# Family Holiday Planner

A Claude **skill** that plans a family holiday end to end — especially trips with babies, toddlers, or young children (and a dog). It produces two documents: a **Strategy Summary** (a wide set of options, so the family can pick a direction) and a full **Holiday Plan** (a day-by-day itinerary plus an objectively ranked reference appendix of every walk, activity, café and restaurant per location).

It is designed for [Claude Cowork](https://www.anthropic.com/) and Claude Code, which support skills.

## What it does

The skill runs as **two loops**:

- **Loop 1 — Strategy (go wide).** Broad discovery → hard filter → rubric scoring → a shortlist of 3–5 directions → the family picks one. Outputs a Strategy Summary document as a restart checkpoint.
- **Loop 2 — Detail (go narrow).** Accommodation → experiences → food → assembly, each with its own judge, run end to end without stopping. Outputs the full Holiday Plan document.

Everything that is researched is **objectively, equal-weight ranked and grouped per location** — walks, activities, cafés/cake/bakeries, and restaurants each get their own stack-ranked table, and the itinerary is built from the top of those ranked lists down (with every deviation justified). Rankings are auditable: a small `rankitems` helper sums fixed 1–5 sub-scores so the model never silently reorders.

## Structure

This skill uses **progressive disclosure** to stay lean:

```
SKILL.md                     # always-loaded spine: architecture, golden rules,
                             #   Phase 0/1, the family context block, phase map,
                             #   the rankitems helper, universal failure modes
references/
  phase2-strategy.md         # Loop 1 strategic options
  phase3-health.md           # passports, visas, EU entry, vaccinations, pet travel
  output1-strategy-summary.md
  phase4-accommodation.md    # Loop 2A
  phase5-experiences.md      # Loop 2B (walks/activities ranking)
  phase6-food.md             # Loop 2C (restaurants + café/bakery ranking)
  timing-module.md           # drive-time / nap-window / transfer timing models
  phase7-assembly.md         # Loop 2D
  output2-plan-template.md   # the full Holiday Plan document template
```

`SKILL.md` is a router: when it reaches a phase, it opens the matching `references/…md` file and follows it. This keeps the orchestrator's context small and lets each phase be handed to its sub-agent as a focused brief.

## Install

**Cowork:** download the packaged `.skill` and use **Save skill**, or drop this folder into your skills directory.

**Claude Code / manual:** copy this folder (`SKILL.md` + `references/`) into your skills directory (e.g. `~/.claude/skills/family-holiday-planner/`).

## Usage

Trigger it naturally, e.g.:

- "Plan a family holiday to Belgium in August with a toddler and our dog."
- "Help me plan a trip — two adults, a baby, ten nights, driving from the UK."

The skill asks for the details it needs (travellers and ages, dates, budget, the child's nap/bedtime routine, dog status, priorities) and runs from there.

## Notes & customisation

- **No personal data ships with this skill.** Examples use generic placeholders (`Adult 1`, `Adult 2`, `Child 1`, `Pet 1`). Your own trip details are supplied at runtime and stay in your output documents, not in the skill.
- **`planner_utils.py` is optional.** The deterministic maths (ages, calendar, budget split, ranking) is documented inline in `SKILL.md` as the canonical reference and can be run in-session. If you prefer a reusable module, lift those inline blocks into a `planner_utils.py` in your project folder.
- **Document output depends on a `docx` skill** to render the two Word documents. If one isn't available, the skill falls back to `python-docx`.
- **Family memory:** Phase 0 optionally reads a project `CLAUDE.md` for stored family details. That file is yours and is **not** part of this repo (see `.gitignore`).

## Scope & assumptions

This skill was built for **UK-based travellers** and reflects that in a few places: budgets are in **£**, the health/admin phase covers **GHIC, NHS, FCDO, and the EES/ETIAS** entry systems for British passport holders, and some drive examples assume a **ferry/tunnel crossing into Europe**. None of this is hard-wired into the logic — it's guidance text and examples — so adapting it to another home country is mostly a matter of swapping the currency and the entry-document section. The planning engine itself (ranking, nap-aware scheduling, walk caps, multi-base routing) is country-agnostic.

## Licence

MIT — see [LICENSE](LICENSE).
