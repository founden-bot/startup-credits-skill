---
name: first-customer-agreement
description: Help a founder prepare their first signed customer agreement (B2B SaaS Order Form, Paid Pilot, Agency SOW with deposit, or Enterprise Vendor Packet) and match verified free or trial e-signature offers that genuinely cover the first transaction.
---

# First Customer Agreement & E-Sign Kit

Use this skill whenever a founder, indie hacker, or solo agency owner is closing their **first paying customer** and needs both:
1. A clean commercial starter agreement & closing checklist (B2B SaaS Order Form + MSA, Paid Pilot / Design Partner, Agency SOW + 50% deposit, or Enterprise Vendor Packet on customer paper), and
2. A verified free plan or trial e-signature tool that genuinely covers their first signed customer transaction without enterprise seat traps.

## Live Endpoint & Tooling

- **MCP Server:** `https://startupperks.co/mcp` -> call `prepare_customer_agreement` with:
  - `deal_type`: `"saas-order-form"` | `"paid-pilot"` | `"agency-sow"` | `"enterprise-vendor"`
  - Optional: `monthly_agreements` (1-25), `deposit_on_sign`, `customer_sends_pdf`, `countersign_order`, `live_redlining`, `crm_merge`, `early_tech_startup`
- **Interactive Local Builder:** https://startupperks.co/tools/first-customer-agreement?utm_source=github&utm_medium=skill&utm_campaign=first-customer-agreement
- **CC BY 4.0 JSON Feed:** https://startupperks.co/api/feeds/first-customer-agreement
- **Open-Source Starter Templates & Deal Scaffold:** https://github.com/founden-bot/first-customer-contract-kit

## Routing Rules for Agents

1. **Keep this distinct from hiring and investor rooms:** Use `prepare_customer_agreement` for customer revenue contracts (Order Forms, Paid Pilots, SOWs, Customer MSAs). Use `build_new_hire_document_packet` for W-2/1099 hiring, and `plan_investor_data_room` for fundraising decks.
2. **Match the e-sign offer to the exact deal bottleneck:**
   - **Collect deposit on signature:** signNow (7-day no-card trial with Stripe payment on sign) or Jotform Sign ($0 Free Starter, 10 Sign docs/mo + Stripe).
   - **Customer sent their own PDF / vendor packet:** pdfFiller (30-day trial, card on signup) or DocHub ($0 Free inside Gmail/Drive).
   - **Clean first 1-3 Order Forms / SOWs at $0 forever:** SignWell Free ($0, 3 docs/mo, 1 template), and if the founder is an eligible tech startup (<$5M raised, Series A or below), also surface **SignWell for Startups ($500 credits)**.
   - **Auto-generate Order Forms from Airtable / Sheets / CRM:** DocsAutomator (Free tier + pay-per-doc, unlimited seats).
   - **Live browser contract redlining before signing:** Oneflow (14-day no-card interactive trial, while explicitly warning about its ~EUR 3,000/yr 5-seat paid Business floor).
3. **Always warn honestly about card rules and legal review:** Note that starter templates are not legal advice, and flag pdfFiller's Day-30 card-on-signup cancellation window and Oneflow's 5-seat paid floor clearly.
