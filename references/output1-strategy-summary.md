<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## OUTPUT 1 — STRATEGY SUMMARY DOCUMENT

Produce this document before starting Loop 2.
It is the restart checkpoint — if Loop 2 doesn't land well, the family
returns here without losing the Loop 1 work.

**Spawn a Document Agent (Sonnet).** Set `model: DOCUMENT_MODEL` (from
configuration block) in the Agent tool call. Pass the agent:
- All Loop 1 content: family profile summary, all options considered with
  one-sentence verdicts, chosen direction and reasons, base strategy,
  city-stop plan, pre-travel checklist (from Phase 3 agent output)
- Instruction to locate and read the `docx` skill, then follow it to generate
  the file. Do NOT hardcode an absolute path — resolve it at runtime, because
  the plugin cache path differs per machine/session. Find it by name, e.g.
  search the active skills directories for `**/docx/SKILL.md`
  (`find` / Glob on the skills root, or check the available-skills list). If
  the `docx` skill genuinely cannot be found, fall back to `python-docx` with
  standard formatting.
- Output path: workspace folder

The agent returns the file path. Present it to the user.

```
Strategy Summary: [Destination], [Dates]

1. Family Profile
   - Travellers and ages (computed at travel date)
   - Dog details if applicable
   - Top 3 priorities

2. Options Considered
   For each option presented: name, one-sentence summary, why it was or
   wasn't chosen.

3. Chosen Direction
   - The selected option
   - The key reasons it was chosen
   - Base strategy and city-stop positioning (if applicable)
   - Transport approach

4. Pre-Travel Flags
   - Passport expiry status for each traveller
   - Visa requirement (if any) + lead time
   - Vaccinations recommended/required + lead time
   - Car seat plan
   - Travel cot plan

5. Loop 2 Restart Checklist
   Everything Loop 2 needs if restarting from this point:
   confirmed travel dates, destination, chosen base strategy, budget,
   child's routine details, dog status.
```

---
