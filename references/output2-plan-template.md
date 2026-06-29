<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## OUTPUT 2 — FULL HOLIDAY PLAN DOCUMENT

**Spawn a Document Agent (Sonnet).** Set `model: DOCUMENT_MODEL` (from
configuration block) in the Agent tool call. Pass the agent:
- All assembled plan content: day-by-day timeline, activity list (with
  AllTrails / booking links), rainy day fallbacks, all confidence flags
  from the Assembly Judge
- Chosen property **per base**: name, **the direct listing link copied
  verbatim from the Accommodation Judge's #1 output for that base** (do
  not paraphrase, regenerate, or placeholder it), and a 2-sentence
  description written by Opus (what makes it right for this family —
  location, character, garden, kitchen). For multi-base trips this is a
  list, one entry per base, not a single property.
- Night-by-night restaurant assignments: name, link, booking method, and
  a 2-sentence description written by Opus (why this restaurant on this
  night — energy level after the day, proximity, food style, character)
- Location sequence: ordered list of bases and city stops with night ranges
  (e.g. "Lagos: Nights 1–3 | Tavira farmhouse: Nights 4–8") — used to build
  location sections. Single-base trips have one location section.
- Key contacts (collected in Phase 4)
- Traveller ages at travel date (already computed by Opus)
- Pre-departure checklist (from Phase 3 agent output, with dated actions)
- Full shortlists for the Appendix: **the Accommodation Judge's complete
  top-3-per-base output, verbatim** (name + direct link + £/night + why
  in/why not for all 3, for every base — not just the booked property),
  plus the filtered search links; the per-base, per-category ranked tables
  from the Experience Judge (Walks, Activities) and Food Judge (Cafés/Cake/
  Bakeries, Restaurants) — verbatim, with Rank, all sub-scores, total Score, and
  the in-plan tag. Do not re-sort, re-score, or collapse categories; the model
  never reorders a Python-ranked list.

  **Hard rule:** every link in this document — accommodation, activities,
  walks, restaurants, and every drive leg's Google Maps directions link —
  must be a real URL that already exists somewhere in the upstream Judge
  outputs (Phase 4/5/6) or is deterministically constructed per the Timing
  Verification Module's Google Maps URL pattern. Never write a placeholder
  like "[link]", "[Airbnb listing link]", "TBC on-site", "n/a", or "retrieve
  from saved search results" — if Opus is about to write one of those, it
  means the actual link was dropped earlier in the chain (or never
  constructed) and must be retrieved or built before spawning this agent,
  not deferred to the reader. If a link is genuinely unavailable (no
  website exists for a restaurant, no trail-specific listing for a walk),
  the Google Maps pin is always available as a fallback — there is no
  category of place without a Google Maps link. Say so explicitly as a
  confidence flag only for things actually unconfirmed (e.g. opening
  hours), never as cover for a missing link.
- Instruction to locate and read the `docx` skill, then follow it to generate
  the file. Do NOT hardcode an absolute path — resolve it at runtime, because
  the plugin cache path differs per machine/session. Find it by name, e.g.
  search the active skills directories for `**/docx/SKILL.md`
  (`find` / Glob on the skills root, or check the available-skills list). If
  the `docx` skill genuinely cannot be found, fall back to `python-docx` with
  standard formatting.
- Output path: workspace folder

**Tone:** Warm, confident, personal. This reads like a specialist travel
agent's itinerary for a valued client — something they'll want to keep and
re-read, not just reference. Evocative but precise: every sentence earns
its place by being specific to this family and this trip. No generic filler
("you'll love this," "a must-see"). Write as if you know the destination
and you know the family.

The agent returns the file path. Present it to the user.

---

### DOCUMENT STRUCTURE

#### 1. Cover Page

Clean, warm, no checklists.

```
[DESTINATION] · [DATES] · [N] NIGHTS

Travelling: Adult 1 (Xyr) · Adult 2 (Xyr) · Child 1 (X mo)
            [+ Pet 1 — {breed}, {weight} — if travelling]

YOUR BASE(S)
[Single-base trips: property name, 2-sentence description, direct link.]
[Multi-base trips: one line per base —
 [Property name] ([Location], Nights N–N) — [direct link]
 repeated for every base. Full descriptions live in each location
 section (Section 4); this is a quick-reference list with real links,
 not a placeholder.]

KEY CONTACTS
Property host:           [name · phone / WhatsApp]
Nearest paediatric A&E:  [name · address · phone]
[Nearest vet (dog trips, international only): name · address · phone]
UK FCDO emergency:       +44 (0)20 7008 5000

BUDGET HEADLINE
Estimated total: £X of £X budget · £X remaining

KEY FLAGS  [a short, scannable box of the things that gate the trip —
 consolidate the Assembly Judge's confidence flags here so they aren't
 buried in Section 5. Include only what matters, e.g.:
 • EES in force for these dates — allow border time  (Schengen flight trips)
 • Enclosed garden to confirm in writing before paying  (dog trips)
 • Child 1's passport runway / GHIC ×3 to sort  (international)
 • Treat-night restaurant books weeks ahead
 Omit the box entirely if there are genuinely no gating flags.]
```

---

#### 2. Your Trip

A narrative introduction — 3–5 sentences, warm second person, personalised
to this family and this trip. Not a bullet list. What is the shape of the
trip? What will they experience? What makes this the right choice for them
right now? This should make the reader want to go.

The register should feel like this (do not use this as a template — write
fresh, specific to the actual trip):
> "Eight days on the Algarve coast, built around Child 1's naps and your
> shared love of good food. You'll spend three nights in Lagos first — long
> enough to find your favourite café and get Child 1 sleeping in the new heat.
> Then east to a farmhouse outside Tavira for five nights of proper space:
> a walled garden, fig trees, and room to properly exhale. Pet 1 will be
> insufferably happy."

---

#### 3. Trip at a Glance

Two tables — one for the story, one for the logistics.

**The Story** (inspiring — read this first):
| Day | Date | Day Name | Highlight | Dinner | Vibe |
|---|---|---|---|---|---|
| 1 | Sat 2 Oct | Arrival day | First swim at Meia Praia | En route | Easy |
| 2 | Sun 3 Oct | Market morning | Loulé Sunday market | Casa Velha | Relaxed |
| … |

Vibe is one word per day — Easy / Relaxed / Active / Adventurous / Treat.

**Logistics** (operational reference):
| Day | Date | Nap | Driving | Dog OK | Rainy fallback |
|---|---|---|---|---|---|
| 1 | Sat 2 Oct | Car nap (en route) | 3h total | ✓ | Stay in |
| 2 | Sun 3 Oct | On time · 12:30 | 25 min | ✓ | Market only, then home |
| … |

---

#### 4. [LOCATION NAME] — Nights N–N

One section per base or city stop, in trip order. Single-base trips have
one section. Multi-stop trips have one section per location — even a one-night
city stop gets its own section, because it has a different character.

**Location intro:** 3–4 sentences. What is this place specifically? What
makes it right for this trip at this point in the journey? What will the
family feel when they arrive? Write with specificity — not "a charming
coastal town" but "a town of whitewashed fishing houses where the market
runs until noon on Saturdays and the restaurants face west across the
estuary." Name the property here and include its direct listing link
(the same one copied verbatim from the Accommodation Judge's #1 output
for this base) — the location section is where the family actually
reads about where they're staying, not just the cover page or Appendix.

**Highlights — what's distinctive here:**
- [Specific thing 1 — a beach, trail, market, producer, restaurant, view]
- [Specific thing 2]
- [Specific thing 3 — 3 to 5 bullets, all specific to this location]

These highlights belong only here and aren't replicated elsewhere on the
trip. They are not a generic tourist list.

---

**For each day within this location:**

> **Day-header dates are copied verbatim from the computed day-of-week
> calendar** (the one printed in Phase 5/6) — do NOT re-type or re-derive them
> per section by hand. Drifting one day's header (e.g. "Monday 15" when the
> calendar says Monday 14) is a silent failure. After drafting, run the
> cross-check below to confirm every day-section header matches both the
> calendar and the Trip-at-a-Glance table, day number for day number.

```
DAY [N] — [DAY NAME]
[Date · Day of week — copied verbatim from the computed calendar]

[Scene-setter: 2 sentences. What is the character of this day? What will
they remember about it? Specific to the activities planned — not generic.
e.g. "An easy morning at the property while Child 1 settles, then a boat
through the Ria Formosa lagoon before the afternoon heat. The kind of day
that feels longer than it is."]

TIME   | EVENT                                    | NOTE
-------|------------------------------------------|--------------------------
09:00  | Breakfast at property                    | Self-catered
10:15  | Depart for [activity / walk name]        | 22 min drive (Google Maps) — [directions link]
10:40  | [Activity name] — [AllTrails / booking link] · [Google Maps link] | Pre-booked ✓
12:30  | Return drive                             | Nap starts in car
13:00  | Nap at property                          | ⚠ 30 min late — manageable
15:00  | [After-nap touchpoint — short town walk / | Dog walk ✓ · [Google Maps link]
       |  dog-friendly café or pub / playground /  |
       |  easy local loop]                         |
17:30  | Depart for dinner                        | 8 min drive (Google Maps) — [directions link]
18:00  | [Restaurant name] — [website link] · [Google Maps link] | [Booking ref TBC]
       | [2 sentences: why this restaurant        |
       |  on this specific night — what the       |
       |  family will be feeling after the day,   |
       |  what the restaurant offers, why the     |
       |  timing and distance works.]             |
19:30  | Drive home                               | 8 min · Child 1 likely asleep
20:00  | Bedtime settled                          |

🌧  Rainy day: [Name — brief note: dog-friendly / "Stay in ✓" / why it
    works on a wet day]

Driving: [X km] · Car: Yes / Optional / No
[Dog: ✓ all venues verified — if dog is travelling]
[⚠ Flag if any — e.g. "book restaurant 2 weeks ahead"]
```

**After-nap slot is the default, not optional.** Most days should fill the
post-nap block with a light touchpoint — a short town walk, a dog-friendly
café or pub, a playground, or an easy local loop — rather than leaving it as
bare "free time" until dinner. On a dog trip this slot is usually the day's
second (shorter) walk. Leave it genuinely open only on an occasional quiet
day, and even then a dog trip still needs a walk somewhere in the day.

Nap status on every day:
✓ On time · ⚠ Late but manageable (power nap rule) · ✗ Compromised — see note

**Margin threshold:** if the computed buffer on any timing check (nap
window, sunset, restaurant booking, bedtime) is under 15 minutes, mark it
⚠ tight, not ✓. A 2-minute margin is not a clean pass — state the margin
explicitly (e.g. "clears the nap window by ~2 minutes") and either build
in slack (cut a stop, shorten the activity) or flag plainly that there is
no room for delay. Never present a single-digit-minute margin as if it
were comfortably checked.

---

**Transfer/travel day template** — use this instead of the activity-day
grid above for any day with no main activity (Day 1, base-change days,
the final day):

```
DAY [N] — [DAY NAME]
[Date · Day of week (verified by code)]

[Scene-setter: 1–2 sentences — this is a logistics day, not an activity
day; set expectations accordingly.]

TIME   | EVENT                                    | NOTE
-------|------------------------------------------|--------------------------
08:30  | Checkout                                  | Confirmed checkout time from listing
08:45  | Pack and load car                         | ~30–45 min allowed
09:30  | Depart for [next base]                    | [X]h[Y]m drive (Google Maps) — [directions link]
11:30  | Comfort stop — [place w/ green space]      | DOG TRIP: real leg-stretch walk ✓ (~1.5–2 km) · [Maps]
13:15  | [City stop / lunch break, if planned]     | [duration] — [Google Maps link]
15:00  | Arrive [next base]                        | Computed arrival time, not just "arrive"
15:30  | Check in and unpack                       | ~30 min
16:00  | Settle dog / child                        |
[Dog trip: if no real walk happened at the comfort stop, a leg-stretch walk
 on arrival ✓ — every day has a dog walk, transfer days included]
[nap, if within window — likely late but recoverable, state explicitly]
[Evening — dinner per Food Judge assignment, or self-catered]
[Bedtime — state computed time and whether it holds]

Driving: [X km / Y h Z m, both legs] · Car: Yes
[Dog: ✓ real leg-stretch walk at comfort stop or on arrival (always, not only if drive >3h)]
[⚠ Flag if any — e.g. "tight against bedtime, no slack for delays"]
```

Every leg must carry a real Google Maps drive time and link — "drive from
X to Y" with no time or link is the same placeholder failure as on an
activity day. Compute the arrival time explicitly and check it against
bedtime using the Transfer Day Timing Model; do not leave "arrive & settle"
unstated. On any dog trip, name a comfort-stop location (services, park, green
space) with a real leg-stretch walk — always, not only when the drive exceeds
3 hours. For longer drives (>3h) the stop also breaks the leg for the toddler.

---

#### 5. Before You Go

Pre-departure checklist — separated from the cover so it doesn't kill the
mood on page one. Actionable, dated where applicable.

```
DOCUMENTS & ADMIN
  ☐ Passport expiry — [specific rule for destination, e.g. "Schengen:
    3 months beyond 10 Oct 2026 + issued within last 10 years"]
  ☐ Visa — [status: not required / e-visa required (apply at [link]) /
    visa required (lead time X weeks)]
  ☐ Vaccinations — [recommended + lead time, or "none required for this
    destination — check fitfortravel.nhs.uk before travel"]
  ☐ Travel insurance — covers [destination], infant, [dog if travelling]
  ☐ GHIC — confirmed individually for Adult 1, Adult 2, and Child 1
    (children cannot be on a parent's card; apply free at nhs.uk)
  ☐ EES biometric registration — allow 30–45 extra min at [border / airport]
    (Schengen trips only, and only if EES is in force for the travel dates —
    confirm via the live check in Phase 3; do not quote a fixed rollout date)

DATED ACTIONS
  📅 [Date range] — Book AHC with DEFRA-authorised vet
     (must be within 10 days of departure; cost ~£89–350)  [dog trips only]
  📅 [Specific date window] — Tapeworm treatment
     (24–120 hours before UK re-entry; must contain praziquantel)  [dog trips]

KIT & LOGISTICS
  ☐ Car seat: [own — bringing from home / rental — confirmed with supplier]
  ☐ Travel cot: [own — bringing / property provides — awaiting confirmation]
  ☐ Driving abroad kit: UK sticker, headlight deflectors, warning triangle,
    hi-vis vests [if driving to Europe — omit for fly trips]
  ☐ [Dog confirmed at all venues — if applicable]

STILL TO CONFIRM  ⚠
  [One line per confidence flag from the Assembly Judge]
  [e.g. "Travel cot — awaiting written confirmation from host"]
  [e.g. "Restaurant X dog policy — call ahead before booking"]
```

Omit entire sections/rows that don't apply, and match them to the trip type:
- **UK trip (any):** no Passport/Visa/Vaccinations/GHIC/EES rows.
- **UK DOG trip specifically:** ALSO omit the AHC and tapeworm Dated Actions
  and the international "nearest vet" contact — these are international-only.
  Keep car-seat/cot/kit, the "dog confirmed at all venues" line, and the
  family's home vet contact. Do not emit empty international dog-admin rows.
- **Fly trip:** no driving-abroad kit; keep passport/visa/EES/GHIC as relevant.
- **International dog trip:** keep AHC + tapeworm Dated Actions and the
  destination vet contact.

---

#### 6. Booking Reference

Three steps, in order.

**Step 1 — Book now, simultaneously:**
- Property: [name + direct link]
- Car hire (if applicable): [supplier + link]
- Arrival transfer / driver (if flagged): [contact + link]

**Step 2 — Book by lead time (longest first):**
| Item | Type | Lead time | How to book | Link / phone |
|---|---|---|---|---|
| [Restaurant / activity] | Restaurant | 4 weeks | Phone | [number] |
| [Restaurant / activity] | Activity | 2 weeks | Online | [link] |
| … |

**Step 3 — Documents & appointments:**
| Item | Action | Deadline |
|---|---|---|
| AHC | Book DEFRA vet | [date range] |
| Tapeworm | Book vet appointment | [specific date] |
| Visa | [action + link] | [deadline] |
| GHIC for Child 1 | Apply at nhs.uk | Before departure |

**Budget:**
| Category | Cost | Basis |
|---|---|---|
| Accommodation | £X | [N nights × £X/night] |
| Activities | £X | [breakdown — paid activities only] |
| Restaurants | £X | [X restaurant nights, avg ~£X/head] |
| Transport | £X | [fuel/ferry/tunnel/flights — from Destination Intel] |
| Transfers / driver | £X | [if pre-booked; omit row if not applicable] |
| **Total** | **£X** | **£X of £X budget · £X remaining** |

---

#### Appendix — Alternatives & Research

*Working reference — use this to swap any element of the plan without
starting from scratch. Everything here has been researched and verified.*

**ACCOMMODATION**

For multi-base trips, repeat this table once per base — every base had
its own Accommodation Judge pass with its own top 3, and every one of
those needs to survive into the Appendix, not just the property that was
booked. Each `[name + link]` is the real link copied verbatim from that
base's Accommodation Judge output — never a placeholder.

*[Base name]:*
| # | Property | Type | £/night | Status | Why / why not |
|---|---|---|---|---|---|
| 1 | [name + link] | Airbnb | £X | ✓ In plan | [why chosen] |
| 2 | [name + link] | Airbnb | £X | Alternative | [what it loses vs #1] |
| 3 | [name + link] | Airbnb | £X | Alternative | [what it offers] |

Browse more: [Airbnb filtered URL for this base] | [Booking.com URL — if hotel path]

*Repeat the above block for each additional base.*

**Rankings — objective & equal-weight.** *Each option is scored 1–5 on fixed,
mostly factual criteria (proximity, dog/kid policy, opening hours, reputation,
distinctiveness); Python sums and sorts them. "Objective" here means transparent
and criteria-based — not that taste has been removed. "In plan" is a tag showing
what the itinerary uses; it does not affect the ranking.*

For every base, the four tables below follow — each stack-ranked best→worst.

**WALKS — [Base name]**
| Rank | Walk | Link | Scenery | Dog | Child/Buggy | Prox | Score/20 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|

**ACTIVITIES — [Base name]**
| Rank | Activity | Link | Appeal | Child | DogPol | Prox | Weather | Score/25 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|---|

**CAFÉS, CAKE & BAKERIES — [Base name]**
| Rank | Venue | Website | Open | Quality | Dog | Kids | Convenience | Local | Score/25 | In plan? | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|

**RESTAURANTS — [Base name]**
| Rank | Restaurant | Website | Open | Quality | DogOut | Kids | DriveHome | EveFit | Score/25 | Night | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|

*Repeat all four tables for each base. The Accommodation table above is
unchanged (already ranked 1/2/3 per base).*

---

**Design principles:**
- Nap status (✓ / ⚠ / ✗) clearly visible on every day
- Evening drives over 25 min or in darkness flagged prominently in red
- Rainy day fallbacks visually distinct (shaded row or icon) — never buried
- All links clickable in the document
- Each location section has a clear visual header separating it from the next
- Before You Go and Appendix are visually distinct from the itinerary —
  different background or border — so the document has two clear modes:
  "reading" (sections 1–4) and "referencing" (sections 5–6 + Appendix)
- Ranked reference tables are grouped by base and by type (Walks · Activities
  · Cafés/Cake/Bakeries · Restaurants); each is sorted by Score, with sub-scores
  shown so the ranking is auditable
- Formatting per `docx` skill conventions

---
