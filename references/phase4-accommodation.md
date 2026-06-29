<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 4 — ACCOMMODATION (Loop 2A)

**Spawn an Accommodation Research Agent.** Set `model: RESEARCH_MODEL` (from
the configuration block) in the Agent tool call.

Pass to the agent:
- Destination and each base location (with number of nights at each)
- Check-in / check-out dates
- Guests: adults and children from the loaded profile (child age computed
  by Opus via Bash at travel date — do not hardcode)
- Dog status: if travelling — name, breed, weight, and garden requirement
  (hard-required enclosed garden or on-lead acceptable) from Phase 1 answer
- Accommodation budget: nightly cap from the loaded profile or Phase 1
  stated budget; aim under the cap
- Top 3 priorities (for location fit)
- Chosen base strategy (one base / two bases / city stops)

The agent must complete the full search and verification below, then return
a shortlist of 2–3 properties, each with the verification checklist
completed.

---

### Search Strategy — Choose Based on Whether the Dog is Travelling

**Dog is travelling → Airbnb first (via Chrome MCP)**

Hotels are the wrong starting point when travelling with a large dog. Most
hotel dog policies cap at 10–15 kg — a large dog will fail nearly all of
them. Airbnb entire-home listings are the right primary globally.

**There is no Airbnb MCP.** The only way to search and read Airbnb listings
is the Claude in Chrome MCP. This sub-agent does the Airbnb search itself,
directly, via Chrome MCP — it works end-to-end and there is no fallback
path or hedge needed. **First call `ToolSearch` for
`mcp__Claude_in_Chrome__tabs_context_mcp`, `mcp__Claude_in_Chrome__navigate`,
`mcp__Claude_in_Chrome__get_page_text`, and `mcp__Claude_in_Chrome__javascript_tool`,
and load all four before doing anything else.** Without this step the agent
defaults to `web_fetch`, which returns an empty shell for Airbnb's
client-rendered pages and silently fails. Do not attempt Airbnb without
Chrome MCP loaded this way, and do not substitute `web_fetch` at any point.

Once loaded, search Airbnb directly. The fastest path is a pre-filtered URL:
`https://www.airbnb.com/s/[Destination]/homes?checkin=YYYY-MM-DD&checkout=YYYY-MM-DD&adults=N&infants=N&pets=1`
(Airbnb does not count infants in the guest total — this is correct.)

**Token-efficient pattern:** don't run `get_page_text` on the full search
results page — it's expensive and mostly noise. Use one
`mcp__Claude_in_Chrome__javascript_tool` call to scrape the listing cards
directly from the DOM (id, url, price, beds, badges) in a single pass.
Then `navigate` + `get_page_text` only the top 2–3 candidates to verify
house rules, garden, and weight limit on the listing page itself.

Once results load:
- Apply the **"Entire home"** property type filter.
- Set **bedrooms ≥ 2** where the base is for more than one night, so the
  child has a separate room from the parents at bedtime. For one-night
  city/transit stops a studio can be filtered in, but flag it as a
  tradeoff (see Sleeping Arrangement check below) rather than silently
  accepting it.
- "Allows pets" badge is not sufficient — open each listing and read the
  **House Rules** section. Hosts set their own weight/breed limits.
  A large dog is non-standard; only shortlist listings that either state
  no weight limit or explicitly welcome large dogs.
- Look for **"enclosed garden"**, **"fenced garden"**, or **"secure
  garden"** in the description, amenities, or photos. If not mentioned,
  message the host before shortlisting. This applies to every base
  including one-night city/transit stops — see the hard-fail rule below.
- Check the **map pin** — results can include locations 20–30 min from
  the target. If a city stop, confirm walkability to the centre.
- Check **floor/lift** in the listing details if the unit isn't ground
  floor — relevant with a pram, travel cot, dog, and luggage in tow.

**If Airbnb yields fewer than 2 viable candidates** (e.g. niche rural
destination, off-season): supplement with a destination-specific web
search — "holiday cottage [destination] dog friendly large dog no weight
limit". For France specifically: Gites.com, Brittany Ferries gîtes.
For UK: Cottages.com, Rural Retreats. This is a supplemental fallback,
not the primary route.

Hotels remain a last resort for dog trips — weight limit verified from
the official website before shortlisting.

---

**Dog is not travelling → ask first, then search**

Before spawning the Accommodation Agent (no dog), the orchestrator
must confirm from Phase 1 whether the family wants:
- **Airbnb / entire home** (use Chrome MCP as above — load the same four
  tools via ToolSearch first — without the pets=1 filter)
- **Hotel** (use Booking.com `accommodations_search` and TripAdvisor
  `search_hotels` / `hotel_details` / `compare_hotels` in parallel — these
  MCP tools are reserved for the no-dog hotel path only; they are not a
  substitute for Airbnb-via-Chrome on a dog trip, since a large dog fails
  most hotel weight caps)

If not stated in Phase 1, ask before Phase 4. Both options are equally
valid — do not assume.

**Hotel search (no dog):** these are deferred MCP tools — **ToolSearch and load
them first** (same discipline as the Chrome MCP path); do not assume they are
connected. If they fail to load or return nothing, fall back to Chrome MCP on
booking.com or a web search.
- **Booking.com** — `accommodations_search`: dates, guests, price filter.
  Good for European coverage and availability.
- **TripAdvisor** — `search_hotels`, `hotel_details`, `compare_hotels`.
  Use for review quality and family-friendliness cross-check.

Use both in parallel. If neither returns useful results, fall back to web
search.

For either path, shortlist 2–3 candidate properties and run each through
the verification checklist below.

---

### Verification Checklist

Run every shortlisted property through this. Fail any item → flag or remove.

### Minimum Age Policy
- Check: official website → FAQ or Policies → booking terms. Not reviews.
- Many boutique hotels exclude under-10s, under-16s, or under-18s entirely.

### Dog Policy (if dog is travelling)
- Entire-home listings (Airbnb/gîtes): confirm large dog explicitly welcome.
  Read the house rules, not just the "pets allowed" badge.
- Hotels: weight limit? Dog allowed in room? On-site areas accessible?
  Dog fee per night? Nearby off-lead walks?
- Fail any of these → remove.

### Crib / Travel Cot
- Confirmed on the official listing or website only. If not stated: client
  must email/message the host and get written confirmation before paying.
- Suggested message: *"We're travelling with a [age]-month-old. Please
  confirm a travel cot is available and note it on our reservation."*

### Meal Plan / Self-Catering
- Hotel: what's included? Minimum stay for the plan? Children's meals?
- Airbnb/gîte: fully equipped kitchen? Highchair available? BBQ?

### Physical Access
- Steps to entrance, garden, or beach? Flat or hilly? Pram-friendly paths?
- **Lift or stairs to the unit itself** — relevant for any property above
  ground floor. A pram, travel cot, dog, and luggage up multiple flights
  with no lift is a real burden, even for one night. Flag if no lift and
  the unit is 2nd floor or higher.
- **Enclosed/fenced garden (dog trips only) — applies to EVERY night,
  including one-night city/transit stops. No silent exceptions.**
  - If Phase 1 answer was **hard requirement** → treat as a hard fail for
    every property at every base, full stop. A property without a
    confirmed enclosed/fenced/secure garden is eliminated. "Garden"
    without "enclosed/fenced/secure" does not pass. Verify from the
    listing description, photos, amenities list, and house rules — this
    is everything the agent can actually check.
  - **The agent cannot send an Airbnb message and wait for a host reply
    in-session — there is no Airbnb account to message from, and no
    real-time turnaround even if there were.** "Message the host" is a
    task for the family to do before they pay, not a verification step
    the agent can complete. So: if enclosure cannot be confirmed from the
    listing itself, the property has NOT passed the hard check — it
    cannot be marked "✓ In plan" as if it had. Two honest options only:
    (a) drop it and promote the next candidate that IS confirmed from its
    listing; or (b) if it's clearly the best option on every other count,
    present it as **"⚠ Provisional — pending host confirmation"**, not
    "✓ In plan," and say explicitly in the cover/Budget Headline (not
    just buried in Still to Confirm at the back) that the whole booking
    is contingent on the family getting that confirmation in writing
    first. Never silently upgrade a provisional pick to a clean ✓.
  - A one-night city/transit stop is NOT an automatic exception to this
    rule. If no candidate at that stop has an enclosed garden, this is a
    genuine conflict to surface to the family, not a rule to quietly drop.
    Resolve it one of these explicit ways, and say which one was used:
    (a) find a property that does have one (courtyard, enclosed terrace);
    (b) confirm a suitable off-lead or securely-fenced space (dog park,
    fenced garden square) within a short walk for a last-thing/first-thing
    break, and name it; or (c) flag it plainly as a one-night on-lead
    exception with the family's sign-off, never as an unflagged pass.
  - If Phase 1 answer was **on-lead acceptable** → treat as a preference.
    Flag properties without an enclosed garden but do not eliminate them;
    note they require on-lead management for the dog outside.
- Shallow pool or calm water access for a toddler?

### Sleeping Arrangement
- Check bedroom count against the family: a studio or 1-bedroom-with-no-
  separation means the child sleeps in the same room as the parents from
  bedtime onward, every night at that property. Cross-check against the
  loaded bedtime (e.g. ~6pm) — if bedtime falls well before the parents'
  evening is over, this is a real constraint, not a minor detail.
- For multi-night bases, prefer a property with a separate room or closeable
  space for the child's cot. For single-night city/transit stops, a studio
  may be an acceptable tradeoff given it's one night — but flag it as a
  tradeoff explicitly in the document, never present it as if no separation
  exists. Never let this pass unflagged for a multi-night base.

### Transfer / Drive
- Drive time from arrival point. Road type (straight / winding / mountain).
- Apply Timing Verification Module. Compare arrival against sunset.
  After-dark on unlit/mountain roads → pre-book a driver. Non-negotiable.

### Parking (self-driving trips only)
- Check: is parking free, included, and on-site (private driveway, garage,
  or dedicated space)? Or is it street parking, paid, or off-site?
- For city-centre or old-town properties (e.g. a Vieux-Lille studio),
  on-site parking is often unavailable — confirm the nearest car park,
  its walking distance, and indicative cost per night before booking.
- If towing a loaded car (car seat, travel cot, dog gear) for the whole
  trip, flag any property with no on-site option as a practical
  inconvenience, not a hard fail — but it must be flagged, not silently
  assumed. Skip this check entirely for fly-and-hire-car or no-car trips.

---

### Accommodation Judge

Compare the shortlisted properties and make a recommendation.

**Process:**
1. Eliminate any property that fails a hard check (dog weight limit,
   minimum age, no crib available, no enclosed/fenced garden when dog
   is travelling — this includes one-night city/transit stops; there is
   no automatic exception for them, see Physical Access above).
   **If zero candidates survive the hard checks — recovery path (in order):**
   (a) Widen the search radius and respawn the Accommodation Agent with a
   broader location catchment;
   (b) Re-read promising listings' photos, full description, and house
   rules closely for anything that confirms or rules out weight limits or
   garden type — the agent cannot send an Airbnb message and wait for a
   host reply in-session, so this step is closer re-reading of what's
   already public, not contacting the host;
   (c) If still blocked after both steps, surface the dead end to the
   orchestrator as an explicit exception to Golden Rule 9. This is a genuine
   blocker requiring user input before Loop 2 can continue. Do not proceed
   to Phase 5 with no confirmed accommodation. For a one-night city/transit
   stop specifically, this means asking the family to sign off on an
   on-lead exception for that one night — not silently booking it.
2. Score remaining properties against: budget fit, proximity to the trip's
   activities, physical access for a toddler, transfer complexity.
3. Rank the top 3. The #1 property is the recommendation — it is what the
   plan is built around. #2 and #3 are preserved so the family can swap
   without a full re-plan.
4. Construct filtered search links so the family can browse beyond the top 3.
5. List confidence flags for each property.

**Never invent a property name.** Only use a specific property name if it is a
real listing you actually found and linked. If the live listing can't be
verified (e.g. Airbnb couldn't be browsed in-session), do NOT fabricate a
plausible-sounding name like "Casa da Muralha" — instead present the entry as a
**search link + the hard criteria to match** ("dog-friendly entire home near
Alnwick, enclosed garden, 2 bed — browse: [filtered search URL]") and mark it
clearly as a starting search, not a confirmed booking. A fabricated name reads
as verified when it isn't.

**Output:**

```
SHORTLIST — top 3 (ranked, all passed hard checks):

#1 — RECOMMENDED (or "⚠ PROVISIONAL — pending host confirmation" if any
hard check could not be confirmed from the listing itself; never label a
property "RECOMMENDED" while a hard check is still open)
[Name] — [direct link] | Type: Airbnb / gîte / hotel | £X/night
Verified: dog ✓/✗ | enclosed garden ✓/✗/⚠ unconfirmed-from-listing | crib ✓/✗ | min age ✓/✗ | transfer Xmin | parking ✓ on-site / ⚠ nearest car park Xmin walk / — n/a (no car) | bedrooms N (sleeping arrangement: ✓ separate room / ⚠ studio — flagged tradeoff)
Why #1: [specific reason connecting to this family's priorities]
Confidence flags: [anything still to confirm before booking — if any flag
here is a hard check (enclosed garden, dog weight, crib, min age), it must
also appear in the document's cover page / Budget Headline, not only here]

#2 — ALTERNATIVE
[Name] — [direct link] | £X/night
Verified: dog ✓/✗ | enclosed garden ✓/✗/⚠ unconfirmed-from-listing | crib ✓/✗ | min age ✓/✗ | transfer Xmin | parking ✓ on-site / ⚠ nearest car park Xmin walk / — n/a (no car) | bedrooms N (sleeping arrangement: ✓ separate room / ⚠ studio — flagged tradeoff)
Why #2 not #1: [what it loses vs the recommendation]
Confidence flags: [...]

#3 — ALTERNATIVE
[Name] — [direct link] | £X/night
Verified: [same row]
Why #3: [what it offers / where it ranks lower]
Confidence flags: [...]

SEARCH LINKS — browse more options directly:
Airbnb: https://www.airbnb.com/s/[Destination]/homes?checkin=YYYY-MM-DD
        &checkout=YYYY-MM-DD&adults=2&infants=1&pets=[1 if dog, omit if not]
        (apply Entire home filter after opening)
Booking.com: https://www.booking.com/searchresults.html?ss=[Destination]
             &checkin=YYYY-MM-DD&checkout=YYYY-MM-DD
             &group_adults=2&group_children=1&age=[child_age_at_travel]
             (omit Booking.com link if dog is travelling — hotels rarely pass weight check)
```

Loop 2 (2B, 2C, Assembly) uses the **#1 recommended property** as the base.
Key Contacts are collected for #1. If the family chooses #2 or #3, re-collect
contacts for that property before producing Output 2.

### Key Contacts — Collect Once Property is Confirmed

After the Accommodation Judge selects a property, collect the following
and pass them to the Output 2 Document Agent for the cover page:

| Contact | What to find | Source |
|---|---|---|
| Property host | Phone / WhatsApp number | Listing or booking confirmation |
| Nearest paediatric A&E | Name, address, phone | Web search: "nearest children's hospital to [accommodation address]" |
| Nearest vet accepting large dogs (international trips, dog travelling) | Name, address, phone | Web search: "vet [town] large dog" or "vétérinaire [commune] grands chiens" |
| UK FCDO emergency line | +44 (0)20 7008 5000 | Standard — pre-populate |

For UK domestic trips, omit the FCDO line. For dog trips in the UK, omit
the vet line (UK vet is already known). Always collect the property host
contact and nearest paediatric A&E for any trip with young children.

---
