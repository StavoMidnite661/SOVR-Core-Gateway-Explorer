# ACCOUNTING SYSTEM BREAKDOWN — SOVR CORE GATEWAY

WHAT IT IS:
Double-entry ledger enforcing GAAP algebraic balance (Debits - Credits = 0).
Accounts use minor-unit balances (e.g., cents for USD, SVT units).
Every transaction is cryptographically sealed via SHA-256 (hash + prevHash chain).

WHAT IT DOES:
- Tracks 5 account kinds: asset, escrow, liability, revenue, equity
- Stores balances in minor units to avoid floating-point errors
- Creates LedgerEntry pairs (debit account + credit account) per transaction
- Updates account balances atomically when posted (pending -> posted promotion)
- Generates audit trail via block chain (merkle root, height, seal time)
- Supports rails: stripe, ach, fednow, onchain, internal, svt

HOW IT ROUTES:
- Client form (ManualTransactionForm) selects debit/credit accounts, rail, denomination, memo, origin app
- POST /api/transactions validates accounts exist and amounts > 0
- Server creates Transaction with 2 LedgerEntries (debitMinor / creditMinor)
- Updates account balances: debit account +amount, credit account -amount
- Computes hash: sha256(id + rail + amountMinor + denomination + prevHash)
- Pushes to transactions array (max 80 retained)

EVENTS:
- 1400ms loop: generates random transactions, updates volume series, promotes pending to posted (25% chance), updates app health/session data, creates notifications
- 3500ms loop: creates new timeline events from random transactions, updates ingestion rates, triggers anomaly events, updates pulse count
- Auto-seal: 12% chance per loop to seal new block in chain

COMMANDS:
- npm run server (express backend)
- POST /api/transactions (manual post)
- POST /api/apps/register (new integration)
- GET /api/observability (monitor apps/geo/routes)
- POST /api/anomalies/trigger / dismiss
- PUT /api/apps/:id, DELETE /api/apps/:id (manage connections)
- npm test (Playwright spec)
