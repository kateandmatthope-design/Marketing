# Camp Sunnystones — Marketing Agent Team

A Claude Code agent team for marketing Camp Sunnystones across its three
revenue streams: **school camps**, **weddings**, and **private groups**.

## The team

| Agent | Role | Ask it for |
|---|---|---|
| `marketing-director` | Strategy & coordination | Campaign plans, quarterly calendars, budget/effort allocation, cross-stream decisions |
| `school-camps-marketer` | School camps stream | Teacher outreach, info packs, re-booking campaigns, curriculum-linked messaging |
| `weddings-marketer` | Weddings stream | Venue-tour promotion, directory listings, enquiry follow-up, open days |
| `private-groups-marketer` | Private groups stream | Gap-date fill campaigns, corporate/church/family/club pitches, group packages |
| `content-creator` | Copy & design | Social posts, brochures, one-pagers, website copy, Canva designs |
| `email-marketer` | Email & CRM | Nurture sequences, newsletters, HubSpot segmentation, Gmail drafts |
| `analytics-reporter` | Measurement | Monthly reports, funnel analysis, channel attribution |

How they fit together: the **director** plans and writes briefs; the three
**stream marketers** own tactics for their audience; **content-creator** and
**email-marketer** produce the assets; **analytics-reporter** closes the loop
with what actually converted.

## Using the team

In Claude Code, just describe the job — the matching agent's description
routes it — or name one explicitly:

- "Plan Q1 marketing" → marketing-director
- "Use the weddings-marketer to draft our open-day promotion"
- "Have the analytics-reporter pull last month's enquiry numbers"

For multi-part work, start with the director: it will delegate to the others.

## First things to do

1. **Fill in `brand/voice-and-audience.md`.** Every agent works from it, and
   the TODOs (location, capacity, pricing, calendar, brand kit) are the facts
   agents are forbidden to invent. Ten minutes here upgrades everything they
   produce.
2. The agents use your connected tools — Canva, HubSpot, Gmail, Google
   Calendar, Windsor.ai. They create **drafts** for your review; nothing is
   sent or published without your approval.

## Layout

```
.claude/agents/   the agent team
brand/            voice & audience guide (single source of truth)
campaigns/        one folder per campaign: brief, assets, results
content/          evergreen copy and templates
reports/          monthly analytics reports
```
