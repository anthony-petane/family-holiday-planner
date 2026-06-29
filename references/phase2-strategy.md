<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 2 — STRATEGIC OPTIONS

**Step 1 — Establish what is already decided (Opus, inline).**

Before conceiving any option, apply two filters:

**Avoid-list filter:** Check the avoid-list from Phase 1. Any direction that
conflicts with a stated item is cut immediately — do not present it as an
option. (e.g. "avoid long-haul flights" eliminates intercontinental options;
"avoid cities" eliminates city-base strategies.)

**Dog strategic fork:**
- Dog travelling → default to UK-focused options (countryside, coastal UK,
  nature). Do not generate beach-abroad or long-haul options unless the
  family explicitly overrides.
- Dog not travelling → default to abroad options (beach, food, culture).
  Do not generate UK-only options unless explicitly requested.
This follows the family's confirmed travel pattern stored in CLAUDE.md.

Three possible starting states for the destination — handle each differently:

- **Destination fully open:** run the Broad Discovery Agent below (Step 1b)
  to generate a wide field first. Opus then narrows to 3–5 for deep research.

- **Country/area fixed, specific region open** (e.g. "France" but not
  where): run the Broad Discovery Agent scoped to that country — generate
  5–8 regional options (Brittany vs Dordogne vs Loire vs Normandy vs
  Alsace, each with possible multi-base / stop structures). Opus narrows
  to 3–4 for deep research.

- **Destination and region fixed** (e.g. "Dordogne"): skip Broad Discovery.
  Generate 2–3 base-strategy options (one-base / two-base / hub-and-spoke).
  Spawn ONE Destination Intel Agent for the region.

---

**Step 1b — DISCOVERY FUNNEL (replaces the old single Broad Discovery Agent)
— destination-open and country-open cases only.**

A single agent emitting 10–15 concepts is one model's brainstorm (correlated
ideas) narrowed by an unauditable judgement call. Destination ideation is a
*generative* task, not retrieval — more searches don't help. Use a funnel:

```
~30-40 raw candidates  ->  hard filter (Python, free)  ->  ~12-15
   ->  rubric scoring (Sonnet rates 1-5, Python sums)  ->  top ~8 ranked
   ->  Opus picks 3-5  ->  Destination Intel agents (Step 2, deep research)
```

**Stage A — Wide generation (`GENERATE_MODEL` = Haiku, parallel).**
Do NOT ask one agent for a flat list. Spawn 3–5 Haiku agents in parallel, each
owning one **geography band**, each told to return *distinct* candidates:
UK regions (default band when the dog travels) · near-Europe drive (≤~6h from
Calais) · short-haul fly (≤~3h) · long-haul (only if dates / priorities / jet-lag
tolerance allow). Within each band vary **structure** (1-base / 2-base /
multi-stop) and **landscape** (coast / mountain / lake / forest-rural /
city-adjacent). Target **30–40 raw candidates total**. Each is labels + rough
attributes only — NO research yet. Pass each agent the FAMILY CONTEXT block.

**Leg-minimising sequencing is a Stage A requirement (drive trips), not a Step 3
afterthought.** Tell each generation agent the **entry port** (e.g. Eurotunnel
from Calais) and require every multi-base candidate to be proposed in its
leg-optimised form, not the naive one:
- (i) **Anchor the FIRST and LAST bases as the ones closest to the entry port**,
  so the outbound and the return are the shortest legs of the trip.
- (ii) **Consider a PORT-ADJACENT CITY as the FINAL night** whenever the natural
  last base is >3h from the port (e.g. Lille as the last night before a ~1h hop to
  Calais). This is the single highest-leverage move for turning a long return into
  a short one — it must be generated, not discovered later.
- (iii) Apply the **start / middle / end / both-ends** city-stop positioning logic
  here: *start* shortens a brutal Day 1; *end* (port-adjacent) flattens the
  return; *both ends* suits longer routes so every leg is short. (Full positioning
  detail still lives in Step 3, but the generation agent must already use it.)
- (iv) Report the resulting **`max_single_leg_h`** AFTER this optimisation — the
  longest single self-driven leg the proposed structure actually requires.

Evaluate city stops on merit only (drives, dog policy, food, walkability) — never
exclude one for being "off-theme." Return strictly a JSON array of objects:

```json
{"name":"Atlantic coast: 2 bases (quiet bay -> harbour town) + port-city final night",
 "band":"near_europe_drive","structure":"2-base+end-city","landscape":"coast",
 "entry_port":"[ferry/tunnel port]",
 "quiet_base":"a low-key resort with year-round dog beaches, away from the busy central strip",
 "route_optimised":"port -> quiet bay -> harbour town -> port-city (final night) -> port",
 "max_single_leg_h":1.6,
 "rough_drive_band":"all legs <2h once a port-adjacent end-stop is used",
 "rough_season":"shoulder — quiet away from the main resorts","rough_nightly":"~[nightly band]",
 "dog_outline":"strong — entire-home coast lets, dog beaches"}
```

**Stage B — Hard filter (Python, deterministic, free).** No LLM judgment. Tag
each candidate with boolean `hard_flags` and run `planner_utils.py score` (it
hard-filters before scoring). Binary eliminations: `avoid_list_conflict`,
`dog_infeasible` (long-haul/flight while the dog travels), `season_hard_no`
(monsoon / dangerous heat / closed season), `budget_blown` (cheapest realistic
nightly + transport still blows the total), `leg_impossible`. Cuts ~40 → ~15 for
zero tokens.

> **Crowds are NOT a hard-filter elimination — never set `avoid_list_conflict`
> for crowds at the region level.** A region that merely *contains* famous crowded
> spots (e.g. a popular coast may contain a couple of busy resort towns while its
> quieter end keeps low-key beaches) must
> never be binary-cut for crowds. Crowd-avoidance is a **base-selection** problem,
> not a region-availability one: require the Stage A generation agents to name a
> **QUIET base / sub-area** within the region (the `quiet_base` field), and let any
> residual crowd risk be handled by **`season_fit` scoring** in Stage C, not by
> elimination. Only set a crowd-based hard flag if the **ENTIRE region/structure**
> is unavoidably crowded in-season with **no quiet base option** at all. When in
> doubt, keep it and let scoring rank it down.

**Stage C — Rubric scoring (`SCORE_MODEL` = Sonnet rates; Python sums).** The key
move: split judgment from arithmetic. Sonnet scores each survivor 1–5 per factor;
`planner_utils.py` computes the weighted total. Only the ~15 survivors need the
cheap lookups (rough weather, rough drive band), so lookup spend stays narrow.

| Factor | Weight (dog) | A 5 looks like |
|---|---|---|
| priority_fit | **0.40** | Hits all of the family's stated top-3 strongly |
| dog_fit | 0.20 | Large-dog gites + gardens plentiful; dog-friendly landscape/venues |
| season_fit | 0.13 | Dates land in the destination's best window |
| travel_friction | 0.12 | Short total travel; no brutal single leg **on the optimised structure** |
| budget_fit | 0.12 | Comfortably under budget at realistic nightly |
| child_logistics | 0.03 | Short transfers, no jet lag, easy with an infant |

> **travel_friction is scored on the OPTIMISED structure, not the naive one.**
> Before rating it, apply the best base ordering (closest-to-port first and last)
> and any port-adjacent final-night city from Stage A — a port-adjacent last night
> can rescue an otherwise-long return (a 3.5h drive home becomes ~1h), and that
> rescued structure is what gets the score. Do not score the long return of an
> un-flattened route. Confirm the optimised `max_single_leg_h` deterministically
> with `python3 planner_utils.py legcheck --spec legs.json` — it reports the max
> leg and whether reordering or a port-adjacent end-stop brings it under 3.5h.

> priority_fit is **0.40, not 0.30** — a dry-run finding: at 0.30 convenience
> factors (season/travel/child) outvoted the family's stated priorities and the
> Cotswolds beat the Lake District for a walking/nature family. **Split priority_fit
> into the family's actual ranked top-3.** Each candidate carries a `priority_scores`
> map (e.g. `{"walking":5,"nature":5,"food":3}`); the engine combines them
> rank-weighted (#1 priority counts most) into priority_fit. This keeps the rating
> honest per priority and tells a walking-rich / food-poor option apart from its
> average.

**Priority-derived weighting is a REQUIRED, computed step — not optional prose.**
Pass the family's ranked top-3 and let the engine build the weights (it sets
priority_fit = 0.40, rescales the rest, and rank-weights the named priorities so #1
counts most). Give the scoring agent this discipline verbatim: score each named
priority and each factor independently; a 3 is "fine, unremarkable"; reserve 5 for
genuinely excellent; return only
`{"name":..., "region":..., "structure":..., "landscape":...,
"scores":{"priority_scores":{...}, "dog_fit":int, "season_fit":int,
"travel_friction":int, "budget_fit":int, "child_logistics":int}}`;
never compute a total — Python owns it. Run, with the actual top-3 in rank order:

```
python3 planner_utils.py score --candidates candidates.json \
    --priorities "walking,nature,food" --shortlist 5      # add --no-dog if no dog
```

**Stage D — diversity-aware shortlist, then Opus picks.** Raw top-N by score is
NOT the shortlist — a dry-run finding: it returned an all-1-base, single-type top-5,
the opposite of Phase 2's 'genuine variety' goal. Run `--shortlist N`: a greedy
picker that takes the best candidate, then prefers the next-best that ADDS variety
(new region / structure / landscape) and never repeats a region. Opus then reviews
that diversity-aware shortlist and confirms or swaps **3–5** for deep research —
overriding a visible number with a stated reason, not an invented list. Only those
3–5 go to the Destination Intel agents below.

For the **country-fixed** case, run the same funnel scoped to that country
(bands become regions within it). For the **fully-fixed region** case, skip the
funnel entirely — generate 2–3 base-strategy options and spawn ONE Destination
Intel Agent (as already described above).

**Step 2 — Spawn Destination Intel Agents in parallel (Sonnet).**
Set `model: RESEARCH_MODEL` (from configuration block). One agent per
shortlisted concept (3–5 concepts from Broad Discovery, or 2–3 for
fixed-region cases). Pass to each agent:
- Destination / region name and full route structure (specific enough to
  be useful — "Algarve: Nights 1–3 Tavira, Nights 4–8 Lagos" not just "Algarve")
- Travel dates
- Family profile summary (from CLAUDE.md)
- Dog status (whole trip)
- Top 3 priorities
- Jet lag approach (if long-haul — from Phase 1)
- One-night stop preference (from Phase 1 Trip Structure)

The agent must return:
- **Drive/flight times from the family's home base via Google Maps** — each leg
  separately (home → stop → base 1 → base 2 → home). No estimates;
  report the Google Maps figure. For any leg >3h, name the city or
  village stop that solves it and confirm it works both logistically
  and as a destination in its own right — do not flag without fixing.
- Weather window assessment for the travel dates
- Dog-friendliness (accommodation availability, outdoor access, venues)
- Food scene summary (quality, style, child-friendly culture)
- Ferry/tunnel cost and crossing time (drive trips) OR indicative
  flight cost — round trip, all travellers including lap infant.
  Note: do NOT calculate fuel costs. Note tunnel/ferry booking link.
- For long-haul options: jet-lag-affected days (typically Days 1–2)
- Any practical flags (border crossings, toll routes, road types)

Spawn all agents simultaneously.

**Step 3 — Synthesise (Opus, inline).**
Take the agents' returns and build the full option presentations below.
Connect every point to this specific family's profile — generic pros/cons
lists are not enough.

**UK trips — seasonal flag:** If travel dates fall in July, August, or the
first two weeks of September, flag UK school summer holidays. Peak weeks
drive accommodation prices up 30–60% and add significant crowd pressure at
popular national park destinations. Note this in the option comparison.

**EU citizenship check (once, not per option):** If the family profile
includes non-British citizenship (e.g. a second adult holding EU citizenship), check once
here whether it offers a practical advantage for the destination type being
planned (EU border lanes, Schengen exemption from EES). Note the finding,
then do not repeat it per option. If the advantage requires a passport the
traveller doesn't currently hold, flag that as a recommended pre-trip action.

**For long-haul options:** the Destination Intel Agent returns which days
are likely jet-lag-affected. In the synthesis, mark these explicitly
(e.g. "Day 1 and Day 2 flagged as jet-lag days — low-key only").
If the family chose a long-haul option, carry these marked days forward
into the Phase 5 agent brief as a hard restriction: the Experiences Agent
must not assign main activities to jet-lag days.

After choosing an option but before starting Loop 2, compute the **derived
budget split** using Bash:
```python
total_budget = XXXX       # from Phase 1
transport_estimate = XXXX # from Destination Intel Agent (see note below)
nightly_cap = 250
nights = N

# Flight trips: transport_estimate = flights (all travellers) + car hire.
# The Destination Intel Agent owns this figure for fly trips. Price indicative
# round-trip fares (Skyscanner / Google Flights) via CHROME MCP — these sites
# are client-rendered, so web_fetch returns an empty shell (same trap as Maps
# and Airbnb). Load tabs_context / navigate / get_page_text first, then read.
# Infants under 2 fly as lap infants at ~10% of adult fare or a flat fee.
# These are estimates — confirm live prices before committing deposits.
# Drive trips: transport_estimate = ferry/tunnel cost only.
# Do NOT calculate fuel — it's a minor variable not worth the tokens.
# Note the round-trip Google Maps distance in the output for reference.

# Ceiling scenario (uses full nightly cap — conservative):
accommodation_ceiling = nights * nightly_cap
remaining_ceiling = total_budget - transport_estimate - accommodation_ceiling
print(f"CEILING — Accommodation: £{accommodation_ceiling} "
      f"| Activity: £{round(remaining_ceiling*0.60)} "
      f"| Food: £{round(remaining_ceiling*0.40)}")

# Realistic scenario (use expected nightly rate from Destination Intel):
expected_nightly = XXXX  # what properties actually cost in this destination/season
accommodation_realistic = nights * expected_nightly
remaining_realistic = total_budget - transport_estimate - accommodation_realistic
print(f"REALISTIC — Accommodation: £{accommodation_realistic} "
      f"| Activity: £{round(remaining_realistic*0.60)} "
      f"| Food: £{round(remaining_realistic*0.40)}")
```
Pass the **realistic** `activity_budget` and `food_budget` to Loop 2 agents
(the ceiling figure systematically understates available headroom).
Transport is reserved off the top — not deducted later.

For each option:

```
Option [A/B/C…]: [Name]

WHY THIS SUITS YOU
Why this fits this specific family — their priorities, the child's age,
the dog, the budget. Connect every point to what was said in Phase 1.
Generic lists are not enough.

BASE STRATEGY
One base / two bases with a move / hub-and-spoke.
Trade-off: one base = less packing, more time; multiple = more variety,
more logistics.

CITY-STOP POSITIONING (drive trips only — omit entirely if flying)
A city stop is not always a middle pivot. Its position shapes the whole trip:
• Start — a city Night 1 shortens an otherwise brutal first drive day (e.g.
  a city as a 2h stop from the entry port before a 4h onward drive to the
  first base). The
  family arrives relaxed, not exhausted.
• Middle — the classic pivot between two countryside bases. Adds variety but
  splits the rural immersion.
• End — a city Night 10/11 transforms the final day from a long motorway grind
  into a rewarding last-night experience. Return leg is then ≤2h.
• Both ends — viable for longer-haul routes (e.g. Lille Night 1 + Reims
  Night 11); each leg becomes ≤3h.

MANDATE (SELF-DRIVE LEGS ONLY): any self-driven leg >3.5h without a
city/village stop in the plan is a structural failure. Do not flag it as a
concern — fix it. Add the stop and present it as a firm part of the plan. The
only question is which city or village to use and whether it sits at the
start, middle, or end of the trip (or both ends for longer routes).
This mandate does NOT apply to flights — a fly trip's "leg from home" is the
flight itself. On fly trips, apply the >3.5h rule only to in-destination
transfer DRIVES, and do not invent stops to break up a flight.

When comparing city candidates, evaluate on merit only: drive times,
accommodation dog policy, food quality, visual appeal, and walkability.
Never dismiss a city because it doesn't match the "theme" of the rest of
the trip (e.g. "it's French, not Belgian" or "it breaks the regional
theme"). Theme is not a criterion. A great city is a great city.

City stops are STRUCTURAL, not optional extras — always present them as firm
elements of the plan, not as "you could also stop at X." Good utility cities
should be pulled from CLAUDE.md if stored there.

TRANSPORT
How they get there and move around. Specific airports if relevant, drive
time from home base, road types.

ROUGH BUDGET RANGE
Accommodation cost range per night. Above or below their stated budget?

PROS — specific to this family's priorities
CONS — specific to their child's age, dog, budget, logistics

DOG NOTE (if dog is travelling)
Accommodation-specific: how available are large-dog-welcome entire-home
listings with enclosed gardens in this destination and season? Any known
weight restrictions or scarcity? General dog-friendliness of the landscape
and venues belongs in PROS/CONS — this section covers accommodation
availability and access specifically. Do not repeat CONS material here.

WEATHER WINDOW
Best and worst months for this destination, and how the travel dates align.
```

Cover genuine variety across the options:
beach / nature / culture / food-led, one-base / multi-base,
short-haul / long-haul, dog-friendly domestic / abroad without dog.

The destination/region fork in Step 1 governs how options are framed —
destination alternatives, regional alternatives within a fixed country, or
base-strategy alternatives within a fixed region.

**Step 3b — Produce Options Document before the family chooses.**

Do NOT ask the family to choose yet. Spawn a Document Agent
(model: DOCUMENT_MODEL) to write a formatted .docx so the family can
read and compare options properly — not scroll back through the
conversation.

Pass to the agent: all option presentations from Step 3 (full text),
family profile summary, travel dates, duration, budget.

Document structure:
- **Cover:** "Your Holiday Options — [Dates] — [N nights]"
- **One section per option** (A, B, C…), containing the full Step 3
  content: Why This Suits You, Base Strategy, City-Stop Positioning,
  Transport, Rough Budget Range, Pros, Cons, Dog Note, Weather Window.
- **Comparison table** at the end:

| Option | Destination | Structure | Budget range | Drive legs | Dog fit | Weather fit |
|--------|-------------|-----------|-------------|------------|---------|-------------|

Save the file as: `Options — [Destination/Date range].docx`
in the workspace folder.

Present the file. Then ask:
"Here are your options — take a look and let me know which direction
you'd like to go, or if you'd like to talk through any of them."

Only proceed to Phase 3 after the family has chosen.

If torn between two, write a short tie-breaker paragraph for each on
request.

---
