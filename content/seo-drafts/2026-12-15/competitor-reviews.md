# Competitor review teardown — Conrad Mortgage / Conrad Team

- Date: 2026-12-15 (Tuesday)
- Brand: Conrad Mortgage / Conrad Team
- Market: Cleveland, OH / Northeast Ohio
- Status: DRAFT — human review only
- Phone lock: 216-250-9078
- Do not publish: 216-513-5139
- Snapshot: **NO_SNAPSHOT** — no SEEN pack competitors from Monday audit (2026-12-14)

*Mirror of canonical CSV: `seo-system/output/week-1/competitor-reviews.csv`*

---

## Blocker (read first)

Monday's `gbp-categories.csv` (2026-12-14) has **no rows** with `our_listing_yn=N` and `verification=SEEN`. Per `competitor-teardown.md`, this run **cannot** name or score pack competitors.

This is the **twenty-sixth consecutive Monday** without pack observation (through 2026-12-14). A public Maps fetch also timed out — competitor names remain blocked until a human completes an incognito pack check.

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
| SUMMARY | Written | Late pre-holiday compression + January handoff themes for Wed/Fri drafts |

---

## Generic review themes (industry — not pack-validated)

Use these to shape Conrad copy **without** naming competitors or inventing star counts. Replace with SEEN competitor quotes after pack observation.

### Praise themes (borrow for Conrad positioning)

| Theme | Polarity | Sample phrasing pattern | Implication for Conrad | Action |
|---|---|---|---|---|
| Wrote when holiday-week closure moved signing | praise | "said title would not clear until after the holiday" / "reset signing before we flew Christmas week" | **Late pre-holiday vendor compression** in plain English | USE_IN_WED_REPLIES |
| Last realistic window before offices close | praise | "walked what could still close vs. what hands to January" | **Last signing windows** — honest calendar talk | USE_IN_WED_REPLIES |
| Condition walkthrough before holiday travel | praise | "knew what was still open before we left town" | **Holiday travel vs. open conditions** | USE_IN_WED_REPLIES |
| Honest when January fit better | praise | "told us to open clean in January" / "no push to force year-end" | **Honest January handoff** | USE_IN_WED_REPLIES |
| Condition list with owners before holiday week | praise | "named who owned each item the last business days" | **Condition list with named owners** | USE_IN_WED_REPLIES |
| Backup during year-end PTO | praise | "someone knew the file when LO was out" | **One accountable backup** through holiday calendars | USE_IN_WED_REPLIES |
| Parallel milestones on one map | praise | "loan title and insurance on same timeline" | Align **Fri 2026-12-11 Services** rows | USE_IN_FRI_SERVICES |
| Document receipt during crunch week | praise | "confirmed year-end pay stub the same day" | **Supply vs. verify** on condition list | USE_IN_WED_REPLIES |
| Calm tone when signing slid into January | praise | "no panic when pre-holiday target moved" | GBP posts: milestone honesty not rate billboard | USE_IN_FRI_SERVICES |
| Reachable at live number | praise | "reached someone at 216-250-9078" | **216-250-9078** on listing you control | USE_IN_WED_REPLIES |

### Complaint themes (address in Conrad process — never mock competitors)

| Theme | Polarity | Sample phrasing pattern | Implication for Conrad | Action |
|---|---|---|---|---|
| Silence while holiday closures approached | complaint | "didn't know title stopped until after Christmas" / "appraisal status was a surprise" | **Proactive written updates** before office closures | USE_IN_WED_REPLIES |
| Signed up to travel without condition walkthrough | complaint | "flew without knowing what was still open" | **Condition list before holiday travel** | USE_IN_WED_REPLIES |
| Forced year-end open without calendar talk | complaint | "sold refi on rate not whether December made sense" | **Honest January handoff** for refi | USE_IN_WED_REPLIES |
| Stale condition list from early December | complaint | "same list as before holiday week" | Refresh owners for **last pre-holiday business days** | USE_IN_WED_REPLIES |
| Learned delay from realtor not lender | complaint | "title slip from agent not loan officer" | **Proactive vendor-slip update** from loan team | USE_IN_WED_REPLIES |
| Nobody home during holiday crunch | complaint | "new person didn't know November notes" | **Backup + file notes** through year-end | USE_IN_WED_REPLIES |
| Cash surprise after travel booked | complaint | "numbers changed and nobody explained before we left" | **Cash-to-close before travel** + written update if dates shift | USE_IN_WED_REPLIES |
| Three calendars no shared map | complaint | "title said one date lender another" | **Parallel loan/title/insurance milestones** | USE_IN_FRI_SERVICES |
| Forced late-December open when January was smarter | complaint | "should have waited — everyone was underwater" | **January handoff honesty** — no forced year-end open | USE_IN_FRI_SERVICES |
| File felt restarted pre-holiday | complaint | "re-sent everything last week of December" | **File continuity confirmation** before holiday week | USE_IN_WED_REPLIES |

---

## Late pre-holiday compression + January handoff (refresh — for posts and page copy)

When borrowers compare Cleveland mortgage teams in the **last pre-holiday business days** — **shortened vendor hours**, **holiday travel**, and **signing targets** on the same calendar — public reviews often reward lenders who:

1. **Write when third-party queues compress** — title, appraisal, and insurance named with realistic buffers before holiday-week closures.
2. **Separate signing from travel** — condition walkthrough and cash-to-close language **before** non-refundable trips.
3. **Discuss refi calendars honestly** — when a **clean January start** beats forcing a **late-December** open.
4. **Refresh condition owners** — not a frozen list from earlier in December.
5. **Keep one accountable thread** — backup contact when primary staff and vendors share year-end PTO.

Align differentiation to **Mon 2026-12-14** category/Services consistency · **Fri 2026-12-11** services · **Thu 2026-12-10** posts · **Wed 2026-12-09** review-replies — not invented competitor quotes.

---

## Compliance

- No fabricated review quotes, star counts, or review volumes.
- No competitor names until `verification=SEEN` on pack rows.
- Never publish **216-513-5139**.