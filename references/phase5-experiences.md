<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 5 — EXPERIENCES (Loop 2B)

### Compute Activity Days (Opus, Bash — before spawning)

"Activity days" is the term used throughout Phase 5 and Phase 6. Define it
precisely and compute it in Python before spawning the Experiences Agent:

```python
import datetime
trip_start = datetime.date(year, month, day)
num_nights = N

# Day-of-week calendar — compute it HERE (Phase 5), not just in Phase 6.
# The Experiences Agent needs it so it never assigns a market/attraction/
# activity on a day it is closed.
for i in range(num_nights + 1):
    d = trip_start + datetime.timedelta(days=i)
    print(f"Day {i+1}: {d.strftime('%A')} {d.day} {d.strftime('%B')}")

total_days = num_nights + 1  # e.g. 7 nights = 8 days total
departure_days = 1           # Day 1 always a travel day
return_days = 1              # final day always a travel day
transfer_days = N            # base-change days with no main activity (0 if one-base)
low_key_days = N             # deliberately gentle days (no MAIN activity) agreed with family
activity_days = total_days - departure_days - return_days - transfer_days - low_key_days
print(f"Total days: {total_days}")
print(f"Activity days: {activity_days}")
```

**"Low-key day" ≠ "do-nothing day".** A low-key day is exempt from a *main*
activity — it is NOT an empty day. On a dog trip a low-key day still needs at
least one real dog walk plus, ideally, a short stroll to a café/pub or into
town. Never label or frame a day as "a day to do nothing" / "nothing planned"
when the dog is travelling — the dog needs walking regardless of how the
humans feel. Cap low-key days at roughly **one per 4–5 days**; do not stack
them or place one straight after a transfer day's enforced quiet.

Pass `activity_days` to the Experiences Agent. Also compute the longlist
target in Bash and pass that number too — do not leave the formula to the
agent to apply:

```python
import math
# Low-key days still need a named walk/outing (especially on dog trips), so
# include them in the sizing base — otherwise the low-key day's walk has no
# researched slot to draw from.
walkable_days = activity_days + low_key_days
longlist_size = max(math.ceil(walkable_days * 1.5), 8)
print(f"Activity days: {activity_days}")
print(f"Walkable days (activity + low-key): {walkable_days}")
print(f"Longlist target: {longlist_size}")
```

Phase 6 uses the same `activity_days` figure for dinner-night assignments.

**Spawn an Experiences Research Agent.** Set `model: RESEARCH_MODEL` (from
the configuration block) in the Agent tool call.

Pass to the agent:
- Destination and confirmed accommodation location
- Travel dates and exact `activity_days` count (computed above)
- **The day-of-week calendar computed above** — so the agent never assigns a
  market, attraction, or activity on a day it is closed (same discipline the
  Food Agent uses; do not make the agent recompute it)
- Family profile: child age at travel, nap time, nap push flexibility, bedtime
- Dog status (whole trip — if travelling: dog-friendly activities only)
- Top 3 priorities
- Avoid-list from Phase 1 (hard exclusion — do not shortlist anything on it)
- Jet-lag-affected days (from Destination Intel Agent — long-haul only):
  mark these as "low-key only — no main activity" in the agent brief
- Car availability
- Activity budget (the **realistic** scenario figure from the Phase 2 budget
  split — not the ceiling figure, and not an estimate)
- Walk-distance caps and daily-rhythm rules. **These apply on DOG TRIPS.**
  Carrier+dog: 3–5 km target, 8 km soft cap, 10 km flat-terrain max; two
  shorter walks per day rather than one long one; every day needs a dog walk;
  most days carry a lighter after-nap touchpoint.
  **If NO dog is travelling:** the distance caps relax (two adults can share
  carrying the baby), the "every day needs a walk" rule does not apply, and
  the after-nap touchpoint can be any light outing (café, playground, stroll,
  pool) — it need not be a walk. Do not force dog-walk logic onto a no-dog trip.

The agent must build a longlist of exactly the **`longlist_size` computed above
and passed in** (Opus does the math; the agent does not re-derive it), complete
the full assessment table for each, and include mandatory links. Return the
completed table — Opus will run the Experience
Judge. Note: for dog trips, rainy day fallbacks may use "Stay in ✓" — these
do not need to come from the longlist and don't consume slots.

**Longlist sizing — worked examples** (base = walkable_days = activity + low-key):
- 4 walkable days → 1.5 × 4 = 6; minimum 8 → **longlist = 8**
- 6 walkable days → 1.5 × 6 = 9; minimum 8 → **longlist = 9**
- 9 walkable days → 1.5 × 9 = 13.5 → round up → **longlist = 14**
Never shortlist fewer than 8 regardless of trip length.

**Tag every option** with `base` (which location it belongs to) and `category`
— exactly one of `walk` (a route/trail) or `activity` (an attraction, market,
experience, or visit). Research the full set per base; these tags drive the
per-location ranked appendix.

---

### Experience Discovery — Use All Available Sources

Build the activity longlist using multiple sources in parallel:

- **TripAdvisor MCP** — tool: `search_hotels` won't help here, but use web
  search on tripadvisor.com for "Things to do in [destination]" filtered by
  Outdoor Activities, Nature & Parks, and Family-Friendly. TripAdvisor
  excursion listings include operating hours, minimum age, booking links,
  and recent reviews — check all of these. The Chrome MCP
  (`mcp__Claude_in_Chrome__*`) can navigate tripadvisor.com directly if the
  MCP tool doesn't surface experience results.
- **AllTrails** — for walks and trails. Use web search or Chrome MCP to find
  dog-friendly, pushchair-accessible routes near the base. Filter by
  difficulty (easy/moderate for a family with a toddler) and length — and
  apply the walk-distance rules below before shortlisting any route.
- **Web search** — for locally distinctive experiences that don't appear on
  aggregators: farm visits, local markets, artisan producers, small boat
  trips, guided foraging walks, etc. These are often the best days.

**Walk-distance & daily-rhythm rules.**

> **These rules are written for DOG TRIPS** (the carrying-adult + dog case).
> **If no dog is travelling**, the distance caps relax (two adults can share
> carrying the baby), the every-day-walk rule does not apply, and the after-nap
> touchpoint can be any light outing rather than a walk. Apply the rest with
> common sense, not as hard gates.

A long walk that's fine for two adults is NOT fine when one adult is carrying
the baby in a carrier and the same party is also handling the dog. Plan walks
to what the carrying adult can actually sustain, not what the route looks like
on a map.

- **Distance ceiling (carrier + dog):** default target **3–5 km** per walk.
  Soft cap **8 km**; go up to **10 km only on flat, easy, well-surfaced
  terrain** with no real climb. Before invoking the 10 km exception, confirm
  the route's AllTrails elevation gain — do not call a route "flat/easy" if
  total ascent exceeds ~100–150 m. Never shortlist a single walk over 10 km as
  a family walk — if a route is longer, either pick a shorter loop, plan to turn
  back at a named halfway point, or cut it. State the chosen distance for every
  walk, and for any route where you're trimming the full trail, name where the
  turnaround is.
- **What counts as a "real walk" (the daily-walk floor).** A qualifying dog
  walk is **at least ~1.5–2 km / ~20–30 min of sustained walking**. A stroll
  to a café door, a 5-minute garden visit, or a car-park leg-stretch does NOT
  by itself satisfy "every day needs a dog walk" (though it can serve as the
  separate after-nap touchpoint). At least one walk each day must clear this
  floor.
- **Two shorter walks beat one long one.** Don't build a day around a single
  big walk. The default dog-day rhythm is **a 3–5 km nature/countryside walk
  in the morning or afternoon, PLUS a separate shorter walk** later — into
  town, to a dog-friendly café or pub, or an easy local loop. This spreads the
  dog's exercise, fills the after-nap gap, and keeps any one walk within the
  carrier limit. Aim for this two-walk pattern on **at least ~80% of
  non-transfer days**; where a day uses only one walk, the Judge notes why.
- **Every day needs a dog walk.** On a dog trip there is no zero-walk day —
  not even low-key days or transfer days. Transfer days must include a real
  leg-stretch walk (clearing the floor above) at a comfort stop or on arrival,
  regardless of total drive length.
- **Non-walk main-activity days.** When the day's *main activity* is itself an
  outing (boat trip, farm, attraction), do NOT stack two separate walks on top
  of it. The main activity replaces the morning walk; keep only one short
  after-nap walk so the day stays humane.
- **Total daily walking AND total time out, not just one leg.** Two 4 km walks
  is a real 8 km day on foot — fine, but don't also stack a long main activity
  on top. The Judge must check the **sum** of the day (combined walking
  distance, and total wake-to-return time out of the property), not only that
  each individual leg passes. Flag any day whose combined load is heavy even if
  every leg individually clears its cap.
- **Poor weather (short of a full rainy-day fallback).** In light rain or high
  heat that doesn't trigger the rainy-day fallback, shorten the default walk
  target (e.g. 2–3 km) rather than holding 3–5 km — and note the adjustment in
  the day's notes.

The Experiences Agent brief must pass these caps explicitly, and the Experience
Judge enforces them as hard guardrails (see below).

For each activity discovered, assess all dimensions below:

| Dimension | What to Capture |
|---|---|
| Location | Distance and drive time from the chosen property (use Google Maps) |
| Total time | Door-to-door including drive each way |
| Car needed | YES / OPTIONAL / NO |
| Dog suitability | If dog: allowed? Lead? Water? |
| Child suitability | Carrier / pushchair / water depth / age minimum |
| Uniqueness | Distinctive to this destination, or generic? |
| Best time of day | Morning / afternoon / sunset — and why |
| Booking required | How far ahead? Method? |
| Current operating status | Open as normal / partial closure or renovation / seasonal closure — check the official site and recent (last 1–2 months) reviews, not just the listing. For any main-day activity (the one thing the day is built around), this must be checked, not assumed from an older review. |
| Trail / booking link | Direct URL — AllTrails for walks, official page for attractions |
| Google Maps link | Direct map link to the trailhead / venue / parking spot |
| Pros | Specific to this family's priorities |
| Cons | Specific to their constraints |

**Main-day activities specifically:** if a day's plan has no fallback
activity besides "stay in," its anchor activity's operating status is a
hard check, not a nice-to-have — an unconfirmed renovation/closure status
on the one thing a day is built around must be resolved (confirmed open,
or swapped) before it's presented as the plan, not left as a loose end in
"Still to Confirm."

**Link requirement — no exceptions:** Every walk or trail must include a
direct AllTrails link (or Komoot / Wikiloc if AllTrails has no listing).
Every bookable activity must include a direct booking URL. Every activity,
walk, and venue — regardless of whether a trail-specific link exists — must
also include a **Google Maps link** to the location itself, so the family
can tap straight into directions. "TBC on-site", "n/a", or any blank link
field is not an acceptable final state: if no trail-specific listing can be
found, the Google Maps pin is the minimum fallback, never nothing. These
links go into the final document — the family should be able to tap a link
and go, not hunt for it themselves.

Use the single `longlist_size` computed in "Compute Activity Days" above (the
formula and worked examples live there — don't restate them). Sizing the
longlist this way ensures the personas can distribute without reusing
activities, and the Experience Judge has room to assign distinct rainy-day
fallbacks without inventing un-researched venues.

### Three Experience Personas

Each persona proposes a different way to distribute the shortlisted
activities across the trip days.

**Persona A — The Maximiser**
Every day has something distinctive. Iconic experiences are secured.
Known weakness: days feel full; fatigue can build.

**Persona B — The Restorer**
Deliberately under-fills. Assigns low-key days up to — but not exceeding — the
Phase 5 cap (roughly one per 4–5 total days; that single ratio is canonical,
do not substitute a different one here). A low-key day has no *main* activity —
just the property, a slow morning, and a gentle local outing. A low-key day is still a real day: on a dog trip it MUST include a
proper dog walk (a concrete, named route, not an "optional stroll if the
mood takes you"), and ideally a short amble to a café/pub or into town later.
Treats under-scheduling of *main* activities as a strategic choice, not a
failure — but never empties the day out entirely. Never frames a day as
"doing nothing" when the dog is travelling.
Known weakness: can feel wasted when the family has energy and the weather
is good.
Known strength: a well-placed low-key day makes the surrounding days better;
toddlers and dogs travel measurably better with recovery built in. This
persona names which day becomes the low-key day and explains why that
position in the trip arc is right.

**Persona C — The Local Texture**
Selects only activities that are genuinely distinctive to this destination —
things unavailable or significantly worse elsewhere. Any activity that could
be done in a generic tourist destination is cut in favour of something that
could only happen here. Accepts more logistics complexity when the payoff
is authenticity or rarity.
Known weakness: can drop convenient activities that are actually good; some
local gems are harder to verify, book, and access. Requires more confirmation
lead time. Known strength: produces the most memorable, place-specific
itinerary — the one the family will still talk about years later.

Present each as a day-by-day activity assignment (one main activity per day
maximum, but most days should also carry a lighter after-nap touchpoint —
see the day-rhythm rules above). Note the philosophy and known risk for each.

### Experience Judge

**Process:**

**Step 1 — Score and rank first.** Before any day assignment, score every
researched option 1–5 on its category rubric (Walks / Activities, below) and
rank each (base × category) with `rankitems`. This ranked list is the spine of
selection, not an afterthought — the itinerary is built from the top of it down.

**Step 2 — Apply hard guardrails to each candidate day-by-day:**
   - Nap window protected (or power nap rule explicitly invoked)
   - Dog-friendly if dog is travelling
   - No self-driving after dark on unlit/winding roads
   - One main activity per day, AND a lighter after-nap touchpoint on most
     days (empty afternoons are the rare exception, not the default)
   - Walk caps respected: no single walk over the carrier+dog ceiling
     (default 3–5 km target, 8 km soft cap, 10 km only on flat/easy terrain)
   - **Combined daily load** (not just per leg): the SUM of the day's walking
     distance, and total wake-to-return time out of the property, is humane —
     two compliant walks plus a full main activity is over-stacking even if
     each leg individually passes. Flag any heavy day.
   - Dog trip → every day has at least one real dog walk (clearing the
     ~1.5–2 km / 20–30 min floor); low-key days and transfer days included
   - Dog-specific guardrails above apply on dog trips only — on a no-dog trip,
     relax the walk caps and the daily-walk rule (see Phase 5 walk rules)

**Step 3 — Select from the top of the ranked list down.** For each day, assign
the **highest-ranked option for that base that clears every guardrail and fits
the day's shape** (open that day-of-week, sensible drive given the day's other
load, right energy level for the child). The three personas propose different
ways to distribute options across days; prefer the distribution that lands the
highest-ranked feasible options on their best-suited days.

**Step 4 — Justify every deviation from rank order.** Whenever a day uses an
option that is NOT the highest-ranked still-available one for that base, state
the rank chosen and the specific reason it beat the higher one (e.g. "Day 4 uses
the #3 walk — #1 is closed Tuesdays; #2 is a 50-min drive, too far after Ghent").
A plan that silently skips the #1 option is a failure, not a judgement call.

**Step 5 — Verify the synthesis end-to-end against guardrails.**

**Step 6 — Assign a rainy day fallback to every day.** Dog travelling →
fallback must be dog-friendly or "Stay in ✓".

**Output:**

Day-by-day synthesis:
> **Base:** Persona [X]
> **Changes:** Day [N] — [what changed], from Persona [Y], because [reason]
> **Rank used:** Day [N] — #[k] of that base's [walk|activity] list ([why not #1, if k>1])
> **Guardrail check:** All ✓ / ⚠ [any accepted exceptions]
> **Confidence flags:** [bookings required, lead times, anything unconfirmed]

Full assessed longlist — scored, grouped by base, split into Walks and
Activities. The appendix renders this directly, so it must be complete per base.

Score each option 1–5 on the rubric for its category (1 = poor, 5 = excellent),
EQUAL WEIGHT (no priority weighting). For "proximity", 5 = closest to base.
Then rank each (base × category) with the `rankitems` helper (`planner_utils.py`
if present, else the inline block in the planner_utils section) — Python owns
rank + total; the model never reorders a ranked list.

WALKS rubric (4 criteria, /20): scenery_distinctiveness | dog_suitability |
child_buggy_fit | proximity
ACTIVITIES rubric (5 criteria, /25): appeal_distinctiveness | young_child_fit |
dog_policy_fit | proximity | weather_resilience

For EACH base, emit two ranked tables (sorted by Score, best→worst):

[Base name] — WALKS
| Rank | Walk | Link | Scenery | Dog | Child/Buggy | Prox | Score/20 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|

[Base name] — ACTIVITIES
| Rank | Activity | Link | Appeal | Child | DogPol | Prox | Weather | Score/25 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|---|

"In plan?" is a tag (✓ used on Day N / —), NOT the sort key — Score is.
Every option carries `base` and `category` (walk | activity).

Also note any activity that nearly made the plan and could substitute if
the family wants to swap: "If Day 4 activity is swapped, [name] is the
closest replacement — same time budget, slightly less unique."

---
