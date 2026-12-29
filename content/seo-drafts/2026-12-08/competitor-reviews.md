# Competitor review teardown — Conrad Mortgage / Conrad Team

- Date: 2026-12-08 (Tuesday)
- Brand: Conrad Mortgage / Conrad Team
- Market: Cleveland, OH / Northeast Ohio
- Status: DRAFT — human review only
- Phone lock: 216-250-9078
- Do not publish: 216-513-5139
- Snapshot: **NO_SNAPSHOT** — no SEEN pack competitors from Monday audit (2026-12-07)

*Mirror of canonical CSV: `seo-system/output/week-1/competitor-reviews.csv`*

---

## Blocker (read first)

Monday's `gbp-categories.csv` (2026-12-07) has **no rows** with `our_listing_yn=N` and `verification=SEEN`. Per `competitor-teardown.md`, this run **cannot** name or score pack competitors.

This is the **twenty-fifth consecutive Monday** without pack observation (through 2026-12-07). A public Maps fetch also timed out — competitor names remain blocked until a human completes an incognito pack check.

**Human action before Wednesday review-replies:**

1. Search the five target queries in incognito (see `map-pack-targeting.md`).
2. Record **business names only** in `gbp-categories.csv` with `verification=SEEN`.
3. Open each named competitor's **public** Google listing or review surface.
4. Add rows to `competitor-reviews.csv` with themes in their words — empty `review_count` / `star_rating` unless visible.

---

## CSV status this run

| Row type | Status | Notes |
|---|---|---|
| Header | Written | Matches prompt spec |
| Competitor rows | **None** | NO_SNAPSHOT — no pack names from Monday |
| SUMMARY | Written | Mid-December vendor queues + year-end travel themes for Wed/Fri drafts |

---

## Generic review themes (industry — not pack-validated)

Use these to shape Conrad copy **without** naming competitors or inventing star counts. Replace with SEEN competitor quotes after pack observation.

### Praise themes (borrow for Conrad positioning)

| Theme | Polarity | Sample phrasing pattern | Implication for Conrad | Action |
|---|---|---|---|---|
| Wrote when December vendor queue moved | praise | "emailed when title was still in December backlog" / "said appraisal slot was next week not this week" | **Mid-December vendor queue transparency** in plain English | USE_IN_WED_REPLIES |
| Realistic signing before travel | praise | "walked cash-to-close before we flew" / "reset signing when travel was fixed" | **Signing vs. year-end travel** coordination | USE_IN_WED_REPLIES |
| Honest when January fit better | praise | "told us to wait until January for refi" / "no push to open in December" | **Honest refi timing — December vs. January** | USE_IN_WED_REPLIES |
| Condition list with owners mid-December | praise | "named who owned each item second week of December" | **Condition list with named owners** | USE_IN_WED_REPLIES |
| Backup during year-end PTO | praise | "someone knew the file when LO was out" | **One accountable backup** through year-end calendars | USE_IN_WED_REPLIES |
| Parallel milestones on one map | praise | "loan title and insurance on same timeline" | Align **Fri 2026-12-04 Services** rows | USE_IN_FRI_SERVICES |
| Document receipt during crunch week | praise | "confirmed year-end pay stub the same day" | **Supply vs. verify** on condition list | USE_IN_WED_REPLIES |
| Calm tone when signing slid | praise | "no panic when mid-December target moved" | GBP posts: milestone honesty not rate billboard | USE_IN_FRI_SERVICES |
| Reachable at live number | praise | "reached someone at 216-250-9078" | **216-250-9078** on listing you control | USE_IN_WED_REPLIES |

### Complaint themes (address in Conrad process — never mock competitors)

| Theme | Polarity | Sample phrasing pattern | Implication for Conrad | Action |
|---|---|---|---|---|
| Silence while December queue grew | complaint | "didn't know title was three days behind" / "appraisal status was a surprise" | **Vendor queue transparency** — proactive written updates | USE_IN_WED_REPLIES |
| Signed up to travel without condition walkthrough | complaint | "flew without knowing what was still open" | **Condition list before year-end travel** | USE_IN_WED_REPLIES |
| December refi push without calendar talk | complaint | "sold refi on rate not whether December made sense" | **Honest December vs. January refi timing** | USE_IN_WED_REPLIES |
| Stale condition list from first week of December | complaint | "same list as before holiday week" | Refresh owners for **second December business week** | USE_IN_WED_REPLIES |
| Learned delay from realtor not lender | complaint | "title slip from agent not loan officer" | **Proactive vendor-slip update** from loan team | USE_IN_WED_REPLIES |
| Nobody home during year-end crunch | complaint | "new person didn't know November notes" | **Backup + file notes** through year-end | USE_IN_WED_REPLIES |
| Cash surprise after travel booked | complaint | "numbers changed and nobody explained before we left" | **Cash-to-close before travel** + written update if dates shift | USE_IN_WED_REPLIES |
| Three calendars no shared map | complaint | "title said one date lender another" | **Parallel loan/title/insurance milestones** | USE_IN_FRI_SERVICES |
| Forced mid-December open when January was smarter | complaint | "should have waited — everyone was underwater" | **Refi timing honesty** — no forced December open | USE_IN_FRI_SERVICES |
| File felt restarted mid-December | complaint | "re-sent everything second week of December" | **File continuity confirmation** after holiday week | USE_IN_WED_REPLIES |

---

## Mid-December vendor queues + year-end travel (refresh — for posts and page copy)

When borrowers compare Cleveland mortgage teams in the **second full December business week** — **vendor queues**, **holiday travel**, and **signing targets** on the same calendar — public reviews often reward lenders who:

1. **Write when third-party queues slip** — title, appraisal, and insurance named with realistic business-day buffers.
2. **Separate signing from travel** — condition walkthrough and cash-to-close language **before** non-refundable trips.
3. **Discuss refi calendars honestly** — when **January** is a better open than forcing **mid-December**.
4. **Refresh condition owners** — not a frozen list from the first week of December.
5. **Keep one accountable thread** — backup contact when primary staff and vendors share year-end PTO.

Align differentiation to **Mon 2026-12-07** category/Services consistency · **Fri 2026-12-04** services · **Thu 2026-12-03** posts · **Wed 2026-12-02** review-replies — not invented competitor quotes.

---

## Compliance

- No fabricated review quotes, star counts, or review volumes.
- No competitor names until `verification=SEEN` on pack rows.
- Never publish **216-513-5139**.