# CounterDesk POS v4 Upgrade Preview

## Added in this preview
- Indian-style date display (DD/MM/YYYY) for transaction cards and CSV dates.
- Money Transfer automatic commission: ₹10 per ₹1,000 slab (`ceil(amount / 1000) * 10`). Examples: ₹1,000 => ₹10; ₹2,000 => ₹20; ₹2,001 => ₹30.
- Transfer principal and commission are stored separately in new transactions for report accounting.
- New Reports panel with daily, monthly, yearly and custom date range filters.
- Service income, transfer commission/principal, shop income, expenses, net profit/loss, cash received, transfer debit and net cash-flow totals.
- Service-wise income breakdown and income-vs-expense bars.
- Expense recording with category/date/note and delete controls.
- Report CSV export (Excel-compatible).
- Language selector listing English plus the 22 languages in the Eighth Schedule. In this preview, English, Hindi and Bengali have translated key interface labels; the remaining languages currently fall back to English. Full translations still need completion and review.
- IndexedDB upgrade to add a dedicated expenses store without deleting existing services/transactions/settings stores.

## Not yet completed
- Firebase/Google login and cloud backup/synchronization (requires a Firebase project, configuration and security rules).
- Credit/debit customer-account tracking (current transactions are cash billing; reports show shop income, expenses and transfer debit).
- Full 22-language translation coverage.
- Advanced trend graphs and an actual `.xlsx` workbook export (CSV is Excel-compatible).

## Safety
This is a development preview. Keep your live app unchanged until you test this copy. Back up/export existing transactions before upgrading. Database stores are preserved by the IndexedDB version upgrade, but test with a backup first.
