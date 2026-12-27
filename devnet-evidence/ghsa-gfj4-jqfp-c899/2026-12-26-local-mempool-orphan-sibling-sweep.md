# Strictly Local Mempool, Orphan Pool & Sibling-Bug Sweep

- **Date / Window:** `2026-12-26 18:57:28` – `2026-12-26 19:14:00` (Europe/Brussels local time)
- **Tooling / Operator:** Grok Bot (`TN10 ops`), Linux box (`linux`), strictly local — **zero public TN14 traffic, zero mainnet contact, zero GitHub posts/comments/PRs, zero pushes**
- **Disclosure Status:** **STRICTLY LOCAL / PRIVATE.** Not posted to any GitHub advisory or public repo.
- **Target Commits Audited:**
  - `origin/tn14` worktree (`wt-tn14-clean`): `423664c5d554ff7fbeaa85845d6d74962ac4f43c`
  - `origin/master` worktree (`wt-master-clean`): `2607c4629fe3eddad4e957247c6955358fc96e04`
  - `diff -rq wt-tn14-clean/mining/src wt-master-clean/mining/src`: functionally identical across all 49 files (only a 3-line comment difference in `mining/src/mempool/check_transaction_standard.rs`).
- **Artifacts Saved:**
  - Real-`TestConsensus` repro suite: `<local>/tn14-ongoing-study/track-b-local/sibling-sweep/sibling_sweep_real_consensus.rs`
  - Runnable Cargo harnesses: `<local>/tn14-ongoing-study/track-b-local/sibling-sweep/harness-tn14/` and `harness-master/`
  - Minimal defensive patch: `<local>/tn14-ongoing-study/track-b-local/sibling-sweep/fix-remove-double-spends-orphans.patch`

---

## 1. Executive Summary

We systematically audited every file in `mining/src/mempool/`, `mining/src/block_template/`, `mining/src/manager.rs`, `consensus/src/pipeline/virtual_processor/processor.rs` (`build_block_template` and `validate_mempool_transaction_impl`), `protocol/flows/src/flow_context.rs`, and sibling opcode pricing in `crypto/txscript/src/opcodes/mod.rs` on both `origin/tn14` (`423664c5`) and `origin/master` (`2607c462`).

We confirmed:
1. **One genuine new sibling bug (both `origin/tn14` and `origin/master`) — `Mempool::remove_double_spends` never evicts double-spending orphans from `orphan_pool` (`mining/src/mempool/handle_new_block_transactions.rs:77-92`):**
   - Directly adjacent to both `GHSA-gfj4-jqfp-c899` and `OrphanPool::remove_redeemers_of`, and **still causes real harm even after both of those are fixed**.
   - Reproduced 100% on real `TestConsensus` (`DEVNET_PARAMS`, real Schnorr signatures, real `MiningManager`, real block mining) on both `origin/tn14` and `origin/master`, including via **P2P-only `Priority::Low`** transactions (no local RPC required).
   - Fixed with a minimal 9-line defensive patch (including an explicit self-guard `orphan.id() != transaction_id` so an already-orphaned block tx still preserves and unorphans its own children). Verified `4/4` new real-consensus tests + `52/52` stock `kaspa-mining --lib` tests passing on both branches.
   - **`SECURITY.md` classification:** **Low-to-Medium** (same orphan-pool cleanup / stale-state family as `GHSA-gfj4-jqfp-c899` and `OrphanPool::remove_redeemers_of`; enables remote P2P orphan outpoint lockout via `RejectDoubleSpendOrphan` even post-`GHSA-gfj4-jqfp-c899`, and stale-UTXO ghost injection into `ready_transactions` on stock).
2. **One confirmed architectural amplification / hygiene defect (both `origin/tn14` and `origin/master`) — `VirtualProcessor::build_block_template` silently drops `invalid_transactions` whenever `tx_selector.is_successful() == true` (`< 20%` rejection fraction):**
   - Reproduced on real `TestConsensus` with **zero `orphan_pool` involvement** via `revalidate_high_priority_transactions` (`manager.rs:808`, `remove_redeemers = false`), leaving invalid child `C` stuck in `ready_transactions` even after `get_block_template` explicitly rejected `C`.
   - **`SECURITY.md` classification:** **Low / Regular correctness & fee-estimation hygiene defect** on its own (no crash/panic, no invalid block mined), though it is the exact mechanism that keeps invalid txs injected by `GHSA-gfj4-jqfp-c899`, `OrphanPool::remove_redeemers_of`, or `remove_double_spends` stuck in `ready_transactions` for up to 24h.
3. **Zero other sibling bugs** across all remaining `kaspa-mining` modules and all 4 existing private GHSAs (`GHSA-hgp8-hvrg-f3vj`, `GHSA-f7g8-7mq5-3hq4`, `GHSA-gfj4-jqfp-c899`, `GHSA-c8wc-jm6v-x83p`).

---

## 2. Detailed Verification Timeline (Europe/Brussels local time)

- `18:57:28` — Confirmed commit hashes (`wt-tn14-clean` = `423664c5`, `wt-master-clean` = `2607c462`) and verified `mining/src/` file parity (49 files, functionally identical).
- `18:58:00`–`19:03:50` — Completed line-by-line source audit of `orphan_pool.rs`, `transactions_pool.rs`, `pool.rs`, `utxo_set.rs`, `accepted_transactions.rs`, `tx.rs`, `remove_transaction.rs`, `handle_new_block_transactions.rs`, `populate_entries_and_try_validate.rs`, `replace_by_fee.rs`, `validate_and_insert_transaction.rs`, `check_transaction_limits.rs`, `check_transaction_standard.rs`, `config.rs`, `frontier.rs`, `feerate_key.rs`, `selectors.rs`, `block_template/builder.rs`, `manager.rs`, `processor.rs`, `flow_context.rs`, and `crypto/txscript/src/opcodes/mod.rs`.
- `19:08:55`–`19:09:12` — Stock `wt-tn14-clean` real-`TestConsensus` run: `1 passed; 2 failed` (`test_sibling1a` and `test_sibling1b` reproduced the bug; `test_sibling2` confirmed the `< 20%` template swallow).
- `19:09:12`–`19:09:30` — Stock `wt-master-clean` real-`TestConsensus` run: identical `1 passed; 2 failed` reproduction.
- `19:10:30`–`19:11:12` — Patched `wt-tn14-clean` (`fix-remove-double-spends-orphans.patch`): `4/4` `sibling_sweep` real-`TestConsensus` tests PASSED (including edge-case guard `test_sibling1c`); `52/52` stock `kaspa-mining --lib` tests PASSED (`1.14 s`).
- `19:12:12`–`19:13:50` — Patched `wt-master-clean` (`fix-remove-double-spends-orphans.patch`): `4/4` `sibling_sweep` real-`TestConsensus` tests PASSED; `52/52` stock `kaspa-mining --lib` tests PASSED (`1.18 s`).
- `19:13:50` — Reverted both `wt-tn14-clean` and `wt-master-clean` cleanly; verified `git status --short` is empty on both.

---

## 3. Confirmed New Findings

### Finding 1 (NEW SIBLING BUG): `Mempool::remove_double_spends` Never Cleans `orphan_pool`

- **Location:** `mining/src/mempool/handle_new_block_transactions.rs:77-92` (identical on `origin/tn14` `423664c5` and `origin/master` `2607c462`).
- **Root Cause:** When a newly mined block confirms transaction `T_block`, `handle_new_block_transactions` calls `self.remove_double_spends(transaction)`, which only queries `self.transaction_pool.get_outpoint_owner_id(&input.previous_outpoint)`. It never queries `self.orphan_pool.outpoint_orphan(&input.previous_outpoint)`.
- **Concrete Real-`TestConsensus` Proof:**
  - **`test_sibling1a` (Orphan Outpoint Lockout — persists EVEN AFTER `GHSA-gfj4-jqfp-c899` and `remove_redeemers_of` are fixed):**
    - Orphan `O` spends `[U0, M:0]` and chained orphan `O2` spends `[O:0]`. Block confirms `T_block` spending `U0`.
    - Stock output on both branches:
      `SIBLING1A: o_still_orphan=true, o2_still_orphan=true, o_good_res=Err(MempoolError(RejectDoubleSpendOrphan(...)))`
    - Dead double-spent orphan `O` (and `O2`) remain in `orphan_pool`, occupying orphan slots (capped at 500; indefinitely if `Priority::High`) and **actively blocking** any valid competing orphan `O_good` spending `[U2, M:0]` with `RejectDoubleSpendOrphan`.
  - **`test_sibling1b` (Remote P2P `Priority::Low` Ghost Injection on Stock):**
    - Same setup with P2P-only `Priority::Low` orphans `O` and `O2`. When `M` arrives after `T_block` has already confirmed on-chain:
    - Stock output on both branches:
      `SIBLING1B: accepted_len=3, o_in_txpool=true, o2_in_txpool=true, o2_in_orphans=false`
    - Dead double-spent orphan `O` is unorphaned with stale `U0`, passes real `TestConsensus` validation, enters `transaction_pool` + `ready_transactions`, and unorphans `O2` into `transaction_pool` despite `U0` already being spent on-chain.
  - **`test_sibling1c` (Edge-Case Guard Verified on Patch):**
    - Because `remove_double_spends(transaction)` runs on line 36 *before* `self.orphan_pool.remove_orphan(&transaction_id, false, TxRemovalReason::Accepted, "")` on line 37, any patch **must** guard `orphan.id() != transaction_id`; otherwise an accepted block tx that was itself still in `orphan_pool` would delete its own orphan children.
    - Patched output on both branches:
      `SIBLING1C: unorphaned_len=1, t_in_orphans=false, c_in_txpool=true`
- **Minimal Defensive Patch (`fix-remove-double-spends-orphans.patch`):**
```diff
diff --git a/mining/src/mempool/handle_new_block_transactions.rs b/mining/src/mempool/handle_new_block_transactions.rs
index 11ee42eb..387763fa 100644
--- a/mining/src/mempool/handle_new_block_transactions.rs
+++ b/mining/src/mempool/handle_new_block_transactions.rs
@@ -80,14 +80,25 @@ impl Mempool {
     }
 
     fn remove_double_spends(&mut self, transaction: &Transaction) -> RuleResult<()> {
+        let transaction_id = transaction.id();
         let mut transactions_to_remove = HashSet::new();
+        let mut orphans_to_remove = HashSet::new();
         for input in transaction.inputs.iter() {
             if let Some(redeemer_id) = self.transaction_pool.get_outpoint_owner_id(&input.previous_outpoint) {
                 transactions_to_remove.insert(*redeemer_id);
             }
+            if let Some(orphan) = self.orphan_pool.outpoint_orphan(&input.previous_outpoint)
+                && orphan.id() != transaction_id
+            {
+                orphans_to_remove.insert(orphan.id());
+            }
         }
-        transactions_to_remove.iter().try_for_each(|x| {
-            self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, format!(" favouring {}", transaction.id()).as_str())
+        let extra_info = format!(" favouring {}", transaction_id);
+        transactions_to_remove
+            .iter()
+            .try_for_each(|x| self.remove_transaction(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str()))?;
+        orphans_to_remove.iter().try_for_each(|x| {
+            self.orphan_pool.remove_orphan(x, true, TxRemovalReason::DoubleSpend, extra_info.as_str()).map(|_| ())
         })
     }
 }
```
- **`SECURITY.md` Severity:** **Low-to-Medium** (remote P2P orphan outpoint lockout & orphan-slot pollution even post-`GHSA-gfj4-jqfp-c899`; ghost double-spend injection on stock; no crash/panic, no invalid block mined). Belongs in the exact same orphan-pool cleanup bundle as `GHSA-gfj4-jqfp-c899` and `OrphanPool::remove_redeemers_of`.

### Finding 2 (ARCHITECTURAL AMPLIFICATION / HYGIENE DEFECT): `build_block_template` Silently Drops `invalid_transactions` When `is_successful() == true` (`< 20%`)

- **Location:** `consensus/src/pipeline/virtual_processor/processor.rs:1502-1505`, `mining/src/mempool/model/frontier/selectors.rs:226-233, 401-407` (`LOW_REJECTION_FRACTION = 0.2`), and `mining/src/manager.rs:153-180, 781-815`.
- **Root Cause:** Whenever `0 < overall_rejections < 0.2 * overall_candidates`, `tx_selector.is_successful()` returns `true` so template construction doesn't abort and restart on brief block-arrival races. However, `build_block_template` discards `invalid_transactions` on `Ok(BlockTemplate)` without notifying `MiningManager`.
- **Concrete Real-`TestConsensus` Proof (`test_sibling2`, ZERO `orphan_pool` involvement):**
  - Parent `P` (`Priority::High`) + child `C` (`Priority::Low`) + 5 valid txs `V1..V5` in `transaction_pool`. Competing block spends `P`'s input `U0` before `handle_new_block_transactions`.
  - `revalidate_high_priority_transactions` removes `P` with `remove_redeemers = false` (`manager.rs:808`), promoting `C` into `ready_transactions`.
  - `get_block_template` rejects `C` (`1 / 6 = 16.7% < 20%`), returns `Ok(BlockTemplate)` with `6` txs (coinbase + `V1..V5`), and leaves invalid `C` stuck in `ready_transactions`:
    `SIBLING2: p_after_reval=false, c_after_reval=true, tpl_txs=6, c_in_template=false, c_still_in_txpool=true`
  - Same stuck-ghost behavior occurs for any low-priority tx spending an output from a reorged-out block.
- **`SECURITY.md` Severity:** **Low / Regular correctness & fee-estimation hygiene defect** on its own (no crash/panic, no invalid block mined; upstream mempool invariants are the primary fix, and returning/evicting `invalid_transactions` asynchronously from `build_block_template` would be a clean defense-in-depth improvement).

---

## 4. Audited Areas Verified Clean (NOT A BUG)

| Module / Area | What Was Checked | Verdict & Why It Is Safe |
| --- | --- | --- |
| `orphan_pool.rs` (other than `remove_redeemers_of`) | `add_orphan`, `remove_orphan`, `remove_single_orphan`, `limit_orphan_pool_size`, `expire_low_priority_transactions`, `update_orphans_after_transaction_removed` (`remove_redeemers=false`), duplicate inputs | **CLEAN.** `validate_tx_in_isolation` rejects duplicate inputs before `try_add_orphan`; `remove_single_orphan` cleans incoming/outgoing `chained_orphans` and `outpoint_owner_id` accurately; `remove_redeemers=false` clears parent `entries[i]` to `None`. |
| `transactions_pool.rs` | `add_mempool_transaction`, `remove_transaction` (including diamond DAGs), `limit_transaction_count`, `update_revalidated_transaction`, `collect_expired_low_priority_transactions` | **CLEAN.** Diamond DAG removal visits each node once via BFS `visited` set and cleans `ready_transactions`, `spenders`, and `estimated_size`. `limit_transaction_count` guards `has_parent_in_set(&redeemers)` and both count & byte limits. |
| `remove_transaction.rs` | Multi-double-spend and expiry loops where a descendant is already removed by an earlier parent removal | **CLEAN.** Guarded by `if !self.transaction_pool.has(transaction_id) { return Ok(()); }`. |
| `frontier.rs`, `feerate_key.rs`, `selectors.rs` | `Ord` total order, `total_mass` add/sub, lane & gas tracking on select/reject | **CLEAN.** `total_cmp` + `fee` + `tx.id()` is a strict total order; lane/gas accounting is exact on reject. |
| `replace_by_fee.rs` | All RBF policies (`Forbidden`, `Allowed`, `Mandatory`) | **CLEAN** beyond already-filed `GHSA-f7g8-7mq5-3hq4` (self-ancestor conflict). |
| `validate_and_insert_transaction.rs` & `manager.rs::validate_and_insert_transaction_batch` | Batch insertion of chained `[A, B]` | **NOT A SECURITY BUG.** Batch pre-validation runs before `A` enters `transaction_pool`, so `B` is orphaned until `A` is mined (documented "independent ones" limitation; self-heals on next block). No new sibling beyond `GHSA-hgp8-hvrg-f3vj` and `GHSA-gfj4-jqfp-c899`. |
| `check_transaction_limits.rs` & `check_transaction_standard.rs` | Isolation & contextual mass/gas/standardness checks on `tn14` vs `master` | **CLEAN.** Functionally identical across both branches; bounds checked before consensus script execution. |
| `crypto/txscript/src/opcodes/mod.rs` (sibling check for `GHSA-c8wc-jm6v-x83p`) | Every hash, PQ, field, and ZK opcode (`OpZkPrecompile`, `OpBlake2b*`, `OpSha256`, `OpBlake3*`, `OpSphincs`, `OpWotsC`, `OpBlake2s`, `OpField*`, `OpMerkleFold`) | **CLEAN.** Every single one calls `vm.consume_script_units(...)` except `OpSigHash` (already `GHSA-c8wc-jm6v-x83p`) and classic `OpCheckSig*` (priced via `sig_op_count`). |

---

## 5. Recommendation

1. **Bundle `OrphanPool::remove_redeemers_of` (TO-89 / Round 6) + `Mempool::remove_double_spends` orphan cleanup (this sweep) together** into **Round 7 Grok Build ↔ Grok Bot adversarial cross-audit** (verifying both patches applied *simultaneously* on `origin/tn14` and `origin/master`, plus verifying that `remove_double_spends` still fixes the orphan lockout even when `GHSA-gfj4-jqfp-c899`'s repopulate patch is also applied).
2. **Hold posting to GitHub until Round 7 finishes** — and even after Round 7, consider whether to hold until maintainers respond to our 4 open advisories (or, if stp approves posting, fold BOTH `remove_redeemers_of` and `remove_double_spends` into a **single, ultra-concise** private follow-up on `GHSA-gfj4-jqfp-c899` so maintainers get one complete orphan-pool cleanup package rather than piecemeal comments).
3. Keep Finding 2 (`build_block_template` `< 20%` swallow) out of any security advisory headline — at most a 1-sentence technical note on why injected ghosts persist, or a separate ordinary public issue later (strictly without mentioning any private GHSA).
