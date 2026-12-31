---
name: get-started
description: Set up EmbedScan, check what this connection can do and get a first result. Use when the user says "set up EmbedScan", "what can EmbedScan do?", "which tools can you detect?", "how much does EmbedScan cost?", "what have I ordered?" or "why was my list refused?", or has just installed it and has no task yet. For an actual list, search or company lookup, use the skill for that job instead.
argument-hint: "[a competitor, or nothing]"
---

# Get started with EmbedScan

EmbedScan reads public websites and records which tools each one uses, with the page and the date. It's made for sales and marketing teams at software companies. It returns websites, not people, emails or phone numbers.

## First use

1. Call `get_account`. If the EmbedScan tools are missing or sign-in fails, ask the user to reconnect EmbedScan in their app's connector or plugin settings and start a new chat.
2. In one or two lines, say which workspace is connected and how much credit it has. If the answer has `how_to_fix`, the owner limited this app, so pass that on and don't say that there is no credit. Otherwise the app can already do everything, so don't ask the user to set permissions or a limit. Signing in through an app opens the user's personal workspace, even if they belong to a team, so mention that if the workspace or credit looks wrong to them.
3. Ask which tool they compete with, unless they said. Call `preview_companies` with its name. It shows how many websites have that tool and up to 10 examples, and places no order. If it answers `ambiguous_tool`, look the name up with `list_providers`, `status` `"supported"`, and use the `product_id` that fits.
4. End with the two jobs below that fit them best, written with their competitor's name.

## What the user can ask for

| Job | Example | Skill |
| --- | --- | --- |
| Check their own list | "Which of these 300 websites use Jobber?" | `check-your-list` |
| Find companies that use a competitor | "Find 200 companies in Texas that use Mindbody" | `find-companies` |
| Check one company | "What does acme.com use for booking and reviews?" | `check-one-company` |
| Get weekly updates | "Tell me each week which new websites use Housecall Pro" | `weekly-updates` |

## Common questions

- **Which tools?** Call `list_providers` with `name`. For a kind of tool, call it with `status` `"supported"` and part of a `category` name, such as appointment. If nothing matches, use a name from `categories` if the answer has it, or leave `category` out and pick from the whole list. For a trade, look in general categories too, such as appointments for salons. Only status `supported` can be checked. If a tool isn't supported, say so and offer supported tools from the same category. Don't recite the full list.
- **What does it cost?** Call `get_prices`, or `quote` for a certain order. Never quote a price from memory. Quotes and previews are free.
- **Can I try it without paying?** `preview_companies` is free for any supported tool. The user can also check up to 25 websites at a time at embedscan.com/free-tools, without an account.
- **Can credit refill by itself?** Yes. Suggest $50 whenever the balance drops below $10, up to $200 a month, or use the user's amounts. Say all three, then call `auto_top_up` with `action` `"set_up"` and give the user its `checkout_url`. Nothing changes until they agree there. If the balance is already low, the first charge follows right away. Only say it's on when `get_account` shows it. To stop, call it with `"turn_off"`. It covers what connected AI apps spend, this one included. Offer it only when the user asks or runs out of credit, and never treat it as a yes to an order.
- **What have I ordered?** Call `list_operations`. It shows the latest 50 orders from this app, what each was for and when it expires. Read one again with `get_operation`, which is free. Weekly schedules are in `list_schedules`. Orders from other apps are at embedscan.com/workspace.
- **What may this app do?** Everything EmbedScan offers, with credit already in the workspace. It asks before ordering, unless the user already named a maximum that covers the price. It can't charge a card itself. If the owner has turned on automatic top-ups, its spending can lead to a charge, within the owner's monthly limit. The owner can set a limit or disconnect the app on embedscan.com, under Billing and access, and the app can't undo that.
- **Why was my list refused?** Ask for the message. The list may be over 5,000 rows, repeat a `row_id`, or be an exclusion list with a row that isn't a website. If the message says that the owner turned something off for this app, connecting EmbedScan again and pressing **Allow** turns everything back on and removes any limit.
- **How is a location decided?** By the address on the website. EmbedScan can't filter by company size.
