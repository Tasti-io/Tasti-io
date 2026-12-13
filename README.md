<h3>Yuriy Romanyuk · Tasti</h3>

I ran a full-service restaurant in Vancouver for three years. Now I build the back office I wished it had:
an AI agent that does the schedule, the supplier bills, menu costs and tips, and checks its own work.

**Now:** [Tasti Desk](https://desk.tasti.io), as a solo founder (product, code, sales). In production since
October 2026 on Square and Clover, with an iPhone app on the App Store, in English and French.

Since April 2026: **900+ commits and 240+ merged pull requests**, almost all in private repositories.
The contribution calendar shows them only as anonymous counts, so this page shows what they turned into.

<table>
<tr>
<td><b>Production</b></td>
<td>Next.js on Vercel · Postgres on Supabase (ca-central-1) with row-level security · Square and Clover APIs · Stripe billing · Twilio SMS · Claude API · Cloudflare Workers and D1 · iOS app</td>
</tr>
<tr>
<td><b>Open source</b></td>
<td>Six working demos, a shared dataset and design system, and a drop-in library. Strict TypeScript, 1,600+ tests, CI on every push, MIT.</td>
</tr>
</table>

## How Tasti Desk is built

The product code is closed. The shape of it is not, and every idea below also runs in the open demos.

```mermaid
flowchart LR
  subgraph Owner["Owner and staff"]
    W[Web app]
    P[iPhone app]
    S[SMS]
  end
  subgraph Desk["Tasti Desk (Next.js on Vercel)"]
    UI[Modules: schedule, bills, menu costs, tips, documents]
    AVO[Avo, the agent: reads, reasons, drafts]
    CONF{{Confirm}}
    CORE[Plain code: arithmetic, rules, checks]
    CRON[Scheduled jobs]
  end
  subgraph Data["Postgres (Supabase, RLS)"]
    DB[(Business data)]
    LOG[(Event log and agent audit trail)]
  end
  subgraph Outside["Outside systems"]
    POS[Square, Clover]
    BILL[Stripe]
    TW[Twilio]
    LLM[Claude API]
  end
  W --> UI
  P --> UI
  S <--> TW
  UI --> AVO
  AVO <--> LLM
  AVO --> CONF
  CONF -->|a person presses Confirm| CORE
  CORE --> POS
  CORE --> DB
  CORE --> LOG
  CRON --> CORE
  UI --> BILL
```

<details>
<summary><b>The rules the architecture enforces</b></summary>

<br>

- **The model reads, reasons and drafts. Code does the arithmetic.** A price per kilogram, a tip split, a labour percentage is never a number the model produced.
- **Nothing reaches a till, a supplier, a guest or a staff member without a person pressing Confirm,** and every agent action is written to an audit log.
- **Isolation at the database, not in the app.** Business data is scoped by row-level security policies, so a bug in a page cannot read another restaurant's data.
- **Trust, then verify.** After a write to the POS or a delivery app, the system reads it back. An integration that said yes and changed nothing is the failure it is built to catch.
- **Guarded AI spend.** Per-business cost tracking with alerts, a regression suite before any prompt or model change, and a prompt-injection suite on anything the agent sends out.
- **Migrations go to a dev database first,** then production. Releases are pull requests with CI, and production is checked after every merge.

</details>

<details>
<summary><b>Shipped lately</b> (Tasti Desk, private)</summary>

<br>

- **Tip pooling for any house rule.** The agent interviews the owner, previews the split, then locks it and exports payroll CSV. *Dec 4*
- **Desk in French** for Quebec: app, staff SMS and the agent's replies. *Dec 4*
- **Documents.** Bill originals kept, phone photos turned into PDFs, a month ZIP for the accountant. *Dec 3*
- **AI cost per business** with alerts, after cutting the agent's cost without losing quality (regression suite first). *Dec 3*
- **The agent writes to the POS.** New items and costs created in Clover and Square straight from a supplier bill, always behind a Confirm. *Dec 2*
- **Prompt-injection test suite** and hard guards on anything the agent sends to staff or suppliers. *Dec 1*
- **Sick-call cover by SMS.** Someone calls in sick, available staff get a text, the first "yes" takes the shift.

</details>

## Open source

Six demos, each taking one job a multi-location operator does by hand and doing it properly, end to end,
on an invented four-site group. Open any of them, nothing asks you to sign in. All of them: **[demo.tasti.io](https://demo.tasti.io)**.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-morning-sheet"><img src="https://raw.githubusercontent.com/Tasti-io/demo-morning-sheet/main/docs/media/tomorrow-light.png" alt="The morning sheet: tomorrow's forecast and proposed rota"></a>
<br><b><a href="https://github.com/Tasti-io/demo-morning-sheet">demo-morning-sheet</a></b> · <a href="https://morning-sheet.tasti.io">live</a>
<br>Four sites on one page before opening, from POS data and the invoices it cannot see. Then tomorrow's rota, proposed from a half-hour forecast under BC's employment rules.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-avo"><img src="https://raw.githubusercontent.com/Tasti-io/demo-avo/main/docs/media/verified-light.png" alt="Avo: one sentence, three channels, verified against the live page"></a>
<br><b><a href="https://github.com/Tasti-io/demo-avo">demo-avo</a></b> · <a href="https://avo.tasti.io">live</a>
<br>Say it once; the agent drafts it for the website, Instagram and Google, publishes with a signed payload, then fetches the page before it says done.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-invoice-reader"><img src="https://raw.githubusercontent.com/Tasti-io/demo-invoice-reader/main/docs/media/results-light.png" alt="Invoice reader: a price per kilogram beside every line"></a>
<br><b><a href="https://github.com/Tasti-io/demo-invoice-reader">demo-invoice-reader</a></b> · <a href="https://invoices.tasti.io">live</a>
<br>A supplier invoice in, a price per kilogram, litre or each beside every line. The model transcribes, code does every sum, and the lines must reconcile to the printed subtotal.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-price-sync"><img src="https://raw.githubusercontent.com/Tasti-io/demo-price-sync/main/docs/media/sweep-light.png" alt="Price sync: the second look catches the app that said yes and changed nothing"></a>
<br><b><a href="https://github.com/Tasti-io/demo-price-sync">demo-price-sync</a></b> · <a href="https://prices.tasti.io">live</a>
<br>One price change across the till, the website and three delivery apps, approved by a person, then read back to catch the channel that said yes and changed nothing.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-delivery-recon"><img src="https://raw.githubusercontent.com/Tasti-io/demo-delivery-recon/main/docs/media/overview-light.png" alt="Delivery reconciliation: statements, POS and bank matched order by order"></a>
<br><b><a href="https://github.com/Tasti-io/demo-delivery-recon">demo-delivery-recon</a></b> · <a href="https://delivery.tasti.io">live</a>
<br>DoorDash, Uber Eats and SkipTheDishes payouts matched three ways against the POS and the bank: commission kept on refunds, payouts that never landed, deposits that came in short.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Tasti-io/demo-tips"><img src="https://raw.githubusercontent.com/Tasti-io/demo-tips/main/docs/media/week-light.png" alt="Tips: a week pooled across four rooms and split to the cent"></a>
<br><b><a href="https://github.com/Tasti-io/demo-tips">demo-tips</a></b> · <a href="https://tips.tasti.io">live</a>
<br>A week of tips pooled across four rooms under BC rules. A person sets the policy, code splits it to the cent with largest-remainder rounding, every room signs off.
</td>
</tr>
</table>

**Shared foundations**

| | |
|---|---|
| [harbour-data](https://github.com/Tasti-io/harbour-data) | Harbour & Co, the invented four-site group every demo runs on, plus the design tokens and the [standard](https://github.com/Tasti-io/harbour-data/blob/main/docs/demo-standard.md) all demos are built to. Vendored into each demo, with drift caught in CI. |
| [ask-your-ai](https://github.com/Tasti-io/ask-your-ai) | "Not sure it fits? Ask your AI." A 4.7 KB web component that opens ChatGPT or Claude with an honest fit-check question. Installable by your coding assistant or as a Claude Code plugin. [Live playground](https://tasti-io.github.io/ask-your-ai/) |
| [demo-gallery](https://github.com/Tasti-io/demo-gallery) | The listing at [demo.tasti.io](https://demo.tasti.io), generated from one JSON file. |

```mermaid
flowchart LR
  H[harbour-data<br/>dataset + design tokens + standard] -->|sync, drift-checked in CI| D1[morning-sheet]
  H --> D2[avo]
  H --> D3[invoice-reader]
  H --> D4[price-sync]
  H --> D5[delivery-recon]
  H --> D6[tips]
  D1 & D2 & D3 & D4 & D5 & D6 --> G[demo.tasti.io]
  subgraph Each demo
    direction TB
    R[React + TypeScript UI] --> F[Vercel function<br/>zod at the boundary] --> C[Pure core<br/>no I/O, fully tested]
  end
```

**Every demo is built the same way:** strict TypeScript, React and Tailwind in the Tasti Desk design,
Vercel functions with zod at every boundary, a pure domain core with no clock or network so every rule is
tested from a table, Vitest plus Playwright on desktop and phone, and CI on every push. Money is integer
cents everywhere. The data is invented on purpose: a real operator's name next to invented numbers would be
putting words in their mouth.

TypeScript · React · Next.js · Node · Python · Postgres · Supabase · Vercel · Cloudflare Workers · Claude API · Square · Clover · Stripe · Twilio

[tasti.io](https://tasti.io) · [Tasti Desk](https://desk.tasti.io) · [LinkedIn](https://www.linkedin.com/in/yuriy-romanyuk-yuraro) · Vancouver, BC
