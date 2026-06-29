---
name: family-holiday-planner
description: >
  Use this skill whenever a user wants help planning a family holiday, trip, or
  vacation — especially with babies, toddlers, or young children under 12.
  Triggers on: "plan a holiday", "help me plan a trip", "going to X with a
  toddler", "build an itinerary", "plan our family vacation", "travel with a
  baby", or any travel planning request where a child is mentioned or implied.
  Two loops: Loop 1 goes wide (strategic options, family picks direction, outputs
  a Strategy Summary doc as a restart checkpoint); Loop 2 runs end-to-end
  without stopping (accommodation, experiences, food, assembly — each with its
  own judge) and outputs the full holiday plan. Two files total. NOT for: solo
  travel, adults-only trips, business travel, or trips with no children.
---

# Family Holiday Planner

Two loops, two output documents.

**Loop 1** goes wide — multiple strategic directions, family picks one, a
Strategy Summary document is produced. If Loop 2 doesn't land well, this
document is the clean restart point.

**Loop 2** runs end-to-end without stopping for confirmation. Four sub-phases
(accommodation, experiences, food, assembly), each with its own judge. The
full holiday plan document is produced at the end.

---

## HOW THIS SKILL IS STRUCTURED — READ FIRST

This `SKILL.md` is the **always-loaded spine**: agent architecture, golden rules,
Phase 0/1, the family context block, the phase map, and the universal failure
modes. The deep per-phase detail lives in **`references/` files loaded on demand**
— this keeps the orchestrator's context lean and lets each phase be handed to its
sub-agent as a focused brief.

**Convention:** when you reach a phase below, its stub names a `references/…md`
file. **Open that file and follow it in full before doing the phase's work** —
the stub is only a pointer, never the whole instruction. Resolve the path
relative to this skill's own directory (the `references/` folder sits next to
`SKILL.md`). The ranking helper (`rankitems`) and the family context block stay
here in the spine because multiple phases depend on them.

---

## AGENT ARCHITECTURE

This skill uses a **multi-agent design**. Run the orchestrating session on
**Opus**. Research and document-generation tasks are delegated to sub-agents
via the `Agent` tool.

### Model configuration

Change these values here — every spawn instruction references them by name.

```
ORCHESTRATOR_MODEL = "opus"      # the session running this skill
GENERATE_MODEL     = "haiku"     # wide candidate generation, simple attribute fill
RESEARCH_MODEL     = "sonnet"    # Destination Intel, Pre-Travel, Accommodation, Experiences, Food
SCORE_MODEL        = "sonnet"    # assigns 1–5 rubric sub-scores (Python does the sum)
DOCUMENT_MODEL     = "sonnet"    # Output 1 and Output 2 Document Agents
```

**Guiding principle: the more formalised the rubric, the cheaper the model that
can apply it.** Most "judgment" in this skill is *applying explicit criteria* —
Sonnet does that ≈ as well as Opus once the criteria are written down. Reserve
Opus for the one or two genuinely cross-cutting reasoning steps. Cost ratios
(approx, per token): Opus→Sonnet ≈ 1/5; Opus→Haiku ≈ 1/10 — so Haiku is right for
bulk generation, wrong for judgment.

### Model responsibilities (three tiers)

| Tier | Model | Tasks |
|---|---|---|
| Generate / extract | **GENERATE_MODEL (Haiku)** | Phase 2 wide candidate generation; simple attribute fill; terse structured returns |
| Apply rubrics | **RESEARCH_MODEL / SCORE_MODEL (Sonnet)** | All research agents; Phase 2 rubric sub-scoring; the accommodation / experiences / food judges; document generation |
| Cross-cutting reasoning | **ORCHESTRATOR_MODEL (Opus)** | Orchestration; the **final shortlist pick** (Phase 2 Stage D); strategic synthesis (Phase 2 Step 3); the **Assembly judge** (Phase 7) |
| Code | **Bash + `planner_utils.py` (inline)** | All Python — ages, dates, timing, budget, longlist, power-nap, rubric summation. Never delegate to an agent |

> Rule of thumb when in doubt: a step with a written rubric/checklist → Sonnet;
> a step weighing many constraints with **no** rubric → Opus. What moves off Opus
> vs the old design: the accommodation, experiences and food judges (they apply
> hard checks + a defined rubric). Keep Opus on the **Assembly judge** — it is the
> only step holding the whole trip's competing constraints at once — and on the
> final shortlist pick, so a human-legible score can be overridden with reasoning.

### Shared deterministic module — `planner_utils.py`

All repeated Python lives in `planner_utils.py`, which is kept in the **project /
workspace folder alongside CLAUDE.md** — NOT in the skill cache (saving the skill
via the UI persists SKILL.md only). Resolve it at runtime from the project folder
(`find . -maxdepth 2 -name planner_utils.py`), as CLAUDE.md instructs; never assume
the skill directory. It is not pasted into each phase. It does arithmetic and date maths only — it never decides
anything. The LLM assigns 1–5 sub-scores; this module computes the weighted total
so ranking is deterministic and auditable. Commands:

```
python3 planner_utils.py ages --travel YYYY-MM-DD --return YYYY-MM-DD --person Name=YYYY-MM-DD ...
python3 planner_utils.py calendar --start YYYY-MM-DD --nights N
python3 planner_utils.py budget --total T --transport X --nights N --expected E
python3 planner_utils.py activitydays --nights N --transfer K --lowkey L
python3 planner_utils.py powernap --nap HH:MM --push MIN --bedtime HH:MM
python3 planner_utils.py score --candidates candidates.json --priorities "walking,nature,food" --shortlist 5 [--no-dog]
python3 planner_utils.py rankitems --items items.json    # equal-weight per (base x category) ranking for the appendix
python3 planner_utils.py selftest    # verify the module after any edit
```

Wherever a phase below shows an inline Python block (ages, calendar, budget,
longlist, power-nap), prefer the matching `planner_utils.py` command. The inline
blocks are kept as the canonical reference for what the module computes.

**Inline ranking reference (`rankitems`) — self-contained.** If
`planner_utils.py` exists in the project folder, add this function there and
call it; if it does not, run this block inline in-session (Bash). Either way
Python owns rank + total — the model never reorders a ranked list. Used by the
Experience Judge (Walks, Activities) and the Food Judge (Cafés/Cake/Bakeries,
Restaurants), for both the appendix and itinerary selection.

```python
# rankitems — equal-weight ranking. items.json (one per base x category):
# {"base":"Coast base","category":"walk",
#  "criteria":["scenery","dog","child_buggy","proximity"],
#  "items":[{"name":"Dune trail","link":"https://...",
#            "scores":{"scenery":5,"dog":4,"child_buggy":3,"proximity":5},
#            "in_plan":True,"note":"off-lead, 10 min"}]}
import json, sys
def rankitems(path):
    d = json.load(open(path)); crit = d["criteria"]; rows = []
    for it in d["items"]:
        sc = it["scores"]
        miss = [c for c in crit if c not in sc]
        if miss: raise ValueError(f'{it["name"]}: missing {miss}')
        total = sum(int(sc[c]) for c in crit)               # EQUAL WEIGHT
        rows.append((total, int(sc.get("proximity", 0)), it["name"], it))
    rows.sort(key=lambda r: (-r[0], -r[1], r[2]))           # tie: closer, then A-Z
    out = {"base": d["base"], "category": d["category"], "criteria": crit, "ranked": []}
    for rank, (total, _, _, it) in enumerate(rows, 1):
        out["ranked"].append({"rank": rank, "total": total, "max": len(crit)*5,
            "name": it["name"], "link": it.get("link", ""),
            "scores": {c: int(it["scores"][c]) for c in crit},
            "in_plan": bool(it.get("in_plan", False)), "note": it.get("note", "")})
    return out
if __name__ == "__main__":
    print(json.dumps(rankitems(sys.argv[sys.argv.index("--items")+1]),
                     ensure_ascii=False, indent=2))
```

### Measure before further token tuning

Before optimising token cost further, measure where it goes. Almost certainly the
top two consumers are the Accommodation Chrome/Airbnb scrape and the parallel
Destination Intel agents — discovery is cheap by comparison. After a real run,
skim the transcript for per-phase spend and optimise the top two, not the cheap
phases. A server deployment is **not** recommended: it adds ops burden, secrets,
and latency for trivial compute — the sandbox Bash + `planner_utils.py` already
gives free local execution; the value here is LLM judgment, not heavy compute.

### Seven agent types used in this skill

| Agent | Phase | Model | Spawned when |
|---|---|---|---|
| Broad Discovery | Phase 2 (Step 1b) | RESEARCH_MODEL | Destination open or country fixed — generates 10–15 high-level concepts before deep research |
| Destination Intel | Phase 2 (Step 2) | RESEARCH_MODEL | One per shortlisted concept (3–5), in parallel, after Broad Discovery |
| Pre-Travel Checks | Phase 3 | RESEARCH_MODEL | Once destination confirmed |
| Accommodation Research | Phase 4 / 2A | RESEARCH_MODEL | Once base strategy confirmed |
| Experiences Research | Phase 5 / 2B | RESEARCH_MODEL | After accommodation decision |
| Food Research | Phase 6 / 2C | RESEARCH_MODEL | After experiences decision; Opus pre-computes calendar first |
| Document | Outputs 1 & 2 | DOCUMENT_MODEL | After Loop 1 decision; after Assembly Judge |

### Rules for spawning agents

0. **Always set the model explicitly in the Agent tool call** — use the value
   from the configuration block above (`RESEARCH_MODEL` or `DOCUMENT_MODEL`).
   Do not omit the model parameter; omitting it risks the sub-agent inheriting
   the orchestrator's model.

1. **Pass all context in the prompt.** Every agent receives: destination,
   travel dates, family profile summary (from CLAUDE.md), dog status,
   budget, top 3 priorities. Agents have no memory of the main session.
2. **Specify the return format.** Tell the agent exactly what to output:
   a shortlist, a verified table, a file path. Unstructured returns waste
   the next Judge pass.
3. **Opus decides — agents research.** Agents return data. The Judge
   (Opus) evaluates it. Agents must not make final calls.
4. **Spawn in parallel where possible.** Phase 2 Destination Intel Agents
   must run in parallel (one per option). Output 1 Document Agent must wait
   for Phase 3 to complete — it requires the Phase 3 pre-travel checklist.
   Do not spawn it in parallel with Phase 3.
5. **No estimation inside agents.** If an agent needs timing or date
   calculation, it runs Python via Bash — it does not estimate.

---

## GOLDEN RULES — Read First

> **Progressive disclosure is mandatory.** Each phase's full instructions are in its `references/…md` file. Reaching a phase means opening and following that file — do not improvise a phase from its one-line stub.

1. **Ask, never assume.** Child routine, nap times, jet lag approach — ask
   every time. Do not infer from destination or trip length.
2. **Verify from official sources.** Age limits, crib availability, dog
   policies, opening days — check official hotel and restaurant websites.
   Reviews and travel agents are not sufficient.
3. **Use web search for verification.** Policies change. Always search.
4. **Use code for timing AND ages.** Never estimate. Python verifies everything.
5. **Verify days of week with code.** `datetime.date(year, month, day).strftime('%A')`.
   A closed restaurant on a day you assumed was open is a critical failure.
6. **One main activity per day — but rarely an empty afternoon.** Don't pack
   a day with two big outings. Do build a lighter second touchpoint into most
   days: after the nap, a short walk into town, a dog-friendly café or pub, a
   playground, or an easy stroll. "Build in rest" means a gentle pace, NOT a
   day (or an afternoon) with nothing planned. A genuinely quiet afternoon is
   fine occasionally, not as the default. **On dog trips this is non-optional:
   every day needs at least one real walk for the dog, and most days work best
   as two shorter walks rather than one long one (see Phase 5 walk rules).**
7. **Output documents contain only final decisions.** All loop work and judge
   reasoning happens in-conversation. Documents are clean.
8. **Dog-friendly is non-negotiable if the dog is travelling.** Every venue —
   hotel, restaurant, activity — must be verified. No assumptions.
9. **Loop 2 runs without stopping.** Once Loop 1 ends and the Strategy Summary
   is produced, move directly through 2A → 2B → 2C → 2D to the final document.
   No confirmation steps in between.

---

## PHASE 0 — FAMILY MEMORY CHECK

Before asking anything, check for `CLAUDE.md` in the workspace folder. If
found, extract: family members, dates of birth, dog details, home base,
passport nationalities, travel preferences, logistics defaults, and any stored
utility cities for drive trips.

**Always compute ages with code — never estimate:**

```python
from dateutil.relativedelta import relativedelta
import datetime

family = {
    "child_name": datetime.date(YYYY, MM, DD),
}
travel_date = datetime.date(YYYY, MM, DD)

for name, dob in family.items():
    age = relativedelta(travel_date, dob)
    print(f"{name}: {age.years}y {age.months}m at start of trip")

# Lap-infant check (FLIGHT trips): eligibility is by age on the RETURN flight,
# not the outbound — a child can turn 2 mid-trip and lose lap-infant status.
return_date = datetime.date(YYYY, MM, DD)   # last day of the trip
for name, dob in family.items():
    on_return = relativedelta(return_date, dob)
    if on_return.years < 2:
        print(f"{name}: lap infant ✓ (still under 2 on return {return_date})")
    elif relativedelta(travel_date, dob).years < 2 <= on_return.years:
        print(f"{name}: ⚠ turns 2 DURING the trip — may need a seat on return; check airline rule")
    else:
        print(f"{name}: 2+ — own seat required")
```

Hotel minimum-age policies, free-child pricing, and lap-infant rules all
hinge on the child's exact age at travel — not their current age. Lap-infant
status specifically hinges on age at the **return** date.

With a profile loaded, only ask for:
- Details not yet stored (trip dates, destination if open, budget)
- Anything that may have changed (passport renewals, new medical needs)

**Always reconfirm at the start of every session, even with a loaded profile:**
- **Top 3 priorities** — these change per trip type (dog/no dog, UK/abroad, beach/nature)
- **Avoid-list** — may differ from the previous trip; never assume it carries over
A stored priority is a default, not a commitment. Ask before planning.

If no profile exists, run full Phase 1 below.

**Dog status is whole-trip binary.** The dog travels for the entire trip or
not at all — never for part of it. Do not model per-base or per-night dog
status. One flag covers all nights, all bases, all venues.

---

## PHASE 1 — CLIENT PROFILING

### Travellers
- Who is travelling? Names, relationships.
- Child under 5: compute exact age at travel date via Phase 0 code.
- Dog coming? Name, breed, weight. (Activates dog-friendly checks everywhere.)
  - If dog: **enclosed/fenced garden — hard requirement or happy with on-lead?**
    Record explicitly. This controls how the Accommodation Agent eliminates properties.
- Any mobility, dietary, or medical needs?

### Trip Details
- Exact travel dates (outward and return).
- Destination decided, or open?
- **Total trip budget** (accommodation + activities + food + transport combined).
  If they only know a per-night accommodation figure, record that and note it
  is partial — the Assembly Judge needs a total to build the budget table.

### Priorities
- Top 3 priorities (food, nature, beach, culture, adventure, relaxation,
  authenticity) — family chooses, don't suggest.
- What do they want to avoid? Record the exact answer — this is passed as
  an exclusion filter to every research agent. Activities, restaurants, and
  accommodation that conflict with the avoid-list are cut without discussion.
- Activity days vs low-key days balance (low-key ≠ empty; dog trips still
  walk daily).

### Child's Routine
- Nap time and duration.
- Can the child push the nap with a short car/pram nap? By how long?
- Bedtime.
- How do they handle long car journeys? Record the answer — this sets the
  real tolerance threshold used in the Timing Module's drive-leg limits.
- Jet lag: manage themselves, or factor into the plan? For long-haul options,
  pass this to the Destination Intel Agent — it affects which days of the
  trip are usable activity days.

### Trip Structure (drive trips)
Ask these explicitly — don't assume the family has thought about them:

- **How many main bases** are they thinking? (1 / 2 / 3 / open to suggestions)
  A single base = less packing, more settled; multiple bases = more variety,
  more logistics. Neither is right — it depends on priorities.

- **One-night stops to break long drives** — are they open to this?
  Legs over 3.5h with a toddler and/or dog are hard. A one-night stop at
  a good city or village turns a brutal Day 1 into a highlight. Ask:
  → "Always, if the leg warrants it" — include a night stop whenever a
    leg exceeds 3–3.5h, regardless of whether the stopover city is a
    priority destination.
  → "Only if it's genuinely worth it as a place" — include a stop only
    if the overnight city is interesting enough to be part of the trip,
    not just a motorway break.
  → "Prefer to drive through" — no overnight stops; manage with service
    station breaks and car naps.

  If the family hasn't considered one-night stops, raise it proactively:
  "Depending on where you go, some legs from home can be 4–6h. A one-night
  stop turns that into two manageable legs and adds a city to the trip —
  worth considering. Are you open to it?"

### Logistics
- Self-driving? Which side of the road?
- Car, or drivers/taxis throughout?
- **Flying?** Which departure airport(s) should we compare? Where a family has
  several airports within reach, they differ a lot on drive time and check-in
  experience. Capture a preference or the set to compare.
- Car seat: own or renting? Rental quality varies — own is safer for
  infants/toddlers. Flag this.
- Travel cot: own or relying on the accommodation?
- **Accommodation type preference** (if dog is not travelling): Airbnb /
  entire home, or hotel? Both are valid — ask, don't assume.
- **Enclosed garden** (if the dog is travelling): is a fenced/secure garden a
  hard requirement, or is on-lead acceptable? If the family is unsure, default
  to treating it as a hard requirement — the safer assumption for a large dog
  in an unfamiliar property. (Stored in family memory where known.)
- **Passports actually held:** confirm every traveller — including the infant —
  currently holds a valid passport. Do not assume; an infant needs their own
  and cannot travel on a parent's. (See Phase 3 for the lead-time check.)

---

## FAMILY CONTEXT BLOCK (pass verbatim to every agent)

Define this once after Phase 0/1 and pass the *string* to every agent — not the
whole CLAUDE.md. Token-budgeted and stable for the session:

```
FAMILY CONTEXT
Travellers: Adult 1 {age}, Adult 2 {age}, {child} {age at travel} | Dog: {name, breed, kg | "no dog this trip"}
Home base: {home town/region} | Dates: {out}–{ret} ({N} nights)
Priorities (this trip): {top 3} | Avoid: {avoid-list}
Budget: £{total} total | nightly cap £{cap} | realistic activity £{x} / food £{y}
Routine: nap {time}/{len}, push {mins}; bedtime {time}
Logistics: car seat {own/hire}; cot {own/property}; garden {hard/on-lead}; depart airport {x}
```

**Return contract — every agent brief ends with an explicit return shape.** State
exactly what to output (JSON array, verified table, file path) and "no prose"
where applicable. Unstructured returns waste the next pass — the orchestrator pays
to re-parse them.

---

╔═══════════════════════════════════════════════╗
║           LOOP 1 — STRATEGY (Go Wide)         ║
╚═══════════════════════════════════════════════╝

Goal: Present multiple strategic directions. Family picks one.
Output: Strategy Summary document (.docx).

---

## PHASE 2 — STRATEGIC OPTIONS

Loop 1's wide strategic search: broad discovery -> Python hard-filter -> rubric scoring -> Opus picks 3-5 concepts -> Destination Intel agents -> synthesis -> family picks a direction. Also computes the derived budget split that Loop 2 spends against.

**STOP — open `references/phase2-strategy.md` and follow it for this section.** Run by the orchestrator; consumed by the Discovery and Destination Intel agents.

---

## PHASE 3 — PRE-TRAVEL DOCUMENTS & HEALTH

Pre-travel documents and health: passports, visas, EU entry (EES/ETIAS), vaccinations, insurance, GHIC, driving abroad, pet travel. Runs once and produces the dated pre-departure checklist.

**STOP — open `references/phase3-health.md` and follow it for this section.** Spawn the pre-travel research agent per the reference.

---

## OUTPUT 1 — STRATEGY SUMMARY DOCUMENT

The Strategy Summary document - the Loop 1 restart checkpoint produced before Loop 2 begins.

**STOP — open `references/output1-strategy-summary.md` and follow it for this section.** Spawn the Document Agent (Sonnet) per the reference.

---

╔═══════════════════════════════════════════════╗
║      LOOP 2 — DETAIL (Go Narrow, No Stops)    ║
╚═══════════════════════════════════════════════╝

Runs 2A → 2B → 2C → 2D without pausing for confirmation.
Each sub-phase has a Judge that produces a decision.
All four decisions feed into the final assembly.

---

## PHASE 4 — ACCOMMODATION (Loop 2A)

Accommodation (Loop 2A): search strategy (dog vs no-dog paths), the verification checklist, the Accommodation Judge's ranked top-3 per base, and key-contact collection.

**STOP — open `references/phase4-accommodation.md` and follow it for this section.** Run by the orchestrator; brief handed to the Accommodation Research Agent.

---

## PHASE 5 — EXPERIENCES (Loop 2B)

Experiences (Loop 2B): compute activity days, walk-distance caps, the three personas, and the Experience Judge - which scores & ranks every walk/activity per base (rankitems), then builds the itinerary from the top of the ranked list down, justifying any deviation.

**STOP — open `references/phase5-experiences.md` and follow it for this section.** Run by the orchestrator; brief handed to the Experiences Research Agent.

---

## PHASE 6 — FOOD (Loop 2C)

Food (Loop 2C): research restaurants AND the cafe/cake/bakery layer, verify opening days against the calendar, and the Food Judge - which ranks both categories per base and assigns nights from the top of the ranked list down.

**STOP — open `references/phase6-food.md` and follow it for this section.** Run by the orchestrator; brief handed to the Food Research Agent.

---

## TIMING VERIFICATION MODULE

Timing Verification Module: drive-time (Chrome-only Google Maps), date/day-of-week, nap-window, and transfer-day timing models. Apply wherever timings appear.

**STOP — open `references/timing-module.md` and follow it for this section.** Shared reference - handed to any agent that computes timings.

---

## PHASE 7 — ASSEMBLY (Loop 2D)

Assembly (Loop 2D): build the timeline, resolve cross-domain conflicts, and the Assembly Judge (Opus) - sequences days, tallies the full budget across all categories, consolidates confidence flags.

**STOP — open `references/phase7-assembly.md` and follow it for this section.** Run by the orchestrator (Opus runs the Assembly Judge).

---

## OUTPUT 2 — FULL HOLIDAY PLAN DOCUMENT

The full Holiday Plan document: spawn the Document Agent, the hard link rules, the complete document structure, and the four ranked per-location appendix tables (Walks / Activities / Cafes-Cake-Bakeries / Restaurants).

**STOP — open `references/output2-plan-template.md` and follow it for this section.** Spawn the Document Agent (Sonnet) per the reference.

---

## UNIVERSAL FAILURE MODES

| Failure | Prevention |
|---|---|
| Research done inline instead of delegated | Phases 2–6 and both Outputs use agents — running them inline defeats the architecture |
| Agent spawned without full context | Every agent prompt must include destination, dates, family profile, dog status, budget, priorities |
| Agent makes the final decision | Agents return data; Opus runs all Judge phases — agents never decide |
| Discovery funnel skipped / collapsed to one agent | Run Stage A→D (wide Haiku generation → Python hard-filter → Sonnet rubric scoring → Opus picks 3–5) before Destination Intel when destination is open or country is fixed. A single agent's brainstorm is not a wide field; an unscored narrow-down is not auditable. |
| Stage A generation researches options in depth | Stage A is labels + rough attributes only — no accommodation searches, opening hours, or restaurant lists. Research happens only on the 3–5 survivors (Step 2). |
| One-night stop not offered when leg exceeds 3.5h | If any drive leg exceeds 3.5h, proactively suggest a one-night stop — don't wait for the family to think of it |
| Drive times estimated or multiplied instead of looked up | Always use Google Maps for drive times — never estimate, never apply a ×1.1 multiplier |
| Fuel cost calculated in detail | Fuel is not worth the tokens — note the round-trip distance for reference and leave the family to calculate. Ferry/tunnel cost is worth noting. |
| Phase 2 destination intel agents run sequentially | Spawn all options in parallel — sequential spawning is a wasted round trip |
| Calendar code run inside Food Agent | Opus runs calendar code (Bash) first, then passes the output to the Food Agent |
| Document agent called without full assembled content | Pass all decisions and links explicitly — the agent has no memory of the planning session |
| Age estimated by LLM | Compute with `relativedelta(travel_date, dob)` |
| Wrong day of week | Run `datetime.date()` in Python |
| Loop 2 started before family decides | Loop 1 ends with a choice and a document — not before |
| Sub-phase judge skipped | Every sub-phase (2A/2B/2C/2D) needs its own judge output |
| Cross-domain conflicts missed | Assembly phase explicitly checks for these |
| Confidence flags buried | Consolidate in Assembly Judge; surface on document cover page |
| Restaurant on its closed day | Run calendar code in-session; verify every assigned night before passing to Food Judge |
| Restaurant closing day "flagged but not checked" | "Verify before you go" is not acceptable — check it now, in-session |
| No restaurant URL provided | Every restaurant must have its official URL or best booking link in the document |
| No AllTrails / trail link provided | Every named walk must have a direct AllTrails (or Komoot/Wikiloc) URL |
| City stop treated as optional add-on | City stops are structural for long-drive legs — present as firm plan elements |
| Long drive leg with no city stop considered | Any leg >3.5–4h with toddler/dog → evaluate city stop at start, end, or both |
| Region hard-cut for "crowds" | Crowds are never an `avoid_list_conflict` at region level. A region that merely contains famous crowded spots must keep a named QUIET base/sub-area; crowd risk is handled by `season_fit` scoring, not elimination. Only hard-cut if the ENTIRE region is unavoidably crowded in-season with no quiet base. |
| City-stop positioned only as a mid-trip pivot; long return leg left unflattened | Always test base reordering AND a port-adjacent final-night city before scoring `travel_friction` or cutting on drive length. Anchor first/last bases nearest the entry port; put a port-adjacent city (e.g. Lille) as the last night to turn a long return into ~1h. Confirm with `planner_utils.py legcheck`. |
| Restaurant adults-only | Check official site + booking platforms + social media |
| Property no cribs | Written/message confirmation before deposit — no exceptions |
| Hotel minimum age excludes child | Check official policy page, not reviews |
| Starting with hotels when dog is travelling | Lead with Airbnb via Chrome MCP — hotels almost always fail on large dog weight limits |
| "Pets allowed" on Airbnb but weight restricted | Read the house rules, not just the badge — hosts set their own limits |
| Garden listed but not enclosed | "Garden" ≠ "enclosed garden" — verify fenced/secure explicitly; unfenced gardens fail for a large dog |
| City option dismissed on thematic grounds ("wrong country", "off-theme") | Evaluate city stops on merit only — drives, dog policy, food, visual appeal. Theme is never a reason to exclude. |
| Hotel/venue excludes dog | Check dog policy including weight limits; prefer gîtes for large dogs |
| Rainy fallback not dog-friendly | Dog travelling → dog-friendly or "Stay in ✓" |
| No rainy fallback | Every day must have one, named |
| Arrival underestimated | Web-search port/airport processing times; compute full sequence |
| Dark driving on unlit/mountain roads | Sunset vs arrival → pre-book driver |
| Activity breaks nap window | Model full day sequence in Python |
| Meal plan doesn't cover stay length | Check minimum-night requirement |
| Over-packed days | One *main* activity per day — but a lighter after-nap touchpoint is expected on most days |
| Empty afternoon after nap ("free time / property" until dinner) | Fill the after-nap slot on most days (short walk, café/pub, playground); a bare afternoon is the rare exception, not the template default |
| Walk too long for carrier + dog | Cap single walks: 3–5 km target, 8 km soft cap, 10 km flat-terrain max; pick a shorter loop or name a turnaround point |
| One long walk instead of two short ones | Default dog-day rhythm is a 3–5 km nature walk plus a separate shorter town/café walk later |
| "Rest day" with no dog walk / framed as "doing nothing" | On a dog trip every day needs a real walk; low-key ≠ empty; never frame a day as nothing-planned when the dog is travelling |
| Itinerary silently skips the top-ranked option | Score and rank options *before* assignment; the plan is built from the top of the ranked list down; every deviation from rank order names the rank chosen and the specific reason it beat the higher option |
| Two compliant walks + a full main activity stacked on one day | Each leg passes its own cap but the combined day is overloaded — Judge checks the SUM (total walking + total time out of property), not just each leg |
| Tight margin (<15 min) presented as a clean ✓ | Mark ⚠ tight, state the margin, and fix it at Assembly (cut a stop / shorten activity) — not just at document drafting |
| "Real walk" satisfied by a 5-min stroll to a café | A qualifying dog walk is ≥ ~1.5–2 km / 20–30 min sustained; a café-door stroll is only the after-nap touchpoint, not the daily walk |
| Dog walk rules forced onto a no-dog trip | Walk caps and "every day needs a walk" are dog-trip-only; with no dog, caps relax and the after-nap touchpoint can be any light outing |
| Transfer/low-key day with no dog walk (dog trip) | Both still need a real leg-stretch walk — comfort stop or on arrival; a walk-less day fails |
| City-stop mandate applied to a flight | The >3.5h-needs-a-stop rule is self-drive legs only; flights are exempt — apply only to in-destination transfer drives |
| Outbound airport leg omitted from Day 1 (fly trip) | Model home→airport→check-in/security (2–3h) before take-off — it's the most demanding half of Day 1 with an infant |
| Property physically inaccessible with pram | Check steps, grounds, pool depth |
| Passport expiry not checked | Verify destination-specific rule: Schengen = 3 months beyond last Schengen day + issued within last 10 years; most non-EU = 6 months beyond return; always check gov.uk/foreign-travel-advice |
| Infant passport assumed to exist | Confirm every traveller has a passport before any international booking — infants need their own and cannot travel on a parent's. UK infant passports take 3–6 weeks; flag urgently if not yet applied for. |
| GHIC checked only for adults | Every traveller needs their own GHIC — including infants. Children cannot be listed on a parent's card. Verify each traveller by name. |
| Visa overlooked | Search official travel advice for every nationality |
| Vaccinations not flagged | NHS Fit for Travel or equivalent |
| Car seat not confirmed | Own vs rental; flag risk for infant/toddler |
| Accommodation judge hits dead end with zero survivors | Follow recovery path: widen radius → message hosts → surface to orchestrator as exception |
| Agent `web_fetch`s Google Maps → empty/timeout → falls back to estimate sites | Maps is browser-only; load Chrome MCP via ToolSearch; never substitute estimates |
| Brief says "use Google Maps"/"search Airbnb" without naming Chrome MCP tools → agent uses web_fetch and fails | Every such brief lists the exact Chrome MCP tools to ToolSearch and load first |
| Avoid-list collected in Phase 1 but not passed to agents | Avoid-list is an exclusion filter for Experiences, Food, and Accommodation agents — pass it explicitly |
| Travel days assigned destination restaurant bookings | Day 1 (departure) and return day are travel days — no destination restaurant; note en-route options |
| Longlist too small for trip length and fallback coverage | Must be 1.5× walkable days (activity + low-key), minimum 8 — do not shortlist fewer |
| Budget never tallied across all cost categories | Assembly Judge sums accommodation + activities + food + transport vs stated total budget |
| After-nap / sunset activity modelled as if it occurs before nap | Use the After-Nap Activity sequence in the Timing Module — the timing maths is different |
| UK-only trip runs unnecessary pre-travel checks | Domestic trips skip Phase 3 entirely — no passport/visa/vaccination work needed |
| GHIC not verified for European trip | Check each traveller's card is valid before departure (free to renew at nhs.uk; EHIC is no longer valid for UK residents) |
| EES / ETIAS not flagged for Schengen trips | Web-search current EES/ETIAS status for the exact travel dates (gov.uk + official EU pages) — never rely on rollout dates written in this skill. If EES applies, allow extra time at the border; if ETIAS applies, register before travel. |
| EES/ETIAS rollout date quoted from memory or from this skill's prose | Both timelines move — any date must come from a live search at planning time, not from training data or hardcoded text |
| Travel insurance not checked | Confirm before booking — must cover destination, infant, dog if travelling |
| AHC not treated as a dated calendar action | Must book with DEFRA vet within 10 days of departure — add specific date range to checklist |
| Tapeworm treatment not treated as a dated calendar action | Vet appointment must fall 24–120h before UK re-entry — add specific date window to checklist |
| Destination Intel Agent given insufficient specificity | "France" is not enough — pass the specific region being researched |
| Fixed-destination case spawns multiple near-identical Intel Agents | Fixed destination + fixed region = ONE Destination Intel Agent; base-strategy options built by Opus from its return |
| Airbnb search attempted via web_fetch or abandoned as "no MCP available" | There is no Airbnb MCP — that's expected. Chrome MCP is the path, not a fallback; load it via ToolSearch and search Airbnb directly, every time, no hedge |
| Airbnb skipped in favour of destination-specific sites as default | Airbnb is the global primary for dog trips; destination-specific sites (gîtes etc.) are supplemental when Airbnb yields fewer than 2 candidates |
| Hotel assumed for no-dog trips without asking | Ask accommodation type preference in Phase 1 — Airbnb or hotel; both are valid |
| Persona B adds no value (duplicates hard guardrails) | Persona B is now The Restorer — its job is strategic under-filling and low-key days (low-key ≠ empty; dog still walks daily), not repeating constraints already applied as guardrails |
| Budget split done after all categories spent | Reserve transport off the top first (Phase 2 budget split), then activities (~60%), then food (~40%) |
| Key contacts not collected | Collect host contact, nearest paediatric A&E, nearest vet (if applicable), FCDO line immediately after accommodation is chosen |
| Key contacts section absent from Output 2 cover page | Pass key contacts explicitly to the Output 2 Document Agent — they are not in the assembled plan by default |
| Docx SKILL.md path not passed to Document Agent | Include the full absolute path in the agent brief for both Output 1 and Output 2 |
| Longlist formula applied inconsistently between Phase 5 and Phase 6 | Use the same activity_days figure (computed in Python before Phase 5) in both phases — never re-estimate |
| Multi-base inter-leg times not returned by Destination Intel | Request each leg time separately (base 1 → city → base 2 → home) — the Assembly Judge needs these to apply the 3.5h threshold per leg |
| Jet lag days collected in Phase 1 but dropped | Mark jet-lag days in Phase 2 synthesis; pass them as "low-key only" restrictions to the Phase 5 Experiences Agent |
| Food plan is dinners-only | Food Agent must specify lunch (café/packed lunch/self-catered) and dinner type (restaurant or self-catered) for every activity day |
| Self-catering nights have no produce/market guidance | Note nearest market or supermarket with opening hours for any self-catering night |
| Transfer day modelled as an activity day | Checkout → pack → drive leg 1 → lunch → drive leg 2 → check-in → nap — no main activity; verify full sequence fits before bedtime |
| Over-budget plan flagged but left unresolved | Assembly Judge makes specific cuts in order (restaurant → activity → accommodation) before surfacing to user — cuts first, escalate only if still over after all three |
| Appendix omitted from Output 2 | The Appendix is required — it lets the family swap accommodation, activities, and restaurants without a full re-plan. Pass all three Judge shortlists explicitly to the Document Agent. |
| "Your Trip" narrative is generic | The opening paragraph must be specific to this family on this trip — if it could apply to any family going to the same destination, rewrite it. No filler phrases. |
| Location sections missing for multi-stop trips | Each base and city stop gets its own section with a location intro and highlights. Single-base trips have one section; multi-stop trips have one per location. |
| Restaurant entry has no description | Every assigned restaurant needs 2 sentences from Opus explaining why it was chosen for that specific night. A name and link alone is not enough. |
| Property description missing from cover | The cover must include 2 sentences describing the property — what makes it right for this family. Not its spec — its character. |
| Pre-departure checklist on the cover | Admin belongs in "Before You Go" (section 5), not the cover. The cover should make the reader want to go, not remind them about tapeworm treatments. |
| Day has no name or scene-setter | Every day needs a name ("Day 3 — Into the hills") and 2 sentences setting the character before the timeline table. |
| Accommodation Judge names only one winner | Output a ranked top 3 with verification rows + Airbnb/Booking.com search links. The family needs alternatives to iterate without re-running the agent. |
| Activity/restaurant longlist hidden after Judge | The full assessed longlist must appear in the Experience Judge output and Section 5 of Output 2 — including everything cut and why. Hiding it forces a full re-plan to make any swap. |
| Power nap rule invoked without bedtime verification | Always run the pushed nap + 90 min + 30 min buffer check against bedtime; if it fails, the power nap rule cannot be used on that day |
| Enclosed garden treated as universally hard | If Phase 1 answer was "on-lead acceptable", treat garden enclosure as preference (flag), not hard fail |
| "Activity days" term undefined | Compute explicitly: total_days − departure − return − transfer − rest; use this number consistently in Phase 5, Phase 6, and Assembly |
