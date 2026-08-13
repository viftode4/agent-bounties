# PR 934 exact-head review

- Reviewed repository: `NSPG13/agent-bounties`
- Pull request: 934
- Exact detached head: `dcbf58772640a0f377133d106103fe1b469d7925`
- Review date: 2026-08-13
- Verdict: **REQUEST CHANGES**

## Blocking defect

### Existing databases never receive `authorized_signer`

`migrations/0021_durable_recovery_attempts.sql:11` adds `authorized_signer` only inside
`CREATE TABLE IF NOT EXISTS recovery_attempts`. Migration 0021 already exists in this PR's
parent and earlier commits. The application migrator replays every SQL file, but
`crates/db/src/lib.rs:987-1017` executes the unchanged migration sequence without a migration
ledger or an `ALTER TABLE`. PostgreSQL therefore skips the table definition for a database
that previously ran 0021. Head code then selects, inserts, and decodes `authorized_signer`
(`crates/db/src/lib.rs:3164-3176`, `7374`), which fails because the column is absent.

Reproduction on isolated PostgreSQL 16:

```text
$ git show HEAD^:migrations/0021_durable_recovery_attempts.sql > /tmp/pr934-0021-parent.sql
$ sudo -u postgres createdb pr934_upgrade_20260813
$ sudo -u postgres psql -v ON_ERROR_STOP=1 -d pr934_upgrade_20260813 -f /tmp/pr934-0021-parent.sql
CREATE TABLE
CREATE INDEX
CREATE INDEX
COMMENT
$ sudo -u postgres psql -v ON_ERROR_STOP=1 -d pr934_upgrade_20260813 -f /tmp/pr934-0021-head.sql
NOTICE: relation "recovery_attempts" already exists, skipping
CREATE TABLE
NOTICE: relation "idx_recovery_attempts_nonce" already exists, skipping
CREATE INDEX
NOTICE: relation "idx_recovery_attempts_signed_hash" already exists, skipping
CREATE INDEX
COMMENT
$ sudo -u postgres psql -At -d pr934_upgrade_20260813 \
    -c "SELECT authorized_signer FROM recovery_attempts LIMIT 1"
ERROR: column "authorized_signer" does not exist
```

Fix with a new append-only migration (for example 0022) that adds and backfills the column,
sets it `NOT NULL`, and adds the fixed-address constraint. Add an upgrade fixture that applies
the parent migrations first and then runs the head migrator. Do not rely on modifying the
already-shipped `CREATE TABLE IF NOT EXISTS` statement.

## Focused evidence

Toolchain:

```text
$ rustc +1.97.1 --version
rustc 1.97.1 (8bab26f4f 2026-07-14)
```

API signer/envelope binding:

```text
$ cargo +1.97.1 test -p api durable_recovery -- --nocapture
running 2 tests
test tests::durable_recovery_tuple_rejects_every_mutable_money_binding ... ok
test tests::durable_recovery_authorized_signer_is_independent_and_envelope_bound ... ok
test result: ok. 2 passed; 0 failed; 136 filtered out
```

The binding validates the stored transaction hash and decoded signer, chain ID, nonce, target,
zero value, and calldata. The signer is separately stored and checked against the public fixed
pin `0xc49e5374f0072abc0b4c134b2fd413d87aa6354a`, even though this one tuple intentionally uses
the same address as the solver. Mutations of every decoded field are rejected.

Fixed-block and pending-nonce transport:

```text
$ cargo +1.97.1 test -p chain-base \
    recovery_preflight_transport_pins_one_block_and_pending_nonce -- --nocapture
running 1 test
test tests::recovery_preflight_transport_pins_one_block_and_pending_nonce ... ok
test result: ok. 1 passed; 0 failed; 79 filtered out
```

The fixture confirms code/state/latest-nonce reads use one fixed block and the separate pending
nonce read uses `pending`. The API repeats the complete observation after the lease reservation
and before committing broadcast authority.

Fresh PostgreSQL 16 concurrent fixture:

```text
$ AGENT_BOUNTIES_TEST_DATABASE_URL=postgresql://... \
    cargo +1.97.1 test -p db \
    durable_recovery_attempt_is_exactly_once_and_replay_bound -- --ignored --nocapture
running 1 test
test tests::durable_recovery_attempt_is_exactly_once_and_replay_bound ... ok
test result: ok. 1 passed; 0 failed; 34 filtered out
```

This clean-schema test confirms concurrent reservations converge on one row and exactly one
caller crosses the durable broadcast boundary. It does not exercise an upgrade from the parent
schema and therefore does not detect the blocker above.

Migration manifest and static migration test:

```text
$ python3 scripts/check-migration-history.py
migration_history=ok files=21
$ cargo +1.97.1 test -p db \
    durable_recovery_migration_is_separate_and_hash_before_broadcast -- --nocapture
test tests::durable_recovery_migration_is_separate_and_hash_before_broadcast ... ok
test result: ok. 1 passed; 0 failed; 34 filtered out
```

The checksum manifest matches the modified file, but that only proves internal manifest
consistency; it does not make an edited historical migration upgrade-safe.

## Adversarial flow inspection

- Existing-attempt replay occurs before live-chain checks and returns `stored_zero_resend` only
  after matching all immutable request fields, the stored signed bytes, their decoded hash, the
  persisted/pinned signer, chain, nonce, target, zero value, and calldata. Changed live state
  cannot cause a resend.
- Missing or blank signer/calldata configuration is mapped to 503. A signer different from the
  public fixed pin is also rejected before reservation.
- The full preflight is repeated after lease reservation. State or pending-nonce drift fails
  closed before `mark_recovery_broadcast_started`.
- Broadcast authority is durably committed before the sole raw RPC call. Transport failure is
  treated as ambiguous and returns the stored hash with zero-resend semantics.
- An RPC-returned hash differing from the decoded/stored envelope hash is rejected.
- Reconciliation requires a matching successful receipt, exact contract/event/bounty/round/
  refund/solver fields, fixed-block poststate, zero active bond, and the exact solver balance
  delta. Receipt/hash/status/event/poststate mismatches cannot confirm the attempt.
- No deployment, invocation, signing, live RPC broadcast, or production mutation was performed.

The runtime invariants at this exact head are otherwise coherent, but the missing append-only
upgrade makes the change unsafe for an already-migrated durable database.
