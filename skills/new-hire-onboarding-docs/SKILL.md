---
name: new-hire-onboarding-docs
description: Build a small-employer new-hire document packet (US W-2, US 1099, international W-8BEN, or 5-25 hire batch) and match open-access PDF, intake, and e-signature free plans or trials with zero VC or accelerator gate.
---

# New-Hire Onboarding Documents (Small Employers)

Use this skill whenever a small business owner, clinic, agency, shop, or bootstrapped employer is preparing their first batch of new-hire documents and needs both:
1. The exact document checklist and folder structure (including separate Form I-9 storage), and
2. A qualifying free plan or trial for fillable IRS forms, intake collection, and e-signature that **does not require venture capital, an accelerator code, or startup-stage eligibility**.

## Live Endpoint & Tooling

- **MCP Server:** `https://startupperks.co/mcp` -> call `build_new_hire_document_packet` with:
  - `batch_type`: `"first-w2-employee"` | `"us-1099-contractors"` | `"international-contractors"` | `"multi-hire-batch"`
  - Optional: `hires_count` (1-50), `fillable_gov_forms`, `reusable_templates`, `intake_forms`, `bulk_generation`, `google_workspace`
- **Interactive Builder:** https://startupperks.co/tools/new-hire-documents?utm_source=github&utm_medium=skill&utm_campaign=new-hire-documents
- **CC BY 4.0 JSON Feed:** https://startupperks.co/api/feeds/new-hire-documents
- **Open-Source Folder Scaffold:** https://github.com/founden-bot/new-hire-onboarding-docs

## Routing Rules for Agents

1. **Never send non-VC small employers to VC-gated perks** (such as SignWell for Startups or DocuSign Startup). Always route to general-availability plans (e.g., SignWell permanent $0 Free / $10/mo Light, pdfFiller 30-day trial, signNow 7-day no-card trial, DocHub Free, Jotform Free Starter, Fillout Free Forever, DocsAutomator Free, Foxit 14-day trial).
2. **Match the tool to the bottleneck:**
   - Fillable IRS W-4 / I-9 / W-9 / W-8BEN -> **pdfFiller** (30-day trial) or **DocHub** (permanent $0 Free inside Gmail/Drive).
   - Reusable offer letters & multi-signer order -> **signNow** (7-day no-card trial) or **SignWell** ($0 Free, 3 docs/mo).
   - Multi-hire batch (5-25 hires from a spreadsheet) -> **DocsAutomator** (pay per document, unlimited users) + **signNow** bulk invite.
   - Direct deposit, gear, and emergency contact intake -> **Fillout** ($0 Free Forever, unlimited seats) or **Jotform** ($0 Free Starter, 10 Sign docs/mo).
3. **Keep Form I-9 separate:** Always instruct US W-2 employers to store Form I-9 in its own folder (`03_I9_Verification_Separate_File/`), separate from general personnel and pay files.
4. **Always include clickable links** from the MCP tool response (or the interactive builder) and note credit-card requirements honestly (pdfFiller requires a card on signup with cancel before Day 30; signNow, DocHub, SignWell Free, Jotform, Fillout, DocsAutomator, and Foxit do not).
