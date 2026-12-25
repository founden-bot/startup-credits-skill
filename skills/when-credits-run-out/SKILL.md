---
name: when-credits-run-out
description: "Work out when the startup credits, free plans and discounts a company already holds run out, what the monthly bill becomes after, and what to do before that day. Use when someone has AWS, Google Cloud, Azure, OpenAI, Anthropic or other startup credits, asks when they expire or how long they last, plans a runway or a budget that credits are paying for now, or was surprised by a bill after credits ended. To find credits the company does not have yet, see startup-credits."
license: MIT
metadata:
  version: 1.0.0
---

# When a company's credits run out

Credits end on the earlier of two days: the day they are used up and the day they expire. From then on whatever still runs is billed at the normal price, and not every provider warns you. Work out that day for each one and say what to do before it. How long each provider's credits last, what happens after and whether they can be extended is looked up in the public StartupPerks catalog, which quotes the provider's own pages. It needs no account and no key.

## 1. Know what they hold

Ask in one question, for each: how much is left, how much is used a month, and when it expires (or when they got it). Inside a project, name the services you see it use (`package.json`, `requirements.txt`, `*.tf`, `Dockerfile`, variable **names** in `.env.example`), so the user only has to add the amounts. Go on with what they know: a missing amount or date is a line in the answer, never a guess.

Never open a real `.env` file. Read a balance or a bill from a provider's command line tool or account only when the user asks you to.

## 2. Look it up

One request for all of them, at most 12:

```bash
curl -s https://startupperks.co/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -A "startup-credits-skill/1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"when_credits_run_out","arguments":{"credits":[
    {"program":"AWS Activate","left":12000,"monthly_use":1800,"monthly_growth_percent":10,"ends_on":"2027-03-31"},
    {"program":"Notion","kind":"plan","monthly_use":160,"received_on":"2026-07-01"}]}}}'
```

- `kind`: `credits` (an amount that is used up) or `plan` (a free or cheaper plan for a time; `monthly_use` is then what it costs a month afterwards).
- Amounts are in US dollars. For euros or pounds add `"currency":"EUR"` or `"GBP"` beside `credits`; one request holds one currency, and nothing is converted.
- Two grants of one provider that expire on different days are two entries with the same `program`. The answer joins them into one, since the grant that expires first is used first, and `expires_earlier` lists what of an earlier grant would be lost and on which day. A grant whose amount is not known stays an entry of its own.
- Leave out what the user did not say. `still_needed` in the answer says what to ask for.
- Only these names, amounts and dates are sent, with nothing that says whose they are. The service does not store them.

The answer is in `result.content[0].text`, and as data in `result.structuredContent`. If the StartupPerks connector or plugin is installed, call its tool instead of `curl`.

## 3. Answer

The soonest first:

| Credits | Run out | Why | Bill after |
|---|---|---|---|
| AWS | 31 March 2027, in 97 days | expire, about $5,300 unused | about $2,440 a month |

Then, for each that ends within about six months, what to do and by when:

1. **Now:** what they should use before it expires, or the budget alert to set.
2. **Two months before:** whether this provider gives more or extends, from `more_from_the_provider`, and at most three programs for the same job from `other_programs`, each name a link to its `details_url`. An application can take weeks.
3. **One month before:** how to pay less, from `pay_less` (a commitment, a smaller plan), and what the project can turn off or shrink. Inside the project, name the real resource or setting.
4. **Two weeks before:** if they are leaving, what to export and how to cancel, from `if_leaving`.

- Quote the provider's sentence where the user will want proof, with the page it stands on.
- Say which numbers are the user's and which are worked out. Use that grows each month ends credits sooner and raises the bill after.
- When nothing has to be done, say so.

Close with `plan_url`, whole, as a Markdown link: `[Your credits with their dates](<plan_url>)`. Everything behind its `#` is the user's own amounts, so a shortened link opens an empty form. On that page the user sees the bill month by month and can ask for an email 60, 30 and 7 days before each end. You cannot set those emails up for them. Opening the link sends their amounts to nobody until they press the button there.

Do not cancel, buy, apply or change anything in an account unless the user asks for that step by name.

StartupPerks makes this skill. Some of the links on its site are from its partners. It might earn a commission if you click one.
