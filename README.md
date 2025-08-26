# interbank-settlement-demo

An educational demo project that simulates **interbank transfers and settlement** across multiple banks using a central clearing house.  
The goal is to illustrate how real financial infrastructure (RTGS/clearing/ledger systems) works under the hood.

## Features
- Multiple banks with customer accounts, balances, and double-entry ledger
- Holds & pending debits to prevent double-spend
- Interbank transfer flow via a central clearing house
- Settlement accounts for each bank at the clearing house
- Reconciliation: banks tie out their ledgers with the clearing balances
- Failure scenarios: nacks, returns, retries, reversals
- Append-only ledger for auditability
 
## Architecture

- **Bank Service**: manages accounts, holds, ledger, payments
- **Clearing House**: routes and settles interbank messages
- **Reconciler**: ensures balances match across banks and clearing
- **APIs**: initiate transfers, inspect ledger, trigger reconciliation

## Tech Stack
- **Go** — services and business logic
- **PostgreSQL** — accounts, holds, ledgers, clearing
- **Kafka / Redis Streams** (optional) — for payment events
- **Docker Compose** — spin up multiple banks + clearing locally

## Example Flow
1. Bank A user sends money to Bank B user.  
2. Bank A creates a **hold** on sender account and submits to clearing.  
3. Clearing debits Bank A’s settlement account and credits Bank B’s.  
4. Bank B applies credit to recipient’s account.  
5. If clearing rejects, Bank A **releases the hold** (refunds availability).

---

 **Disclaimer**  
This is a learning demo, **not production banking software**.  
Do not use it to manage real money.

