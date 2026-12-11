# NoMissedJobs Office

Daily routines for trades and home-service shops that use [NoMissedJobs](https://nomissedjobs.ca), the AI phone line and field app for shops in Canada. Ask Claude in plain words, from the truck or the office.

## What's inside

| Skill | Ask something like | What it does |
|---|---|---|
| `shop-briefing` | "What's on today?" | Today's visits, calls that need a call back, who owes money, and 2 or 3 things to do next. |
| `missed-call-follow-up` | "Who do I need to call back?" | Calls to your line that didn't book, what each caller wanted, and a suggested call back. Can save a job for a caller you take on, after you approve a preview. |
| `chase-unpaid-invoices` | "Who owes me?" | Unpaid invoices and open quotes by priority, with short, polite reminder texts for you to send. |
| `quote-from-a-call` | "Quote the hot water tank for Dana" | Builds a draft quote from your prices, shows a preview, and saves it as a draft after you say yes. You send it from NoMissedJobs. |

It also connects the **NoMissedJobs** MCP connector at `https://app.nomissedjobs.ca/mcp`. You sign in with the same email or mobile code you use for NoMissedJobs. You need a NoMissedJobs account.

## What it runs, sends and fetches

- The skills are instructions only. There are no scripts, hooks, agents or local servers, and nothing is installed.
- The only service used is the NoMissedJobs connector above (OAuth sign-in, your own shop only). Its tools read jobs, visits, customers, calls and invoices, and two tools write: `add_job_from_call` and `draft_quote`. Both show a preview first and save only after you agree.
- Nothing texts or emails your customers, sends invoices or takes payments. Reminder texts are drafts for you to send.
- This plugin sends no data anywhere else. NoMissedJobs' privacy policy: https://nomissedjobs.ca/privacy

## Support

hello@nomissedjobs.ca · https://nomissedjobs.ca/claude
