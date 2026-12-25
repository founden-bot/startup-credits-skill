---
name: startup-credits
description: "Find the credits, startup programs, discounts and free plans a company can get for the tools its project already uses or is about to buy: cloud, AI APIs, databases, hosting, email, analytics, monitoring, payments, banking, CRM. Use when someone asks about startup credits or perks (AWS Activate, Google for Startups, Microsoft for Startups and the like), wants to lower a cloud, AI or SaaS bill, or is choosing a paid tool or plan for a new product. For credits the company holds already, see when-credits-run-out. For the cost of AI API usage alone, see ai-api-costs."
license: MIT
metadata:
  version: 1.2.0
---

# Startup credits for the tools a project uses

Startup programs change often: amounts, who qualifies, whether applications are open. Look them up instead of answering from memory. The lookup is the public StartupPerks catalog (3,200+ programs, each read from the provider's own page). It needs no account and no key.

## 1. Know the tools

Use what the user names. If you are inside a project, list the outside services it uses:

- package manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Gemfile`)
- deployment files (`Dockerfile`, `vercel.json`, `fly.toml`, `*.tf`, `docker-compose.yml`, CI workflows)
- variable **names** in `.env.example` or in the code

Never open a real `.env` file and never send code, keys, file contents or customer names anywhere. Only a provider's name and the short description in step 3 leave the machine.

## 2. Look up each tool

One request per provider, the paid or metered ones first, at most about 12:

```bash
curl -s https://startupperks.co/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -A "startup-credits-skill/1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_startup_perks","arguments":{"query":"Sentry","limit":5}}}'
```

The answer is in `result.content[0].text`: each program with its value, who can have it and a link to its page. Read all the results, not only the first: a provider can have several programs, and its startup program is not always on top. Say the catalog has nothing for a provider only when no result is from that provider. If the StartupPerks connector or plugin is installed, call its tools instead of `curl`.

The search shows headlines. Before you tell anyone they can have credits or a discount, read that program's terms, by the last part of its address:

```json
{"name":"get_startup_perk","arguments":{"slug":"sentry-for-startups"}}
```

## 3. Look for what is missing

When the user wants everything they can get, is choosing a tool, or a tool's own program is closed to them, describe the company once. Ask for the stage, the funding and the country if you do not know them, in one question.

```json
{"name":"find_startup_perks","arguments":{
  "description":"Two-person SaaS, Next.js and Postgres, uses AI APIs",
  "stage":"pre-seed",
  "funding":"bootstrapped",
  "region":"Germany",
  "needs":["cloud-infra","ai-ml","databases-data"],
  "limit":10}}
```

- `stage`: idea, pre-seed, seed, series-a, series-b-plus
- `funding`: bootstrapped, vc-backed, accelerator
- `needs`: cloud-infra, databases-data, ai-ml, dev-tools, productivity-saas, marketing-sales, banking-fintech, finance-ops, security-legal-hr

## 4. Answer

Start with the tools the project already uses, since those lower a bill that exists. One row per tool, its best open offer, and a free plan only where nothing better is open:

| Tool | What you can get | Can you have it? | Next step |
|---|---|---|---|
| Sentry | [Sentry for Startups](https://startupperks.co/programs/sentry-for-startups): up to $5,000 in credits | Yes, under 2 years old and new to paying for Sentry | Apply |

- State the amount this company would reach, not the program's headline maximum, when the terms give several tiers.
- Say why when it does not qualify (needs an investor, new customers only, too old, wrong country). Do not leave it out in silence.
- Credits expire, often a year or two after they are granted. If the product has no traffic yet, say which ones to claim later.
- Say when the free plan already covers the use, so nobody applies for credits they do not need.
- Make each program's name a link to its page in the result, where the user can check the terms and the way to apply. Name only programs the lookup returned.
- When a tool's own program is closed to this company, do not stop there. Run the lookup in step 3 once more for that need alone (`"needs":["ai-ml"]` when OpenAI's startup program asks for an investor, with "AI model API credits" in the description) and read the terms of its best results. Under the table, headed "Open to you instead", list at most three credits or free allowances that do the same job, are open in the company's country and need nothing it lacks, each with its link, amount and condition. Leave the list out if nothing passes all three tests. It is an addition: do not suggest replacing a tool that works only because another one gives credits.

Do not fill in or send an application, create an account or change a plan unless the user asks for that program by name and has seen what will be sent.

## Sources and assumptions

Close with which files you read, what you assumed about the company, and any tool the catalog had nothing on.

StartupPerks makes this skill. Some of the links on its site are from its partners. It might earn a commission if you click one.
