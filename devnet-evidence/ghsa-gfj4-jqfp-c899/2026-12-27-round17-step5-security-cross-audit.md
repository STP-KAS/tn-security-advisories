# Cross-Audit Round 17 — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch (Independent Two-Way Audit)

- **Date:** 2026-12-27 (Europe/Brussels UTC+1)
- **Grok Build Round 17 Verdict:** `ERRATA FOUND (1 erratum: 1 LOW, draft line 24 precision)`; R16-E2 `PASS`, R16-E3 `PASS`, Sanitization `PASS`.
- **Grok Bot Independent Verification & Fix Pass:** Confirmed — in the multi-output diamond (`O1a`, `O1b`, `D`), `O1a` and `O1b` are distinct direct redeemers, so `remove_orphan(O1a, true)` removes `O1a` + `D` (clearing `D` from `chained[O1b]`) and `remove_orphan(O1b, true)` removes `O1b` without hitting the `orphan_pool.rs:171-173` already-removed early return (which handles a single orphan spending two outputs of `P`, safe by code inspection and untested in the suite). Fixed line 24 and staged Round 18 final sign-off.

## Side-by-Side Position Record (Round 17)

| Item | Grok Build Position | Grok Bot Independent Verification Position | Status |
| --- | --- | --- | --- |
| R16-E2 (`git diff` path limiter) | `PASS` | Confirmed. | **RESOLVED** |
| R16-E3 (6 bounded disclosures + expiry) | `PASS` | Confirmed. | **RESOLVED** |
| R17-E1 (LOW, draft line 24) | Multi-output diamond `O1a`/`O1b`/`D` never hits `orphan_pool.rs:171-173` early return; both roots are present when called. | Confirmed directly in `orphan_pool.rs:171-173,205-212`. Fixed line 24 to state duplicate direct redeemer IDs are safe by code inspection (`orphan_pool.rs:171-173`, untested), while multi-output diamond (`0/3`, asserted) verifies sequential `remove_orphan(..., true)` cleanup with shared descendant `D` removed on the first call, and single-call in-pool diamond (`0/4`, asserted) verifies `visited.insert` in `pool.rs:74-85`. | **RESOLVED (duplicate-direct case = UNCERTAIN / code-inspection only)** |

---

## Raw Grok Build Round 17 Report

# Round 17 Final Verification — `GHSA-gfj4-jqfp-c899` Private Comment

Read-only check of `draft/GHSA-gfj4-jqfp-c899-unified-followup-draft.md` against `src/`, `harness/step5_scale_suite.rs`, `logs/`, `patches/`, and `git-checks/verify-round16.txt`. Git apply was not re-executed.

## Overall Verdict

**ERRATA FOUND (1 errata)**

R16-E2 and R16-E3 hold. The comment body (`Hi maintainers,` through `we will stop.`) has no banned `ceil…` word, no `/workspace` or `/tmp`, and no `stp`, `<user>`, `TN10`, or `Grok`. One wording erratum remains inside that span, on draft line 24.

## Section 1: Verification of R16-E1, R16-E2, R16-E3

### R16-E1 — multi-output vs single-call diamond (draft line 24): FAIL

The single-call half is accurate. The multi-output half cites a path the test does not take.

**Single-call in-pool diamond — accurate.** `P2` has one output (`harness/step5_scale_suite.rs:953`). `O_root` is the only orphan spending it (`:955-961`). `O_left` and `O_right` spend `O_root`, and `O_join` spends both (`:962-971`). `remove_redeemers_of` walks `0..outputs.len()` and calls `remove_orphan(&orphan_id, true)` once per owner (`src/orphan_pool.rs:237-246`). One owner means one `remove_orphan(O_root, true)`.

`get_redeemer_ids_in_pool` (`src/pool.rs:74-85`) declares `visited` at line 74 and dedups with `visited.insert(*redeemer_id)` at line 83. `add_orphan` records both in-pool parents (`src/orphan_pool.rs:140-144`), so `chained[O_left]` and `chained[O_right]` each contain `O_join`. The second `visited.insert` drops `O_join`. The id list is built before any `remove_single_orphan` (`src/orphan_pool.rs:175-180`). A second copy would hit `RejectMissingOrphanTransaction` (`:228-229`) and fail the RBF `.unwrap()` at `harness:983`. Hard asserts: `harness:980` (`single_call_diamond_before == 4`) and `:988` (`single_call_diamond_orphans_left == 0`). Log `logs/scale-suite-selfguard-diamond.log:15-18`: `single_call_diamond_before:4`, `single_call_diamond_orphans_left:0`, `ok`.

**Multi-output diamond — the two calls are real; `orphan_pool.rs:171-173` is not what they hit.** `P` has two outputs. `O1a` spends `P:0`, `O1b` spends `P:1`, and `D` spends `O1a:0` and `O1b:0` (`harness:916-937`). Insert order is `P`, `O1a`, `O1b`, `D` (`:939-942`). `remove_redeemers_of(P)` therefore pushes two distinct ids and calls `remove_orphan(O1a, true)` then `remove_orphan(O1b, true)`.

Lines 171-173 return `Ok(vec![])` only when the root id is already absent:

```rust
if !self.has(transaction_id) {
    return Ok(vec![]);
}
```

Both roots are still present when their call starts. `O1b` does not spend `O1a`, so the first call does not remove `O1b`. `D` is removed inside the first call, as a descendant, by `remove_single_orphan` after the id list `[O1a, D]` is built. `remove_single_orphan(D)` unlinks `D` from `chained[O1b]` (`src/orphan_pool.rs:205-215`) because `O1b` is still in the pool. The second call’s BFS is empty. It never passes `D`, or any missing id, to `remove_orphan`.

`O1a` and `O1b` are not duplicate direct redeemer ids. The shared node is descendant `D`. The early return at 171-173 would matter for one orphan spending two outputs of the same parent (the same id pushed twice). This harness does not build that shape. The assert at `harness:987` (`diamond_orphans_left == 0`) and `logs/scale-suite-selfguard-diamond.log:15` (`diamond_orphans_left:0`) show that `O1a`, `O1b`, and `D` are gone and that the RBF did not return `RejectMissingOrphanTransaction`. They do not show that 171-173 ran. That branch can be changed to an error and this test still passes. If the second BFS still listed `D`, 171-173 would not save it: root `O1b` exists, so execution would reach `remove_single_orphan(D)` and return `RejectMissingOrphanTransaction` at line 229.

### R16-E2 — path-limited `git diff` (draft line 15): PASS

Draft line 15 quotes `git diff --stat 650f712c..423664c5 -- mining/ consensus/` and says that command reports only `consensus/core/src/config/params.rs`, `+1/-6`.

`git-checks/verify-round16.txt:26-29`:

```
git diff --stat 650f712c..423664c5 -- mining/ consensus/
 consensus/core/src/config/params.rs | 7 +------
 1 file changed, 1 insertion(+), 6 deletions(-)
```

The command text matches. `7 +------` is `+1/-6`. The five patched paths in `verify-round16.txt:6-10` (`consensus/core/src/block.rs`, `consensus/src/pipeline/virtual_processor/processor.rs`, `mining/src/manager.rs`, `mining/src/mempool/handle_new_block_transactions.rs`, `mining/src/mempool/model/orphan_pool.rs`) are under `mining/` or `consensus/` and are absent from that stat, so the five-file identity claim holds for this path-limited diff.

### R16-E3 — six bounded disclosures and expiry lines: PASS

All six Round 16 items are in `Verification Scope & Bounded Evidence (Uncertainties)` (draft lines 76-82), and expiry is also in the Finding 1 trigger list (draft line 23).

| # | Disclosure | Check |
| --- | --- | --- |
| 1 | Expiry calls `remove_transaction(..., true)` and was not suite-targeted; other `build_block_template` callers keep the no-op hook | Patched `src/manager.rs:657` is `mempool.remove_transaction(tx, true, TxRemovalReason::Muted, "")` inside `expire_low_priority_transactions`. Stock line is 640: manager hunks net **+17** after stock line 217 (`@@ -36,7 +36,7` 0; `@@ -117,6 +117,9` +3; `@@ -125,6 +128,13` +7; `@@ -153,51 +163,7` −44; `@@ -212,6 +178,57` +51), and `@@ -1164,3 +1181,26` confirms the +17 holds (`1164+17=1181`). `657−17=640`. No `expire` call in `harness/step5_scale_suite.rs`. `ReportingTransactionSelector` is constructed only at `src/manager.rs:121-122`. Trait default is empty at `src/block.rs:112`. |
| 2 | `?` after earlier ids are already removed, plus cyclic-orphan gap | `src/orphan_pool.rs:175-180` builds the full id list, then `collect::<RuleResult<_>>()?` on `remove_single_orphan`. `src/orphan_pool.rs:245-246` applies `?` on each direct `remove_orphan`. `src/pool.rs:74-88` starts `visited` empty and inserts only redeemer ids, so a cycle that returns the root includes the root again and the second `remove_single_orphan` hits `RejectMissingOrphanTransaction` at `:229`. No cyclic test in the harness. |
| 3 | Self-guard / diamond row is its own process | `logs/scale-suite-selfguard-diamond.log:14,18`: `running 1 test`, `4 filtered out`, `finished in 5.02s`. Table A timing runs are `running 4 tests` (`logs/scale-suite-stock.log:14`, `logs/scale-suite-patched.log:14`). |
| 4 | No guard-removed negative control | Patched `src/handle_new_block_transactions.rs:36` calls `remove_double_spends` before `:37` `remove_orphan(&transaction_id, false, ...)`. The guard is `:90-94` (`orphan.id() != transaction_id`). Positive result `logs/scale-suite-selfguard-diamond.log:15`: `b_in_orphans_before:10`, `true_self_guard_preserved:10`. No guard-removed log is in `logs/`. |
| 5 | Table A invalid-block `0` is an assert, not a JSON field | `harness/step5_scale_suite.rs:91`: `assert!(status.is_utxo_valid_or_pending(), ...)`. |
| 6 | Table B `0` crashes / `0` reorgs and `1,200 B` are inferred | `CLEAN_SHUTDOWN_AND_CLEANUP` is `logs/live-bench-stock.log:30` and `logs/live-bench-patched.log:30`. Case-insensitive `panic` / `reorg` is absent from `live-bench-*.log` and `live-kaspad-*.log`. `mempool_est_bytes` is `23640` at 60 txs and `63760` at 40 txs (stock `:13,:23`; patched `:13,:23`). `(63760/40) − (23640/60) = 1594 − 394 = 1200`. |

Post-patch, `remove_transaction(..., true)` reaches `update_orphans_after_transaction_removed(..., true)` and `remove_redeemers_of` (`src/orphan_pool.rs:256-257`). On stock that callee looked the parent up inside `OrphanPool` and returned no ids (`patches/01-orphan-pool-remove-redeemers-of.patch`, old body at stock `orphan_pool.rs:233-234`). “Now walks orphan redeemers post-patch” matches that diff. The suite never calls expiry.

## Section 2: Any New Errata

**1. LOW — Draft line 24 credits `orphan_pool.rs:171-173` to the multi-output diamond.**

The visited-insert overclaim from Round 16 is gone from the single-call clause. The replacement sentence says duplicate direct redeemer ids are safe because `remove_orphan` returns `Ok(vec![])` at `orphan_pool.rs:171-173`, “verified with hard assertions on a multi-output diamond test `O1a`/`O1b`/`D`”.

That test’s two `remove_orphan(..., true)` calls are on `O1a` and `O1b`, and both ids are still in the pool. `D` is removed once, inside the first call’s prebuilt descendant list, via `remove_single_orphan`. The second call does not see `D` because the chained edge was cleared. Lines 171-173 do not run. The `0/3` assert does not verify them.

The single-call clause (`pool.rs:74-85`, `visited.insert`, `O_root -> O_left/O_right -> O_join`) is accurate and should stay.

## Section 3: Final Ready-to-Post Verdict

**NO**

Banned-token scan of draft lines 13-92 (`Hi maintainers,` through `please just let us know and we will stop.`): `ceil` / `ceiling`, `/workspace`, `/tmp`, `stp`, `<user>`, `TN10`, and `Grok` are absent. Those strings remain in the header (lines 4-5) and the omit block (lines 96-105), which sit outside the comment body.

The line 24 mechanism error is inside the comment body. Post lines 13-92 only after that sentence describes the multi-output case as two `remove_orphan(O1a, true)` / `remove_orphan(O1b, true)` calls whose shared descendant `D` is removed inside the first call and unlinked from `O1b` before the second BFS. Reserve `orphan_pool.rs:171-173` for a duplicate direct id (the same orphan spending two outputs of the removed parent), which this harness does not run.

