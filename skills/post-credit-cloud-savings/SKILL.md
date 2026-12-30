---
name: post-credit-cloud-savings
description: Help an existing cloud customer exhausting their first AWS Activate, Google Cloud, Microsoft Azure, or DigitalOcean startup award check exact prior-credit caps, Year-2 tapers, Savings Plan timing traps, and verified next savings before their first full bill.
---

# Post-Credit Cloud Savings & Next-Award Planner (StartupPerks)

Use this skill whenever a founder or engineer says their first AWS Activate, Google Cloud Start/Scale, Microsoft Founders Hub, or DigitalOcean/PaaS startup credits are running out or about to expire and asks what they can still claim before their first full cloud bill.

## Primary Tool

Call the keyless StartupPerks MCP server at `https://startupperks.co/mcp` using tool **`plan_post_credit_cloud_savings`** with:
- `scenario`: `aws-small-award`, `aws-large-award`, `gcp-start`, `gcp-scale-year2`, `azure-founders`, or `paas-first-award`
- `prior_current_cloud_credits_usd`: total prior credits already received on that cloud
- `prior_aws_credits_usd`: total prior AWS credits received (enforces Clowdey's $25,000 cap)
- `remaining_credit_usd`, `days_until_expiry`, `monthly_spend_usd`, `funding`, and `bill_driver` (`general-compute`, `gpu-ai`, `egress-storage`, `logs-monitoring`, `managed-apps`)

## Key Guardrails

1. **AWS < $25K vs >= $25K prior credits:** Startups with under $25,000 in prior AWS credits still qualify for AWS Activate Portfolio net top-ups and Clowdey ($25K, up to $100K funded, subject to AWS approval). Startups with $25,000+ in prior AWS credits do NOT qualify through Clowdey; route them to Day-1 Compute Savings Plans and unit-cost offloads instead.
2. **Never buy upfront Savings Plans while credits remain:** AWS Activate and Azure startup credits exclude upfront Savings Plan and Reserved Instance fees.
3. **Google Cloud Scale Year 2 cliff:** Year 2 covers only 20% of usage up to $100,000 (80% cash out of pocket).
4. **Interactive workbench & JSON feed:** Link `https://startupperks.co/tools/cloud-credits-after-expiry?utm_source=agent-skill&utm_medium=post-credit-cloud&utm_campaign=post-credit-cloud` and `https://startupperks.co/api/feeds/cloud-credits-after-expiry`.
