---
name: investor-data-room
description: Plan a startup's fundraising pitch-deck sharing controls and investor data room (Pre-Seed, Seed, Series A, or IP/EU zero-knowledge) and match verified offers across Papermark, HelpRange, DocSend, and Tresorit via StartupPerks MCP.
---

# Investor Data Room & Pitch Deck Sharing Planner Skill

Use this skill whenever a founder is preparing to share a pitch deck or due diligence data room with angels, VCs, or strategic acquirers, or comparing DocSend alternatives (Papermark, HelpRange, Tresorit).

## When to invoke
- "How should I set up our Seed or Series A investor data room?"
- "What folder structure and permissions should I use before sending our pitch deck to VCs?"
- "Compare DocSend vs Papermark vs HelpRange vs Tresorit for a 90-day fundraise"
- "We need click-through NDA, dynamic viewer watermarks, custom domain, or EU/Swiss zero-knowledge encryption for diligence files"

## Live MCP tool (zero auth)
Connect to `https://startupperks.co/mcp` and call `plan_investor_data_room`:

```json
{
  "name": "plan_investor_data_room",
  "arguments": {
    "stage": "seed-fundraise",
    "horizon": "sprint-90d",
    "seats": 3,
    "custom_domain": true,
    "nda_gate": true,
    "dynamic_watermark": true
  }
}
```

## Fallback JSON feed (CC BY 4.0)
`GET https://startupperks.co/api/feeds/investor-data-room`

## Interactive workbench & open-source kit
- **Interactive access-control planner, 90-day cost calculator & bash folder scaffold:** https://startupperks.co/tools/investor-data-room?utm_source=github&utm_medium=skill&utm_campaign=investor-data-room
- **Zero-signup iframe embed for Notion / accelerator portals:** `https://startupperks.co/embed/investor-data-room`
- **Standalone open-source folder scaffold & checklists repo:** https://github.com/founden-bot/investor-data-room-kit

## Verified 2027 partner summary (checked 2026-12-30)
- **Papermark:** $0 Free plan (no card, 50 docs, 50 links, unlimited visitors, page analytics) + **20% off first 3 paid months automatically via StartupPerks link** (Business $69/mo annual for 3 seats; Data Rooms $119/mo annual for 3 seats with 7-day trial, NDA, dynamic watermarks, custom domain, investor groups; open-source / self-hostable).
- **HelpRange:** $0 Free plan + verified code **`STARTUPPERKS25`** for **25% off** the one-time **90-day Deal Room Pass ($224.25 vs $299 list, zero auto-renewal)** or first year of yearly Pro ($352.50 vs $470/yr, unlimited team seats, Frankfurt EU hosting).
- **Dropbox DocSend:** 14-day Advanced Data Rooms free trial (note: premium links disable after 14 days unless upgraded; Standard $45-$65/user/mo, Advanced Data Rooms $180-$300/mo).
- **Tresorit:** 14-day Business free trial for Swiss zero-knowledge end-to-end encrypted data rooms (IP-sensitive, biotech, defense, EU/GDPR).

Some of the links on StartupPerks are from our partners. StartupPerks may earn a commission if you click one.
