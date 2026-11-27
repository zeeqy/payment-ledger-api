# Demo video script (60 to 90 s)

**Hook (0:00 to 0:08)**
"If two taps on 'Pay' go through at once, someone loses real ringgit. This is an e-wallet ledger that can't
double-spend, even when I hit it with 100 transfers at the same moment."

## Shots

**1. Swagger UI (0:08 to 0:20)**
Screen: `docker compose --profile app up -d --build`, then http://localhost:8080/docs scrolling past auth, wallets,
topups, transfers, payments, refunds, reconciliation.
Say: "Java 25, Spring Boot 4 and Postgres 17. One command starts it. Every money movement is a double-entry journal
entry whose postings sum to zero."

**2. Idempotent top-up (0:20 to 0:35)**
Screen: register, open a wallet, send the same top-up of RM 50 (`amountSen: 5000`) twice with the same
`Idempotency-Key`. Show the second response header `Idempotent-Replayed: true`, same `entryId`, then `GET /wallets/me`
showing `balanceSen: 5000`.
Say: "A phone retries after a timeout. Same key, same response, and the money moves once: the balance is RM 50, not
RM 100."

**3. The concurrency proof (0:35 to 0:50)**
Screen: `ConcurrencyTest` in the IDE, then the README Proof table.
Say: "100 parallel RM 1.50 transfers from a RM 100 wallet: exactly 66 succeed, 34 get insufficient funds, the final
balance is RM 1.00. 100 opposing A-to-B and B-to-A transfers: no deadlocks, because rows are always locked in id order."

**4. The database guards itself (0:50 to 1:00)**
Screen: `V1__ledger_schema.sql` trigger `trg_entry_balanced` and the `CHECK` constraint, then `SchemaGuardsTest`.
Say: "Even raw SQL can't break the books. Postgres rejects unbalanced entries, overdrafts and any UPDATE or DELETE on
postings."

**5. Load test (1:00 to 1:15)**
Screen: k6 run inside Compose, then `load/RESULTS.md` table.
Say: "On one laptop it sustains 600 requests a second with transfer p95 at 69 ms and 0% errors, and saturates near
677. Payments are about twice as slow, 157 ms p95, because they all lock the same merchant row: the hot-account
problem, and DESIGN.md has the fixes."

**6. Tests and CI (1:15 to 1:22)**
Screen: `./mvnw verify` finishing with 61 tests green, then the green GitHub Actions badge.
Say: "61 tests on a real Postgres through Testcontainers, including a property test with 1,600 random operations."

**Closing (1:22 to 1:30)**
"The hard part of a wallet isn't the UI, it's making sure the money adds up. This one proves it does.
Code's at github.com/zeeqy/payment-ledger-api."
