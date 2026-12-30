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
> Charged: $1.50. Results are saved until Jan 29, 2027.

## Set up

1. Install the plugin. In Claude Code, run:

   ```
   /plugin install embedscan --marketplace pagefarms/embedscan-claude-plugin
   ```

   Connect EmbedScan when Claude asks. Sign in or create an account on embedscan.com in your browser.
2. Press **Allow**. Claude can then look up tools, estimate costs, save lists of websites and place orders with the credit already in your workspace. It can't charge your card.
3. For weekly updates, open **Billing and access** on embedscan.com. Find this connection under **Connections**, choose **Edit permissions** and turn on **Schedule recurring work**. If an older connection isn't allowed to save lists, turn on **Save lists of websites** there too.

The skills tell Claude to show the maximum cost and ask before each order. Without a limit, an order can use any credit in your workspace. You can set a limit in the same place.

## What a match means

The tool was on the website on the date shown. It doesn't show who pays for it or when a contract ends. If a tool wasn't found, the company could still use it somewhere EmbedScan didn't look. EmbedScan doesn't return people's names, emails or phone numbers, and it can't filter by company size.

## What the plugin contains

- Five skills, which are plain text instructions: `get-started`, `check-your-list`, `find-companies`, `check-one-company` and `weekly-updates`.
- A set of tests in `evals/`, which use made-up websites and never contact EmbedScan.
- One connection to `https://embedscan.com/mcp`, the EmbedScan service. It receives the websites, lists, search filters and schedules you ask Claude to send.

The plugin runs no code on your computer, has no hooks and contacts no other service. EmbedScan's crawler may later visit websites you submit so its public index stays current. The index doesn't include your name, account or list. See the [privacy policy](https://embedscan.com/privacy).

## If something goes wrong

- **Claude can't see the tools:** open your connectors, reconnect EmbedScan and start a new chat.
- **A list or order is refused:** change this connection's permissions or limit under **Billing and access**.
- **A result says unknown:** the website couldn't be checked well enough to answer. It doesn't mean the tool is absent.

Help: [embedscan.com/support](https://embedscan.com/support) or heyandypage@gmail.com
