# Local Isolated `origin/tn14` Audit — Orphan Pool, Deep Chained Eviction, RBF, and PQ/Field/MerkleFold Opcodes

- **Date / Window:** `2026-12-26 16:29:13` – `16:40:00` (Europe/Brussels local time)
- **Tooling / Operator:** Grok Bot (`TN10 ops`), Linux box (`linux`), strictly local — **zero public TN14 traffic, zero mainnet contact**
- **Target Checkout:** `<local>/tn14-ongoing-study/track-b-local/wt-tn14-clean` at commit `423664c5d554ff7fbeaa85845d6d74962ac4f43c` (`Testnet14 guide (#1218)`). Identical `mining/`, `crypto/txscript/`, `crypto/field-tower/`, and `consensus/` code to `origin/tn14` HEAD `650f712c` (PR `#1222` only added a second TN14 DNS seeder).
- **Disclosure Status:** **STRICTLY LOCAL / PRIVATE.** Contains a newly verified P2P-triggerable ghost-transaction bug affecting both `origin/tn14` and `origin/master` (`mining/src/mempool/model/orphan_pool.rs:233-245`). Do **not** publish to `STP-KAS/tn-master` or any public channel prior to Round 6 Grok Build adversarial cross-audit and `SECURITY.md` private disclosure.

---

## 1. Read-Only Upstream Watch (`2026-12-26 16:29:26`)

Checked via `gh api` against `kaspanet/rusty-kaspa`:

| Item | State | Last Updated (Brussels) | Notes |
|---|---|---|---|
| `GHSA-hgp8-hvrg-f3vj` | `triage` | `2026-12-24 21:33:50` | No new maintainer replies |
| `GHSA-f7g8-7mq5-3hq4` | `triage` | `2026-12-25 13:15:12` | No new maintainer replies |
| `GHSA-gfj4-jqfp-c899` | `triage` | `2026-12-25 15:37:05` | No new maintainer replies |
| `GHSA-c8wc-jm6v-x83p` | `triage` | `2026-12-25 16:09:23` | No new maintainer replies |
| PR `#1150` (`master`) | `open` (`3550f8d5`, 5 comments) | `2026-12-25 18:42:18` | No new replies or merges |
| PR `#1221` (`master`) | `open` (`6b616f70`, 7 comments) | `2026-12-25 19:36:22` | No new replies or merges |
| PR `#1229` (`master`) | `open` (`46ace47e`, 0 comments) | `2026-12-26 04:16:03` | No new replies or merges |
| `origin/tn14` HEAD | `650f712c` (PR `#1222`) | `2026-12-26 13:26:12` | No commits merged since `650f712c` |

---

## 2. Baseline Local Test Runs (`16:30:52` – `16:33:09`)

All baseline suites on `wt-tn14-clean` (`423664c5`) passed cleanly:
- `cargo test -p kaspa-field-tower --lib`: `0 failed` (unit tests live in `kaspa-txscript::field::tests`)
- `cargo test -p kaspa-txscript --lib`: `176 passed; 0 failed; 3 ignored` (`1.89s`)
- `cargo test -p kaspa-txscript --test field_and_hash_chain_fuzz`: `5 passed; 0 failed` (`2.31s`)
- `cargo test -p kaspa-consensus-core mass`: `9 passed; 0 failed` (`0.00s`)
- `cargo test -p kaspa-mining --lib`: `52 passed; 0 failed` (`0.95s`)

---

## 3. NEW VERIFIED FINDING (Private / Do Not Publish) — `OrphanPool::remove_redeemers_of` Is a 100% No-Op, Allowing Ghost Transaction Injection via Mempool Parents

### Affected Code (Verified on both `origin/tn14` `423664c5`/`650f712c` and `origin/master`)
- `mining/src/mempool/remove_transaction.rs:18-39`
- `mining/src/mempool/model/orphan_pool.rs:233-259`
- `mining/src/mempool/model/pool.rs:71-93`
- `consensus/src/pipeline/virtual_processor/utxo_validation.rs:405-427`

### Exact Root Cause
1. In `Mempool::remove_transaction` (`remove_transaction.rs:18-20`), if `transaction_id` is in `orphan_pool`, it returns early. Otherwise, at line 35 it removes `tx` from `self.transaction_pool` and at line 37 calls:
   ```rust
   let txs = self.orphan_pool.update_orphans_after_transaction_removed(&tx, remove_redeemers)?;
   ```
2. In `OrphanPool::update_orphans_after_transaction_removed` (`orphan_pool.rs:243-245`), when `remove_redeemers == true` (used by **RBF**, **mempool eviction / `MakingRoom`**, **on-chain double-spend**, and **low-priority expiration**), it returns early via:
   ```rust
   if remove_redeemers {
       return self.remove_redeemers_of(&removed_transaction_id);
   }
   ```
3. `OrphanPool::remove_redeemers_of` (`orphan_pool.rs:233-235`) calls `self.get_redeemer_ids_in_pool(transaction_id)` on `OrphanPool`.
4. `Pool::get_redeemer_ids_in_pool` (`pool.rs:76`) starts with `if let Some(transaction) = self.get(transaction_id)`. Because `removed_transaction` lived in `transaction_pool` and **not** in `orphan_pool`, `self.orphan_pool.get(&removed_transaction_id)` is **unconditionally `None`** (and `chained_orphans` has no edge from `removed_transaction_id` anyway).
5. `remove_redeemers_of` has **no other caller** in the codebase. It is a **100% silent no-op**.
6. Consequently, when a mempool parent `P` is removed with `remove_redeemers = true`:
   - Orphan redeemers `O1` (and any orphan descendants `O2...`) are **never removed** from `orphan_pool`.
   - `O1.mtx.entries[i]` (previously populated with `Some(UtxoEntry { block_daa_score: UNACCEPTED_DAA_SCORE, .. })` from `P`) is **never cleared to `None`** (the clearing loop at `orphan_pool.rs:247-257` only runs when `remove_redeemers == false`).
7. When `O1`'s other missing input `M` is later mined in a block (or enters mempool and is mined):
   - `O1` is unorphaned and passed to `validate_mempool_transaction`.
   - `populate_mempool_transaction_in_utxo_context` (`utxo_validation.rs:412`) sees `mutable_tx.entries[0].is_some()` and **skips UTXO lookup** for dead `P:0`.
   - `O1` passes validation against the **non-existent/dead parent `P:0`** and is inserted into `transaction_pool.ready_transactions` as a **permanently unmineable ghost transaction**, which `BlockTemplateBuilder` selects into block templates (where real consensus rejects it for `MissingTxOutpoints`, wasting template cycles and distorting `FeerateEstimator`).

### Relationship to `GHSA-gfj4-jqfp-c899`
- `GHSA-gfj4-jqfp-c899` targets stale **confirmed** UTXO entries in `orphan_pool` after an on-chain spend.
- This finding targets stale **unaccepted mempool** UTXO entries (`UNACCEPTED_DAA_SCORE`) caused by the broken `OrphanPool::remove_redeemers_of` no-op on `remove_redeemers = true`.
- **Important:** Even if `GHSA-gfj4-jqfp-c899` were patched by only re-verifying confirmed UTXO entries, this bug would **still** allow P2P ghost-transaction injection (via RBF, mempool eviction, or on-chain double-spend — the latter two requiring **zero RBF**). Recommend cross-auditing in Round 6 and either filing as a new private GHSA or adding as a private follow-up on `GHSA-gfj4-jqfp-c899` (checking `SECURITY.md` and maintainer preference).

### Verified Proof (`16:38:51`)
Temporary integration test `mining/tests/tmp_tn14_audit_areas_ab.rs` (cleaned up after run) using `MiningManager::new_with_extended_config` + `TESTNET14_PARAMS` + `MassCalculator::new_with_consensus_params(&TESTNET14_PARAMS)`:
- `area_a2_deep_chained_eviction_and_orphan_cleanup`: evicting depth-28 chain `C0..C27` left attached orphan chain `O1 -> O2` leaked in `orphan_pool` (`o1_leaked=true o2_leaked=true orphans_remaining=2`).
- `area_b2_multi_input_rbf_with_children_and_orphans`: RBF replacing `P1 -> C1 -> C2` left orphan `O1` spending `C2` leaked in `orphan_pool` with `o1_stale_entry=true`.
- `area_a4_orphan_pool_remove_redeemers_noop_injects_ghost_tx`: RBF-replacing `P` and mining `M` unorphaned `O1` directly into `transaction_pool` and into `get_block_template` without `P` (`AREA_A4_GHOST_TX_REPRODUCED o1_in_tx_pool=true o1_in_template=true p_in_template=false`).

### Suggested Fix (To Verify Against Real `TestConsensus` in Round 6)
In `OrphanPool::update_orphans_after_transaction_removed` (`mining/src/mempool/model/orphan_pool.rs:237-259`):
- Look up direct orphan redeemers via `self.outpoint_owner_id` for each output `(removed_transaction_id, 0..outputs.len())`, then call `self.remove_orphan(&orphan_id, true, TxRemovalReason::Muted, "")` for each (which removes both the direct orphan and its transitive orphan descendants cleanly and deduplicates multi-output spends).
- Additionally (defense-in-depth alongside `GHSA-gfj4-jqfp-c899`), clear cached `entries` on unorphaning before re-populating from `transaction_pool` + consensus UTXO set.

---

## 4. Area-by-Area Verification Summary

### Area A — Orphan Pool & Deep Chained-Child Eviction (`16:38:51`)
- **Orphan flood (`area_a1`):** `1,200` `Priority::Low` 64 KB / PQ-script orphans flooded against `maximum_orphan_transaction_count = 500` in `87 ms`; cap held strictly at `<= 500`, duplicate/double-spend orphans cleanly rejected, DAA expiration cleared all `500` with `0` leaks, and `500` `Priority::High` orphans + 1 cleanly returned `RejectOrphanPoolIsFull(500, 500)`.
- **Deep chain eviction (`area_a2`):** Depth-28 64 KB `Priority::Low` chain (`C0..C27`) evicted in `504 µs` (`0.50 ms`, no quadratic blowup, no panics, no `estimated_size` underflow on drain). Exposed the `orphan_pool::remove_redeemers_of` no-op bug on attached `O1 -> O2`.
- **Deep chain unorphaning (`area_a3`):** 19 reverse-inserted chained orphans (`C1..C19`) unorphaned cleanly in `handle_new_block_transactions` when `C0` was mined (`19/19` unorphaned, `0` stuck, `0` panics, clean drain to `estimated_size == 0`).

### Area B — RBF Invariants & Remove-Before-Size-Check (`16:38:51`)
- **Remove-before-size-check (`area_b1`):** Confirmed the documented silent-drop behavior at `validate_and_insert_transaction.rs:82-94`: at a `210 KB` ceiling with 3× `Priority::High` 64 KB txs + 1× small `Priority::Low` victim `V` (`0.01 KAS` fee), submitting a 64 KB higher-feerate replacement `R` (`200 KAS` fee) removed `V` via `execute_replace_by_fee` and then rejected `R` with `RejectMempoolIsFull`. **No panic and no state corruption:** `spenders`, `ready_transactions`, and `estimated_size` remained consistent (re-inserting a small tx spending `V`'s input succeeded cleanly, and full drain passed `assert_eq!(0, self.estimated_size)`).
- **Multi-input RBF with children (`area_b2`):**
  - `RbfPolicy::Allowed` beating `P1` but not `P2`: rejected atomically (`RejectDoubleSpendInMempool`), `P1`, `C1`, `C2`, `O1`, `P2` all intact.
  - `RbfPolicy::Mandatory` with 2 conflicts: rejected cleanly with `RejectRbfTooManyDoubleSpendingTransactions`, all intact.
  - `RbfPolicy::Allowed` beating both `P1` and `P2`: `P1`, `C1`, `C2`, `P2` cleanly removed, `R` inserted and selected into block template; exposed the same `orphan_pool::remove_redeemers_of` no-op on `O1`.
- **High-mass PQ RBF (`area_b3`):** 64 KB + `OpSphincs`/`OpWotsC`/`OpBlake2s` scripts under `TESTNET14_PARAMS` mass cofactors: lower-feerate replacement rejected cleanly, higher-feerate replacement succeeded cleanly, full drain passed `estimated_size == 0`.
- **Production panic sweep (`mining/src/mempool/`):** All 123 grep hits audited; no new reachable production panic/unwrap site beyond the already-filed `GHSA-hgp8-hvrg-f3vj` (`validate_and_insert_transaction.rs:123`).

### Area C — PQ + Finite-Field + `OpMerkleFold` + `OpBlake2s` Adversarial Boundaries (`16:35:08`)
- Inspected `crypto/txscript/src/opcodes/mod.rs:60-154,1560-1770`, `opcodes/sphincs_plus.rs`, `opcodes/wots_c.rs`, `field.rs`, and `crypto/field-tower/src/{lib,coefficients,residues}.rs`. Zero production `unwrap()`/`panic!` bugs in `field.rs` (all 56 hits in `#[cfg(test)]`) or `field-tower`.
- Ran temporary adversarial test suite `crypto/txscript/tests/tmp_tn14_audit_area_c.rs` (`4 passed; 0 failed` in `0.01s`, cleaned up after run):
  - `OpFieldDefine` / `OpFieldAdd` / `OpFieldSub` / `OpFieldMul`: disabled flag, invalid moduli (`[]`, `0`, `1`, non-minimal `[2,0]`, `[17,0,0]`, `2^4096`, 513-byte), valid edge moduli (`2`, `4`, `6`, `256`, `2^4096 - 1`), non-canonical elements `== p`, malformed/truncated/overflow extension levels, 100 KB levels hitting budget cleanly, no-field-defined, empty stack, mismatched operand widths.
  - `OpMerkleFold`: disabled flag, 0–5 item stacks, invalid tags (`-1`, `4`, `100`, `i64::MAX`, `i64::MIN+1`), invalid `x` lengths (`0`, `33`, `64`), negative index/steps, extreme `steps = 1_000_000 / u32::MAX / i64::MAX` hitting script-unit budget cleanly before loop, `steps = 0` chain vs tree, prefix address boundaries (`len 3/4/7/8`, `u32::MAX + 1` vs `+ 2`), all 4 hash tags `0..=3` for `n = 1, 32`.
  - `OpSphincs` (`0xdb`) & `OpWotsC` (`0xdd`): disabled flags, invalid tags, wrong `msg_hash`/`pubkey`/`sig` lengths across all 12 SLH-DSA tags `0x00..=0x0b` and WOTS+C tag `0` (`1727`/`1728`/`1729` bytes), exact-length garbage WOTS+C sig returning `false`, tight script-unit budget rejection before verification.
  - `OpBlake2s` (`0xe0`) & `OpSigHash` (`0xdc`): disabled flags, empty stack, empty-input known digest vector, 64 KB budget enforcement, standalone `NotATransactionInput`, empty/2-byte/invalid sighash flag bytes, valid `0x01` 32-byte digest. (Note: uncached BLAKE2b pricing in `OpSigHash` is already covered by private advisory `GHSA-c8wc-jm6v-x83p`.)
- **Result for Area C:** **0 panics, 0 integer overflows, 0 OOMs** — every invalid input returned a clean `TxScriptError`.

---

## 5. Cleanup & Box Health
- Removed temporary files `crypto/txscript/tests/tmp_tn14_audit_area_c.rs` and `mining/tests/tmp_tn14_audit_areas_ab.rs`.
- `wt-tn14-clean` `git status` restored to pre-audit state (zero modified tracked files; pre-existing untracked `crypto/txscript/tests/tb_opsighash_pricing.rs` left untouched).
- No `/tmp` devnet directories created.
- Disk headroom verified healthy after cleanup.
