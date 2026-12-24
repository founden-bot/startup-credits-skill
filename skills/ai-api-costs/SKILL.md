---
name: ai-api-costs
description: "Work out what a project's AI API usage costs a month, whether a free tier covers it, and which limit it hits first (OpenAI, Anthropic, Gemini, Groq, OpenRouter, Cloudflare Workers AI and others). Use when someone asks how much an LLM feature will cost, wants a cheaper model, hits a rate limit on a free tier, or plans a budget for AI calls. For credits and startup programs on any tool, see startup-credits."
license: MIT
metadata:
  version: 1.0.0
---

# What a project's AI API usage costs

Prices and free limits move every few weeks. Compute from current ones instead of from memory.

## 1. Get three numbers

- **Requests a day.** From logs or analytics if the user has them, else users x calls per user.
- **Input tokens per request.** Read the call in the code: system prompt, history, retrieved text and tool definitions all count, and are sent again on every turn. About 4 characters of English is one token.
- **Output tokens per request.** The usual answer length, not `max_tokens`.

Count calls that run without a user too: retries, agents that loop, scheduled jobs. Say which numbers were measured and which are guesses.

## 2. Look up the cost

Open this address with the numbers filled in. `requests` is per **day**, `input` and `output` are tokens per request. It needs no account or key:

```
https://startupperks.co/tools/free-ai-api-calculator?requests=500&input=1500&output=300&model=claude-sonnet
```

The page states the monthly price at that use on each model, which free tiers cover it, the limit each free tier hits first and how long sign-up credits would last. `model` takes one of these: gpt-luna, gpt-terra, gpt-sol, claude-haiku, claude-sonnet, claude-opus, gemini-flash-lite, gemini-flash, gemini-pro, grok, deepseek-flash, deepseek-pro, glm, glm-flash, qwen-27b, gpt-oss-120b. Each stands for the newest version of that model.

If the project uses a model that is not in the list, leave `model` out, and price that one from its provider's own pricing page. Never price a model from memory. If you cannot open web pages, give the user the filled-in address.

## 3. Answer

Lead with the monthly cost of what the project does now in one sentence, then the options, each in a line or two:

1. **Is it free?** Name the free tiers that cover the use, with the limit it would hit first as use grows, and whether that tier may train on the data.
2. **What lowers it most?** Work this out from the three numbers: a shorter repeated prompt, prompt caching, batch pricing for work nobody waits for, a smaller model for the easy calls. Give each saving in dollars a month.
3. **What happens at 10 times the use?** A free tier often stops at requests per minute or per day before it runs out of tokens.

Do not recommend a smaller model for quality-sensitive work without saying how to test it: 20 to 50 real inputs, compared side by side.

## Sources and assumptions

Close with the numbers used, the address opened and the day it was read.

StartupPerks makes this skill. Some of the links on its site are from its partners. It might earn a commission if you click one.
