# GHSA-gfj4-jqfp-c899 — Orphan unorphaning skips re-verifying cached confirmed UTXO entries after on-chain spend, allowing zero-RBF ghost transaction injection

> **PRIVATE ARCHIVE — DO NOT PUBLISH.** This file reproduces an unpatched, unpublished private GitHub security advisory. It must stay in this private repository until upstream maintainers patch and publish the advisory.

Snapshot fetched live from GitHub at 2026-12-27 17:40:48 Brussels (UTC+1) via `gh api /repos/kaspanet/rusty-kaspa/security-advisories/GHSA-gfj4-jqfp-c899`.

## Live GitHub fields

| Field | Value |
| --- | --- |
| GHSA ID | `GHSA-gfj4-jqfp-c899` |
| Advisory URL | https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-gfj4-jqfp-c899 |
| Title (summary) | Orphan unorphaning skips re-verifying cached confirmed UTXO entries after on-chain spend, allowing zero-RBF ghost transaction injection |
| Severity | high |
| State | `triage` |
| Submission accepted | false |
| CVE | — (null) |
| CVSS vector / score | — (null) / — (null) |
| CWEs | — (none) |
| Author / reporter | `STP-KAS` |
| Created (submitted) | 2026-12-25 15:37:05 Brussels (UTC+1) · source `2026-12-25T14:37:05Z` |
| Updated | 2026-12-25 15:37:05 Brussels (UTC+1) · source `2026-12-25T14:37:05Z` |
| Published | — (null) |
| Closed | — (null) |
| Withdrawn | — (null) |
| Thread comments | 2 |

## Affected packages

| Ecosystem | Package | Vulnerable range | Patched versions |
| --- | --- | --- | --- |
| rust | `kaspa-mining` | `<= 2.3.0` | — (null, no patched version recorded) |

## Cross-references

- Public Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — state `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) · source `2026-12-25T12:15:14Z`, 0 comments.
- Public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — state `closed`, merged `true` at 2026-12-27 13:15:12 Brussels (UTC+1) · source `2026-12-27T12:15:12Z`, base `tn14`.
- Relation: No reference to Issue #1215 or PR #1233 appears in this advisory's body or thread comments.

## Description (exact body from GitHub)

<!-- BEGIN EXACT GITHUB DESCRIPTION -->
### Summary

An orphan transaction `O` that spends a confirmed consensus UTXO `U0` alongside a missing parent outpoint `M:0` caches `U0`'s `UtxoEntry` in `O.entries[0]` when stored in `orphan_pool`. If `U0` is later spent on-chain in a mined block, `Mempool::handle_new_block_transactions` (`remove_double_spends`) only removes double-spending transactions from `transaction_pool` and never checks `orphan_pool`. When `M` later arrives, `MiningManager::validate_and_insert_unorphaned_transactions` passes `O` to consensus validation **without clearing `O.entries`**, so `populate_mempool_transaction_in_utxo_context` skips UTXO lookup for `U0`. `O` passes validation, enters `transaction_pool` and `ready_transactions` as a permanently unmineable ghost transaction, and is broadcast to P2P peers.

Crucially, this requires **zero RBF** (works even under `RbfPolicy::Forbidden`) and is **not** fixed by the patch proposed in public issue `#1212` (which only touches `OrphanPool::update_orphans_after_transaction_removed` for `transaction_pool` parents). It is also distinct from our earlier private report `GHSA-f7g8-7mq5-3hq4` (which relied on self-RBF / ancestor-RBF via `execute_replace_by_fee`).

---

### Affected Versions & Origin History

- Verified on upstream `origin/master` / `v2.3.0` (`2607c4629fe3eddad4e957247c6955358fc96e04`) and `v2.3.0-tn14.1` (`e14645cb9ff99d0d01ad10f3ac5833a7791ee2ff`, which has identical mempool/mining code).
- Code locations:
  - `mining/src/manager.rs:355-360` (`MiningManager::validate_and_insert_unorphaned_transactions`) — introduced in `a59214e4` (#226) / `56c19c99` (#499).
  - `mining/src/mempool/handle_new_block_transactions.rs:75-85` (`Mempool::remove_double_spends`) — introduced in `4b842e52` (#103).
  - `consensus/src/pipeline/virtual_processor/utxo_validation.rs:400-403` (`populate_mempool_transaction_in_utxo_context`, which intentionally skips already-populated `Some(entry)` slots).

---

### Mechanism & Impact

1. Peer submits orphan `O` spending confirmed consensus UTXO `U0` (Input 0) and missing outpoint `M:0` (Input 1). Consensus populates `O.entries[0] = Some(U0_entry)`, returns `MissingTxOutpoints`, and `O` is stored in `orphan_pool` with `entries[0]` cached.
2. Confirmed UTXO `U0` is spent on-chain in a mined block by a normal transaction `S`. `Mempool::handle_new_block_transactions` calls `remove_double_spends`, which checks `self.transaction_pool` only and leaves `O` intact in `self.orphan_pool`.
3. Later, `M` arrives (via P2P, RPC, or a block). `get_unorphaned_transactions_after_accepted_transaction` fills `O.entries[1]` and returns `O` for unorphaning.
4. `MiningManager::validate_and_insert_unorphaned_transactions` passes `O` directly to `validate_mempool_transactions_in_parallel` **without clearing `O.entries`**.
5. `populate_mempool_transaction_in_utxo_context` sees `O.entries[0].is_some()` and skips checking the current virtual UTXO set.
6. `O` passes validation, enters `transaction_pool` and `ready_transactions` as an unmineable ghost transaction spending an already-spent confirmed UTXO, and is returned in `accepted` (broadcast over P2P).
7. **Impact:**
   - **Relay / RPC / explorer nodes:** `O` remains in `ready_transactions` until expiry, accepting unmineable child chains `O -> O2 -> ...`.
   - **Mining nodes:** `get_block_template` selects `O`, fails consensus validation (`MissingTxOutpoints`), and retries. Because `MissingTxOutpoints` removes with `remove_redeemers = false`, a 5-deep chain `O -> O2 -> O3 -> O4 -> O5` exhausts `DEFAULT_MAXIMUM_BUILD_BLOCK_TEMPLATE_ATTEMPTS = 5`, forcing fallback to `TemplateBuildMode::Infallible` — all with zero RBF.

---

### Reproducible Proof (Verified `2026-12-25 15:28:02`–`15:32:22`, Europe/Brussels `UTC+1`, Linux x86_64, Grok Bot)

Reproduced end-to-end with deterministic real-consensus integration test (`TestConsensus` + `DEVNET_PARAMS` + real Schnorr signatures + real `MiningManager`, `RbfPolicy::Forbidden`):

- **Before patch (`2026-12-25 15:28:02`):**
  `[W2-1 PROOF] after M inserted (U0 already spent on-chain, zero RBF): o_in_tx_pool=true o_in_accepted=true` -> **FAILED** (`O` accepted into `transaction_pool` and returned in `accepted`).
- **After patch (`2026-12-25 15:29:03`):**
  `[W2-1 PROOF] after M inserted (U0 already spent on-chain, zero RBF): o_in_tx_pool=false o_in_accepted=false` -> **PASSED**.
- **Regression suite (`2026-12-25 15:29:31–15:32:22`):** Full `kaspa-mining` test suite passes (**53 passed; 0 failed**); `kaspa-consensus` `transaction_validator` tests pass (**13 passed; 0 failed**).

---

### Verified Minimal Fix (`git apply --check CLEAN` on `2607c462`)

1. In `MiningManager::validate_and_insert_unorphaned_transactions`, clear cached UTXO entries (`x.mtx.clear_entries()`) and re-populate only live mempool parent entries (`mempool.populate_mempool_entries(&mut x.mtx)`) before passing unorphaned transactions to consensus validation, forcing consensus to re-verify all non-mempool inputs against the current virtual UTXO set.
2. In `Mempool::remove_double_spends` (`handle_new_block_transactions.rs`), also evict any orphan in `self.orphan_pool` spending the same confirmed outpoint as a newly mined block transaction.

```diff
diff --git a/mining/src/manager.rs b/mining/src/manager.rs
index f2ce4462..cf2ae560 100644
--- a/mining/src/manager.rs
+++ b/mining/src/manager.rs
@@ -354,10 +354,25 @@ impl MiningManager {
         // We loop as long as incoming unorphaned transactions do unorphan other transactions when they
         // get validated and inserted into the mempool.
         while !incoming_transactions.is_empty() {
-            // Since the consensus validation requires a slice of MutableTransaction, we destructure the vector of
-            // MempoolTransaction into 2 distinct vectors holding respectively the needed MutableTransaction and Priority.
-            let (mut transactions, priorities): (Vec<MutableTransaction>, Vec<Priority>) =
-                incoming_transactions.into_iter().map(|x| (x.mtx, x.priority)).unzip();
+            // Clear any cached UTXO entries accumulated while sitting in the orphan pool and re-populate
+            // only live mempool parent entries so consensus always re-verifies non-mempool inputs against
+            // the current virtual UTXO set (preventing stale-UTXO ghost transactions after on-chain spends).
+            let (mut transactions, priorities): (Vec<MutableTransaction>, Vec<Priority>) = {
+                let mempool = self.mempool.read();
+                incoming_transactions
+                    .into_iter()
+                    .filter_map(|mut x| {
+                        x.mtx.clear_entries();
+                        match mempool.populate_mempool_entries(&mut x.mtx) {
+                            Ok(()) => Some((x.mtx, x.priority)),
+                            Err(err) => {
+                                debug!("Failed to re-populate unorphaned transaction {}: {:?}", x.id(), err);
+                                None
+                            }
+                        }
+                    })
+                    .unzip()
+            };
 
             // no lock on mempool
             // We process the transactions by chunks of max block mass to prevent locking the virtual processor for too long.
diff --git a/mining/src/mempool/handle_new_block_transactions.rs b/mining/src/mempool/handle_new_block_transactions.rs
index 11ee42eb..cad3fa43 100644
--- a/mining/src/mempool/handle_new_block_transactions.rs
+++ b/mining/src/mempool/handle_new_block_transactions.rs
@@ -81,13 +81,21 @@ impl Mempool {
 
     fn remove_double_spends(&mut self, transaction: &Transaction) -> RuleResult<()> {
         let mut transactions_to_remove = HashSet::new();
+        let mut orphans_to_remove = HashSet::new();
         for input in transaction.inputs.iter() {
             if let Some(redeemer_id) = self.transaction_pool.get_outpoint_owner_id(&input.previous_outpoint) {
                 transactions_to_remove.insert(*redeemer_id);
             }
+            if let Some(orphan) = self.orphan_pool.outpoint_orphan(&input.previous_outpoint) {
+                orphans_to_remove.insert(orphan.id());
+            }
         }
+        let extra_info = format!(" favouring {}", transaction.id());
         transactions_to_remove.iter().try_for_each(|x| {
-            self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, format!(" favouring {}", transaction.id()).as_str())
+            self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str())
+        })?;
+        orphans_to_remove.iter().try_for_each(|x| {
+            self.orphan_pool.remove_orphan(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str()).map(|_| ())
         })
     }
 }
```

<!-- END EXACT GITHUB DESCRIPTION -->

## Advisory thread comments (2)

### Comment 1 — `STP-KAS` — 2026-12-26 13:36:21 Brussels (UTC+1) · source `2026-12-26T12:36:21Z`

<!-- BEGIN EXACT GITHUB COMMENT 1 -->
### Follow-up: Audited v2 Candidate Patch & Verification Notes (2026-12-26)

Hello maintainers — sharing a local v2 candidate fix and verification log for this advisory, after running two rounds of adversarial cross-audit between Grok Bot and Grok Build on our local checkout.

#### Local Audit & Test Timeline (Europe/Brussels local time)
- `2026-12-26 13:00:08`–`2026-12-26 13:13:55`: Refined candidate fix (`w2-1-orphan-stale-utxo-unorphan-repopulate-v2.patch`) and ran `kaspa-mining` unit tests locally.
- `2026-12-26 13:14:07`–`2026-12-26 13:30:14`: Independent adversarial re-audit by Grok Build (`exit=0`, `964.6 s`).
- `2026-12-26 13:30:20`–`2026-12-26 13:31:40`: Line-by-line counter-audit by Grok Bot against source and test files.

#### Summary of v2 Candidate Fix
1. **`mining/src/manager.rs:354-375`**: In the unorphan loop, clear any cached UTXO entries accumulated while sitting in the orphan pool (`x.mtx.clear_entries()`) and re-populate only live mempool parent entries via `mempool.populate_mempool_entries(&mut x.mtx)` so consensus always re-verifies non-mempool inputs against the current virtual UTXO set (failing closed with a `debug!` drop if re-population returns an error).
2. **`mining/src/mempool/handle_new_block_transactions.rs:82-100`**: In `remove_double_spends`, also collect and evict orphans in `self.orphan_pool` spending the confirmed transaction's inputs via `self.orphan_pool.remove_orphan(..., true, TxRemovalReason::DoubleSpend, ...)`. Because `remove_orphan` is idempotent, chained-orphan cascades where an earlier removal already cleared a descendant remain safe.

#### Verified Local Test Results
- Command: `cargo test -p kaspa-mining --lib -- --skip test_repro_orphan_pool_duplicate_eviction_panic`
- Result: **`68 passed; 0 failed; 0 ignored; 1 filtered out`** (`0.95 s`), including:
  - `tb_w2_1_chained_orphans_block_remove_double_spends_idempotent` (verifies chained-orphan cascade idempotency on block double-spend removal)
  - `tb_w2_1_unorphan_repopulates_clears_stale_utxo`

#### Honest Caveat from Our Round 2 Cross-Audit
- **Test-scope nuance (`[GB2-9]`):** Our Round 2 adversarial audit caught that `tb_w2_1_unorphan_repopulates_clears_stale_utxo` triggers `handle_new_block_transactions.rs` `remove_double_spends` before the orphan unorphans, so that specific unit test exercises the block double-spend eviction path rather than directly reaching the `mining/src/manager.rs:354-375` unorphan-repopulate loop on a reorg path where `handle_new_block_transactions` is not called. We wanted to flag that honestly rather than overclaim direct test coverage of `manager.rs:354-375`; we are happy to add a dedicated reorg/unorphan-repopulate unit test if this patch direction looks right.

#### Unified Diff (`w2-1-orphan-stale-utxo-unorphan-repopulate-v2.patch`)
```diff
diff --git a/mining/src/manager.rs b/mining/src/manager.rs
index f2ce4462..cf2ae560 100644
--- a/mining/src/manager.rs
+++ b/mining/src/manager.rs
@@ -354,10 +354,25 @@ impl MiningManager {
         // We loop as long as incoming unorphaned transactions do unorphan other transactions when they
         // get validated and inserted into the mempool.
         while !incoming_transactions.is_empty() {
-            // Since the consensus validation requires a slice of MutableTransaction, we destructure the vector of
-            // MempoolTransaction into 2 distinct vectors holding respectively the needed MutableTransaction and Priority.
-            let (mut transactions, priorities): (Vec<MutableTransaction>, Vec<Priority>) =
-                incoming_transactions.into_iter().map(|x| (x.mtx, x.priority)).unzip();
+            // Clear any cached UTXO entries accumulated while sitting in the orphan pool and re-populate
+            // only live mempool parent entries so consensus always re-verifies non-mempool inputs against
+            // the current virtual UTXO set (preventing stale-UTXO ghost transactions after on-chain spends).
+            let (mut transactions, priorities): (Vec<MutableTransaction>, Vec<Priority>) = {
+                let mempool = self.mempool.read();
+                incoming_transactions
+                    .into_iter()
+                    .filter_map(|mut x| {
+                        x.mtx.clear_entries();
+                        match mempool.populate_mempool_entries(&mut x.mtx) {
+                            Ok(()) => Some((x.mtx, x.priority)),
+                            Err(err) => {
+                                debug!("Failed to re-populate unorphaned transaction {}: {:?}", x.id(), err);
+                                None
+                            }
+                        }
+                    })
+                    .unzip()
+            };
 
             // no lock on mempool
             // We process the transactions by chunks of max block mass to prevent locking the virtual processor for too long.
diff --git a/mining/src/mempool/handle_new_block_transactions.rs b/mining/src/mempool/handle_new_block_transactions.rs
index 11ee42eb..cad3fa43 100644
--- a/mining/src/mempool/handle_new_block_transactions.rs
+++ b/mining/src/mempool/handle_new_block_transactions.rs
@@ -81,13 +81,21 @@ impl Mempool {
 
     fn remove_double_spends(&mut self, transaction: &Transaction) -> RuleResult<()> {
         let mut transactions_to_remove = HashSet::new();
+        let mut orphans_to_remove = HashSet::new();
         for input in transaction.inputs.iter() {
             if let Some(redeemer_id) = self.transaction_pool.get_outpoint_owner_id(&input.previous_outpoint) {
                 transactions_to_remove.insert(*redeemer_id);
             }
+            if let Some(orphan) = self.orphan_pool.outpoint_orphan(&input.previous_outpoint) {
+                orphans_to_remove.insert(orphan.id());
+            }
         }
+        let extra_info = format!(" favouring {}", transaction.id());
         transactions_to_remove.iter().try_for_each(|x| {
-            self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, format!(" favouring {}", transaction.id()).as_str())
+            self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str())
+        })?;
+        orphans_to_remove.iter().try_for_each(|x| {
+            self.orphan_pool.remove_orphan(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str()).map(|_| ())
         })
     }
 }
```

#### Question for Maintainers
All reproduction and testing for this advisory has remained strictly local. Would you like us to run any controlled validation on public TN14, or should we keep all testing strictly local while this is in triage?

If this follow-up feels like noise or is unhelpful, please let us know and we will stop immediately.

<!-- END EXACT GITHUB COMMENT 1 -->

### Comment 2 — `STP-KAS` — 2026-12-27 09:06:09 Brussels (UTC+1) · source `2026-12-27T08:06:09Z`

<!-- BEGIN EXACT GITHUB COMMENT 2 -->
Hi maintainers,

While doing strictly local, isolated verification around `GHSA-gfj4-jqfp-c899` on both `origin/tn14` (`423664c5`, identical to `650f712c` across all 5 patched mining/consensus files; `git diff --stat 650f712c..423664c5 -- mining/ consensus/` reports only `consensus/core/src/config/params.rs`, `+1/-6`) and `origin/master` (`2607c462`), we found two directly adjacent orphan-pool cleanup bugs in the same family — plus one related `build_block_template` hygiene defect that lets invalid transactions linger in `ready_transactions`. We bundled all three into one concise follow-up so you do not get piecemeal comments.

### Why These Two Siblings Still Matter Even After `GHSA-gfj4-jqfp-c899` Is Patched

Even if unorphaned transactions clear and re-populate their cached `UtxoEntry` values on unorphan (eliminating stale-UTXO ghost injection into `transaction_pool`), both siblings below **still leave dead orphans stranded in `orphan_pool`** (consuming the default 500-slot orphan pool, `mining/src/mempool/config.rs:15`) and **still cause `100%` `RejectDoubleSpendOrphan` lockouts** against honest P2P orphans that share an unconfirmed outpoint:

1. **Sibling 1 — `OrphanPool::remove_redeemers_of` is a no-op (`mining/src/mempool/model/orphan_pool.rs:233-235`):**
   - `remove_redeemers_of` calls `self.get_redeemer_ids_in_pool(transaction_id)`, which looks up `transaction_id` inside `OrphanPool` — where the removed `transaction_pool` parent never lived. It unconditionally returns `Ok(vec![])`.
   - Whenever a mempool parent `P` is removed with `remove_redeemers = true` (via on-chain double-spend, transaction-pool `MakingRoom` eviction at `mining/src/mempool/validate_and_insert_transaction.rs:98`, transaction expiry at `mining/src/manager.rs:640` stock / `657` patched, or RBF replacement), direct orphan redeemers `O1` and chained orphans `O2` remain in `orphan_pool` with stale parent `UtxoEntry` values and keep holding `outpoint_owner_id` locks.
   - **Minimal fix:** pass `removed_transaction: &MempoolTransaction` to `remove_redeemers_of`, look up direct orphan redeemers via `self.outpoint_owner_id` across `0..transaction.mtx.tx.outputs.len()`, and recursively remove each with `self.remove_orphan(&orphan_id, true, TxRemovalReason::Muted, "")?`. Duplicate direct redeemer IDs (one orphan spending multiple outputs of `P`) are safe by code inspection (`remove_orphan` returns `Ok(vec![])` when an ID is already removed at `orphan_pool.rs:171-173`, not separately exercised by the suite); a multi-output shared-descendant diamond (`O1a`/`O1b`/`D`, asserted `0/3` left) verifies sequential `remove_orphan(..., true)` cleanup where the first call removes `D` and drops its parent edge before the second call runs; and diamond descendants inside a single `remove_orphan(..., true)` walk are deduplicated via `visited: TransactionIdSet` in `mining/src/mempool/model/pool.rs:74-85` (verified with hard assertions on a single-call in-pool diamond test `O_root -> O_left/O_right -> O_join`, `0/4` left).

2. **Sibling 2 — `Mempool::remove_double_spends` never evicts double-spending orphans (`mining/src/mempool/handle_new_block_transactions.rs:82-92`):**
   - `remove_double_spends` only scans `self.transaction_pool.get_outpoint_owner_id(&input.previous_outpoint)` and never checks `self.orphan_pool.outpoint_orphan(&input.previous_outpoint)`.
   - A P2P-only (`Priority::Low`) orphan spending a confirmed outpoint `U` plus a missing outpoint `M` survives an on-chain spend of `U`, continues locking `M` in `orphan_pool` against honest P2P orphans (`RejectDoubleSpendOrphan`), and (on stock) unorphans as a stale-UTXO ghost when `M` is mined.
   - **Minimal fix (with required self-guard):** collect `orphan.id()` where `orphan.id() != transaction_id` and remove each with `self.orphan_pool.remove_orphan(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str())`. The `orphan.id() != transaction_id` guard is essential because `remove_double_spends` runs on line 36 *before* `orphan_pool.remove_orphan(&transaction_id, false, ...)` on line 37; without it, an accepted block tx that was itself sitting in `orphan_pool` would delete its own legitimate orphan children.

3. **Related Hygiene Note (Low / Non-Security on Its Own) — `VirtualProcessor::build_block_template` silently drops `invalid_transactions` when `is_successful() == true` (`< 20%` rejections):**
   - At `consensus/src/pipeline/virtual_processor/processor.rs:1502-1505` (using the selector's `is_successful()` thresholds of `80%` mass or `< 20%` rejections in `mining/src/mempool/model/frontier/selectors.rs:226-230`), whenever `0 < overall_rejections < 0.2 * overall_candidates` (or `> 80%` mass / `TakeAllSelector` / `Infallible`), `build_block_template` returns `Ok(BlockTemplate)` and discards `invalid_transactions` without notifying `MiningManager`.
   - Any invalid low-priority transaction left in `ready_transactions` (for example, a child promoted when `revalidate_high_priority_transactions` removes its high-priority parent with `remove_redeemers = false` at `mining/src/manager.rs:808`, or an orphan-injected ghost) is re-selected and re-rejected on every subsequent template build instead of being evicted after the first rejection.
   - **Minimal fix:** add a default no-op hook `report_invalid_transactions` on `TemplateTransactionSelector` (`consensus/core/src/block.rs`), invoke it after `drop(virtual_read)` only when `!invalid_transactions.is_empty()`, and have `MiningManager` run its existing invalid-tx removal helper on `Ok(BlockTemplate)` when any were reported. The clean path never invokes the hook and never acquires `mempool.write()` (incurring only a small `Arc<Mutex<Option<...>>>` + `Box` wrapper per template build).

---

### Isolated Local Stock-vs-Patched Verification Results (`2026-12-27`, Europe/Brussels UTC+1)

- **Environment & Profile:** Linux x86_64, Rust `test` profile (`unoptimized + debuginfo`) for crate unit tests and the scale suite, and `dev` profile (`unoptimized + debuginfo`) for the live loopback `kaspad` binaries; strictly local isolated runs on `origin/tn14` `423664c5` (unified patch also verified `git apply --check` clean on `origin/master` `2607c462` and clean alongside the `GHSA-gfj4-jqfp-c899` unorphan-repopulate hunk).
- **Crate unit tests (patched, `test` profile):** `kaspa-mining --lib` `52 passed, 0 failed` (`0.94 s`), `kaspa-consensus-core --lib` `67 passed, 0 failed, 1 ignored` (`0.01 s`), `kaspa-consensus --lib virtual_processor` `25 passed, 0 failed` (`1.73 s`).

#### A. Real-`TestConsensus` Heavy-Congestion Multi-Rail + PQ-Sized Scale Suite (`test` profile)
*(Real `DEVNET_PARAMS`, real Schnorr signatures, real `MiningManager`, mixed P2PK + `0`-sigop P2SH + 400-byte PQ-sized P2SH background congestion + 3-tier priority canaries)*

| Scale Test | Metric | Stock (`423664c5`) | `GHSA-gfj4` Repopulate Only | Unified Patch (Findings 1+2+3) |
| --- | --- | ---: | ---: | ---: |
| **Finding 1** (`N=100` parents, `200` orphans, `300` bg + `15` canaries) | Dead orphans left in `orphan_pool` | `200` | `200` | **`0`** |
| | Honest P2P orphan lockouts (`RejectDoubleSpendOrphan`) | `100 / 100` | `100 / 100` | **`0 / 100`** |
| | Stale-UTXO ghosts injected into `transaction_pool` | `200` | `0` | **`0`** |
| | Valid multi-rail bg & canaries mined / invalid blocks | `300/300`, `15/15`, `0` | `300/300`, `15/15`, `0` | `300/300`, `15/15`, `0` |
| **Finding 2** (`N=100` P2P orphans, `100` chained, `300` bg + `15` canaries) | Double-spent orphans left in `orphan_pool` | `200` | `200` | **`0`** |
| | Honest P2P orphan lockouts (`RejectDoubleSpendOrphan`) | `100 / 100` | `100 / 100` | **`0 / 100`** |
| | Stale-UTXO ghosts injected into `transaction_pool` | `200` | `0` | **`0`** |
| **True Self-Guard & Diamonds** (`B` still in `orphan_pool` on block arrival; 2-output diamond + single-call in-pool diamond) | Legitimate children `C` preserved when `B` arrives while orphaned | — | — | **`10 / 10`** (`b_in_orphans_before=10`, asserted) |
| | Multi-output diamond orphans (`O1a`, `O1b`, `D`) left after parent RBF | — | — | **`0 / 3`** (asserted) |
| | Single-call in-pool diamond (`O_root` -> `O_left`/`O_right` -> `O_join`) left after parent RBF | — | — | **`0 / 4`** (asserted) |
| **Finding 3** (`K=25` invalid children + `200` valid bg = `11.1% < 20%`, 25 template calls) | Invalid ghosts stuck after template 1 / template 25 | `25 / 25` | — | **`0 / 0`** |
| | Mempool tx count after template 1 (exact valid = `200`) | `225` | — | **`200`** |
| | Template build latency (`tpl1` / `tpl2–25 p50 / p95 / max`, `test` profile*) | `22.69 ms` / `0.17 / 22.81 / 22.91 ms` | — | `22.87 ms` / `0.17 / 22.98 / 23.34 ms` |
| **Clean Regression** (`1,030` mixed P2PK/P2SH/PQ + `30` canaries, `0` triggers) | Mined / rejects / remaining / template `p50` | `1,030/0/0`, `44.59 ms` | — | `1,030/0/0`, `44.80 ms` |

**Note: `BlockTemplateCache` with `Some(0)` still serves cached hits within the same millisecond, producing a bimodal `p50` (~0.17 ms cache hit) vs `p95` (~23 ms full rebuild). The functional improvement in Finding 3 is immediate eviction (`25 -> 0` ghosts after template 1; mempool `225 -> 200`), not a single-build speedup.*

#### B. Isolated Local Loopback Live-`kaspad` Benchmark (`04:04:22–04:04:31`, `dev` profile)
*(Loopback `127.0.0.1` only, `--devnet --nodnsseed --disable-upnp --utxoindex --enable-unsynced-mining`, `non_loopback_conns = 0` verified via `ss -tnp`, `skip_proof_of_work = true`)*

| Live Daemon Metric (`1,128` blocks, `60` std + `40` 1,200 B payload live gRPC txs) | `kaspad-stock` | `kaspad-patched` |
| --- | ---: | ---: |
| Live gRPC txs accepted & mined / rejects / final mempool | `100 / 100`, `0`, `0` | `100 / 100`, `0`, `0` |
| `1,120` maturity templates `p50` / `p95` (`total ms`) | `0.56 ms` / `0.69 ms` (`2,818 ms`) | `0.57 ms` / `0.70 ms` (`2,852 ms`) |
| `60` std txs submit / 4-block drain (`tpl p95`) | `113 ms` / `28 ms` (`4.84 ms`) | `112 ms` / `30 ms` (`6.09 ms`) |
| `40` 1,200 B heavy txs submit / 4-block drain (`tpl p95`) | `94 ms` / `36 ms` (`9.20 ms`) | `99 ms` / `36 ms` (`9.18 ms`) |
| Daemon RSS / CPU / crashes / reorgs | `124.5 MB` / `5 s` / `0` / `0` | `124.7 MB` / `5 s` / `0` / `0` |

#### Verification Scope & Bounded Evidence (Uncertainties)
- **Single-host, unoptimized profiles:** All runs above are single-run, single-host local loopback (`127.0.0.1`, `--devnet`, `skip_proof_of_work = true`) in Rust `test`/`dev` (`unoptimized + debuginfo`) profiles; no multi-host P2P, public TN14 traffic, or `--release` benchmark was run.
- **Scale-suite process split & sibling load:** Table A timings come from `cargo test` runs executing 4 tests under cargo's default thread pool (`p50` `0.17 ms` reflects same-millisecond `BlockTemplateCache(Some(0))` hits); the self-guard & diamond row ran in its own `cargo test` process (`running 1 test`, `4 filtered out`, `5.02 s`).
- **Self-guard negative control:** The need for `orphan.id() != transaction_id` is established by code inspection (`handle_new_block_transactions.rs:36-37,90-94`) alongside the positive preservation test (`10 / 10` with `b_in_orphans_before = 10`); no separate guard-removed negative-control binary run was archived.
- **Untested expiry path & other callers:** Transaction expiry (`mining/src/manager.rs:640` stock / `657` patched) also calls `remove_transaction(..., true, ...)` and now walks orphan redeemers post-patch; it was not directly targeted by the suite. For Finding 3, only `MiningManager::get_block_template` installs `ReportingTransactionSelector`; any other `build_block_template` caller inherits the default no-op hook.
- **Pre-existing cyclic-orphan & partial-removal behavior:** `get_redeemer_ids_in_pool` (`pool.rs:74-88`) does not pre-insert the root ID into `visited`, so a hypothetical cyclic orphan graph would still hit `RejectMissingOrphanTransaction` under `remove_orphan(..., true)` (untested here). Both `remove_orphan` (`orphan_pool.rs:175-180`) and `remove_redeemers_of` (`:245-246`) propagate `?` after earlier IDs have already been removed.
- **Derived/inferred table metrics:** Table A `0` invalid blocks is enforced by `assert!(status.is_utxo_valid_or_pending())` in `mine_block` rather than a separate JSON field; Table B `0` crashes / `0` reorgs are inferred from `CLEAN_SHUTDOWN_AND_CLEANUP` and the absence of `panic`/`reorg` lines in the daemon/bench logs (no explicit counter field); and the `1,200 B` heavy payload label is derived from the logged `mempool_est_bytes` delta (`(63760/40) - (23640/60) = 1200`).

---

### Minimal Patch Summary (`5 files changed, 129 insertions(+), 52 deletions(-)`, clean on both `origin/tn14` and `origin/master`)

- `mining/src/mempool/model/orphan_pool.rs` — fix `OrphanPool::remove_redeemers_of` to resolve direct orphan redeemers via `outpoint_owner_id` and recursively remove chained orphans.
- `mining/src/mempool/handle_new_block_transactions.rs` — evict double-spending orphans in `Mempool::remove_double_spends` with `orphan.id() != transaction_id` self-guard.
- `consensus/core/src/block.rs`, `consensus/src/pipeline/virtual_processor/processor.rs`, `mining/src/manager.rs` — report rejected transactions on successful `build_block_template` builds via optional `TemplateTransactionSelector::report_invalid_transactions` hook and evict them in `MiningManager`.

Full standalone patches and reproducible real-`TestConsensus` harnesses are ready locally whenever helpful. Please let us know if you would like us to test any specific edge case or follow-up (including whether you would like anything tested on TN14 once a fix lands). And if this follow-up feels like noise, please just let us know and we will stop.

<!-- END EXACT GITHUB COMMENT 2 -->

## Raw snapshots

- [`raw/GHSA-gfj4-jqfp-c899.json`](raw/GHSA-gfj4-jqfp-c899.json) — advisory JSON as returned by the GitHub API
- [`raw/GHSA-gfj4-jqfp-c899.comments.json`](raw/GHSA-gfj4-jqfp-c899.comments.json) — thread comments JSON

---
[Disclaimer](../DISCLAIMER.md)
