



EMI Ledger
A local-first personal loan repayment tracker. The complete application is contained in index.html. No packages, build process, backend, external fonts or API keys are required.

Features
Dashboard and Manage EMIs views, with hash navigation.
Monthly repayment schedules, historical paid instalments, different final EMI amounts, individual and bulk payment recording, undo, overdue detection and loan editing.
Outstanding scheduled repayments, current-month scheduled and unpaid totals, historical payments, projected payoff date, SVG projection and monthly unpaid obligation charts.
Versioned localStorage, JSON backup export/import with merge or replace, conflict choices, CSV reporting, native sharing when supported.
Run locally
Open index.html in a modern browser. Browser policies for file: URL storage vary. For a consistent origin, optionally serve the directory using python -m http.server 8000 and open http://localhost:8000/. Use the same origin and browser profile to access existing records. The optional server is only a static file server, not an application backend.

Deploy on GitHub Pages
Create a GitHub repository named emi-ledger.
Upload index.html and README.md to the root of the main branch.
Open repository Settings > Pages. Select Deploy from a branch, then main and / (root), and save.
Open the URL GitHub Pages provides. Each browser profile stores its own data.
Storage and backups
The key emi-ledger.v1 stores schema version, revision, loan schedules, preferences and activity. Monetary values are integer paise. A successful storage write is required before a mutation is committed in memory. Stale dialog edits are detected when storage changes across tabs; simultaneous cross-tab writes are not transactionally locked.

Use Data & backup > Export JSON backup to create a portable file. On another browser or profile, use Import JSON backup and select Merge or Replace. Resolve conflicts using the provided choices; conflicting loans are replaced as complete records, not merged instalment by instalment. CSV is intended for reporting only. Native share and clipboard support depend on browser capabilities and permissions.

Backups and browser storage are not encrypted by this app. Anyone with access to the same browser profile may access the data. There is no automatic device synchronization. Browser data clearing, private browsing, storage failures or a changed website origin may affect access to records. Export backups regularly. Do not share sensitive backups with untrusted recipients. The app makes no external network requests during normal use; offline reopening of a hosted page is not guaranteed.

Financial assumptions
Outstanding repayments equal the sum of unpaid scheduled instalments, not outstanding principal or foreclosure amount.
Original principal and interest rate are informational. No amortization, lender fees, interest-saving estimates or bank integration are provided.
Monthly dates retain the first due-day anchor, clamping to the last day of shorter months.
Previously paid instalments are marked paid without invented actual dates.
Debt-free date uses the last unpaid due date on or after today, assuming overdue payments are settled. The projection assumes overdue amounts are settled before future payments and all other payments occur on schedule.
Monthly chart shows unpaid instalments by due month, including overdue instalments scheduled this month; earlier overdue obligations are shown separately.
Structural edits preserve paid records; first due date cannot change once any payment is recorded. Undoing a paid historical instalment after a structural edit restores the currently applicable scheduled amount.
Positive INR amounts, up to 600 instalments per loan and 200 loans are supported, subject to browser quota and validation limits. Backups over 4.5 MB are rejected.
Verification
JavaScript syntax check passed. Seventeen isolated Node.js domain checks passed: empty-state arithmetic, historical loan totals, paid/undo arithmetic, overlapping obligations, month-end/leap-year calculations, overdue/due-today status, completed status, JSON schema roundtrip, invalid schema/amount/date/duplicate IDs, duplicate merge, different final EMI, HTML escaping and currency precision.

The execution environment blocked Chromium navigation to local files, localhost and a synthetic test origin. Consequently the end-to-end UI, browser restart persistence, download/import UI round-trip, cross-tab/profile behavior, storage failure UI, native sharing, full keyboard flow, responsive overflow and visual inspection were not verified. GitHub reference access also failed in the execution environment. This release should be treated as an implementation candidate, not a fully verified production release.

Manual acceptance checks
Open with empty storage and check that no demo loans are inserted.
Add a ₹10,000 loan with 24 instalments and 8 previously paid. Verify ₹240,000 scheduled, ₹80,000 repaid, ₹160,000 outstanding and 16 remaining.
Record one instalment; verify ₹90,000 paid, ₹150,000 outstanding and 15 remaining. Undo and verify the original totals.
Add a ₹5,000 × 12 loan with no payments; combined outstanding should be ₹220,000. Check overlapping monthly schedules.
Test January 31, leap-year February, due-today, overdue, completed loans and a ₹10,000 × 3 loan with a ₹5,000 final instalment (₹25,000 total).
Refresh, close and reopen the browser. Export a backup, import in a separate profile, compare records, then import again to check duplicate handling.
Try invalid JSON, unsupported versions, negative amounts, invalid dates and duplicate identifiers. Check that existing records are unchanged. Enter HTML-like text and verify it is inert.
Test storage denial/quota failure, conflicting tab edits, CSV export, clipboard and native file sharing.
Inspect both views at 360, 390, 768, 1024, 1440 and 1920 px. Check keyboard navigation, dialog dismissal, payment recording and undo, export and focus restoration.



