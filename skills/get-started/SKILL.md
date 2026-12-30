---
name: get-started
description: Set up EmbedScan, check what this connection can do and get a first result. Use when the user says "set up EmbedScan", "what can EmbedScan do?", "which tools can you detect?", "how much does EmbedScan cost?" or "why was my list refused?", or has just installed it and has no task yet. For an actual list, search or company lookup, use the skill for that job instead.
argument-hint: "[a competitor, or nothing]"
---

# Get started with EmbedScan

EmbedScan reads public websites and records which tools each one uses, with the page and the date. It's made for sales and marketing teams at software companies. It returns websites, not people, emails or phone numbers.

## First use

1. Call `get_account`. If the EmbedScan tools are missing or sign-in fails, ask the user to reconnect EmbedScan in their app's connector or plugin settings and start a new chat.
2. In two or three lines, say which workspace is connected, how much credit it has, whether this app has a limit, and whether it may save lists and run weekly updates. For anything that is off, say once that the owner can turn it on at embedscan.com, under Billing and access. Signing in through an app always opens the user's personal workspace, even if they belong to a team, so mention that if the workspace or credit looks wrong to them.
3. Ask which tool they compete with, unless they said. Call `preview_companies` with its name. It shows how many websites have that tool and up to 10 examples, and places no order.
4. End with the two jobs below that fit them best, written with their competitor's name.

## What the user can ask for

| Job | Example | Skill |
| --- | --- | --- |
| Check their own list | "Which of these 300 websites use Jobber?" | `check-your-list` |
| Find companies that use a competitor | "Find 200 companies in Texas that use Mindbody" | `find-companies` |
| Check one company | "What does acme.com use for booking and reviews?" | `check-one-company` |
| Get weekly updates | "Tell me each week which new websites use Housecall Pro" | `weekly-updates` |

## Common questions

- **Which tools?** Call `list_providers` with `name`. For a kind of tool, call it with `status` `"supported"` and pick from the answer, because `category` needs the exact name. For a trade, look in general categories too, such as appointments for salons. Only status `supported` can be checked. If a tool isn't supported, say so and offer supported tools from the same category. Don't recite the full list.
- **What does it cost?** Call `get_prices`, or `quote` for a certain order. Never quote a price from memory. Quotes and previews place no order.
- **What may this app do?** It can look things up and use credit already in the workspace. It can't charge a card. The owner can set a limit, change permissions or disconnect the app on embedscan.com, under Billing and access.
- **Why was my list refused?** Call `get_account`. If its permissions include `upload`, ask for the message. The list may be over 5,000 rows, or an exclusion list may hold a row that isn't a website. If `upload` is missing, the owner opens Billing and access on embedscan.com, finds this app under Connections, chooses **Edit permissions**, turns on **Save lists of websites** and saves.
- **How is a location decided?** By the address on the website. EmbedScan can't filter by company size.
