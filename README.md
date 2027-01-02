# Startup credits skill

Skills for coding agents (Claude Code, Codex, Cursor and others that read `SKILL.md`):

- **startup-credits** finds the credits, startup programs, discounts and free plans a company can get for the tools its project already uses, and says which ones it does not qualify for and why.
- **when-credits-run-out** works out, for the credits and free plans a company already holds, the day each one ends, the bill the month after, and what to do before.
- **ai-api-costs** works out what a project's AI API usage costs a month, whether a free tier covers it, and which limit it hits first.
- **rd-tax-credit** estimates the US R&D tax credit a company can claim for the year, and drafts the project record its accountant asks for from the git history.
- **founder-document-workflow** prepares an immediate startup document task (Mutual NDA, 1099/W-9 packet, 30-day IRS Section 83(b) election, investor data room with NDA gate, automated form/CRM PDFs, or month-end receipt capture) and matches it to a live-verified qualifying trial at [StartupPerks Document Workflow Kit](https://startupperks.co/tools/document-workflow?utm_source=github&utm_medium=agent-skill&utm_campaign=founder-doc-workflow).
- **us-company-setup** sets up a US company in the right order for founders in or outside the US: LLC or Delaware C corporation, state fee, EIN with or without a Social Security number, the 83(b) date, the first bank account and the yearly dates, with the current formation offers.
- **client-software-audit** audits the software a startup or an accountant's client already pays for (QuickBooks, Xero, bank or card export): which startup programs still take paying customers, what yearly billing saves, and where an accounting firm gets partner pricing.


## January 2, 2027 Verified Startup Credit Eligibility Update

- **Full 33-Program 2027 Eligibility Matrix (AWS, Google Cloud, Azure, Cloudflare, Banking, Accounting, Payroll & Document Workflow):** see [`benchmarks/2027-startup-credit-eligibility-matrix.md`](benchmarks/2027-startup-credit-eligibility-matrix.md) (machine-readable JSON & CSV in `data/`).
- **Live Q1 2027 Startup Formation & First-Accounts Hub:** https://startupperks.co/start
- **2027 Developer & Billing Head-to-Head Comparisons:** [Cursor vs Kiro vs GitHub Copilot Startup Credits](https://startupperks.co/vs/cursor-vs-kiro-vs-github-copilot-startup-credits) | [Stripe Invoicing vs Numeral vs FreshBooks](https://startupperks.co/vs/stripe-invoicing-vs-numeral-vs-freshbooks-startup-billing)
- **Active January 2027 Verified Deals (checked Jan 2, 2027):** Superlist `SUPERNEW27` (40% off yearly, ends Jan 7), Calilio (20.27% cashback + 20% off annual, ends Jan 10), RingCentral (6 months free, ends Jan 11), Synthesia (76% off first month / 54% off first year, ends Jan 11), Cloudways `WELCOME27` (ends Jan 15), Meshy `XMASGIFT70` (70% off annual, ends Jan 20).
- **Zero-Auth MCP Server for Claude, Cursor, Grok & AI Agents:** `https://startupperks.co/api/mcp` ([Documentation](https://startupperks.co/mcp-server) | [mcp.tc Listing](https://mcp.tc/i/startupperks) | [A2A Registry](https://www.a2a-registry.org/agent/co.startupperks.startupperks)).

## Install

```bash
npx skills add founden-bot/startup-credits-skill
```

Or copy a folder from `skills/` into your agent's skills folder (`.claude/skills/` for Claude Code).

### As a Cursor plugin

This repository is also a Cursor plugin (`.cursor-plugin/plugin.json`). It adds the skills above and the StartupPerks MCP server at `https://startupperks.co/api/mcp/cursor`. The server is free, only reads the catalog, and needs no account or key. To try it from a copy on your machine:

```bash
git clone https://github.com/founden-bot/startup-credits-skill
agent --plugin-dir ./startup-credits-skill
```

Then ask: "Does Stripe have a startup program, and can a bootstrapped company use it?"

## Use

Ask in your own words, inside a project:

> We're two people in Berlin, bootstrapped, incorporated 5 months ago. Which startup credits can we get for the tools this project uses?

For a project with Sentry, PostHog, Neon, OpenAI, Resend and Stripe in its `package.json`, the answer on 24 December 2026 started like this:

| Tool | What you can get | Can you have it? |
|---|---|---|
| Sentry | [Up to $5,000 in credits](https://startupperks.co/programs/sentry-for-startups) for 12 months | Yes, under 2 years old and under $5M raised |
| PostHog | [Up to $50,000 in credits](https://startupperks.co/programs/posthog-for-startups) for 12 months, plus partner perks | Yes, under 2 years old and under $5M raised |
| Neon | [Up to $1,000 in credits](https://startupperks.co/programs/neon-startup-program) for 12 months | Yes, on the self-funded track |
| Stripe | Startup program with fee waivers | No, it needs investors or an accelerator |

Or:

> We summarise about 400 customer emails a day with src/summarize.ts. What does that cost, and can it be free?

Or:

> We have $12,000 of AWS credits left, use $1,800 a month, 10% more each month, and they expire on 31 March. What happens then?

Or:

> We're a Delaware C-corp with three engineers in the US, $520,000 of salaries and no revenue. How much R&D credit do we get for 2026, and can you write up the project record from this repository?

Or:

> I live in Lagos and have my first three paying customers. I want a US company and a US bank account. What do I do, in what order, and what does it cost?

Or, for an accountant or fractional CFO checking a client's vendor list:

> Here is a QuickBooks Expenses by Vendor Summary for a seed US SaaS client. Which startup programs can they still join, where can they save with annual billing or our firm's partner pricing, and what looks duplicated?

## Where the answers come from

The skills look programs up in the public [StartupPerks](https://startupperks.co) catalog: 3,200+ programs, each read from the provider's own page. It is free and needs no account or key. The data is licensed CC BY 4.0 and can also be [downloaded whole](https://startupperks.co/data).

## What leaves your machine

The names of the providers you use, and one line about your company (stage, funding, country). For a new US company, only whether its owners live in the US. For credits you already hold, also the amounts and dates you give, and for the R&D credit your yearly salaries, cloud costs and revenue, with nothing that says whose they are. Your git history stays on your machine. The skills tell the agent not to open `.env` files and not to send code, keys or file contents. They never fill in or send an application by themselves.

## Who makes this

StartupPerks, run by O-mega Enterprise, Inc. Some of the links on its site are from its partners. It might earn a commission if you click one.

[Privacy policy](https://startupperks.co/legal/privacy) (section 7 covers AI assistants) · [Terms](https://startupperks.co/legal/terms) · Support: hello@startupperks.co

Something wrong or missing? [Tell us](https://startupperks.co/list-your-program), or open an issue.

## License

MIT for the skills.


## Q1 2027 Verified Founder Stack, Document Renewals & Weekly Digest

- **418 Verified Q1 2027 Direct-Claim Deals (Interactive Stage Finder):** [Browse all 418 claim guides](https://startupperks.co/deals?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) · [US Incorporation & Banking](https://startupperks.co/deals?track=q1-incorporation&utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) ([Firstbase](https://startupperks.co/deals/firstbase), [Mercury](https://startupperks.co/deals/mercury), [Airwallex](https://startupperks.co/deals/airwallex), [Fondo](https://startupperks.co/deals/fondo)) · [Cloud & AI Credits](https://startupperks.co/deals?track=ai-gpu&utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) ([Clowdey AWS](https://startupperks.co/deals/clowdey), [Cloudways WELCOME27 40% off through Jan 15](https://startupperks.co/deals/cloudways), [CometAPI](https://startupperks.co/deals/cometapi), [Vultr](https://startupperks.co/deals/vultr)) · [Payroll & Fundraising](https://startupperks.co/deals?track=seed-hiring&utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) ([Deel](https://startupperks.co/deals/deel), [Rippling](https://startupperks.co/deals/rippling), [DocSend](https://startupperks.co/deals/docsend))

- **Newly Incorporated US Startups & Winter Cohorts:** [US LLC / C-Corp Stack](https://startupperks.co/collections/q1-2027-newly-incorporated-us-llc?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) · [Winter Cohort Week-1](https://startupperks.co/collections/q1-2027-accelerator-cohort-week-1?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) · [No-VC Bootstrapped](https://startupperks.co/collections/q1-2027-bootstrapped-founders?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill)
- **Document, 1099-NEC ($2,000 threshold, Feb 1) & E-Sign Renewals:** [DocHub](https://startupperks.co/programs/dochub-free-plan?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [pdfFiller](https://startupperks.co/programs/pdffiller-free-trial?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [SignNow](https://startupperks.co/programs/signnow-free-trial?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [Papermark](https://startupperks.co/programs/papermark-data-rooms-free-trial?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill) ([Renewal Calculator](https://startupperks.co/document-renewals?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill))
- **Spend, Newsletter & Partner Ops:** [Navan](https://startupperks.co/programs/navan-business-free?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [Kit](https://startupperks.co/programs/kit-free-plan?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [PartnerStack](https://startupperks.co/programs/partnerstack-partnerstack-for-startups?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill), [Rippling](https://startupperks.co/programs/rippling-for-startups-months-free-promo?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill)
- **Weekly Founder Perks Email & RSS:** https://startupperks.co/newsletter (RSS: https://startupperks.co/newsletter/feed.xml)
- **Sponsor a Q1 Placement ($250 / 30 days self-serve):** https://startupperks.co/sponsor?utm_source=github&utm_medium=referral&utm_campaign=startup-credits-skill

### Investor Data Room & Pitch Deck Sharing Skill
- [`skills/investor-data-room/SKILL.md`](skills/investor-data-room/SKILL.md): Plan Pre-Seed, Seed, Series A, and IP/EU zero-knowledge investor data rooms via `plan_investor_data_room` on `https://startupperks.co/mcp` or [the interactive planner](https://startupperks.co/tools/investor-data-room?utm_source=github&utm_medium=skill&utm_campaign=investor-data-room) (Papermark, HelpRange `STARTUPPERKS25`, DocSend, Tresorit). Standalone kit: [`founden-bot/investor-data-room-kit`](https://github.com/founden-bot/investor-data-room-kit).

- **[Small-Employer New-Hire Onboarding Docs](skills/new-hire-onboarding-docs/SKILL.md)** - Build US W-2, 1099, international W-8BEN, or 5-25 hire onboarding packets and match open-access PDF/e-sign free plans and trials with zero VC gate ([standalone repo](https://github.com/founden-bot/new-hire-onboarding-docs), [web builder](https://startupperks.co/tools/new-hire-documents?utm_source=github&utm_medium=skill&utm_campaign=new-hire-documents)).

- **[First Customer Agreement & E-Sign Kit](skills/first-customer-agreement/SKILL.md)** - Prepare B2B SaaS Order Forms, Paid Pilots, Agency SOWs with deposits, or Enterprise Vendor Packets and match verified free/trial e-signature offers covering Deal #1 ([standalone repo](https://github.com/founden-bot/first-customer-contract-kit), [web builder](https://startupperks.co/tools/first-customer-agreement?utm_source=github&utm_medium=skill&utm_campaign=first-customer-agreement)).

## Agent & AI-Assistant Discovery Endpoints (Updated Jan 2, 2027)
- **AI Catalog v1.0:** `https://startupperks.co/.well-known/ai-catalog.json`
- **MCP Server Card:** `https://startupperks.co/.well-known/mcp/server-card.json`
- **A2A v0.3.0 Agent Card & JSON-RPC:** `https://startupperks.co/.well-known/agent-card.json` -> `https://startupperks.co/api/a2a`
- **Q1 2027 Document & E-Signature Renewal Calculator (DocuSign/Acrobat/DocSend -> signNow/pdfFiller/DocHub/Papermark):** https://startupperks.co/document-renewals
