# GHSA-f7g8-7mq5-3hq4 — Self-RBF / ancestor-RBF inserts permanently unmineable ghost transaction into mempool ready_transactions (P2P & RPC)

> **PRIVATE ARCHIVE — DO NOT PUBLISH.** This file reproduces an unpatched, unpublished private GitHub security advisory. It must stay in this private repository until upstream maintainers patch and publish the advisory.

Snapshot fetched live from GitHub at 2026-12-27 17:40:48 Brussels (UTC+1) via `gh api /repos/kaspanet/rusty-kaspa/security-advisories/GHSA-f7g8-7mq5-3hq4`.

## Live GitHub fields

| Field | Value |
| --- | --- |
| GHSA ID | `GHSA-f7g8-7mq5-3hq4` |
| Advisory URL | https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-f7g8-7mq5-3hq4 |
| Title (summary) | Self-RBF / ancestor-RBF inserts permanently unmineable ghost transaction into mempool ready_transactions (P2P & RPC) |
| Severity | medium |
| State | `triage` |
| Submission accepted | false |
| CVE | — (null) |
| CVSS vector / score | — (null) / — (null) |
| CWEs | — (none) |
| Author / reporter | `STP-KAS` |
| Created (submitted) | 2026-12-25 13:15:12 Brussels (UTC+1) · source `2026-12-25T12:15:12Z` |
| Updated | 2026-12-25 13:15:12 Brussels (UTC+1) · source `2026-12-25T12:15:12Z` |
| Published | — (null) |
| Closed | — (null) |
| Withdrawn | — (null) |
| Thread comments | 1 |

## Affected packages

| Ecosystem | Package | Vulnerable range | Patched versions |
| --- | --- | --- | --- |
| rust | `kaspa-mining` | `<= 2.3.0` | — (null, no patched version recorded) |

## Cross-references

- Public Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — state `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) · source `2026-12-25T12:15:14Z`, 0 comments.
- Public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — state `closed`, merged `true` at 2026-12-27 13:15:12 Brussels (UTC+1) · source `2026-12-27T12:15:12Z`, base `tn14`.
- Relation: No reference to Issue #1215 or PR #1233 appears in this advisory's body or thread comments. (The body does reference public issue #1212 and PR #1150.)

## Description (exact body from GitHub)

<!-- BEGIN EXACT GITHUB DESCRIPTION -->
### Summary

A transaction `R` that simultaneously double-spends an input of an in-mempool transaction `P` **and** spends an output of `P` (or any in-pool descendant `C` of `P`) with `feerate(R) > feerate(P)` passes mempool validation, evicts `P` (and its redeemers `C`) via Replace-By-Fee, and is inserted into `transaction_pool` and `ready_transactions` as a permanently unmineable ghost transaction.

This is reachable remotely over **P2P transaction relay** (`RbfPolicy::Allowed`, `protocol/flows/src/v10/txrelay/flow.rs:233`) as well as via **RPC** `submit_transaction_replacement` (`RbfPolicy::Mandatory`, `protocol/flows/src/flow_context.rs:712`).

---

### Affected Versions & Origin History

- Verified on upstream `v2.3.0` (`2607c462`) and PR #1150 HEAD (`3550f8d5`).
- Code locations:
  - `mining/src/mempool/replace_by_fee.rs:28-55` (`get_replace_by_fee_constraint`) and `94-135` (`execute_replace_by_fee`) — introduced in `56c19c995`, touched in `#868`, `#995`, `#1089`.
  - `mining/src/mempool/validate_and_insert_transaction.rs:78-137` (`post_validate_and_insert_transaction`).
- Distinct from public issue `#1212` (which covers RBF replacement without ancestor-conflict self-spending) and PR `#1150` (dual-pool eviction / outpoint owner unindexing).

---

### Mechanism & Impact

1. Transaction `P` is in `transaction_pool` spending confirmed UTXO `U0` (optionally with descendant `C` spending `P:0`).
2. Incoming transaction `R` spends **both** `U0` (double-spending `P`) **and** `P:0` (or `C:0`), with `feerate(R) > feerate(P)`.
3. `populate_mempool_entries` populates `R`'s unconfirmed input from `P`/`C` in `transaction_pool`; consensus validation passes (`Ok(())`).
4. `execute_replace_by_fee` removes `P` (and all redeemers `C`), destroying `R`'s own parent, and `transaction_pool.add_transaction` inserts `R` directly into `transaction_pool` and `ready_transactions` (since `P`/`C` is now gone, `parents.is_empty() == true`).
5. **Impact:**
   - **Non-mining nodes (relays / explorers / RPC nodes):** `R` remains in `ready_transactions` for 24 hours, locking `U0` and accepting unmineable child chains `R -> R2 -> ...`.
   - **Mining nodes:** `get_block_template` selects `R` and fails consensus validation (`TxRuleError::MissingTxOutpoints`), wasting template-build cycles. Because `MissingTxOutpoints` removes with `remove_redeemers = false`, a 5-deep chain `R -> R2 -> R3 -> R4 -> R5` exhausts `DEFAULT_MAXIMUM_BUILD_BLOCK_TEMPLATE_ATTEMPTS = 5`, forcing fallback to `TemplateBuildMode::Infallible`.
6. **Concurrent race variant:** Between `pre_validate_and_populate_transaction` (read lock) and `post_validate_and_insert_transaction` (write lock), if a mempool parent is concurrently evicted or RBF'd, a child can also be inserted with a stale `UNACCEPTED_DAA_SCORE` entry.

---

### Reproducible Proof (Verified `2026-12-25 12:13`–`12:19`, `Europe/Brussels` `UTC+1`, Linux x86_64, Grok Bot)

Both direct (`P -> R` via P2P `RbfPolicy::Allowed`) and descendant (`P -> C -> R` via RPC `RbfPolicy::Mandatory`) cases were reproduced with unit tests in `mining/src/manager_tests.rs` against upstream `v2.3.0` (`2607c462`) and `3550f8d5`:

- **Before fix (`2026-12-25 12:13`, `cargo test -p kaspa-mining --lib manager_tests::tests::audit_f -- --nocapture`):**
  - `audit_f2_self_rbf_spends_replaced_parent_output`: `[audit_f2_direct] P2P Allowed result: Ok(1) | after R: P_in_pool=false R_in_pool=true` -> **FAILED** (ghost `R` accepted into `transaction_pool`).
  - `audit_f2_ancestor_rbf_spends_replaced_descendant_output`: `[audit_f2_descendant] after R: P=false C=false R=true` -> **FAILED** (cascade-removed `C` and inserted `R` spending non-existent `C:0`).
- **After fix (`2026-12-25 12:18`):** Both tests return `Err(MempoolError(RejectImpossibleOutpoint))`, leaving `P` and `C` intact; full `cargo test -p kaspa-mining --lib` passes **`98 passed; 0 failed`**.

---

### Verified Minimal Fix (`git apply --check CLEAN` on `3550f8d5`)

1. Add `Mempool::check_rbf_no_ancestor_conflict` called in both `get_replace_by_fee_constraint` and `execute_replace_by_fee` to reject with `RuleError::RejectImpossibleOutpoint` if `transaction.has_parent_in_set(&removed_set)` (all double-spend owners plus their in-pool redeemers).
2. Add a defense-in-depth check in `post_validate_and_insert_transaction` verifying that every `UNACCEPTED_DAA_SCORE` input's parent still exists in `transaction_pool` or `accepted_transactions` under the write lock.

```diff
diff --git a/mining/src/mempool/replace_by_fee.rs b/mining/src/mempool/replace_by_fee.rs
index b730e37e..47a9c516 100644
--- a/mining/src/mempool/replace_by_fee.rs
+++ b/mining/src/mempool/replace_by_fee.rs
@@ -1,8 +1,14 @@
-use crate::mempool::{
-    Mempool,
-    errors::{RuleError, RuleResult},
-    model::tx::{DoubleSpend, MempoolTransaction, TxRemovalReason},
-    tx::RbfPolicy,
+use crate::{
+    mempool::{
+        Mempool,
+        errors::{RuleError, RuleResult},
+        model::{
+            pool::Pool,
+            tx::{DoubleSpend, MempoolTransaction, TxRemovalReason},
+        },
+        tx::RbfPolicy,
+    },
+    model::TransactionIdSet,
 };
 use kaspa_consensus_core::tx::{MutableTransaction, Transaction};
 use std::sync::Arc;
@@ -31,6 +37,7 @@ impl Mempool {
                 if double_spends.is_empty() {
                     Ok(None)
                 } else {
+                    self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                     let mut feerate_threshold = 0f64;
                     for double_spend in double_spends {
                         // We take the max over all double spends as the required threshold
@@ -46,6 +53,7 @@ impl Mempool {
                 match double_spends.len() {
                     0 => Err(RuleError::RejectRbfNoDoubleSpend),
                     1 => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let feerate_threshold = self.get_double_spend_feerate(&double_spends[0])?;
                         Ok(Some(feerate_threshold))
                     }
@@ -96,6 +104,7 @@ impl Mempool {
                 match double_spends.is_empty() {
                     true => Ok(None),
                     false => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let removed = self.validate_double_spending_transaction(transaction, &double_spends[0])?.mtx.tx.clone();
                         for double_spend in double_spends.iter().skip(1) {
                             // Validate the feerate threshold is passed for all double spends
@@ -120,6 +129,7 @@ impl Mempool {
                 match double_spends.len() {
                     0 => Err(RuleError::RejectRbfNoDoubleSpend),
                     1 => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let removed = self.validate_double_spending_transaction(transaction, &double_spends[0])?.mtx.tx.clone();
                         self.remove_transaction(
                             &double_spends[0].owner_id,
@@ -135,6 +145,21 @@ impl Mempool {
         }
     }
 
+    /// Reject an RBF candidate that also spends an output of any transaction it would evict
+    /// (directly or via redeemer cascade), preventing permanently unmineable ghost transactions.
+    fn check_rbf_no_ancestor_conflict(&self, transaction: &MutableTransaction, double_spends: &[DoubleSpend]) -> RuleResult<()> {
+        let mut removed_set = TransactionIdSet::default();
+        for double_spend in double_spends {
+            if removed_set.insert(double_spend.owner_id) {
+                removed_set.extend(self.transaction_pool.get_redeemer_ids_in_pool(&double_spend.owner_id));
+            }
+        }
+        if transaction.has_parent_in_set(&removed_set) {
+            return Err(RuleError::RejectImpossibleOutpoint);
+        }
+        Ok(())
+    }
+
     fn get_double_spend_feerate(&self, double_spend: &DoubleSpend) -> RuleResult<f64> {
         let owner = self.transaction_pool.get_double_spend_owner(double_spend)?;
         // RBF compares both transactions under the current mempool policy.
diff --git a/mining/src/mempool/validate_and_insert_transaction.rs b/mining/src/mempool/validate_and_insert_transaction.rs
index 5ab8be97..518a817e 100644
--- a/mining/src/mempool/validate_and_insert_transaction.rs
+++ b/mining/src/mempool/validate_and_insert_transaction.rs
@@ -78,6 +78,18 @@ impl Mempool {
         self.validate_transaction_limits_in_context(&transaction)?;
         self.validate_transaction_std_in_context(&transaction)?;
 
+        // Verify that any unconfirmed parent UTXO populated before releasing the read lock still
+        // exists in the transaction pool or was accepted into consensus (guards against concurrent
+        // parent eviction/RBF inserting an unmineable ghost transaction).
+        for (input, entry) in transaction.tx.inputs.iter().zip(transaction.entries.iter()) {
+            if entry.as_ref().is_some_and(|e| e.block_daa_score == UNACCEPTED_DAA_SCORE) {
+                let parent_id = &input.previous_outpoint.transaction_id;
+                if !self.transaction_pool.has(parent_id) && !self.accepted_transactions.has(parent_id) {
+                    return Err(RuleError::RejectMissingOutpoint);
+                }
+            }
+        }
+
         // Check double spends and try to remove them if the RBF policy requires it
         let removed_transaction = self.execute_replace_by_fee(&transaction, rbf_policy)?;
```

<!-- END EXACT GITHUB DESCRIPTION -->

## Advisory thread comments (1)

### Comment 1 — `STP-KAS` — 2026-12-26 13:36:32 Brussels (UTC+1) · source `2026-12-26T12:36:32Z`

<!-- BEGIN EXACT GITHUB COMMENT 1 -->
### Follow-up: Audited v2 Candidate Patch & Verification Notes (2026-12-26)

Hello maintainers — sharing a local v2 candidate fix and verification log for this advisory, after running two rounds of adversarial cross-audit between Grok Bot and Grok Build on our local checkout.

#### Local Audit & Test Timeline (Europe/Brussels local time)
- `2026-12-26 13:00:08`–`2026-12-26 13:13:55`: Refined candidate fix (`finding2-self-rbf-ancestor-conflict-v2.patch`) with asserting unit tests and ran `kaspa-mining` tests locally.
- `2026-12-26 13:14:07`–`2026-12-26 13:30:14`: Independent adversarial re-audit by Grok Build (`exit=0`, `964.6 s`).
- `2026-12-26 13:30:20`–`2026-12-26 13:31:40`: Line-by-line counter-audit by Grok Bot against source, test files, and P2P relay error handling.

#### Summary of v2 Candidate Fix
1. **`mining/src/mempool/replace_by_fee.rs:37-161`**: Added `check_rbf_no_ancestor_conflict` across both feerate-threshold and execution paths (`RbfPolicy::Allowed` and `RbfPolicy::Mandatory`). It builds `removed_set` from each double-spend owner plus `self.transaction_pool.get_redeemer_ids_in_pool(&double_spend.owner_id)` and rejects with `RuleError::RejectImpossibleOutpoint` if `transaction.has_parent_in_set(&removed_set)`. This blocks self-RBF, direct child-of-evicted, and grandchild-of-evicted ghost insertions.
2. **`mining/src/mempool/validate_and_insert_transaction.rs:81-92`**: Before executing RBF, verify that any input whose populated `UtxoEntry` carries `block_daa_score == UNACCEPTED_DAA_SCORE` (`u64::MAX`) still has its `parent_id` present in `self.transaction_pool`; otherwise reject with `RuleError::RejectMissingOutpoint`, preventing both ghost insertion after concurrent eviction and stale `UNACCEPTED_DAA_SCORE` entries after a parent is mined.
3. **Peer-ban safety check (`protocol/flows/src/v10/txrelay/flow.rs:236-252`):** Verified that only `RuleError::RejectInvalid(tx_id)` disconnects a peer; both `RuleError::RejectImpossibleOutpoint` and `RuleError::RejectMissingOutpoint` fall into `Err(_) => {}` (silent drop, no disconnect, no ban).

#### Verified Local Test Results
- Command: `cargo test -p kaspa-mining --lib -- --skip test_repro_orphan_pool_duplicate_eviction_panic`
- Result: **`68 passed; 0 failed; 0 ignored; 1 filtered out`** (`0.95 s`), including asserting tests:
  - `tb_f2_self_rbf`
  - `tb_f2_ancestor_rbf`
  - `tb_f2_ancestor_rbf_spends_replaced_grandchild_output`
  - `tb_f2_stale_unaccepted_daa_score_rejected_when_parent_accepted`

#### Honest Tradeoff from Our Round 2 Cross-Audit
- **Just-mined parent resubmit tradeoff (`[GB2-14]`):** Rejecting stale `UNACCEPTED_DAA_SCORE` entries via non-banning `RuleError::RejectMissingOutpoint` means that if an unconfirmed parent is mined into consensus during the narrow window between `populate_mempool_entries` (read lock) and `validate_and_insert_transaction` (write lock), the child submission is rejected and must be resubmitted (at which point it populates cleanly against consensus UTXOs). Our cross-audit judged this fail-closed behavior safe and preferable to retaining a stale `u64::MAX` `UtxoEntry`, though we wanted to call out the tradeoff explicitly.

#### Unified Diff (`finding2-self-rbf-ancestor-conflict-v2.patch`)
```diff
diff --git a/mining/src/mempool/replace_by_fee.rs b/mining/src/mempool/replace_by_fee.rs
index b730e37e..47a9c516 100644
--- a/mining/src/mempool/replace_by_fee.rs
+++ b/mining/src/mempool/replace_by_fee.rs
@@ -1,8 +1,14 @@
-use crate::mempool::{
-    Mempool,
-    errors::{RuleError, RuleResult},
-    model::tx::{DoubleSpend, MempoolTransaction, TxRemovalReason},
-    tx::RbfPolicy,
+use crate::{
+    mempool::{
+        Mempool,
+        errors::{RuleError, RuleResult},
+        model::{
+            pool::Pool,
+            tx::{DoubleSpend, MempoolTransaction, TxRemovalReason},
+        },
+        tx::RbfPolicy,
+    },
+    model::TransactionIdSet,
 };
 use kaspa_consensus_core::tx::{MutableTransaction, Transaction};
 use std::sync::Arc;
@@ -31,6 +37,7 @@ impl Mempool {
                 if double_spends.is_empty() {
                     Ok(None)
                 } else {
+                    self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                     let mut feerate_threshold = 0f64;
                     for double_spend in double_spends {
                         // We take the max over all double spends as the required threshold
@@ -46,6 +53,7 @@ impl Mempool {
                 match double_spends.len() {
                     0 => Err(RuleError::RejectRbfNoDoubleSpend),
                     1 => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let feerate_threshold = self.get_double_spend_feerate(&double_spends[0])?;
                         Ok(Some(feerate_threshold))
                     }
@@ -96,6 +104,7 @@ impl Mempool {
                 match double_spends.is_empty() {
                     true => Ok(None),
                     false => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let removed = self.validate_double_spending_transaction(transaction, &double_spends[0])?.mtx.tx.clone();
                         for double_spend in double_spends.iter().skip(1) {
                             // Validate the feerate threshold is passed for all double spends
@@ -120,6 +129,7 @@ impl Mempool {
                 match double_spends.len() {
                     0 => Err(RuleError::RejectRbfNoDoubleSpend),
                     1 => {
+                        self.check_rbf_no_ancestor_conflict(transaction, &double_spends)?;
                         let removed = self.validate_double_spending_transaction(transaction, &double_spends[0])?.mtx.tx.clone();
                         self.remove_transaction(
                             &double_spends[0].owner_id,
@@ -135,6 +145,21 @@ impl Mempool {
         }
     }
 
+    /// Reject an RBF candidate that also spends an output of any transaction it would evict
+    /// (directly or via redeemer cascade), preventing permanently unmineable ghost transactions.
+    fn check_rbf_no_ancestor_conflict(&self, transaction: &MutableTransaction, double_spends: &[DoubleSpend]) -> RuleResult<()> {
+        let mut removed_set = TransactionIdSet::default();
+        for double_spend in double_spends {
+            if removed_set.insert(double_spend.owner_id) {
+                removed_set.extend(self.transaction_pool.get_redeemer_ids_in_pool(&double_spend.owner_id));
+            }
+        }
+        if transaction.has_parent_in_set(&removed_set) {
+            return Err(RuleError::RejectImpossibleOutpoint);
+        }
+        Ok(())
+    }
+
     fn get_double_spend_feerate(&self, double_spend: &DoubleSpend) -> RuleResult<f64> {
         let owner = self.transaction_pool.get_double_spend_owner(double_spend)?;
         // RBF compares both transactions under the current mempool policy.
diff --git a/mining/src/mempool/validate_and_insert_transaction.rs b/mining/src/mempool/validate_and_insert_transaction.rs
index d286938c..4d7dd479 100644
--- a/mining/src/mempool/validate_and_insert_transaction.rs
+++ b/mining/src/mempool/validate_and_insert_transaction.rs
@@ -78,6 +78,19 @@ impl Mempool {
         self.validate_transaction_limits_in_context(&transaction)?;
         self.validate_transaction_std_in_context(&transaction)?;
 
+        // Verify that any unconfirmed parent UTXO populated before releasing the read lock still
+        // exists in the transaction pool. If parent_id left the pool (whether via concurrent
+        // eviction/RBF OR block acceptance into consensus), reject so we never insert a ghost
+        // transaction or retain a stale UNACCEPTED_DAA_SCORE (u64::MAX) UtxoEntry for a confirmed parent.
+        for (input, entry) in transaction.tx.inputs.iter().zip(transaction.entries.iter()) {
+            if entry.as_ref().is_some_and(|e| e.block_daa_score == UNACCEPTED_DAA_SCORE) {
+                let parent_id = &input.previous_outpoint.transaction_id;
+                if !self.transaction_pool.has(parent_id) {
+                    return Err(RuleError::RejectMissingOutpoint);
+                }
+            }
+        }
+
         // Check double spends and try to remove them if the RBF policy requires it
         let removed_transaction = self.execute_replace_by_fee(&transaction, rbf_policy)?;
```

#### Question for Maintainers
All reproduction and testing for this advisory has remained strictly local. Would you like us to run any controlled validation on public TN14, or should we keep all testing strictly local while this is in triage?

If this follow-up feels like noise or is unhelpful, please let us know and we will stop immediately.

<!-- END EXACT GITHUB COMMENT 1 -->

## Raw snapshots

- [`raw/GHSA-f7g8-7mq5-3hq4.json`](raw/GHSA-f7g8-7mq5-3hq4.json) — advisory JSON as returned by the GitHub API
- [`raw/GHSA-f7g8-7mq5-3hq4.comments.json`](raw/GHSA-f7g8-7mq5-3hq4.comments.json) — thread comments JSON

---
[Disclaimer](../DISCLAIMER.md)
