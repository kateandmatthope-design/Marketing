# Camp Sunnystones — Marketing Workspace

This repository holds the marketing operation for Camp Sunnystones, a camp and
events venue with three revenue streams sharing one property:

1. **School camps** — midweek, term-time bookings. Long sales cycle (schools
   book 6–12 months ahead). Buyers: teachers, principals, outdoor-ed
   coordinators. Messaging leads with safety, curriculum links, and logistics.
2. **Weddings** — weekend bookings, peak season. Buyers: engaged couples
   (plus parents/planners). Messaging is visual and emotional; long
   consideration with venue tours and showcase events.
3. **Private groups** — corporate retreats, church groups, family reunions,
   clubs. Fills weekends outside wedding season and school-holiday weeks.
   Mix of B2B outreach and inbound.

Because all three streams share the venue, campaign timing matters: never
promote availability one stream has already claimed. Check the booking
calendar before promising dates.

## How this workspace is organised

- `.claude/agents/` — the marketing agent team. Delegate work to the matching
  specialist rather than doing it all in the main conversation.
- `brand/voice-and-audience.md` — the single source of truth for brand voice,
  audience profiles, and per-stream messaging. Every agent reads it before
  producing anything customer-facing.
- `campaigns/` — one folder per campaign (brief, assets, copy, results).
- `content/` — evergreen copy: website, brochures, email templates.
- `reports/` — analytics output from the analytics-reporter agent.

## Connected tools

Canva (design), HubSpot (CRM, campaigns, landing pages), Gmail (outreach and
nurture drafts), Google Calendar (bookings and campaign calendar), Windsor.ai
(cross-channel ad/analytics data). Agents should use these rather than
producing output that has to be re-entered by hand.

## Ground rules

- Drafts before sends: create email drafts and Canva designs for human review;
  never send external email or publish without explicit approval.
- Every piece of copy states which stream and audience it targets.
- Keep claims about the venue factual — if a detail (capacity, facilities,
  pricing) isn't in `brand/voice-and-audience.md`, ask rather than invent.
