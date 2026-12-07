# DUOZA — Share. Split. Settle.

A responsive, dependency-free expense-sharing application built to run directly in a modern browser.

## Run it

Open `index.html` in a browser. There is no build step, package installation, or server in this demo. The initial workspace is seeded with sample groups, expenses, approval requests, budgets, and settlement history. Changes persist in browser `localStorage` under `duoza.workspace.v1`.

## Modules and workflows

- **Overview:** shared spending, your net balance, amounts owed to/by you, recent expenses, group balances, and a weekly spending chart.
- **Expenses:** create, edit, filter, approve/reject, and delete entries. Attach and download a small receipt image or PDF. Choose a group, multiple contributors, participants, category, currency, date, and equal/custom/percentage/share split.
- **Groups:** create friend, trip, home, project, department, or organization groups; see member counts, budgets, spend, and balances; assign demo role labels; copy demo invite text.
- **Balances & settlements:** minimize transfers per group, record full or partial payments, and retain settlement history.
- **Analytics:** review category breakdowns and per-group budget usage; download expense records as CSV (Excel-compatible) or use the browser print dialog to save the current report as PDF.
- **Activity & approvals:** review pending entries and browse the local audit-style activity history.
- **Team tools:** adjust group budgets and save reusable split-rule configurations.

## Architecture and data model

The application is a small single-page app with vanilla HTML, CSS, and JavaScript. Keeping the domain logic in the page makes the sample runnable without a package manager or external dependencies.

The persisted workspace is a versioned object with these relationships:

- `profile`: local demo profile and preferred display currency.
- `groups`: team metadata, member names, local role labels, currency, owner label, and budget.
- `expenses`: group reference, amount in integer minor units, contributor list, participants, split method, per-person integer shares, approval state, recurring flag, and optional receipt data.
- `settlements`: group reference, payer, recipient, amount in integer minor units, date, and note.
- `activity`: human-readable local change history.
- `rules`: reusable split method and participant configuration.

Money is stored as integer minor units (for example, paise for INR). Equal splits distribute remainder minor units deterministically; percentage and share-based splits use largest-remainder allocation. Custom splits must sum exactly to the amount. Settlement suggestions net balances within each group and currency, then greedily match debtors to creditors. The demo supports INR, USD, EUR, GBP, CAD, and AUD, and keeps native-currency totals separate.

## Free-tier deployment assessment

The closest-fit pilot architecture is **Cloudflare Pages (static frontend) + Supabase (Postgres, Auth, and optional receipt storage)**. It preserves the current frontend approach while adding the relational database and row-level access policies a real multi-user pilot needs. This is a recommendation only; no source code or data has been uploaded and no cloud project has been created.

Current published limits to re-check before signup:

- [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/): Free allows 500 builds per month, one concurrent build, and a 20-minute build timeout. Pages Functions use Workers quotas; the [Workers Free plan](https://developers.cloudflare.com/workers/platform/pricing/) lists 100,000 requests per day. Keep the pilot static where possible and do not enable paid Workers features.
- [Supabase pricing](https://supabase.com/pricing): Free includes 2 active projects, a 500 MB database, 1 GB file storage, 5 GB egress, and 50,000 monthly active users. Free projects may pause after 7 days of inactivity, and downloadable database backups are not included. Do not select Pro (listed from $25/month) for a zero-budget pilot.
- Quotas and pricing can change. Avoid entering payment details or enabling metered add-ons; exceeding quotas, enabling paid plans, or using paid services may create charges. A free-tier pilot has no production availability or backup guarantee.

Deployment cannot be completed from this workspace: it is not connected to a source-control remote or an authorized hosting/backend account, and the demo has no production authentication or database configuration. Never put a Supabase service-role key in browser code; only a public client key may be exposed, and every database table must have reviewed row-level security policies before real users are invited.

## Demo boundary and production requirements

This is a functional **single-browser demo**, not a hosted multi-user financial service. Browser storage is not a structured server database and is not protected by a user login. The included approval/role labels are for demonstrating workflows only; they are not authorization controls. A production deployment must add:

1. A backend API and relational database (for example, PostgreSQL) with transactional, decimal-safe ledger operations, membership constraints, and migrations.
2. A trusted identity provider and server-enforced user/team authorization for every read and write.
3. Server-side approval state transitions, append-only audit events, scheduled recurring-expense jobs, notification/reminder delivery, backups, and monitoring.
4. An email/invitation provider for deliverable invitations and a rates API for timestamped currency conversion. This demo stores currencies but deliberately does not convert cross-currency totals or claim to use live rates.
5. A secure object-storage service and access controls for production receipt uploads. Demo receipts are kept as small data URLs in local browser storage.

Do not use the demo with sensitive financial data or treat its local role labels as security boundaries.
