<!-- family-holiday-planner · reference file · loaded on demand from SKILL.md -->

## PHASE 7 — ASSEMBLY (Loop 2D)

Takes the outputs of 2A, 2B, and 2C and builds the full day-by-day plan.

### Build the Timeline

For each day, construct the full sequence:
```
Morning routine / breakfast
→ depart for activity (computed drive time)
→ activity
→ return (computed drive time)
→ settle + nap
→ afternoon / free time
→ depart for dinner (computed drive time)
→ dinner
→ return (computed drive time)
→ bedtime
```

Apply the Timing Verification Module to every day. Check nap windows,
sunset times, drive lengths.

### Resolve Cross-Domain Conflicts

The three separate judges (accommodation, experiences, food) made decisions
independently. The assembly phase finds and resolves any conflicts that
emerge when they're stitched together:

- A long-drive activity day followed by a far restaurant → flag or swap
  restaurant to something closer that night.
- A rainy day fallback that conflicts with a restaurant reservation →
  either the fallback is indoors, or the reservation needs flexibility.
- A tight nap window on a day with both a morning activity and an evening
  booking → check whether the day still holds together.

### Assembly Judge

A final pass across the full assembled plan before the document is produced.

**Checks:**
1. Every hard guardrail passes end-to-end (nap windows, dog-friendly,
   no dark driving, one main activity).
2. No cross-domain conflict introduced in assembly.
3. The trip has a sensible arc — active days balanced with low-key days, the
   best experiences on days when the family will be freshest.
4. Every day has a named rainy day fallback.
5. All drive legs are within tolerable limits for a toddler and dog.
   Any self-driven leg >3.5h without a city/village stop is a plan failure —
   add the stop; do not flag without fixing. (Flights are exempt; apply only
   to in-destination transfer drives.) Confirm this deterministically with
   `python3 planner_utils.py legcheck --spec legs.json` (entry port + base
   distances): it reports the max single leg and whether **reordering the bases**
   or adding a **port-adjacent final-night city** brings it under 3.5h. Apply the
   flattening it identifies before declaring any leg a failure.
5b. **Day-load check (per day):** the combined out-of-property time and, on a
    dog trip, the combined walking distance are humane — not just each leg in
    isolation. Flag any day stacking two walks plus a full main activity.
5c. **Timing margins:** any nap/sunset/bedtime check with under ~15 min of
    buffer is marked ⚠ tight (not ✓), with the margin stated — and fixed here
    (cut a stop / shorten the activity) rather than deferred to the document.
5d. **Dog trip:** every day — including transfer and low-key days — contains at
    least one real dog walk (≥ ~1.5–2 km / 20–30 min). A walk-less day fails.
5e. **Date consistency:** every day-section header's date/day-of-week matches
    the computed calendar AND the Trip-at-a-Glance table, day number for day
    number. Spot any drift (e.g. a header reading "Monday 15" when the calendar
    says Monday 14) and fix it before the document is produced.
5f. **Restaurant links:** every assigned dinner is a specific named venue with
    a venue-specific URL — no placeholders, no category/search-page links.
6. **Budget reconciliation.** Run this in Bash before deciding whether cuts
   are needed — do not estimate in prose:

   ```python
   total_budget       = XXXX  # from Phase 1
   accommodation_cost = XXXX  # nights × chosen property rate (split if multi-base)
   activities_cost    = XXXX  # sum of actual costs from Experience Judge shortlist
                               # (use 0 for free activities, estimate for unpriced)
   food_cost          = XXXX  # avg restaurant spend per night × restaurant nights
   transport_cost     = XXXX  # fuel/ferry/tolls/flights from Destination Intel;
                               # + driver hire or arrival transfers if pre-booked

   total_committed = accommodation_cost + activities_cost + food_cost + transport_cost
   variance = total_budget - total_committed
   status = "under" if variance >= 0 else "OVER"
   print(f"Accommodation: £{accommodation_cost}")
   print(f"Activities:    £{activities_cost}")
   print(f"Food:          £{food_cost}")
   print(f"Transport:     £{transport_cost}")
   print(f"Total:         £{total_committed} vs budget £{total_budget}")
   print(f"Variance:      £{abs(variance)} {status}")
   ```

   If over: the Assembly Judge is authorised to make specific cuts in this
   priority order — do not simply flag and leave it for the user:
   1. Swap the most expensive restaurant nights to self-catered (save
      immediately, no quality impact on core experience).
   2. Replace the most expensive paid activity with a free alternative
      that achieves a similar experience type.
   3. Downgrade accommodation if a cheaper property survives all hard
      checks (return to Accommodation Agent result set for the runner-up).
   After each cut, re-run the budget sum. If still over budget after all
   three steps, this is a sanctioned stop: surface a clear message to the
   user before producing Output 2 — "still £X over budget after cuts; need
   a decision before proceeding." This is the only permitted stop in Loop 2.
   If well under: note it — there may be room to upgrade an experience or
   add a treat night out.

**Output:**
> **Arc assessment:** [brief note on how the trip flows day to day]
> **Conflicts resolved:** [list any changes made in assembly]
> **Remaining confidence flags:** [consolidate all unresolved items from
>   2A, 2B, 2C into one list]
> **Final verdict:** Ready to document / ⚠ [any item that must be resolved
>   before committing money]

---
