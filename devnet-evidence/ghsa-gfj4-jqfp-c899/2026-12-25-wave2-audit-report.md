# Wave 2 Deep At-Scale Audit Report — `kaspanet/rusty-kaspa`

- **Date / Timezone:** 2026-12-25 (Europe/Brussels local time)
- **Runner:** Grok Bot on Linux x86_64 (`Linux 6.12.115+ x86_64 GNU/Linux`)
- **Target Commits:**
  - `origin/master` / `v2.3.0`: `2607c4629fe3eddad4e957247c6955358fc96e04`
  - `v2.3.0-tn14.1`: `e14645cb9ff99d0d01ad10f3ac5833a7791ee2ff`
- **GitHub Write Policy:** Strictly read-only. Zero issues, PR comments, commits, or GHSAs posted.
- **Privacy Notice:** Finding **W2-1** is classified as **Private GHSA / private supplement to `GHSA-f7g8-7mq5-3hq4`** under `kaspanet/rusty-kaspa/SECURITY.md`. Keep strictly local and private until maintainers coordinate disclosure.

---

## Timeline (Europe/Brussels, second-accurate)

- `2026-12-25 15:13:34` — Initial disk & environment check (`/`: 119G free; `/workspace`: 52G free).
- `2026-12-25 15:13:45` — Cloned clean isolated repo to `<local>/wave2-rusty-kaspa-audit/rusty-kaspa` (`--reference` read-only) and fetched `origin/master` + tags.
- `2026-12-25 15:13:58` — Completed Phase 1 diff of `v2.3.0-tn14.1` (`e14645cb`) vs `v2.3.0` / `origin/master` (`2607c462`).
- `2026-12-25 15:14:00–15:22:06` — Completed Phase 2 code audit across P2P flows (`protocol/flows/src`, `protocol/p2p/src`), mempool & mining (`mining/src`), consensus (`consensus/src`), UTXO index (`indexes/utxoindex/src`), and RPC (`rpc/service/src`).
- `2026-12-25 15:22:06` — Ran git blame/log archaeology and GitHub issue/PR deduplication checks (`gh issue list`, `gh pr list`, `gh issue view 1212`).
- `2026-12-25 15:28:02` — Ran deterministic real-consensus integration tests (`TestConsensus` + `DEVNET_PARAMS` + real Schnorr signatures + real `MiningManager`) on unmodified `origin/master` (`2607c462`): **3/3 failed as expected, proving W2-1, W2-2, and W2-3**.
- `2026-12-25 15:29:03` — Applied standalone patches for W2-1, W2-2, and W2-3; re-ran `wave2_audit_repro`: **3/3 passed**.
- `2026-12-25 15:29:31–15:32:22` — Ran full `kaspa-mining` test suite (**53 passed; 0 failed**) and `kaspa-consensus` `transaction_validator` tests (**13 passed; 0 failed**); verified `git apply --check` for each patch individually and all 3 combined on clean `origin/master` (`2607c462`); restored checkout clean.

---

## Phase 1: `v2.3.0-tn14.1` (`e14645cb`) vs `v2.3.0` / `origin/master` (`2607c462`)

- `origin/master` and `v2.3.0` point to the exact same commit: `2607c4629fe3eddad4e957247c6955358fc96e04` (`chore: improve internal consistency (#1179)`).
- `v2.3.0-tn14.1` (`e14645cb9ff99d0d01ad10f3ac5833a7791ee2ff`) is **strictly 11 commits ahead** of `origin/master` (`0` commits behind; merge-base is `2607c462`), changing 259 files (+38,775 / -1,009 lines):
  1. `39d6584f` Testnet 14
  2. `bf27e4f2` Add post-quantum fork activation parameters
  3. `db206130` Add OpSphincsPlus and OpSigHash (#1199)
  4. `e5fdb3e5` Add an opcode for WOTS+C (#1201)
  5. `045eb46a` More accurate OpSphincs pricing (#1214)
  6. `ecc77c8b` QuHash 1 · Compute and validate QuHash commitments in the virtual processor (#1208)
  7. `b8461100` QuHash 2 · Persist the queue and upgrade consensus databases to v8 (#1209)
  8. `09e0976b` QuHash 2a · Commit the outpoint bucket in the event tag (#1210)
  9. `08c68625` QuHash 3 · Verify and resume pruning-point sync over P2P v12 (#1211)
  10. `2833a3dd` Add generic field tower and hash opcodes for covenant proof verification (#1207)
  11. `e14645cb` Add TN14 DNS seed, enable unsynced Stratum mining and bump version to v2.3.0-tn14-1 (#1217)
- **Non-PQ / non-QuHash core changes in `v2.3.0-tn14.1`:** Virtually none. Only a comment update in `mining/src/mempool/check_transaction_standard.rs`, plus TN14 DNS seed & unsynced Stratum bridge flag in `bridge/src/` (`#1217`). All core mempool, P2P relay, RPC, and consensus transaction validation paths on `v2.3.0-tn14.1` match `origin/master` (`2607c462`).

---

## Phase 2 & 3: Verified Findings on `origin/master` (`2607c462`)

### Finding W2-1 — Confirmed-UTXO On-Chain Spend + Orphan Unorphaning Stale-Entry Ghost Transaction Injection
- **Severity:** High
- **`SECURITY.md` Classification:** **Private GHSA** (or private supplement to `GHSA-f7g8-7mq5-3hq4`). Do **not** publish publicly until maintainers coordinate disclosure.
- **Deduplication Note (vs `#1212` and `GHSA-f7g8-7mq5-3hq4`):**
  - Public issue `#1212` reported `OrphanPool::remove_redeemers_of` being a no-op for `transaction_pool` parents after RBF/eviction, and its proposed fix only modifies `OrphanPool::update_orphans_after_transaction_removed`.
  - `GHSA-f7g8-7mq5-3hq4` (Wave 1 F2) reported self-RBF / ancestor-RBF ghost injection via `execute_replace_by_fee`.
  - **W2-1 is a distinct, more general root cause NOT fixed by `#1212`'s patch and requiring ZERO RBF (works under `RbfPolicy::Forbidden`):**
    1. Peer submits orphan `O` spending confirmed consensus UTXO `U0` (Input 0) and missing outpoint `M:0` (Input 1). Consensus populates `O.entries[0] = Some(U0_entry)`, returns `MissingTxOutpoints`, and `O` is stored in `orphan_pool` with `entries[0]` cached.
    2. Confirmed `U0` is spent on-chain in a mined block (normal tx `S`). `Mempool::handle_new_block_transactions` calls `remove_double_spends` (`mining/src/mempool/handle_new_block_transactions.rs:75-85`), which only checks `self.transaction_pool` and never `self.orphan_pool`.
    3. Later, `M` arrives (via P2P/RPC or block). `get_unorphaned_transactions_after_accepted_transaction` fills `O.entries[1]` and unorphans `O`.
    4. `MiningManager::validate_and_insert_unorphaned_transactions` (`mining/src/manager.rs:344-415`) passes `O` directly to `validate_mempool_transactions_in_parallel` **without clearing `O.entries`**.
    5. `populate_mempool_transaction_in_utxo_context` (`consensus/src/pipeline/virtual_processor/utxo_validation.rs:400-403`) skips UTXO lookup for already-populated `Some(entry)` inputs.
    6. `O` passes validation, enters `transaction_pool` + `ready_transactions` as an unmineable ghost transaction spending an already-spent confirmed UTXO, and is returned in `accepted` (broadcast to all P2P peers). Chaining `O -> O2 -> O3 -> O4 -> O5` hits the same `DEFAULT_MAXIMUM_BUILD_BLOCK_TEMPLATE_ATTEMPTS = 5` BBT exhaustion as `GHSA-f7g8-7mq5-3hq4`, without needing RBF.
- **Exact File:Line:**
  - `mining/src/manager.rs:355-360` (`validate_and_insert_unorphaned_transactions`)
  - `mining/src/mempool/handle_new_block_transactions.rs:75-85` (`remove_double_spends`)
- **Introducing Commits:** `a59214e4` (#226) / `56c19c99` (#499) / `4b842e52` (#103).
- **Direct Proof (`TestConsensus` + `DEVNET_PARAMS` + real Schnorr signatures + `MiningManager`):**
  - **Before patch (`15:28:02`):** `[W2-1 PROOF] after M inserted (U0 already spent on-chain, zero RBF): o_in_tx_pool=true o_in_accepted=true` (**FAILED**)
  - **After patch (`15:29:03`):** `[W2-1 PROOF] after M inserted (U0 already spent on-chain, zero RBF): o_in_tx_pool=false o_in_accepted=false` (**PASSED**)
- **Patch:** `<local>/wave2-rusty-kaspa-audit/patches/w2-1-orphan-stale-utxo-unorphan-repopulate.patch`

---

### Finding W2-2 — `check_sequence_lock` Signed-Cast Wraparound on `UNACCEPTED_DAA_SCORE` (`u64::MAX as i64 == -1`)
- **Severity:** Medium (mempool validation bypass / BBT churn)
- **`SECURITY.md` Classification:** **Public GitHub Issue** (no crash/panic, no invalid block, consensus rejects in BBT and removes tx + descendants cleanly).
- **Deduplication Check:** `gh issue list` and `gh pr list` confirmed 0 matching issues or PRs.
- **Root Cause:**
  - In `consensus/src/processes/transaction_validator/tx_validation_in_utxo_context.rs:136-159`, `check_sequence_lock` casts `entry.block_daa_score as i64` and computes `lock_daa_score = entry.block_daa_score as i64 + relative_lock - 1`.
  - For a mempool child spending an unconfirmed mempool parent, `entry.block_daa_score == UNACCEPTED_DAA_SCORE == u64::MAX`, which casts to `-1i64`.
  - Thus `lock_daa_score = relative_lock - 2`. Whenever `pov_daa_score > relative_lock - 2` (always true on mainnet/TN10/devnet for normal relative locks), any child transaction with an active relative sequence lock (`SEQUENCE_LOCK_TIME_DISABLED` unset, `relative_lock >= 1`) passes mempool validation, enters `transaction_pool`, and relays across P2P. Once the parent is mined at `D`, the child is promoted to `ready_transactions` and immediately fails `get_block_template` with `TxRuleError::SequenceLockConditionsAreNotMet`.
- **Exact File:Line:** `consensus/src/processes/transaction_validator/tx_validation_in_utxo_context.rs:136-159`
- **Introducing Commits:** `7699efce` (#41) / `df65a484` (#90).
- **Direct Proof (`TestConsensus` + `DEVNET_PARAMS` + real Schnorr signatures + `MiningManager`):**
  - **Before patch (`15:28:02`):** `[W2-2 PROOF] pov_daa_score=1010 relative_lock=50 insert_result=Ok(1)` (**FAILED**)
  - **After patch (`15:29:03`):** `[W2-2 PROOF] pov_daa_score=1010 relative_lock=50 insert_result=Err(MempoolError(RejectTxRule(SequenceLockConditionsAreNotMet)))` (**PASSED**)
- **Consensus Safety:** Mined blocks never have `UNACCEPTED_DAA_SCORE` in consensus UTXO views, so checking `if entry.block_daa_score == UNACCEPTED_DAA_SCORE { return relative_lock > 0; }` has zero consensus impact on mined blocks.
- **Patch:** `<local>/wave2-rusty-kaspa-audit/patches/w2-2-sequence-lock-unaccepted-daa-score.patch`

---

### Finding W2-3 — `feerate_stats` Divides by `Transaction::storage_mass()` Instead of Normalized 3D Mass (`f64::INFINITY` in `get_fee_estimate_experimental(verbose: true)`)
- **Severity:** Low / Medium (RPC estimator correctness bug)
- **`SECURITY.md` Classification:** **Public GitHub Issue** (non-security RPC/fee-estimator defect).
- **Deduplication Check:** `gh issue list` and `gh pr list` confirmed 0 matching issues or PRs.
- **Root Cause:**
  - In `mining/src/manager.rs:1107-1122`, `feerate_stats` (called by `get_realtime_feerate_estimations_verbose` / RPC `get_fee_estimate_experimental(verbose: true)`) still computes `fee as f64 / tx.storage_mass() as f64`.
  - After Toccata 3D mass (`compute_mass`, `transient_mass`, `storage_mass`) and PR `#1039` (`a9451167`, "Rename tx.mass -> tx.storage_mass"), ordinary transactions that do not increase UTXO storage pressure (consolidations, 1-in-1-out large transfers) have `tx.storage_mass() == 0`.
  - Dividing by `0.0` produces `f64::INFINITY` (or `NaN` if `fee == 0`) for `next_block_template_feerate_{min,median,max}`; even when `storage_mass > 0`, ignoring `compute_mass` and `transient_mass` inflates reported feerates.
- **Exact File:Line:** `mining/src/manager.rs:253` and `mining/src/manager.rs:1093-1125`
- **Introducing Commit:** `a9451167` (PR `#1039`, touched in `2a47b249` PR `#1138`).
- **Direct Proof (`TestConsensus` + `DEVNET_PARAMS` + real Schnorr signatures + `MiningManagerProxy`):**
  - **Before patch (`15:28:02`):** `[W2-3 PROOF] expected_feerate=307.881773 (norm_mass=1624) | got min=inf median=inf max=inf` (**FAILED**)
  - **After patch (`15:29:03`):** `[W2-3 PROOF] expected_feerate=307.881773 (norm_mass=1624) | got min=307.8817733990148 median=307.8817733990148 max=307.8817733990148` (**PASSED**)
- **Patch:** `<local>/wave2-rusty-kaspa-audit/patches/w2-3-feerate-stats-normalized-mass.patch`

---

## Disproven / Dropped Leads (Do Not Re-Audit)

1. **`indexes/utxoindex/src/stores/covenant_ids.rs:226` (`assert!(*daa_score_range.end() < u64::MAX)`):** Checked `get_utxos_by_covenant_ids_page` at line 357 — it clamps `(*daa_score_range.end()).min(u64::MAX - 1)` before calling `iterate_covenant_rows`. Not reachable from RPC.
2. **`rpc/service/src/service.rs:1145` (`daa_score_timestamp_map[curr_daa_score]`):** Checked `get_chain_block_samples` (`consensus/src/consensus/mod.rs:876`) and `genesis.rs` — Mainnet prepends a `daa_score: 0` sample and Testnet/Devnet/Simnet genesis all have `daa_score: 0`. Safe.
3. **`protocol/flows/src/v10/request_headers.rs:100` (`hashes.last().expect(...)`):** Checked `antipast_hashes_between` (`consensus/src/processes/sync/mod.rs:76-112`) — pushes `highest_reached` at the end and validates both `low` and `high` exist. Safe.
4. **`protocol/flows/src/flowcontext/orphans.rs` (`OrphanBlocksPool` unbounded `children` growth):** `blockrelay/flow.rs` validates PoW/header-in-isolation via `validate_and_insert_block` before `add_orphan`, so fake-PoW spam cannot enter `OrphanBlocksPool`.
5. **`mining/src/mempool/handle_new_block_transactions.rs` coinbase maturity bypass via unorphaning:** `handle_new_block_transactions` iterates `block_transactions[1..]`, skipping the coinbase tx. Safe.
6. **`mining/src/mempool/model/orphan_pool.rs:242` (`remove_redeemers_of` no-op for `transaction_pool` parents):** Confirmed real, but already publicly reported in `kaspanet/rusty-kaspa#1212` — not duplicated.
7. **Minor non-security notes (not worth standalone issues on their own):**
   - `consensus/src/processes/transaction_validator/tx_validation_in_isolation.rs:75`: `TxRuleError::TooManyOutputs(tx.outputs.len(), self.max_tx_inputs)` reports `self.max_tx_inputs` instead of `self.max_tx_outputs`.
   - `protocol/flows/src/v10/txrelay/flow.rs:323`: `check_tx_throttling` guards un-throttling behind `if snapshot_delta.low_priority_tx_counts > 0`, so if P2P traffic drops to exactly 0, `should_throttle` stays `true` until at least 1 tx arrives.

---

## Artifacts & Cleanup Confirmation

- Report: `<local>/wave2-rusty-kaspa-audit/WAVE2-AUDIT-REPORT-2026-12-25.md`
- Standalone repro test: `<local>/wave2-rusty-kaspa-audit/wave2_audit_repro.rs`
- Patches (all verified with `git apply --check` individually and combined on clean `2607c462`):
  - `<local>/wave2-rusty-kaspa-audit/patches/w2-1-orphan-stale-utxo-unorphan-repopulate.patch`
  - `<local>/wave2-rusty-kaspa-audit/patches/w2-2-sequence-lock-unaccepted-daa-score.patch`
  - `<local>/wave2-rusty-kaspa-audit/patches/w2-3-feerate-stats-normalized-mass.patch`
- Repo checkout `<local>/wave2-rusty-kaspa-audit/rusty-kaspa` restored clean to `2607c462`.
- Temporary `target/` build directory removed to preserve disk headroom; zero devnet `kaspad` processes started or left running.
