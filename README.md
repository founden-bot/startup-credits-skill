# Startup credits skill

Three skills for coding agents (Claude Code, Codex, Cursor and others that read `SKILL.md`):

- **startup-credits** finds the credits, startup programs, discounts and free plans a company can get for the tools its project already uses, and says which ones it does not qualify for and why.
- **when-credits-run-out** works out, for the credits and free plans a company already holds, the day each one ends, the bill the month after, and what to do before.
- **ai-api-costs** works out what a project's AI API usage costs a month, whether a free tier covers it, and which limit it hits first.

## Install

```bash
npx skills add founden-bot/startup-credits-skill
```

Or copy a folder from `skills/` into your agent's skills folder (`.claude/skills/` for Claude Code).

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

## Where the answers come from

The skills look programs up in the public [StartupPerks](https://startupperks.co) catalog: 3,200+ programs, each read from the provider's own page. It is free and needs no account or key. The data is licensed CC BY 4.0 and can also be [downloaded whole](https://startupperks.co/data).

## What leaves your machine

The names of the providers you use, and one line about your company (stage, funding, country). For credits you already hold, also the amounts and dates you give, with nothing that says whose they are. The skills tell the agent not to open `.env` files and not to send code, keys or file contents. They never fill in or send an application by themselves.

## Who makes this

StartupPerks. Some of the links on its site are from its partners. It might earn a commission if you click one.

Something wrong or missing? [Tell us](https://startupperks.co/list-your-program), or open an issue.

## License

MIT for the skills.
