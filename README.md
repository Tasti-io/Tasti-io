### Tasti.io · Yuriy Romanyuk

I ran a full-service restaurant in Vancouver for three years, then started building the software I wished it had. Tasti.io builds AI agents for restaurant groups: one platform runs a paying client's brand and online presence end to end, and a set of back-office demos shows where it goes next.

**Live demos** (on an invented four-site group, [Harbour & Co](https://github.com/Tasti-io/harbour-data))

| | |
|---|---|
| [invoices.tasti.io](https://invoices.tasti.io) | A supplier invoice in, a price per kg beside each line. The model transcribes, code does every sum, unreadable lines are set aside. [Source](https://github.com/Tasti-io/demo-invoice-reader) |
| [delivery.tasti.io](https://delivery.tasti.io) | POS tickets vs DoorDash, Uber Eats and Skip payouts vs bank deposits |
| [prices.tasti.io](https://prices.tasti.io) | One price change across the till, three apps and the website, re-read independently, with rollback |
| [tips.tasti.io](https://tips.tasti.io) | A week of tips pooled across four rooms under BC employment standards, split to the cent, signed off |
| [avo.tasti.io](https://avo.tasti.io) | One sentence from the owner, three channel drafts, approve, then the agent checks the live page |
| [morning-sheet.tasti.io](https://morning-sheet.tasti.io) | Four sites on one page: POS on top, supplier invoices below |

All of them at **[demo.tasti.io](https://demo.tasti.io)**.

**How I build:** agents reason and draft; ordinary code does the arithmetic and the checks. Next.js, TypeScript, Python, Supabase (Postgres + RLS), Cloudflare Workers, Vercel, Claude API.

[tasti.io](https://tasti.io) · [LinkedIn](https://www.linkedin.com/in/yuriy-romanyuk-yuraro)
