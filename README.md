# LinkedIn Outreach Skills for Claude

8 Claude skills that run a LinkedIn outreach campaign from the lead list to the booked call. One skill for every job. None of them send anything: they draft, you approve and send.

Built from the process behind 1,000+ booked meetings across 140+ B2B companies.

| # | Skill | What it does |
|---|---|---|
| 1 | [list-checker](list-checker/SKILL.md) | Cuts everyone on your list with no reason to buy this month & ranks the rest |
| 2 | [first-dm](first-dm/SKILL.md) | A 2 line LinkedIn DM for every lead, written from their own reason to buy |
| 3 | [follow-ups](follow-ups/SKILL.md) | 3 follow ups per lead, each with a new reason to reply |
| 4 | [setter](setter/SKILL.md) | The reply that turns a yes into a call, with 2 times instead of a link |
| 5 | [show-up](show-up/SKILL.md) | The confirmation, the morning of & 1 hour before messages & the rebook |
| 6 | [handover](handover/SKILL.md) | One page on the whole conversation before you get on the call |
| 7 | [reply-sorter](reply-sorter/SKILL.md) | Tells you who to answer first |
| 8 | [not-now](not-now/SKILL.md) | Saves the month they gave you & writes the message for that day |

## Install

**Claude Code**

Copy each folder into `~/.claude/skills/` (works in every project) or `.claude/skills/` inside one project. Type `/` to see them.

**Claude app (web or desktop)**

1. Settings → Capabilities → turn on code execution and file creation
2. Zip one skill folder (the folder, not the file inside it)
3. Customize → Skills → + → Create skill → Upload a skill → pick the zip
4. Turn the skill on. Repeat for the other 7

## Start here

1. Run `list-checker` on your next export. The first time, it asks you 3 questions & writes `my-offer.md`: what you sell, who says yes & your best result. Every other skill reads that file.
2. Paste the last 10 LinkedIn replies you never turned into a call into `setter`, with your free times for the next 3 days. Send the answers it drafts today.

## The 3 rules every skill follows

- Only use what's in your data. Never invent a signal, a name, a number or a result
- One question per message & never a booking link before they've said yes to a call
- Nothing gets sent until you send it

---

Made by [Din](https://x.com/DinScales26) · EagleRev runs LinkedIn & email outreach for B2B companies.
