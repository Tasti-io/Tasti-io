### Yuriy Romanyuk · Tasti

I ran a full-service restaurant in Vancouver for three years. Now I build the back office I wished it had:
an AI agent that does the schedule, the supplier bills, menu costs and tips, and checks its own work.

**Now:** [Tasti Desk](https://desk.tasti.io), as a solo founder (product, code, sales). In production since
October 2026 on Square and Clover, with an iPhone app on the App Store, in English and French.

Since April 2026: **~530 commits and 210+ merged pull requests**, almost all in private repositories.
The calendar below shows them only as anonymous counts, so here is what they turned into.

**Shipped lately** (Tasti Desk, private)

- **Tip pooling for any house rule.** The agent interviews the owner, previews the split, then locks it and exports payroll CSV. *Dec 4*
- **Desk in French** for Quebec: app, staff SMS and the agent's replies. *Dec 4*
- **Documents.** Bill originals kept, phone photos turned into PDFs, a month ZIP for the accountant. *Dec 3*
- **AI cost per business** with alerts, after cutting the agent's cost without losing quality (regression suite first). *Dec 3*
- **The agent writes to the POS.** New items and costs created in Clover and Square straight from a supplier bill, always behind a Confirm. *Dec 2*
- **Prompt-injection test suite** and hard guards on anything the agent sends to staff or suppliers. *Dec 1*
- **Sick-call cover by SMS.** Someone calls in sick, available staff get a text, the first "yes" takes the shift.

**Open source**

| | |
|---|---|
| [ask-your-ai](https://github.com/Tasti-io/ask-your-ai) | *New.* "Not sure it fits? Ask your AI." ChatGPT and Claude buttons with an honest fit-check question, installable by your coding assistant or as a Claude Code plugin |
| [demo-invoice-reader](https://github.com/Tasti-io/demo-invoice-reader) | A supplier invoice in, a price per kg beside each line. The model transcribes, code does every sum · [live](https://invoices.tasti.io) |
| [demo-tips](https://github.com/Tasti-io/demo-tips) | A week of tips pooled across four rooms under BC rules, split to the cent, signed off · [live](https://tips.tasti.io) |
| [demo-price-sync](https://github.com/Tasti-io/demo-price-sync) | One price change across the till, three delivery apps and the website, re-read after it lands · [live](https://prices.tasti.io) |
| [demo-delivery-recon](https://github.com/Tasti-io/demo-delivery-recon) | DoorDash, Uber Eats and Skip payouts checked against the POS and the bank · [live](https://delivery.tasti.io) |
| [harbour-data](https://github.com/Tasti-io/harbour-data) | Harbour & Co, the invented four-site group every demo runs on |

All demos: **[demo.tasti.io](https://demo.tasti.io)**

**How I build.** Agents read, reason and draft. Ordinary code does the arithmetic and the checks. Nothing
reaches a till, a supplier or a guest without a person pressing Confirm, and every agent change is logged.
TypeScript, Next.js, Python, Postgres (Supabase, row-level security), Cloudflare Workers, Vercel,
Claude API, Twilio, Square and Clover APIs.

[tasti.io](https://tasti.io) · [LinkedIn](https://www.linkedin.com/in/yuriy-romanyuk-yuraro) · Vancouver, BC
