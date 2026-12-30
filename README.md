# My Bank

A personal savings book web app built in a single `index.html` file (HTML5, CSS3, Vanilla JS) with no external libraries, frameworks, or build tools. Track your Indonesian Rupiah (IDR) income, expenses, savings goals, weekly budget, and receivables right in your browser.

## Live Demo

Open the app at: `https://muhzakimaulana.github.io/my-bank/`

## Features

- **Home:** Shows your `Available Balance`, `Locked Savings`, `Active Loans`, monthly income/expenses, weekly budget progress (Monday to Sunday), and two pure SVG charts (6-month bar chart and category donut breakdown).
- **Transactions:** Add, edit, and delete income, expense, and savings allocation entries with filters (month, type, category, and search).
- **Savings Goals:** Create savings targets and allocate funds directly to them.
- **Loans (Receivables):** Track money lent to others with reversible paid/unpaid checklists, temporary in-list visibility (`Marked as paid` / `Marked as unpaid`), and an `Undo` toast.
- **Settings & Data:** Light (default), Dark, or System theme, custom category management, JSON backup export/import (merge mode with validation), CSV export (transactions and loans), and two-step reset.
- **Backup reminder:** Home shows a reminder when there is no backup in the last 7 days.

## Privacy & Local Storage

All financial data is stored locally in your browser via `localStorage` (`buku_tabungan_data`). Nothing is sent to a server.

- Data does **not** sync automatically between devices. Use **Export JSON** and **Import JSON** in Settings to move or back up your records.
- **Never upload your JSON backup files** to a public repository.
- On iOS (Safari), opening the app from the Home Screen uses separate storage from a regular Safari tab.
- Clearing browser data or removing the Home Screen app may delete your records, so back up regularly.

## Limitations

- Offline use is not guaranteed yet because there is no service worker.
- No multiple accounts, recurring transactions, login, or cloud sync.

## Balance Formula

`Available Balance = income - expenses - savings allocations - active loans`

## Project Structure

- `index.html`: the complete application (markup, styles, `StorageRepo` data layer, and UI logic).
- `spec.md`: features, business rules, and data schema.
- `DESIGN.md`: visual design and layout guide.
- `README.md`: this file.
