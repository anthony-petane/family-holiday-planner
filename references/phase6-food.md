<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 6 — FOOD (Loop 2C)

**Before spawning: Opus runs the calendar code inline (Bash).**
The day-of-week calendar is a hard prerequisite for the Food Agent — it
cannot verify closing days without it. Run this first:

```python
import datetime
trip_start = datetime.date(year, month, day)
num_nights = N  # set this
for i in range(num_nights + 1):
    d = trip_start + datetime.timedelta(days=i)
    label = ""
    if i == 0:
        label = " ← DEPARTURE DAY (travel — no destination dinner)"
    elif i == num_nights:
        label = " ← RETURN DAY (travel home — no destination dinner)"
    print(f"Day {i+1}: {d.strftime('%A')} {d.day} {d.strftime('%B')}{label}")
```

Day 1 (departure) and the final day (return) are travel days. The Food
Agent must not assign destination restaurants to these nights. For Day 1,
note that dinner may be at home or at an en-route stop. For the return day,
note en-route lunch options for the drive home.

**Then spawn a Food Research Agent.** Set `model: RESEARCH_MODEL` (from the
configuration block) in the Agent tool call.

Pass to the agent:
- Destination and confirmed accommodation location(s) — one per base if
  multi-base, with the nights assigned to each
- The full day-of-week calendar (output of the code above), with departure
  and return days clearly labelled as no-restaurant-assignment nights
- Day-by-day activity assignments from the Experience Judge: activity name,
  location, approximate distance from property, energy level (high/low)
- Dog status (whole trip: if travelling, all restaurants need outdoor seating
  confirmed; if not, no restriction)
- Dietary requirements from Phase 1 (record exactly what was stated)
- Child age at travel (for high chair and noise tolerance notes)
- Total trip budget and estimated spend to date (accommodation + activities)
  so the agent can gauge the appropriate restaurant price range
- Avoid-list from Phase 1

The agent must research, verify, and return a shortlist of restaurants with
all checks completed (children's policy, dog policy, opening-day
verification against the calendar, links). Return format: one full profile
per restaurant. Opus will run the Food Judge.

**Research TWO food categories per base, each as its own list:**
1. `restaurant` — sit-down dinner venues (above).
2. `cafe` — cafés, coffee shops, bakeries, patisseries, ice-cream/waffle stops:
   the breakfast / coffee / cake / small-eatery layer. Same verification
   (specific named venue, venue-specific link, opening days vs the calendar,
   dog/kid policy). These are first-class options, not afterthoughts — today
   they get dropped into the restaurant table or lost.
Tag every venue with `base` and `category` (`restaurant` | `cafe`).

---

Research a shortlist of restaurants for the destination. For each one:

### Children's Policy
1. Official website — any age restriction?
2. Booking platform listing — flags anything?
3. Social media — management posts are often most current.
4. Unclear after all three → flag with a prominent warning.

### Dog Policy (if dog is travelling)
- Allowed? Outdoor seating only?
- Outdoor seating covered or heated?
- Indoors-only → flag or remove.
- Uncertain → client must call ahead.

### Opening Days & Hours — MUST RUN CODE

The calendar was pre-computed by Opus and passed in the agent prompt —
use that output. Do not re-run it. Verify each restaurant's closing day
against the actual calendar dates. Departure day (Day 1) and return day
(final day) are travel days — no restaurant assignment for these.

Flag any restaurant where the assigned dinner night falls on its closing day.
Replace it before returning results. A restaurant on its closed day
is a critical failure — do not pass it through.

**Before writing "Verify" for opening days, exhaust the sources in order:**
official website → Google Business listing hours → TripAdvisor/booking
platform hours → reviews from the last 1–2 months (small village places
often only surface current hours this way) → social media posts. Many
Belgian/French restaurants, especially small or rural ones, run reduced or
different hours in August (congé annuel / summer closure) — check for this
specifically, not just the normal weekly pattern. Only after all of these
turn up nothing should the document say so — and even then, write the
specific reason, not a bare "Verify": e.g. "Hours not published online —
common for August in small Ardennes towns; phone to confirm before the
night, especially the August closure risk," not just "Verify." A bare
"Verify" with no stated reason reads as the check having been skipped, not
attempted — which is the same failure as flagging-but-not-checking.

### Restaurant Links — REQUIRED

Every restaurant shortlisted must be a **specific, named venue** — never a
placeholder like "a seafront trattoria" or "an old-town restaurant." If a
specific venue can't be found for a night, make that night self-catered rather
than inventing a generic one. Each named venue must include:
- **Official website URL** — the restaurant's OWN site, or if it genuinely has
  none, a venue-specific listing (its own TripAdvisor/Google Business/Facebook
  page). **A category/search page is NOT acceptable** — e.g. a TripAdvisor
  "Restaurants in [town]" page, or a Google Maps `search?query=trattoria`
  link, fails. The link must resolve to THAT restaurant.
- **Google Maps link** to the restaurant itself — in addition to the website,
  not instead of it. The family needs directions as well as a menu.
- **Reservation method** (phone number, online booking link, or walk-in note)

These links go into the final document. The family should be able to tap and
book directly, and tap again for directions.

### Practical Notes
- High chairs? Advance booking required (how far, what method)?
- Access road needing an SUV?

### Lunch and Self-Catering

The Food Agent's job is a full meal plan, not just dinner assignments.
For each activity day, the agent must also specify:

**Lunch:**
- **At or near activity site** — is there a café, pub, or restaurant close
  to the day's activity? If so, find one, verify it is dog-friendly (if
  applicable) and child-friendly, and include it in the plan.
- **Packed lunch** — for walks, remote sites, or days where no suitable
  café exists nearby. Flag this explicitly; the family needs to know to
  prepare one.
- **Self-catered at the property** — for low-key days, nap-heavy days, or
  when the morning is free. Gîtes and Airbnbs with full kitchens make this
  the path of least resistance.

**Dinner — self-catered or restaurant:**
The Food Judge decides per night, not per trip. On a high-energy day where
the family is tired, dinner at the property (gîte/Airbnb with kitchen) is
often the right call — even if a good restaurant is nearby. The agent
returns a dinner type (restaurant or self-catered) and reasoning for each
night. Self-catered nights don't need a restaurant shortlisted.

**Produce sourcing (self-catering nights):**
If the property has a kitchen and multiple nights will be self-catered,
note the nearest market or supermarket — opening days and hours verified.
Local markets are often the highlight of a food-led trip.

### Food Judge

The food judge doesn't use personas. Instead, it pairs verified restaurants
to specific nights based on the day's structure.

**Hard gate before pairing — reject any restaurant that fails:**
- It is a **specific named venue** (not "a seafront trattoria" / "an old-town
  restaurant" — a placeholder name fails; make the night self-catered instead).
- Its link is **venue-specific** (own site, or its own TripAdvisor/Google/
  Facebook page). A category or map-search link ("Restaurants in [town]",
  `maps/search?query=...`) fails — send it back for a real URL or drop it.
- Opening day verified against the computed calendar for that specific night.
Any night that can't clear this gate becomes self-catered — never paper over
it with a generic venue and a search link.

**Rank before pairing.** Score every verified venue 1–5 on its category rubric
(below) and rank each (base × category) with `rankitems` *before* assigning any
night. Assign each restaurant night from the **top of that base's ranked
restaurant list down** — the highest-ranked venue open that night that fits the
day's energy and drive-home. When a night uses a lower-ranked venue, state the
rank and why it beat the higher one (closed that night / too far after a big day
/ wrong formality for a tired child). Cafés/cake/bakeries are ranked the same
way and drawn on for breakfast / coffee / light stops.

**Pairing logic for each evening:**
- What activity happened that day? High-energy days call for nearby,
  relaxed dining — not a 45-minute drive to a destination restaurant.
- What is the drive time home from this restaurant to tonight's base?
  (Use the correct base for multi-base trips — the base they're sleeping at
  that night, not the trip's primary base.) Over 25 minutes after a full
  day → flag.
- Is the child likely to be tired? Match the restaurant's formality and
  noise level to the child's probable state.
- Does the family arrive home before the child's bedtime?
  Child asleep in the car on return → note as accepted outcome.

**Special night types:**
- **Travel day (Day 1):** note dinner options en route or at home — do not
  assign a destination restaurant unless the family will already be at the
  destination by early afternoon.
- **Transfer/base-change day:** the family is driving between bases. Pair
  with a restaurant near the new base or en route, not the old base.
- **City-stop night:** the family is in a city for one night — prioritise
  walkable restaurants from the accommodation. Drive-home logic doesn't
  apply; walk-home time does. Dog outdoor seating is still required if dog
  is travelling.
- **Return day:** no dinner assignment — note lunch options for the drive
  home instead.

**Output:**

Night-by-night assignment:
> **Night [N] — [Day of week, verified by code]:** [Restaurant name]
> Website: [direct URL] | Booking: [method + link or phone]
> Reason: [why this restaurant on this night]
> Rank used: #[k] of [base] restaurants — [why not a higher-ranked venue, if k>1]
> Drive home: [X min] — [assessment]
> **Confidence flags:** [dog policy unconfirmed / booking lead time tight]

Full food shortlist — scored, grouped by base, split into Cafés/Cake/Bakeries
and Restaurants. The appendix renders this directly, so it must be complete
per base.

Score each venue 1–5 per its category rubric, EQUAL WEIGHT (proximity /
drive-home: 5 = closest). Rank each (base × category) with the `rankitems` helper
(`planner_utils.py` if present, else the inline block in the planner_utils
section) — Python owns rank + total.

CAFÉ/CAKE/BAKERY rubric (5 criteria, /25): quality_reputation | dog_friendly |
kid_pram_fit | route_convenience | local_distinctiveness
RESTAURANT rubric (5 criteria, /25): food_quality_reputation | dog_outdoor |
kid_friendliness | drive_home_from_base | tired_child_evening_fit

For EACH base, emit two ranked tables (sorted by Score, best→worst):

[Base name] — CAFÉS, CAKE & BAKERIES
| Rank | Venue | Website | Open | Quality | Dog | Kids | Convenience | Local | Score/25 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|

[Base name] — RESTAURANTS
| Rank | Restaurant | Website | Open | Quality | DogOut | Kids | DriveHome | EveFit | Score/25 | Assigned night | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

"In plan?" / "Assigned night" is a tag, NOT the sort key — Score is.

Self-catered nights: note the nearest market / supermarket for each
self-catered night, with verified opening day and hours.

---
