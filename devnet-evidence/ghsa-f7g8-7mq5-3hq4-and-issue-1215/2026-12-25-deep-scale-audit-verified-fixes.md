# Rusty-Kaspa Deep Scale Audit & Verified Fixes (2026-12-25)

- **Date / Window (Brussels local time):** `2026-12-25 11:53:48` – `2026-12-25 12:19:11`
- **Runner:** Grok Bot (TN10 ops, isolated local Linux x86_64 box, 8 vCPU, 15 GiB RAM)
- **Target Repository:** `<local>/pr1150-bytecap-test/rusty-kaspa`
  - Checked out at `pr-1150` commit `3550f8d5` (`fix(mining): only unindex outpoints a removed transaction owns`)
  - Every finding below was also verified directly against upstream `v2.3.0` tag / `master` commit `2607c462` (`chore: improve internal consistency (#1179)`)
- **Safety & Privacy:** Strictly local and private. Zero public git commits, zero git pushes, zero GitHub issues/PRs/GHSAs filed, zero contact with public TN10 or mainnet peers (all live node tests ran on `loopback` with `--devnet --nodnsseed --disable-upnp`). Desk PC untouched.

---

## Executive Summary

We completed both Workstream 1 (isolating the `~4.94 GB` `VmRSS`/`VmHWM` peak observed on `--ram-scale=0.1`) and Workstream 2 (systematic scale and state-consistency audit across `mining/src/mempool/`, `protocol/flows/src/v10/txrelay/`, `consensus/src/model/stores/`, and `rpc/`).

| # | Subsystem | Summary | Verified on `v2.3.0` (`2607c462`) | Patch & Tests | `SECURITY.md` Classification |
|---|---|---|---|---|---|
| **F1** | `rpc/` + `utils/alloc/` | `~4.94 GB` RSS on `--ram-scale=0.1` caused by `get_mempool_entries` (~5x hex/protobuf amplification) + `mi_option_purge_decommits = false` (`MADV_FREE` leaving 78% `LazyFree` in `VmRSS`). Mempool itself is tight (`1.04x`). | Yes | Live 4-phase devnet + `smaps_rollup` + `MIMALLOC_SHOW_STATS=1` | **Regular Public Issue / PR** (explicitly excluded by `SECURITY.md`) |
| **F2** | `mining/src/mempool/` | **Self-RBF / Ancestor-RBF ghost transaction:** tx `R` spending both a double-spent input of `P` and an output of `P` (or descendant `C`) evicts `P`+`C` and inserts `R` into `ready_transactions` as a permanently unmineable ghost (P2P `RbfPolicy::Allowed` & RPC `RbfPolicy::Mandatory`). | Yes | `finding2-self-rbf-ancestor-conflict.patch` (reproduced & fixed; 98/98 `kaspa-mining` pass) | **Private GHSA Candidate** (remotely triggerable over P2P; mempool poisoning + miner block-template disruption) |
| **F3** | `protocol/flows/src/v10/txrelay/` | **P2P tx-relay throttling broken:** `flow.rs:153` computes `older - newer` with `saturating_sub`, making dynamic overage throttling 100% dead code (`curr_p2p_tps == 0`); `check_tx_throttling` also stays stuck throttled at `0` TPS. | Yes | `finding3-txrelay-throttling-sub-order.patch` (30/30 `kaspa-p2p-flows` pass) | **Regular Public Issue / PR** (note: check with maintainers whether P2P throttling bypass warrants private coordination first) |
| **F4** | `mining/src/mempool/` | **`limit_transaction_count` eviction bugs:** (a) evicts `Priority::High` children when evicting a `Priority::Low` root; (b) undercounts chained redeemers' bytes/count, falsely returning `RejectMempoolIsFull` for valid higher-feerate txs. | Yes | `finding4-limit-tx-count-redeemers-and-high-priority.patch` (reproduced & fixed; 98/98 `kaspa-mining` pass) | **Regular Public Issue / PR** (non-security eviction policy inconsistency) |
| **F5** | `consensus/src/model/stores/` | **`BlockBody::estimate_mem_bytes()` omits `tx.payload.len()`:** ~300x undercount on 90 KB payload blocks in `DbBlockTransactionsStore` byte-budgeted LRU cache. | Yes | `finding5-block-body-estimate-mem-bytes-payload.patch` (1/1 unit test pass) | **Regular Public Issue / PR** (cache-accounting undercount; no panic/consensus break) |

---

## Workstream 1 — Isolating the `~4.94 GB` (`5,183,344 kB`) `VmRSS`/`VmHWM` Peak on `--ram-scale=0.1`

### Controlled 4-Phase Isolated Devnet Benchmark (`12:01:20`–`12:07:49`)
- **Setup:** Two local `kaspad v2.3.0-3550f8d5` nodes on `loopback` (`--devnet --override-params-file=override-devnet.json` with `coinbase_maturity: 20`, `--nodnsseed --disable-upnp`). Node A ran with `--ram-scale=0.1` and `MIMALLOC_SHOW_STATS=1`; Node B ran with `--ram-scale=1.0` as P2P feeder.
- **Measured Node A Memory Progression:**

| Timestamp | Phase | Mempool | `VmRSS` | `VmHWM` | `VmSize` |
|---|---|---|---|---|---|
| `12:01:20` | Phase 0: Startup idle | 0 txs | `56,852 kB` (55.5 MiB) | `56,852 kB` | `2.28 GiB` |
| `12:03:05` | Phase 0: Synced 95 blocks, pre-flood | 0 txs | `70,868 kB` (69.2 MiB) | `70,868 kB` | `2.28 GiB` |
| `12:03:26` | **Phase 1: 445 x 90 KB (`40.2 MB`) P2P flood, ZERO `get_mempool_entries` RPC calls** | **445 txs (40.2 MB)** | **`112,736 kB` (110.1 MiB, `+41.9 MB` = `1.04x`)** | `112,736 kB` | `2.28 GiB` |
| `12:03:30` | **Phase 2a: 5x `get_mempool_entries` on REUSED gRPC connection** | 445 txs | **`331,956 kB` (324.2 MiB, `+219 MB`)** | `425,440 kB` | `4.28 GiB` |
| `12:03:39` | **Phase 2b: 5x `get_mempool_entries` on FRESH gRPC connections** | 445 txs | **`976,764 kB` (953.9 MiB, `+645 MB`, ~`+129 MB`/conn)** | `977,484 kB` | `10.63 GiB` |
| `12:07:49` | **Phase 3: After draining 600 blocks down to 0 mempool txs (+15s idle)** | **0 txs** | **`995,572 kB` (972.2 MiB, only `+18.8 MB` from mining)** | `995,572 kB` | `10.46 GiB` |

- **`MIMALLOC_SHOW_STATS=1` on Node A shutdown:** `reserved: 10.4 GiB`, `committed: 10.4 GiB`, `purged: 5.4 GiB`, `arenas: 9`, `rss: 971.5 MiB`.

### `/proc/<pid>/smaps_rollup` Proof (`12:09:40`–`12:09:47`)
On a single `--ram-scale=0.1` node holding `300 x 90 KB` (`27 MB`) mempool transactions:
- **Before 6 fresh `get_mempool_entries` polls:** `Rss: 111,764 kB`, `Private_Dirty: 83,856 kB`, `LazyFree: 892 kB`.
- **After 6 fresh `get_mempool_entries` polls (+3s idle):** `Rss: 835,792 kB` (`+724 MB`), `Private_Dirty: 242,404 kB` (`+155 MB`), **`LazyFree: 566,372 kB` (`553 MB` = `78%` of the RSS increase!)**.

### Exact Root Cause & Solution
1. **Mempool itself is tight and leak-free:** `40.2 MB` of transactions in `TransactionPool` increased RSS by only `+41.9 MB` (`1.04x`).
2. **`get_mempool_entries` (`rpc/service/src/service.rs:641-655`, `rpc/grpc/core/src/convert/tx.rs:17`):** Every call clones all payloads (`1x`), hex-encodes each payload into a `String` (`+2x`), and prost-encodes the entire response into one contiguous `BytesMut` (`+2x`) — **~5x transient memory amplification** (~500 MB per call on a 100 MB mempool; ~5 GB on a 1 GB default mempool).
3. **`kaspa-alloc` (`utils/alloc/src/lib.rs:55`):** Disables `mi_option_purge_decommits` (`false`), which on Linux uses `madvise(MADV_FREE)` instead of `madvise(MADV_DONTNEED)`. `MADV_FREE` leaves freed pages resident in `VmRSS` as `LazyFree` until kernel memory pressure reclaims them, while fresh gRPC connections spread across tokio worker threads (`arenas: 9`), driving `VmRSS`/`VmHWM` to `~4.94 GB` during our earlier `samples.log` polling loop.
4. **Recommended Solution:**
   - For monitoring/ops: use `get_info()` (`mempool_size`) instead of polling `get_mempool_entries()` on large mempools.
   - Upstream improvement (Public Issue / PR): add a lightweight `get_mempool_stats` / paginated `get_mempool_entries` RPC or optional `include_payload` flag so callers inspecting mempool counts/IDs/fees don't serialize hundreds of megabytes of hex payloads.
5. **`SECURITY.md` Classification:** **Regular Public Issue / PR** (`SECURITY.md` explicitly states: *"RPC or wallet client requests that cause high memory or CPU consumption on the server, including slowdown or stalling caused solely by that resource use."*).

---

## Workstream 2 — Verified Code Findings, Reproductions & Tested Fixes

### Finding 2 — Self-RBF / Ancestor-RBF Inserts Permanently Unmineable Ghost Transaction into `ready_transactions` (Private GHSA Candidate)

- **Code Locations:**
  - `mining/src/mempool/replace_by_fee.rs:28-55` (`get_replace_by_fee_constraint`) and `94-135` (`execute_replace_by_fee`)
  - `mining/src/mempool/validate_and_insert_transaction.rs:78-137` (`post_validate_and_insert_transaction`)
  - Reachable from **P2P tx relay** (`protocol/flows/src/v10/txrelay/flow.rs:233`, `RbfPolicy::Allowed`) and **RPC `submit_transaction_replacement`** (`protocol/flows/src/flow_context.rs:712`, `RbfPolicy::Mandatory`).
- **Mechanism:**
  1. Transaction `P` is in `transaction_pool` spending confirmed UTXO `U0` (optionally with descendant `C` spending `P:0`).
  2. Incoming transaction `R` spends **both** `U0` (double-spending `P`) **and** `P:0` (or `C:0`), with `feerate(R) > feerate(P)`.
  3. `populate_mempool_entries` populates `R`'s unconfirmed input from `P`/`C` in `transaction_pool`. Consensus validation passes (`Ok(())`).
  4. `execute_replace_by_fee` removes `P` (and all redeemers `C`), destroying `R`'s own parent, and `transaction_pool.add_transaction` inserts `R` directly into `transaction_pool` and `ready_transactions` (since `P`/`C` is now gone, `parents.is_empty() == true`).
  5. **Impact:** On non-mining nodes (relays/explorers/RPC nodes), `R` remains in `ready_transactions` for 24 hours locking `U0` and accepting unmineable child chains `R -> R2 -> ...`. On mining nodes, `get_block_template` selects `R` and fails consensus validation (`TxRuleError::MissingTxOutpoints`), wasting template-build cycles; a 5-deep chain `R -> R2 -> R3 -> R4 -> R5` exhausts `DEFAULT_MAXIMUM_BUILD_BLOCK_TEMPLATE_ATTEMPTS = 5` (because `MissingTxOutpoints` removes with `remove_redeemers = false`), forcing `TemplateBuildMode::Infallible`.
  6. **Concurrent race variant:** Between `pre_validate_and_populate_transaction` (read lock) and `post_validate_and_insert_transaction` (write lock), if a mempool parent is concurrently evicted/RBF'd, the child could also be inserted with a stale `UNACCEPTED_DAA_SCORE` entry.
- **Before-Fix Proof (`12:13`):**
  - `audit_f2_self_rbf_spends_replaced_parent_output`: `[audit_f2_direct] P2P Allowed result: Ok(1) | after R: P_in_pool=false R_in_pool=true` (**FAILED**)
  - `audit_f2_ancestor_rbf_spends_replaced_descendant_output`: `[audit_f2_descendant] after R: P=false C=false R=true` (**FAILED**)
- **Tested Fix (`<local>/pr1150-bytecap-test/audit-patches/finding2-self-rbf-ancestor-conflict.patch`):**
  - Added `Mempool::check_rbf_no_ancestor_conflict` called in both `get_replace_by_fee_constraint` and `execute_replace_by_fee` (rejects with `RuleError::RejectImpossibleOutpoint` if `transaction.has_parent_in_set(&removed_set)` where `removed_set` is all double-spend owners plus their in-pool redeemers).
  - Added defense-in-depth check in `post_validate_and_insert_transaction` verifying every `UNACCEPTED_DAA_SCORE` input's parent still exists in `transaction_pool` or `accepted_transactions`.
- **After-Fix Verification:** Both tests return `Err(MempoolError(RejectImpossibleOutpoint))`, leave `P`/`C` intact, and pass; full `kaspa-mining` suite: `98 passed; 0 failed`.
- **`SECURITY.md` Classification:** **Private GHSA Candidate** — keep strictly private until stp decides whether to submit a private advisory.

---

### Finding 3 — P2P Tx-Relay Dynamic Throttling Disabled by Reversed Subtraction + Stuck at 0 TPS

- **Code Locations:**
  - `protocol/flows/src/v10/txrelay/flow.rs:153` (`request_transactions`)
  - `protocol/flows/src/v10/txrelay/flow.rs:335-349` (`check_tx_throttling`)
  - `mining/src/lib.rs:185-194` (`impl Sub for &P2pTxCountSample` uses `saturating_sub`)
- **Bug Details:**
  1. Line 153 computes `let snapshot_delta = curr_snapshot - &self.ctx.mining_manager().clone().p2p_tx_count_sample();` (**older minus newer**). Because `Sub` uses `saturating_sub`, both `elapsed_time` and `low_priority_tx_counts` **always saturate to `0`**, so `curr_p2p_tps == 0`, `overage == 0`, and `limit == MAX_TPS_THRESHOLD (3000)` even during 10,000+ TPS floods.
  2. In `check_tx_throttling`, the `if snapshot_delta.low_priority_tx_counts > 0` guard skips resetting `should_throttle = false` when traffic drops to `0` TPS, leaving peers stuck throttled until new traffic arrives.
- **Tested Fix (`<local>/pr1150-bytecap-test/audit-patches/finding3-txrelay-throttling-sub-order.patch`):**
  - Extracted `compute_throttled_request_limit(should_throttle, curr_snapshot, next_snapshot)` using `next_snapshot - curr_snapshot`.
  - Added `else if throttling_state.should_throttle && !snapshot_delta.elapsed_time.is_zero()` branch in `check_tx_throttling` to un-throttle at 0 TPS.
  - Added unit tests `test_compute_throttled_request_limit` and 0-TPS un-throttle check in `test_check_tx_throttling`.
- **After-Fix Verification:** `cargo test -p kaspa-p2p-flows --lib` -> **`30 passed; 0 failed`**.
- **`SECURITY.md` Classification:** **Regular Public Issue / PR** (protocol throttling defect; no crash/panic/consensus break).

---

### Finding 4 — `limit_transaction_count` Evicts `Priority::High` Children & Falsely Rejects Valid Higher-Feerate Txs

- **Code Location:** `mining/src/mempool/model/transactions_pool.rs:220-290`
- **Bug Details:**
  1. `limit_transaction_count` filters `ready_transactions` by `mtx.priority == Priority::Low`, but never checks whether any chained redeemer in `redeemers` has `Priority::High`. When `validate_and_insert_transaction` calls `remove_transaction(x, true, MakingRoom, ...)`, it silently evicts `Priority::High` (RPC-submitted) children.
  2. `limit_transaction_count` only counts `tx.mtx.mempool_estimated_bytes()` and `1` slot per root, ignoring the bytes and count of chained redeemers that `remove_transaction(x, true, ...)` actually frees. When removing a low-feerate root + its large redeemers would free enough room, `limit_transaction_count` keeps scanning into higher-feerate roots and falsely returns `Err(RuleError::RejectMempoolIsFull)`.
  3. Doc comment on lines 220–223 inaccurately claims returned transactions are *"guaranteed to be unchained (no successor in mempool)"*.
- **Before-Fix Proof (`12:13` & `12:17`):**
  - `audit_f4_limit_transaction_count_must_not_evict_high_priority_child`: `insert S res=Ok(1) | P=false C(High)=false S=true` (**FAILED**)
  - `audit_f4_limit_transaction_count_counts_redeemer_bytes_freed`: `FAILED` (falsely returned `RejectMempoolIsFull`)
- **Tested Fix (`<local>/pr1150-bytecap-test/audit-patches/finding4-limit-tx-count-redeemers-and-high-priority.patch`):**
  - Skips any root whose `redeemers` contain a `Priority::High` transaction.
  - Tracks deduplicated `evicted_ids: TransactionIdSet` and sums `mempool_estimated_bytes()` across all newly-covered redeemers to compute exact `new_tx_count` and `new_size`.
- **After-Fix Verification:** Both tests pass; full `kaspa-mining` suite: **`98 passed; 0 failed`**.
- **`SECURITY.md` Classification:** **Regular Public Issue / PR** (eviction policy inconsistency; no crash/panic/consensus break).

---

### Finding 5 — `BlockBody::estimate_mem_bytes()` Omits `tx.payload.len()` (~300x Cache Undercount)

- **Code Location:** `consensus/src/model/stores/block_transactions.rs:27-41`
- **Bug Details:** `BlockBody::estimate_mem_bytes()` folds over `self.0.iter()` summing `inputs.len()` and `outputs.len()` while completely omitting `tx.payload.len()`. A block containing 5 x 90 KB payload transactions (~450 KB) is estimated at ~1.5 KB (~300x undercount) by the byte-budgeted `CachedDbAccess` LRU cache.
- **Tested Fix (`<local>/pr1150-bytecap-test/audit-patches/finding5-block-body-estimate-mem-bytes-payload.patch`):**
  - Added `payload + tx.payload.len()` in the existing single-pass fold and added `+ payload_bytes` to the estimate.
  - Added unit test `block_body_estimate_mem_bytes_includes_payload`.
- **After-Fix Verification:** `cargo test -p kaspa-consensus --lib model::stores::block_transactions` -> **`1 passed; 0 failed`**.
- **`SECURITY.md` Classification:** **Regular Public Issue / PR** (cache-accounting undercount).

---

## Saved Local Artifacts & Clean Checkout Verification (`12:19:11`)

- **Report:** `<local>/pr1150-bytecap-test/DEEP-SCALE-AUDIT-2026-12-25.md`
- **Patches (all 4 verified `git apply --check` CLEAN against `3550f8d5`):**
  - `<local>/pr1150-bytecap-test/audit-patches/finding2-self-rbf-ancestor-conflict.patch`
  - `<local>/pr1150-bytecap-test/audit-patches/finding3-txrelay-throttling-sub-order.patch`
  - `<local>/pr1150-bytecap-test/audit-patches/finding4-limit-tx-count-redeemers-and-high-priority.patch`
  - `<local>/pr1150-bytecap-test/audit-patches/finding5-block-body-estimate-mem-bytes-payload.patch`
- **RSS Profiling Harness & Logs:** `<local>/pr1150-bytecap-test/audit-rss/` (`run-rss-prof.sh`, `run-smaps.sh`, `override-devnet.json`, `nodeA.stderr.log`)
- **Repo & Disk State:** `<local>/pr1150-bytecap-test/rusty-kaspa` restored cleanly to its exact pre-audit state; `/tmp/audit-rss-prof` and `/tmp/audit-smaps-prof` removed; disk healthy (`119G` free on `/`, `57G` free on `/workspace`).
