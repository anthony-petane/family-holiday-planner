<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 3 — PRE-TRAVEL DOCUMENTS & HEALTH

**UK-only trip → skip this phase entirely.** No passport, visa, vaccination,
or pet import checks apply for UK citizens travelling domestically. Note in
Output 1 Pre-Travel Flags: "Domestic trip — no pre-travel document
requirements." Continue directly to Output 1.

**Spawn a Pre-Travel Checks Agent (Sonnet)** once an international destination
is confirmed. Set `model: RESEARCH_MODEL` (from configuration block) in the Agent tool call.

Pass to the agent:
- Confirmed destination and return date
- Traveller nationalities and passport details (from CLAUDE.md / Phase 1)
- Child's age at travel (computed by Opus via Bash before spawning)
- Dog status (whole trip — if travelling: breed, weight)
- Whether the family is self-driving to Europe (triggers driving-abroad checks)
- Today's date

The agent must research and return all of the following:

### Passport Validity
- **First: confirm every traveller actually holds a passport** (captured in
  Phase 1 — do not assume). Infants need their own; they cannot travel on a
  parent's passport. UK infant passports take ~3–6 weeks (longer at peak).
  If one is not yet held, **compute the runway in code**: weeks between today
  and departure vs the processing time — flag urgently if the margin is tight
  or negative, not just "apply soon".
  ```python
  import datetime
  weeks_to_departure = (departure_date - datetime.date.today()).days / 7
  print(f"Weeks to departure: {weeks_to_departure:.1f} (infant passport needs ~3–6, longer at peak)")
  ```
- The destination's passport validity rule (6 months beyond return is common
  but not universal — search gov.uk/foreign-travel-advice for the exact rule)
- Flag any traveller whose passport is marginal; recommend renewal before booking
- Note whether any EU citizenship in the group offers Schengen advantages

### Visa Requirements
- Search UK FCDO (gov.uk/foreign-travel-advice) for each nationality
- Visa required / on arrival / e-visa / visa-free, plus conditions and lead times

### EU Entry Systems (Schengen / European destinations)

> **Do NOT trust any rollout date written in this skill — they go stale.**
> EES and ETIAS are on a moving regulatory timeline. ALWAYS web-search the
> current status at planning time (gov.uk/foreign-travel-advice plus the
> official EU pages travel-europe.europa.eu) for the specific travel dates,
> and base the return on what you find — not on dates baked into this file.

- **EES (Entry/Exit System):** A biometric border system being phased in across
  the Schengen area (progressive rollout began late 2025). Where it applies,
  British passport holders register fingerprints + facial image on first
  Schengen entry (one-time, then valid for a few years). **Search for whether
  EES is live at the specific border/airport for the travel dates.** If it
  applies, build extra time into the arrival sequence and return as: ⚠ "EES
  biometric registration required on first Schengen entry — allow 30–45 extra
  minutes at [airport/crossing name]." If confirmed not yet in force for those
  dates, say so explicitly.
- **ETIAS (European Travel Information and Authorisation System):** A pre-travel
  visa-waiver authorisation for British passport holders, expected to follow
  EES. **Search for the current launch/enforcement timeline against the travel
  dates.** If not yet required for those dates: return ✓ "ETIAS not yet required
  for these dates — re-check gov.uk before travel." If required: return ⚠ "ETIAS
  registration required before travel — apply via the official EU ETIAS site."

### Vaccination & Health
- Mandatory vaccination requirements for entry
- NHS Fit for Travel (fitfortravel.nhs.uk) recommended precautions
- Child-specific considerations (minimum age limits for any vaccines)
- Infant/toddler health flags (water quality, altitude, heat)

### Travel Insurance
- Confirm the family has (or needs to purchase) travel insurance covering:
  medical repatriation for an infant, the destination country, and the dog
  if travelling. Flag if not yet confirmed.

### GHIC (European destinations)
- Confirm each traveller has a valid GHIC (Global Health Insurance Card).
  Check current validity. Free to apply/renew via nhs.uk. Note: EHIC cards
  issued to UK residents are no longer valid — GHIC is the current instrument.
  Children cannot be added to a parent's GHIC — every traveller, including
  infants, requires their own individual card. Verify each traveller by name.

### Driving Abroad (if self-driving to Europe)
- UK sticker (required in EU since September 2021 — note: it must read "UK",
  not "GB"). If the vehicle's number plate already displays the UK identifier,
  no additional sticker is needed. For locally hired cars at the destination,
  no UK sticker is required — they are foreign-registered.
- Headlight beam deflectors
- Warning triangle and hi-vis vests (mandatory in several countries)
- Breathalyser (mandatory in France — verify current law for destination)
- List only what applies to the specific destination and route

### Pet Travel (if dog is travelling)
- AHC requirement confirmed (DEFRA-authorised vet, within 10 days of departure)
  — return as a **dated action**: "Book AHC appointment for [date range]"
- Tapeworm treatment window (24–120 hours before UK re-entry, praziquantel)
  — return as a **dated action**: "Book vet appointment for [specific date
  window based on return date]"
  - **Cross-check the window against the destination vet's actual opening
    days/hours** (same rigour as restaurant closing-day checks — rural vets
    often close weekends/half-days). If the 24–120h window falls when the
    nearest vet is closed, flag it and identify an alternative vet now, not
    at the door.
- Any destination-specific import requirements

Return format: a checklist, one row per item, with status (✓ clear /
⚠ action required / 📅 dated action to book) and lead time where applicable.

---
