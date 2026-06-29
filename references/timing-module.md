<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## TIMING VERIFICATION MODULE

Apply wherever timings appear. Never estimate drive times — always use
Google Maps. Never estimate dates or days of week — always compute with
Python.

**Google Maps is browser-only — never `web_fetch` it.** maps.google.com is
client-rendered; `web_fetch` returns an empty shell with no timing data.
Every agent that needs a drive time must use Chrome MCP: **first
`ToolSearch` for `mcp__Claude_in_Chrome__tabs_context_mcp`,
`mcp__Claude_in_Chrome__navigate`, and `mcp__Claude_in_Chrome__get_page_text`,
and load all three before doing anything else.** Then `navigate` to the
directions URL below and `get_page_text` to read the "X hr Y min / Z km"
line. A brief that says "use Google Maps" or "compute drive time" without
naming these three tools will cause the agent to default to `web_fetch`
and fail silently — name them explicitly every time this module is invoked
from an agent brief.

**Every drive time must come with a tappable Google Maps link, not just a
number.** Construct the URL directly — no need to search for it:
```
https://www.google.com/maps/dir/?api=1&origin=[start address or place name]
&destination=[end address or place name]&travelmode=driving
```
URL-encode the addresses. This applies to every leg in the document: home
to first base, base to base, base to activity, base to restaurant, and the
return leg home. The same construction works for a venue pin on its own
(activity, restaurant, accommodation):
```
https://www.google.com/maps/search/?api=1&query=[place name or address]
```
A drive time without an accompanying link is treated the same as a
placeholder link — not an acceptable final state for Output 2.

**If a leg won't load in Chrome MCP, retry it. Never substitute an
estimate-site fallback** (ViaMichelin, Rome2Rio, Trippy, or any other
third-party estimator) — these give different routing and different
numbers from Google Maps, and silently swapping the source breaks the
nap/bedtime math without anyone noticing. Retry up to **3 times** (with a
short pause between) — do not retry indefinitely. If a leg still cannot be
loaded after 3 attempts, return it as an explicit TODO ("drive time not yet
verified — retry needed") rather than papering over it with a guessed or
third-party figure.

### Verify All Dates
Use the calendar computed in Phase 6 (Opus pre-ran this before spawning the
Food Agent). If running outside that context, use:
```python
import datetime
trip_start = datetime.date(year, month, day)
num_nights = N
for i in range(num_nights + 1):
    d = trip_start + datetime.timedelta(days=i)
    label = " ← travel day" if i == 0 or i == num_nights else ""
    print(f"Day {i+1}: {d.strftime('%A')} {d.day} {d.strftime('%B')}{label}")
```

### Departure Sequence (FLIGHT trips — model the outbound airport leg too)
On a fly trip, Day 1 starts hours before take-off — this half is the most
demanding part of the day with an infant and must be modelled, not skipped:
```
home → airport drive (Google Maps) + parking/drop-off (~20–30 min)
+ bag drop / security  (allow 2–3h before take-off with a baby; longer at
                        peak times — web-search the airport's guidance)
+ EES registration, if it applies AT THE DEPARTURE airport for the dates
+ flight (duration)
→ then continue into the Arrival Sequence below
```
Pick the departure airport deliberately (see Phase 1) — where a family has
several airports within reach, each may serve many European destinations with
very different drive times and check-in dynamics.

### Arrival Sequence
```
land_time / ferry arrival
+ disembark        (~10–15 min)
+ immigration      (web search for this port/airport — 10 to 90+ min)
+ EES registration on first Schengen entry, IF it applies for the dates
                   (live-checked in Phase 3 — allow 30–45 min where in force)
+ baggage / car    (~10–20 min)
+ drive to hotel   (Google Maps drive time)
= realistic arrival time
```
Compare against local sunset. After-dark on unlit/mountain roads → driver.

### Morning Activity Day (activity before nap)
```
depart property
→ drive (Google Maps)
→ activity
→ drive home (Google Maps)
→ +15 min settle
= nap start
```
Does nap start fall in the family's stated window?

**Power nap rule.** Return drive 15–25 min + child can push the nap →
model nap starting in the car, up to 90 min later than normal. State this
explicitly when used. When invoking the power nap rule, run the bedtime
check in Python:
```python
nap_start_pushed = normal_nap_time + push_minutes   # e.g. 12:30 + 60 min = 13:30
nap_end = nap_start_pushed + 90                     # e.g. 15:00
wake_buffer = nap_end + 30                          # e.g. 15:30
# wake_buffer must be before bedtime; if not, the day does not hold
assert wake_buffer < bedtime, "Power nap rule invoked but bedtime is compromised"
```
If the assertion fails, do not use the power nap rule for this day — find
a different activity structure instead.

**If the power nap rule is invoked AND the same day has an after-nap activity
or touchpoint**, feed the *pushed* `nap_end` (from the calc above) into the
After-Nap Activity Day model below — do NOT use the standard nap_start + 90.
Otherwise a delayed morning silently double-stacks into the afternoon chain
without the bedtime check catching it.

### After-Nap Activity Day (activity starts mid-afternoon or at sunset)
```
nap end (computed — use pushed nap_end if the power nap rule was invoked)
→ +15 min settle / snack
→ depart (Google Maps drive time)
→ activity
→ depart for dinner or home (Google Maps drive time)
= return time
```
The after-nap touchpoint's start is always `nap_end` (computed per day, never a
fixed clock time copied from a template) + 15 min settle. Does the full
sequence complete before the child's bedtime? If dinner follows the activity:
activity end → drive to restaurant → dinner → drive home — does this chain fit
inside bedtime?

**Sunset activities:** search "[destination] sunset time [month year]"
for the exact local time. The activity must be positioned to catch sunset —
verify the activity's duration and start time align with it. **If a sunset
activity is a walk**, assess the return route for lighting: returning on foot
after dark on an unlit path/trail with a carrier + dog is a safety issue —
choose a lit route back, or treat it as a drive/transport leg, not a walk.

### Transfer Day Timing Model (base-change days)

Transfer days are not activity days. Model them as:
```
checkout time (varies — get from listing)
→ pack and load car (~30–45 min)
→ drive Leg 1 (Google Maps)
→ leg-stretch / comfort stop — ON A DOG TRIP this must be a real walk
  clearing the ~1.5–2 km / 20–30 min floor, not just a bathroom break
  (regardless of total drive length)
→ city stop / lunch break (allow 1.5–2h if city stop planned)
→ drive Leg 2 (Google Maps)
→ check-in and unpack (~30 min)
→ settle dog / child
→ if the dog has not yet had a real walk today, a leg-stretch walk on arrival
→ nap (if within nap window — likely late but recoverable)
```
The Assembly phase must verify that:
- The full transfer sequence completes before the child's bedtime.
- Each drive leg is ≤3.5h (toddler tolerance limit) — if not, flag and
  check whether a city or lunch stop splits the leg appropriately.
- Transfer days do not have a "main activity" assigned — they are
  travel-logistics days.
- **Dog trip:** the day still contains at least one real dog walk (at the
  comfort stop or on arrival). A transfer day with no walk is a failure.

---
