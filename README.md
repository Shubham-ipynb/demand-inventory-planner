# Demand & Inventory Planner

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Offline first](https://img.shields.io/badge/runs-fully%20offline-0F766E)
![Excel](https://img.shields.io/badge/import%2Fexport-XLSX-217346?logo=microsoftexcel&logoColor=white)

A planning tool that becomes the **system of record** for a brand's weekly demand and inventory:
projection against actual, starting inventory, inbound shipments, warehouse availability, weeks of
stock, and the recommended shipment that falls out of all of it.

It runs on the planner's own machine — double-click, browser opens, no server, no account.

> **About this write-up.** No client name, forecast, SKU or sales figure appears here. The planning
> model is described; the data it was built around is not mine to publish, and no source code is
> included.

---

## The problem

Demand planning for a marketplace brand lives in a spreadsheet, and the spreadsheet is both the
model and the memory. That works until it doesn't:

- **Weeks drift.** "Week 34" means one thing in the projection tab and another in the inbound tab,
  and nobody notices until a shipment lands a month late.
- **Nobody knows which copy is current.** The file goes round by email; three people edit three
  versions; the one that gets used is whichever was opened last.
- **Reconciliation is manual.** Projected versus actual versus adjusted is re-derived by hand every
  cycle, which is exactly where arithmetic errors enter.
- **The arithmetic is simple, the bookkeeping is not.** Weeks of stock is a division. Doing it for
  dozens of SKUs across 52 forward weeks, against moving inbound quantities, is not.

## What it does

Takes the planning workbook as input and turns it into a live model across a **52-week forward
horizon**:

| Dimension | What it tracks |
|---|---|
| **Projection vs actual** | the forecast, what really happened, and the percentage gap |
| **Adjusted forecast** | the corrected number the plan actually runs on |
| **Starting inventory** | opening position per week |
| **Inbound** | shipments by dispatch week, so stock arrives on the right line |
| **Warehouse availability** | what is actually sellable, not just owned |
| **Weeks of stock** | the number that triggers a decision |
| **Recommended shipment** | what to send, derived rather than guessed |
| **Subscriptions** | recurring demand, which behaves differently from one-off |
| **Flags** | SKUs that need a human to look |

---

## Architecture

```mermaid
flowchart TB
    XLSX["Planning workbook<br/>projection - inbound - initial plan"] --> IMP["Importer<br/>week normalisation"]
    IMP --> MODEL["Planning model<br/>52-week forward horizon"]
    MODEL --> CALC["Derived per SKU per week"]
    CALC --> WOS["Weeks of stock"]
    CALC --> REC["Recommended shipment"]
    CALC --> FLAG["Flags needing attention"]
    MODEL --> STORE[("Local data folder<br/>the system of record")]
    STORE --> UI["Browser UI<br/>localhost"]
    STORE --> EXP["XLSX export"]
    STORE -.-> SYNC["Optional: folder inside<br/>Drive/Dropbox = backup"]
```

### Why it runs locally rather than as a hosted service

This was a deliberate choice, not a shortcut.

- **The planner owns the data.** It sits in a folder next to the app. Dropping that folder into a
  synced drive gives cloud backup without the tool needing an account system, a hosting bill, or a
  privacy conversation about a client's forecast.
- **No login means no adoption barrier.** The people who need it are planners, not engineers. A
  double-click and a browser tab is a workflow they already have.
- **It works on a plane.** Planning is exactly the kind of focused work people do without a
  connection.
- **The alternative costs more than it returns.** A hosted version needs auth, multi-tenancy,
  backups and an on-call rotation to serve a handful of planners. The spreadsheet it replaced had
  none of that either.

The trade-off is real and worth stating: **there is no central copy and no concurrent editing.** For
one planner per brand that is correct. For a team editing simultaneously it would not be, and the
model would need to move server-side.

### Week normalisation is the whole game

Most of the bugs in spreadsheet planning come from weeks not meaning the same thing in two places.
The importer normalises every week reference to one canonical scheme on the way in, so a shipment
dispatched in a given week lands against the correct opening inventory. Everything downstream —
weeks of stock, recommended shipment, the flags — is only as correct as that.

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Local-first, no server** | The planner owns the data, there is no hosting cost or auth system, and backup is "put the folder in Drive". |
| **One-click start script** | The users are planners. Setup on first run, browser opens itself, no terminal. |
| **Plain data folder as the store** | Inspectable, copyable, backup-able with tools people already have. No export step to lose data behind. |
| **Normalise weeks at import** | The single largest source of silent error in spreadsheet planning. Fix it once, at the boundary. |
| **XLSX in and out** | Meets the team where they are. A tool that cannot round-trip to the spreadsheet does not get adopted. |
| **Derive the recommendation, show the inputs** | A number nobody can check is a number nobody trusts. Every recommendation is traceable to the figures behind it. |

## Stack

**Python** · **Flask** · **pandas** · **openpyxl** · **Jinja2** · **local file storage** ·
**cross-platform launch scripts (macOS/Windows)**

---

*Design write-up only. No source code, client data, forecasts or SKU-level figures are published
here.*
