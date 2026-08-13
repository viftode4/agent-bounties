# PR 934 exact-head re-review

- Repository: `NSPG13/agent-bounties`
- Pull request: 934
- Exact detached head: `2480a0edea5149d13dfe0708f019f79f9b2f884f`
- Review date: 2026-08-13
- Verdict: **APPROVE**

## Resolved upgrade blocker

The previous `dcbf587` review requested changes because it edited shipped migration 0021
inside `CREATE TABLE IF NOT EXISTS`. This head restores 0021 byte-for-byte to the shipped
version and adds forward-only migration 0022.

```text
$ sha256sum migrations/0021_durable_recovery_attempts.sql
7a0f1f218e474285ea5b233bd8b12424bac74c1b1d11e5aedf325e5569977082  migrations/0021_durable_recovery_attempts.sql
$ git show 1416141:migrations/0021_durable_recovery_attempts.sql | sha256sum
7a0f1f218e474285ea5b233bd8b12424bac74c1b1d11e5aedf325e5569977082  -
$ cmp -s migrations/0021_durable_recovery_attempts.sql \
    <(git show 1416141:migrations/0021_durable_recovery_attempts.sql)
$ echo $?
0
```

`0022_recovery_authorized_signer.sql` performs, in order: `ADD COLUMN IF NOT EXISTS`,
backfill of nulls to public signer `0xc49e5374f0072abc0b4c134b2fd413d87aa6354a`,
`SET NOT NULL`, and a named fixed-address check constraint. The migrator includes 0022 after
0021 and uses `sqlx::raw_sql`, which correctly executes immutable 0021 despite its semicolon
inside the table comment.

## Isolated PostgreSQL 16 upgrade evidence

The repository fixture explicitly applies shipped 0021, proves the signer column absent, runs
the complete head migrator, proves the signer column present and non-null, exercises active and
forged lease rollback, then runs concurrent reservation and broadcast-boundary calls.

```text
$ AGENT_BOUNTIES_TEST_DATABASE_URL=postgresql://... \
    cargo +1.97.1 test -p db \
    durable_recovery_attempt_is_exactly_once_and_replay_bound -- --ignored --nocapture
running 1 test
test tests::durable_recovery_attempt_is_exactly_once_and_replay_bound ... ok
test result: ok. 1 passed; 0 failed; 34 filtered out
```

The two concurrent reservations converged on one durable row; the two concurrent
`mark_recovery_broadcast_started` calls produced exactly one `Some`, so only one caller
received broadcast authority.

I separately seeded a valid row under immutable 0021 before applying 0022:

```text
$ sudo -u postgres psql -v ON_ERROR_STOP=1 -d pr934_seeded_upgrade_20260813 \
    -f /tmp/pr934-head-0022.sql
ALTER TABLE
UPDATE 1
ALTER TABLE
ALTER TABLE
ALTER TABLE
$ sudo -u postgres psql -At -d pr934_seeded_upgrade_20260813 -c \
    "SELECT authorized_signer FROM recovery_attempts; ..."
0xc49e5374f0072abc0b4c134b2fd413d87aa6354a
NO
recovery_attempts_authorized_signer_pin|CHECK ((lower(authorized_signer) =
'0xc49e5374f0072abc0b4c134b2fd413d87aa6354a'::text))
$ sudo -u postgres psql ... -c \
    "UPDATE recovery_attempts SET authorized_signer='0x0000000000000000000000000000000000000001'"
ERROR: new row for relation "recovery_attempts" violates check constraint
"recovery_attempts_authorized_signer_pin"
```

This directly verifies backfill, non-nullability, and pin enforcement on an existing row.

## Rust 1.97.1 and repository gates

```text
$ rustc +1.97.1 --version
rustc 1.97.1 (8bab26f4f 2026-07-14)
$ python3 scripts/check-migration-history.py
migration_history=ok files=22
$ cargo +1.97.1 test -p api durable_recovery -- --nocapture
test result: ok. 2 passed; 0 failed; 136 filtered out
$ cargo +1.97.1 test -p chain-base \
    recovery_preflight_transport_pins_one_block_and_pending_nonce -- --nocapture
test result: ok. 1 passed; 0 failed; 79 filtered out
$ cargo +1.97.1 test -p db \
    durable_recovery_migration_is_separate_and_hash_before_broadcast -- --nocapture
test result: ok. 1 passed; 0 failed; 34 filtered out
$ git diff --check HEAD^ HEAD
$ git diff --check origin/main...HEAD
```

Both diff checks returned no output and exit status 0. PR head identity was independently
confirmed by fetch and GitHub as `2480a0edea5149d13dfe0708f019f79f9b2f884f`.

## Full-diff safety inspection

- The authorized signer remains independently persisted and checked against the public C49e
  pin, even though this fixed tuple intentionally uses the same address as the solver.
- Signed replay is bound to stored raw bytes plus decoded transaction hash, signer, chain 8453,
  nonce 41, destination, zero value, and calldata. Envelope mutations fail closed.
- Existing durable state returns zero-resend without consulting changed live state.
- Initial and post-lease preflights pin code/state reads to one block and separately read pending
  nonce. Drift prevents broadcast authority.
- The database commits the broadcast boundary before the sole raw RPC call. Transport ambiguity
  remains stored and replay cannot resend. RPC-returned hash mismatch is rejected.
- Reconciliation requires matching successful receipt, exact event identity and fields, fixed-
  block poststate, zero bond, and exact solver balance delta; mismatches cannot confirm.
- Migration 0022 is idempotent for the intended fixed table and fails closed if a pre-existing
  non-null signer violates the public pin.
- Changing migration execution from manual semicolon splitting to `sqlx::raw_sql` fixes the
  immutable 0021 comment case. A full clean migration run succeeded in the PG16 fixture; no
  unrelated migration or runtime behavior changed in the repair commit.

No merge, deployment, invocation, signing, live broadcast, or production mutation was
performed. Approval is source-level for this exact SHA only; settlement remains locked behind
normal review/checks, exact-main merge, deployment, and revision parity.
