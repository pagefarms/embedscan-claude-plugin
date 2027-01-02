# EmbedScan for Claude

EmbedScan shows which tools companies have on their websites, such as Jobber, Mindbody, Housecall Pro or Judge.me. It's made for sales and marketing teams at software companies that want to find businesses using a competitor. Every match comes with the page where the tool was found and the date it was checked.

## What you can ask

**Check your own list.** Paste or attach up to 5,000 websites. EmbedScan answers from saved visits and goes to look at the rest, in one order with one maximum price.
- "Which of these 300 websites use Jobber or Housecall Pro?"
- "Add a column to this spreadsheet showing which leads use Mindbody."

**Find companies that use a competitor.**
- "We compete with Jobber. Find 200 companies in Texas that use it. Tell me the cost first."
- "How many websites have Mindbody but not Podium?"

**Check one company.**
- "I have a call with acme.com. Which booking, review and chat tools does its website use?"

**Get weekly updates.**
- "Tell me each week which new websites start using Mindbody."

**Pick up where you left off.**
- "Show me the Jobber list I ordered yesterday, as a file."

Not sure where to start? Ask "Set up EmbedScan".

You can also call a skill by name:

```
/embedscan:check-your-list leads.csv for Jobber
/embedscan:find-companies 200 in Texas using Jobber but not CallRail
/embedscan:check-one-company acme.com
```

## What you get back

An example with made-up websites:

> **50 companies in Texas with Jobber on their website.** About 510 exist in total. About 500 more had no known location and were left out.
>
> | Website | Tool | Found on | Checked |
> | --- | --- | --- | --- |
> | lawn.example | Jobber | lawn.example/book | Dec 28, 2026 |
> | pipes.example | Jobber | pipes.example/contact | Dec 21, 2026 |
>
> Charged: $1.50. Results are saved until Jan 7, 2027.

## Set up

1. Install the plugin. In Claude Code, run:

   ```
   /plugin install embedscan --marketplace pagefarms/embedscan-claude-plugin
   ```

   Connect EmbedScan when Claude asks. Sign in or create an account on embedscan.com in your browser.
2. Press **Allow**. Claude can then look up tools, estimate costs, save lists of websites, run weekly searches and place orders with the credit already in your workspace.
3. That's all. There are no permissions or limits to set. If your credit runs out, Claude can give you a payment link, and nothing is charged until you pay there. You can also ask Claude to set up automatic top-ups. They start only after you agree to the amounts on Stripe's page.

The skills tell Claude to show the maximum cost and ask before ordering, unless you already named a maximum that covers it. You approve a weekly schedule once, with its limits. Each order has its own maximum, which EmbedScan enforces. Without a limit, an order can use any credit in your workspace. If you want a limit for this connection, set one on embedscan.com under **AI apps**. Claude can't lift it. Claude can't charge a card itself. If you have turned on automatic top-ups, its spending can lead to a charge, within your monthly limit.

## What a match means

The tool was on the website on the date shown. It doesn't show who pays for it or when a contract ends. If a tool wasn't found, the company could still use it somewhere EmbedScan didn't look. EmbedScan doesn't return people's names, emails or phone numbers, and it can't filter by company size.

## What the plugin contains

- Five skills, which are plain text instructions: `get-started`, `check-your-list`, `find-companies`, `check-one-company` and `weekly-updates`.
- One connection to `https://embedscan.com/mcp`, the EmbedScan service. It receives the websites, lists, search filters and schedules you ask Claude to send.

A list of more than 1,000 websites, and any list used to leave websites out of a search, is saved privately in your EmbedScan workspace for 7 days. A shorter list you check goes straight into the order. The plugin runs no code on your computer, has no hooks and contacts no other service. EmbedScan's crawler may later visit websites you order a check of, or put on a list you save, so its public index stays current. Asking for a price adds nothing. The index doesn't include your name, account or list. See the [privacy policy](https://embedscan.com/privacy).

## If something goes wrong

- **Claude can't see the tools:** open your connectors, reconnect EmbedScan and start a new chat.
- **An order is refused because of a limit:** you set that limit. Raise it under **AI apps**, or connect EmbedScan again and press **Allow** to remove it completely.
- **You lost an earlier list:** ask Claude what you ordered. Searches are kept for 7 days, and lists that needed a visit for 30.
- **A result says "can't tell":** the pages we could read didn't settle it, and the answer gives the reason. It doesn't mean the tool is absent.
- **A result says "not found":** the tool wasn't on the pages we read, but that isn't a firm no. The answer says why.

Help: [embedscan.com/support](https://embedscan.com/support) or heyandypage@gmail.com
