# Donation Management System

A web application for non-profit organizations to record donors, fundraising campaigns, donations, and contribution histories.

**Live application:** https://donation-management-system-ten.vercel.app

**Group:** CSE CD17 | Web and Mobile Application Development (B25EA0304) | REVA University

## Team
- Greeshma V (R25EF092)
- Dudekula Tahareen (R25EF079)
- Madhu M (R26EF821)
- Mohammed Anis M (R26EF822)

## Features
- **Dashboard:** total donated amount, number of donors, campaigns and donations, and a progress bar for every campaign
- **Donors:** add, search, edit and delete donors
- **Campaigns:** create campaigns with a goal amount, see the amount raised, edit and delete
- **Donations:** record a donation for a donor and campaign, view the history, filter by campaign, delete
- **Validation:** name required, valid email, 10-digit phone, amounts greater than zero

## Tech stack
- HTML, CSS, JavaScript
- Supabase (PostgreSQL) with the supabase-js library
- Hosted on Vercel, code on GitHub

## Database
Three tables: `donors`, `campaigns` and `donations`. The `donations` table links to the other two with foreign keys and uses `ON DELETE CASCADE`.

## How to run
1. Clone this repository.
2. Create a free project at [supabase.com](https://supabase.com) and open the SQL Editor.
3. Run `schema.sql` to create the tables.
4. In Supabase, open Project Settings > API, and paste the Project URL and publishable key into `SUPABASE_URL` and `SUPABASE_KEY` at the top of `script.js`.
5. Open the folder in VS Code and run `index.html` with the Live Server extension.

## Limitations and future scope
Row Level Security is disabled and there is no login, so anyone with the link can edit data. Future work: admin login, donation receipts, PDF/CSV export, charts and email thank-you messages.

## Files
- `index.html`: page structure
- `style.css`: styling
- `script.js`: logic and Supabase connection
- `schema.sql`: database tables
