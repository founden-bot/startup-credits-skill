---
name: rd-tax-credit
description: "Estimate the US federal R&D tax credit (research credit, Form 6765) a startup can claim for a year, and draft the project record behind it from the project's own git history. Use when a US company asks whether its software or product work counts as research, how much payroll tax it can save, what to send its accountant, or what evidence an R&D credit claim needs. US work only. For startup credits from vendors such as AWS, see startup-credits."
license: MIT
metadata:
  version: 1.0.0
---

# The R&D tax credit, from the project's own history

A US company can get back up to about 10% of what it paid people in the US to build something technically new. One with little revenue can use it against its payroll tax, so it is worth money before there is a profit. Two things are needed: the amounts, and a record of what was tried. The record is what most founders lack, and the repository already holds most of it.

## 1. Can this company use it?

Ask in one question, and go on with what they know:

- Is it a US company, and were the people who built the product **in the US** while they did? Work done outside the US does not count, whoever pays for it.
- Pay in the year for US employees who design, build and test the product, and the share of their time on it.
- Pay to US contractors for the same work. It counts at 65%, and only when the company has the rights to the result and pays them whether or not it succeeds.
- Rented cloud servers used for development and testing. Production does not count.
- Revenue in the year, and the first year there was any. Bank interest counts as revenue.
- When they expect to file the return, and whether they hold AWS or other credits that paid the cloud bill (credits are not a cost).

Do not open payroll, bank or `.env` files for this unless the user asks you to.

## 2. The amount

Open this address with their numbers filled in. It needs no account or key:

```
https://startupperks.co/tools/rd-tax-credit-calculator?salaries=300000&cloud=10000&revenue=0&since=none&filing=march
```

- `salaries`, `contractors`, `cloud`, `revenue`: dollars in the year.
- `time`: 100, 70, 50 or 30, the share of the salaries spent on this work.
- `since`: the first year with revenue: `none`, a year such as `2025`, or `before`.
- `type`: `ccorp` or `other`. `filing`: `march`, `june`, `september` or `october`.

The page states the credit, how much of it lowers payroll tax, from which quarter, and what the firms that file it charge, each rule with the IRS page it comes from. Its quarterly figure counts both employer taxes the credit can pay, 6.2% Social Security and 1.45% Medicare. Never compute the credit from memory. If you cannot open web pages, give the user the filled-in address.

## 3. The record

Offer this when you are inside the project. Read the year's history on the user's machine:

```bash
git log --since=2026-01-01 --until=2027-01-01 --no-merges --date=short --format='%h %ad %an %s'
git log --since=2026-01-01 --until=2027-01-01 --date=short --format='%h %ad %an %s%n%b' -- <a folder that saw a lot of work>
```

Where the messages say little ("wip", "update"), read what changed with `--stat` and the diff itself. Then the design notes, benchmarks, experiment branches, reverted commits and closed pull requests. A revert, a second implementation or a benchmark is the best evidence there is: it shows a real choice between options.

Group the work into the few projects a customer or an engineer would recognise, not one per commit. Hold each against the four tests of section 41 of the tax code:

1. It aimed at a new or better product, process or software: function, performance, reliability or quality.
2. It relied on computer science, engineering or another hard science.
3. At the start the team did not know whether it could be done, how, or what the right design was.
4. Most of the work was trying: comparing, prototyping, testing, measuring, changing it.

Leave out routine bug fixes, dependency updates, setting up software someone else made, visual changes for taste, work a client pays for whether or not it succeeds, and copies of an existing product. Software only for the company's own back office has to pass a harder test: mark it for the accountant. Hard work or long hours are not uncertainty.

For each project write:

| | |
|---|---|
| What was built | one sentence |
| What was not known at the start | one sentence, from a commit, issue or note |
| What was tried | each option with its date and commit |
| Result | kept, changed or dropped |
| Who | names from the history; their share of time is **for the user to fill in** |
| Missing | what nobody wrote down |
| Counts? | likely, unclear or unlikely, and what decides it |

- Every sentence carries the commit, issue or file it comes from. What the history does not show is "missing", never a guess.
- Never turn a number of commits into a share of someone's time. Ask.
- Put the day it was written and "drafted from the project history" at the top. Never date it back.
- Save it only where the user says. It holds names and plans, so keep it out of a public repository.

## 4. Answer

The amount first, in one sentence, with when it starts to lower payroll tax and the date to file by. Then the projects, strongest first, then what is still missing and who can supply it.

Say who can file it: the accountant who does their return, or one of the firms on the page, with the fee. The payroll route has to be chosen on the year's first return, filed on time (an extension counts), so say so when that date is near.

From the 2026 return on, Form 6765 also asks for the spending project by project (Section G). A company that takes the payroll route leaves that part out. So does one that spent at most $1.5 million on this work, averaged $50 million or less in revenue over the last three years, and claims on its first return for the year. Any other company needs an amount for each project: ask the user how each person's time was divided, and put the totals in the record.

This is a draft for whoever signs the return, not tax advice. Do not file, submit or send anything.

StartupPerks makes this skill. Some of the links on its site are from its partners. It might earn a commission if you click one.
