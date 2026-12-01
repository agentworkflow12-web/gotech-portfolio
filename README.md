# Go Tech — Custom Software Studio

We build software that runs a business, not a demo.

**Live site:** https://agentworkflow12-web.github.io/gotech-portfolio/

## What we build

| Service | Typical scope |
|---|---|
| Web applications | React / Next.js dashboards, portals, admin panels |
| Desktop software | Electron + SQLite, fully offline, installable `.exe` |
| Mobile apps | Android and iOS, React Native |
| Business systems | POS, inventory, billing, accounts, CRM |
| AI agents | Assistants that read, decide and act inside your workflow |
| Automation | Report generation, data sync, scheduled jobs |

## Case study: PharmaTrace Pro

A complete offline pharmacy management system for Windows, built end to end:
design, database, business rules, installer and release pipeline.

**Screens**

![Dashboard](images/dashboard.png)
![Point of sale](images/pos.png)
![Medicines](images/medicines.png)
![Customer credit](images/credit.png)

**What it does**

- Tablet-level stock. Sell 1 tablet from a box of 30 and stock shows 29, not 29 boxes.
- Batch and expiry control with first-expiry-first-out selling.
- Purchase orders, delivery receiving and supplier returns.
- Customer credit ledger (udhaar) with partial payments and a Paid button.
- Role-based access: owner, sub-admin and salesman each see a different set of numbers.
- Real cost and profit visible only to the owner; salesman never sees profit.
- Encrypted local database, encrypted backups, restore verification.
- Append-only activity log of every sale, adjustment and approval.
- Automatic Windows installer built by CI on every release.

**Stack:** Electron, React, TypeScript, SQLite (SQLCipher), Prisma-style data layer, Jest/Node test suite, GitHub Actions, NSIS installer.

## How we work

1. **Requirement call** — we list what the software must do, in plain words.
2. **Fixed quote** — scope, price and delivery date agreed before any code.
3. **Milestones** — you see a working build at every stage, not at the end.
4. **Delivery** — installer, source code, user manual and training.
5. **Support** — bug fixes included after handover.

## Contact

**Go Tech**
Phone / WhatsApp: +92 308 7528379
Email: Agentworkflow12@gmail.com
