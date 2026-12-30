# spec.md: Personal Savings Book Web App

## 1. Goals & Problem

A personal savings book in Indonesian Rupiah for recording income, expenses, savings allocations, a weekly budget limit, and receivables (money lent to others), all in a single `index.html` file.
Main problems solved: never forgetting who still owes money, keeping weekly spending under control, and separating money that is truly free to spend from money locked in savings or still held by others.

## 2. Version 1 Scope & Constraints

**In Scope:**

* A single `index.html` file (HTML5, CSS3, Vanilla JS) with no framework, backend, build tool, or external library.
* Runs on mobile browsers (including iOS Safari / Add to Home Screen after hosting on GitHub Pages) and on laptops. Opening the local file works offline; offline use of the hosted page is not guaranteed because there is no service worker.
* One total balance (`Available Balance`), initially stored in `localStorage` through a single async-ready data layer (`StorageRepo`) so it can later move to a database such as Supabase without reworking the UI.
* Starts empty, with no sample transactions, goals, or loans.
* Light and dark modes through CSS variables, mobile-first, minimum 44px touch targets.
* **UI language:** all text in the app (menus, buttons, labels, validation messages, empty states, default categories, toasts, and CSV headers) **must be natural English**, while currency stays **Rupiah (IDR)** using `Intl.NumberFormat('id-ID')`.

**Non-Goals (v1):**

* Multiple wallets or accounts and transfers between them.
* The user's own debts to others (receivables only).
* Per-category budget limits.
* Automatic recurring transactions.
* Multiple currencies.
* CSV import.
* Login, cloud sync, and backend.
* Automatic sample or demo data.
* A multi-file PWA split (`manifest.json` and `sw.js`).

**Anti-Goals (counts as failure even if it runs):**

* Money allocated to savings or lent to others is counted as spending in the monthly chart or weekly budget.
* Marking a loan paid (or unpaid) throws off the balance or creates a duplicate transaction row.
* A freshly ticked loan disappears immediately or is locked permanently, making a mistaken tick hard to undo.
* UI code reads or writes `localStorage`, or calls `JSON.parse`, outside `StorageRepo`.
* A corrupted JSON backup overwrites or deletes healthy existing data.

## 3. Chosen Technical Approach

1. **A separate `debts` collection instead of merging into `transactions`:**
   Changing paid status only updates `isLunas` and `tanggalLunas`, then the balance is recalculated from the formula. This avoids duplicated rows or a stuck balance when a mistaken tick is reverted.
2. **A single `index.html` instead of a multi-file PWA:**
   One file is easier to run, back up, and maintain through a Claude chat without files drifting out of sync. It can still be added to an iPhone 17 Home Screen after hosting on GitHub Pages, keeping it apart from Safari's 7-day storage cleanup.

## 4. Formulas & Business Rules

Field names and enum values are in Indonesian because the code and saved data use them.

* **Available Balance:** `totalPemasukan - totalPengeluaran - totalAlokasi - piutangAktif`
  * `totalPemasukan` (total income): sum of transactions with `jenis === "pemasukan"`.
  * `totalPengeluaran` (total expenses): sum of transactions with `jenis === "pengeluaran"`.
  * `totalAlokasi` (total allocations): sum of transactions with `jenis === "alokasi_tabungan"`.
  * `piutangAktif` (active loans): sum of `debts` entries with `isLunas === false`.
  * The balance may be negative (still allow saving if the starting balance has not been recorded, and show a red indicator).
* **Locked Savings:** equals `totalAlokasi`.
* **Loan paid status:**
  * `isLunas` is never locked and can be toggled freely (`true` / `false`).
  * When ticked as paid, `tanggalLunas` is set to today's local calendar date; when unticked, it is cleared (`null`).
  * `Undo` on the toast restores the exact previous `isLunas` and `tanggalLunas` (keeping the old paid date after a mistaken untick).
* **Weekly Budget:** one total spending limit for the current week (Monday 00:00 to Sunday 23:59 local time). Only `jenis === "pengeluaran"` counts.
  * Safe: below 80%.
  * Warning: 80% to 100%.
  * Over budget: above 100%.
  * If `budgetMingguan` is `null`, show a `Set weekly budget` prompt.
* **Savings allocations & goals:**
  * A goal's progress is the sum of `alokasi_tabungan` transactions with a matching `targetId`.
  * Editing or deleting an allocation immediately updates Available Balance and goal progress.
  * A goal cannot be deleted while any allocation still refers to it (ask the user to delete or move those allocations first).
* **Categories:**
  * Start with minimal English default categories so the user can record right away (these are not sample transactions):
    * Expense (`pengeluaran`): Food & Drink, Transport, Essentials, Entertainment, Others.
    * Income (`pemasukan`): Allowance, Salary, Others.
  * The user can add, rename, and delete categories.
  * A category in use cannot be deleted (show a clear refusal message).
* **Dates & amounts:**
  * `tanggal` and `tanggalLunas` are local calendar date strings `YYYY-MM-DD` (avoid `toISOString().slice(0, 10)` so dates do not shift in WIB/UTC+7).
  * `createdAt`, `updatedAt`, and `exportedAt` use ISO 8601 UTC (`toISOString()`).
  * All Rupiah amounts are stored as positive integers (`> 0`) and displayed with `Intl.NumberFormat('id-ID')`.
  * IDs are UUIDs from `crypto.randomUUID()` with a UUID v4 fallback.

## 5. Data Schema (`localStorage` key: `buku_tabungan_data`)

```
{
  "schemaVersion": 1,
  "exportedAt": "2026-12-28T07:30:00.000Z",
  "categories": [
    { "id": "uuid", "nama": "Food & Drink", "jenis": "pengeluaran", "createdAt": "iso-string" }
  ],
  "targets": [
    { "id": "uuid", "nama": "Emergency Fund", "nominalTarget": 5000000, "createdAt": "iso-string", "updatedAt": "iso-string" }
  ],
  "transactions": [
    {
      "id": "uuid",
      "jenis": "pemasukan | pengeluaran | alokasi_tabungan",
      "nominal": 50000,
      "kategoriId": "uuid-or-null-for-allocations",
      "targetId": "uuid-or-null-if-not-an-allocation",
      "tanggal": "YYYY-MM-DD",
      "catatan": "optional",
      "createdAt": "iso-string",
      "updatedAt": "iso-string"
    }
  ],
  "debts": [
    {
      "id": "uuid",
      "nama": "Borrower Name",
      "nominal": 100000,
      "barang": "Debt or item description",
      "tanggal": "YYYY-MM-DD",
      "isLunas": false,
      "tanggalLunas": null,
      "createdAt": "iso-string",
      "updatedAt": "iso-string"
    }
  ],
  "settings": { "budgetMingguan": null, "tema": "light", "lastBackupAt": null }
}
```

`exportedAt` is only included in exported JSON files. `lastBackupAt` (ISO 8601 UTC or `null`) is optional; older data without it stays valid with no migration.

## 6. Data Layer Contract (`StorageRepo`)

All `localStorage` reads and writes must go through one `StorageRepo` object that returns Promises (`async/await` ready):

* `init()` and automatic migration based on `schemaVersion`.
* Transactions: `ambilTransaksi()`, `tambahTransaksi(data)`, `ubahTransaksi(id, data)`, `hapusTransaksi(id)`.
* Categories: `ambilKategori()`, `tambahKategori(data)`, `ubahKategori(id, data)`, `hapusKategori(id)`.
* Goals: `ambilTarget()`, `tambahTarget(data)`, `ubahTarget(id, data)`, `hapusTarget(id)`.
* Loans: `ambilPiutang()`, `tambahPiutang(data)`, `ubahPiutang(id, data)`, `toggleLunasPiutang(id)`, `hapusPiutang(id)`.
* Settings: `ambilPengaturan()`, `simpanPengaturan(data)`.
* Utilities: `exportJSON()`, `importJSONMerge(obj)`, `hapusSemuaData()`, `ambilDataMentah()` (to rescue damaged data).

Validation is required both in the UI forms and inside `StorageRepo`.

## 7. Screens & Behaviour

1. **Home (dashboard):**
   * Backup reminder when there is data and no JSON backup yet, or the last one is 7 or more days old (`Back up now` button). The date is recorded when the download starts.
   * The 5 most recent transactions with a `See all` link.
   * On phones, hold the `+` button to open `Add transaction`, `Add goal`, `Add loan`.
   * Main figure: `Available Balance`.
   * Small companion figures: `Locked Savings` and `Active Loans`.
   * Current month summary: `Income this month` and `Expenses this month`.
   * `Weekly Budget` card: amount used, limit, remaining or excess, progress bar, and colour indicator.
   * Two charts without external libraries (SVG or Canvas): monthly income vs expenses (last 6 months) and spending share per category for a chosen month.
   * Clear empty states when there are no transactions or expenses.
2. **Transactions:**
   * Add and edit form for `Income`, `Expense`, and `Savings Allocation` (the form switches between `kategoriId` and `targetId`).
   * Filters: month (`YYYY-MM` or `All`), type, category, and text search (`catatan` or category name).
   * Default order: newest `tanggal`, then newest `createdAt`.
   * Edit and delete buttons (delete asks for confirmation).
3. **Savings Goals:**
   * Create, read, update, delete goals (name, target amount).
   * Show saved amount, remaining, percentage, and an `Allocate Funds` shortcut that opens an `alokasi_tabungan` form with the goal selected.
4. **Loans (receivables):**
   * Create, read, update, delete loan records (`nama`, `nominal`, `barang`, `tanggal`).
   * Filters: `Active`, `Paid`, `All`.
   * Reversible paid checkbox (can be unticked at any time):
     * Ticking in `Active` sets `isLunas` to `true`, sets `tanggalLunas` to today, and updates `Available Balance` at once, but **the item does not disappear**. It stays in place (temporary in-memory UI state, not saved) struck through with a `Marked as paid` label.
     * Unticking in `Paid` behaves the same, with a `Marked as unpaid` label.
     * The list is tidied when the user presses `Clean up list`, switches filter or tab, or reloads.
     * Every status change shows a toast (about 6 seconds) with **Undo**, which restores the previous `isLunas` and `tanggalLunas` (via `ubahPiutang`) and removes the item from the temporary state.
     * In `All`, the item stays in the list and its status updates directly.
5. **Settings & Data:**
   * Change `budgetMingguan` (or leave it empty to turn it off).
   * Manage custom income and expense categories.
   * Theme: `Light` (default), `Dark`, `System`.
   * If saved data is damaged, show a recovery screen with `Download saved data` and `Delete all data`.
   * **Export JSON:** download all data with `schemaVersion` and `exportedAt`.
   * **Import JSON (merge):** validate structure, `schemaVersion`, data types, integer amounts `> 0`, date formats, and `kategoriId`/`targetId` references. If anything is invalid, reject the whole file and change nothing. If valid, merge in order (`categories`, `targets`, `transactions`, `debts`), skipping existing IDs. Use the file's `settings.budgetMingguan` only if the current value is `null`. Show how many items were added and skipped.
   * **Export CSV:** separate buttons for Transactions and Loans. Include a UTF-8 BOM for Excel, and prefix text cells starting with `=`, `+`, `-`, or `@` with `'` (formula injection protection).
   * **Delete All Data:** two-step confirmation. Afterwards, restore the default categories.

## 8. Left to the Builder

* Exact light and dark palettes (readable contrast, consistent via CSS variables).
* Detailed navigation layout (bottom bar on phones, sidebar or top bar on laptops).
* Chart style, as long as it is responsive and not clipped at 360px.
* Wording of validation messages and empty states in natural English.

## 9. Staged Build Plan

1. **Stage 1 (Foundation & Transactions):** `index.html` structure, light and dark CSS variables, responsive navigation, full `StorageRepo` with schema migration and default categories, basic transaction CRUD, and a dashboard with the balance.
2. **Stage 2 (Goals, Budget, Loans):** Savings Goals tab and `alokasi_tabungan` type, Weekly Budget card, and Loans tab with reversible checklist, `Clean up list`, and `Undo`, connected to the balance formula.
3. **Stage 3 (Filters & Charts):** transaction filters and two SVG/Canvas charts.
4. **Stage 4 (Backup, Reset & Audit):** JSON export/import with strict validation, CSV export, two-step Delete All Data, XSS check, 44px targets, and iOS Safari polish.

Each stage must produce a complete, runnable `index.html` without breaking earlier schema or features.

## 10. Acceptance Criteria

* All UI text is consistent English.
* On first open, transactions, goals, and loans are empty, and all empty-state buttons work.
* Add income Rp100,000, expense Rp20,000, allocation Rp30,000, and loan Rp25,000: Available Balance shows Rp25,000, Locked Savings Rp30,000, Active Loans Rp25,000.
* Mark the Rp25,000 loan paid: Available Balance becomes Rp50,000, monthly chart and weekly budget unchanged. Untick it: back to Rp25,000.
* In `Active`, a ticked loan stays visible (struck through, `Marked as paid`), can be unticked, `Undo` restores status and `tanggalLunas`, and it moves to `Paid` only after `Clean up list`, a filter or tab switch, or reload.
* In `Paid`, a loan can be unticked at any time and stays visible (`Marked as unpaid`) until tidied; `Undo` restores the old `tanggalLunas`.
* An expense on Sunday 23:00 counts in this week's budget; Monday 00:01 starts a new week.
* A corrupted JSON import is rejected with an error and existing data is untouched.
* Importing the same JSON twice creates no duplicates.
* No `localStorage` or `JSON.parse` calls outside `StorageRepo`.
