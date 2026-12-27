# Cross-Audit Round 15 — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch (Independent Two-Way Audit)

- **Date:** 2026-12-27 (Europe/Brussels UTC+1)
- **Methodology:** Strict two-way independence (Grok Build independently audited Grok Bot's Round-14-remediated bundle; Grok Bot independently verified every Grok Build claim against raw source/git/logs). Bounded/inconclusive items are explicitly marked `UNCERTAIN` rather than forced to consensus.
- **Grok Build Round 15 Verdict:** `ERRATA FOUND (6 errata: 4 LOW, 2 NIT)`; all 10 Round 14 errata `VERIFIED_FIXED`.
- **Grok Bot Independent Verification & Fix Pass:** Verified all 6 errata + 1 additional source-accuracy catch (`650f712c..423664c5` touches `consensus/core/src/config/params.rs`). Fixed all 6 errata + added explicit `Verification Scope & Bounded Evidence (Uncertainties)` section to the proposed comment.

## Side-by-Side Position Record (Round 15 Findings & Uncertainties)

| Item | Grok Build Position | Grok Bot Independent Verification Position | Status |
| --- | --- | --- | --- |
| Round 14 Errata 1–10 | All 10 `VERIFIED_FIXED` against raw logs/code. | Independently confirmed in Round 14 fix pass; no regressions. | **RESOLVED (10/10)** |
| R15-E1 (LOW): `MakingRoom` trigger | Only saw `orphan_pool.rs:99` (`remove_redeemers = false`); no tx-pool caller in bundle. | Verified `mining/src/mempool/validate_and_insert_transaction.rs:98` passes `remove_redeemers = true` for `TxRemovalReason::MakingRoom`. Cited exact file:line in draft & added file to Round 16 bundle. | **RESOLVED** |
| R15-E2 (LOW): Diamond test & missing asserts | Current test removed `D` across two `remove_orphan` calls (didn't exercise `visited` inside one call); results printed without `assert_eq!`; no guard-removed negative control. | Agreed on all 3 points. Added hard `assert_eq!` locks + Part C true single-call in-pool diamond (`O_root -> O_left/O_right -> O_join`, `0/4` left, passed in `5.02s`). Guard-removed negative control not archived -> marked `UNCERTAIN` and disclosed in comment. | **CODE/TEST FIXED; NEGATIVE CONTROL = UNCERTAIN** |
| R15-E3 (LOW): `TN10 ops` inside comment | Draft line 40 leaked internal bot name `TN10 ops`. | Confirmed. Removed `TN10 ops` (and unlogged `8 vCPU, 15 GiB RAM`) from proposed comment. | **RESOLVED** |
| R15-E4 (LOW): Stale harness comment | `step5_scale_suite.rs:724` still said `Some(0)` forces fresh rebuild. | Confirmed. Replaced comment with accurate cache-hit note. | **RESOLVED** |
| R15-E5 (NIT): Missing issue-1553 comment | 5-line original golang/issue-1553 benign-error comment dropped when moving block into `manager.rs` helper. | Confirmed. Restored all 5 comment lines in `wt-patched/mining/src/manager.rs`, regenerated patches (`+129/-52`, `14,923 B`, `CONCAT_EXACT_MATCH`), re-ran `cargo test -p kaspa-mining --lib` (`52 passed, 0.94s`). | **RESOLVED** |
| R15-E6 (NIT): Table A `dev` vs `test` profile | Logs show `test` profile for crate tests & scale suite; `dev` only for `kaspad` binaries. | Confirmed. Updated draft to `test` profile for Table A & unit tests, keeping `dev` for Table B. | **RESOLVED** |
| Grok Bot extra catch: `650f712c..423664c5` | Flagged as unverified in Section 3 (`UNCERTAIN`). | `git diff --stat 650f712c..423664c5 -- mining/ consensus/` showed `consensus/core/src/config/params.rs` differs (1 file, +1/-6). Tightened draft wording to "identical across all 5 patched mining/consensus files". | **RESOLVED** |
| Bounded evidence (single-host loopback, `test`/`dev` profile, cargo thread pool, no negative-control run, cyclic-orphan root not in `visited`, other `build_block_template` callers) | Listed in Section 3 as `UNCERTAIN / Bounded Evidence`. | Agreed. Kept explicitly labeled `UNCERTAIN` and added a dedicated `Verification Scope & Bounded Evidence (Uncertainties)` section inside the proposed private comment. | **UNCERTAIN (DISCLOSED)** |

---

## Raw Grok Build Round 15 Report

# Round 15 Adversarial Audit — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch

Read-only check of the patched sources, `pool.rs`, the five patches, `harness/step5_scale_suite.rs`, `logs/`, `results/kaspad-binaries.sha256`, `git-checks/wt-patched-verify.txt`, and `draft/GHSA-gfj4-jqfp-c899-unified-followup-draft.md` against the 10 Round 14 errata.

## Overall Verdict

**ERRATA FOUND (6 errata)**

The three functional fixes behave as the new logs describe. All 10 Round 14 errata are fixed in the draft or the code they named. Six new errata remain: four `LOW`, two `NIT`. None of them reopen Findings 1–3.

## Section 1: Verification of All 10 Round 14 Errata

| # | Round 14 | Round 15 | Evidence |
| --- | --- | --- | --- |
| 1 | HIGH torn stock live log, `117 ms`, `crashes = 0` | **VERIFIED_FIXED** | `logs/live-bench-stock.log` is one run: start `04:04:22`, `SUBMIT_STD_60_MS=113` (line 12), `submitmany done ok 60 err 0` (line 11), heavy `SUBMIT_HEAVY_40_MS=94` (line 22), final `blocks 1128` / `mempool_txs 0` (line 28), cleanup `04:04:26` (line 30). No `panic`. Patched twin is equally clean (`live-bench-patched.log`). |
| 2 | MEDIUM `−17.9%` mean treated as a rebuild speedup; debug profile hidden | **VERIFIED_FIXED** | Draft lines 59–62 publish `tpl1 / p50 / p95 / max` and state that `BlockTemplateCache(Some(0))` still hits inside one millisecond. No speedup sentence. Logged stock `22694 / 167 / 22809 / 22914` µs and patched `22868 / 168 / 22976 / 23335` µs (`scale-suite-stock.log:21`, `scale-suite-patched.log:21`) round to the table. |
| 3 | MEDIUM “zero allocation” on the clean path | **VERIFIED_FIXED** | Draft line 34 says the clean path does not call the hook and does not take `mempool.write()`, and that the build still allocates `Arc<Mutex<Option<...>>>` + `Box`. That matches `src/manager.rs:120-122` (always) and `src/processor.rs:1512-1514` (hook only if the map is non-empty). Cache hits return at `manager.rs:92-95` before that allocation. |
| 4 | MEDIUM self-guard `10/10` never saw `orphan.id() == transaction_id` | **VERIFIED_FIXED** | New test seats `B` and `C`, asserts `b_in_orphans_before == 10` (`harness/step5_scale_suite.rs:909-911`), then delivers `B`’s block before `A`’s (`:912-913`). `logs/scale-suite-selfguard-diamond.log:16` is `b_in_orphans_before:10`, `true_self_guard_preserved:10`. The old `f2` path still mines `A` to completion first (`harness/step5_scale_suite.rs:577-588`) and still prints `10` on stock (`scale-suite-stock.log:19`). The draft no longer cites that print. |
| 5 | MEDIUM `virtual_processor` `25/25` in `1.80 s` had no log | **VERIFIED_FIXED** | `logs/cargo-test-patched-consensus-vp.log:70` `running 25 tests`; line 208 `25 passed; 0 failed; 0 ignored; … 84 filtered out; finished in 1.73s`. Named tests are `pipeline::virtual_processor::…`. Draft line 41 matches `1.73 s`, not the old `1.80 s`. |
| 6 | LOW `67/67` ignored the ignored test | **VERIFIED_FIXED** | `logs/cargo-test-patched-consensus-core.log:152` `running 68 tests`; line 153 `gen_ghostdag_table … ignored`; line 222 `67 passed; 0 failed; 1 ignored; … finished in 0.01s`. Draft line 41 says `67 passed, 0 failed, 1 ignored` (`0.01 s`). |
| 7 | LOW diamond descendants inside one `remove_orphan(..., true)` were unproven; `pool.rs` was absent | **VERIFIED_FIXED** | `src/pool.rs:74-85` inserts each descendant into `visited: TransactionIdSet` before pushing it. A second edge to the same id is dropped inside that BFS. `remove_orphan` still returns `Ok(vec![])` when the id is already gone (`src/orphan_pool.rs:171-173`), so a repeated direct redeemer does not call `remove_single_orphan` again. The new run reports `diamond_orphans_left:0` (`scale-suite-selfguard-diamond.log:16`). See erratum 2 for what that run does not isolate. |
| 8 | NIT citation `80-92` | **VERIFIED_FIXED** | Stock hunk `@@ -80,14` starts on the previous function’s brace. The function itself is stock lines 82–92 (`patches/02-mempool-remove-double-spends-orphans.patch`). Draft line 26 cites `82-92`. Patched function still starts at `src/handle_new_block_transactions.rs:82`. |
| 9 | NIT `MissingTxOutpoints` rationale dropped | **VERIFIED_FIXED** | The rationale is in `src/manager.rs:190-199`, and `MissingTxOutpoints` still uses `remove_transaction(..., false)` at `:205` while every other error uses `true` at `:212-216`. |
| 10 | LOW clock windows were not in the logs | **VERIFIED_FIXED** | Draft line 65’s `04:04:22–04:04:31` is the union of stock `04:04:22`–`04:04:26` and patched `04:04:26`–`04:04:31`. Table A no longer cites the old unlogged `03:33` / `03:49` scale-suite clocks. |

## Section 2: New Errata Found in Round 15

### 1. LOW — `MakingRoom` is not a `remove_redeemers = true` trigger in this bundle

Draft line 23 lists on-chain double-spend, `MakingRoom` eviction, and RBF as the cases that remove a mempool parent with `remove_redeemers = true`.

The only `TxRemovalReason::MakingRoom` call in the bundle is `src/orphan_pool.rs:97-99`:

```rust
self.remove_orphan(&orphan_to_remove.unwrap().id(), false, TxRemovalReason::MakingRoom, "")?;
```

The comment at `97-98` says redeemers are kept on purpose. No transaction-pool `MakingRoom` caller is in `src/`. RBF and on-chain removal are the paths the scale suite actually exercises (`harness/step5_scale_suite.rs:354-377`).

**Fix:** Delete `MakingRoom` from that sentence, or cite the transaction-pool call site that really passes `true`.

### 2. LOW — The diamond sentence overclaims what the new test proves, and the success counts are not asserted

Draft line 24 says diamond descendants are deduplicated by `visited` in `pool.rs:74-85` and that this was verified on the multi-output diamond test.

The test (`harness/step5_scale_suite.rs:916-947`) builds `P` with two outputs, `O1a` on `P:0`, `O1b` on `P:1`, and `D` spending `O1a:0` and `O1b:0`, then RBF-removes `P`. `remove_redeemers_of` (`src/orphan_pool.rs:245-247`) calls `remove_orphan(..., true)` once per direct redeemer. Each BFS sees `D` once, because `TransactionIdSet` edges cannot store `D` twice. After the first call removes `D`, the second call’s BFS does not see `D` (`remove_single_orphan` drops the parent edge, `src/orphan_pool.rs:205-212`). That run passes even if `visited.insert` is deleted. The shape `visited` actually protects is one orphan whose descendant DAG reaches the same id twice. The suite does not build that shape.

The same test prints `true_self_guard_preserved` and `diamond_orphans_left` (`:949-951`) and does not assert them. The only hard assert is `b_in_orphans_before == 10` (`:911`). `test result: ok` (`scale-suite-selfguard-diamond.log:19`) would still be ok if those two counts regressed, as long as `handle_new_block_transactions` and the RBF insert do not return `Err`. This run’s print is `10` and `0` (log line 16), so the numbers in the draft are true for this log. The test does not lock them.

There is still no stock or guard-removed log of this test. Stock failure is inferred from `src/handle_new_block_transactions.rs:90-94` plus `remove_orphan(..., true)`, not measured.

**Fix:** Assert `true_self_guard_preserved == 10` and `diamond_orphans_left == 0`. Add one in-pool diamond that is removed by a single `remove_orphan(..., true)`, or stop saying the current test verifies `visited`. Archive a guard-removed run if the comment is going to say the guard is what saved `C`.

### 3. LOW — `TN10 ops` is inside the proposed comment

The word `ceiling` does not appear anywhere in the draft.

The proposed comment is the block from “Hi maintainers” (draft line 13) through the stop line (line 83). That block contains `` `TN10 ops` `` at line 40. The “omit before posting” section starts at line 87 and does not say to strip line 40. `/tmp`, `/workspace`, and `stp` are outside that comment block.

`loopback` is also in the comment (line 65). It is the loopback address used as the isolation claim (`non_loopback_conns=0` is in both live-bench logs, line 3). It is not a host-private address, and it is not counted as an erratum.

**Fix:** Remove `` `TN10 ops` `` from the comment before posting.

### 4. LOW — The harness still says `Some(0)` forces a fresh template build

`harness/step5_scale_suite.rs:724`:

`cache_lifetime=Some(0) forces fresh template build each time`

`new_mm` sets `Some(0)` at `:107`. The logs contradict a forced rebuild: stock `tpl1_us:22694` vs `tpl2_25_p50_us:167`; patched `22868` vs `168`. The draft note at line 62 is the correct description. The comment on the test that produced Table A is not.

**Fix:** Replace that comment with the draft’s cache-hit note.

### 5. NIT — The issue-1553 “keep going after remove errors” comment was not moved

Erratum 9’s `MissingTxOutpoints` comment is back. The moved block used to also say that `remove_transactions` errors can be benign, cite `kaspad` issue 1553, and note that removal continues after an error (`patches/03-build-block-template-report-invalid-txs.patch` deleted that text with the old arm). `src/manager.rs:219-221` now only logs `Error from mempool.remove_transactions`. Behavior is unchanged: the error is swallowed and the successful template is still cached (`manager.rs:131-138`).

**Fix:** Put those four comment lines back above the `error!` in the helper.

### 6. NIT — Table A is labeled `dev` profile; those logs say `test` profile

Draft lines 40 and 43 call the scale suite and the crate tests `dev` profile (`unoptimized + debuginfo`).

The scale-suite logs say `Finished test profile [unoptimized + debuginfo]` (`scale-suite-patched.log:11`, `scale-suite-stock.log:11`, `scale-suite-selfguard-diamond.log:12`). The crate logs say the same (`cargo-test-patched-mining.log:74`, `cargo-test-patched-consensus-core.log:149`, `cargo-test-patched-consensus-vp.log:67`).

The kaspad binaries used for Table B are `dev` profile (`logs/build-kaspad-patched.log:69`, `logs/build-kaspad-stock.log:360`). The parenthetical “unoptimized + debuginfo” is true for both profiles. The profile name on Table A is not.

**Fix:** Call Table A and the crate tests `test` profile. Keep `dev` for the `kaspad` binaries.

## Section 3: Items Marked UNCERTAIN / Bounded Evidence

These are not counted as errata. They should be explicit if the comment is posted.

- **Single run, one machine, loopback only.** Table B is `loopback`, `--devnet`, `MINE_NOPOW_OK`, `non_loopback_conns=0`. No second host, no public TN14 traffic, no release profile. `8 vCPU` and `15 GiB` are not in any log.
- **Table A latency is not an isolated benchmark.** `scale-suite-stock.log:14` and `scale-suite-patched.log:14` both say `running 4 tests` with cargo’s default thread pool. `p50` near `0.17 ms` is a same-millisecond cache hit, which the draft now says. It is still one debug-info run under sibling load.
- **`500`-slot orphan pool.** Draft line 19. The bundle only has `maximum_orphan_transaction_count` (`src/orphan_pool.rs:69-89`). The literal `500` is not in `src/`, the harness, or the logs.
- **`git apply --check` on `origin/master` `2607c462`, and “clean alongside” the w21 hunk.** `git-checks/wt-patched-verify.txt` records the three hashes, the tn14 diffstat `5 files, +124/−52`, and an empty `diff wt-patched vs unified patch` section. It does not record an apply transcript. Hunk ranges do not overlap: w21 is `mining/src/manager.rs` `@@ -354,10 +354,25`; the unified `manager.rs` hunks are at stock lines 36, 117, 125, 153, 212, and 1164. “Alongside” is consistent with those ranges and is not a logged apply.
- **`423664c5` matches `650f712c` on every mining/consensus file.** Only the two hashes are in `git-checks/wt-patched-verify.txt`. No file diff is archived.
- **Binary SHA-256.** Draft lines 95–96 match `results/kaspad-binaries.sha256` byte for byte, including the `/tmp/step5-bin/` paths (those lines are in the omit block). The binaries are not in this workspace, so the hashes were not recomputed.
- **Crashes `0` and reorgs `0`.** No `panic`, `ERROR`, or `reorg` line in `live-bench-*.log` or `live-kaspad-*.log`. Both benches end at `CLEAN_SHUTDOWN_AND_CLEANUP`. There is no explicit crash or reorg counter. `DAEMON_METRICS` is `rss_kb=124548` / `cpu_time=00:00:05` (stock line 29) and `rss_kb=124736` / `cpu_time=00:00:05` (patched line 29). `124.5 MB` and `124.7 MB` are `rss_kb/1000`, rounded.
- **`1,200 B` heavy payload.** The logs never print `1200`. They do print `mempool_est_bytes 23640` for 60 txs and `63760` for 40. `(63760/40) − (23640/60) = 1200`. The label matches that delta.
- **Invalid-block `0` in Table A.** Not a JSON field. `mine_block` asserts `status.is_utxo_valid_or_pending()` (`harness/step5_scale_suite.rs:91`). The green runs mean that assert did not fire. `blocks_mined` is a different counter (stock Finding 1 `1`, patched `2`) and is not what the draft prints.
- **Self-guard negative control.** Not run. See erratum 2.
- **One orphan spending two outputs of the removed parent.** Code path is safe (`orphan_pool.rs:171-173` then the loop at `245-247`). The diamond test uses two different orphans, so this case is untested.
- **Cyclic orphan graph.** `get_redeemer_ids_in_pool` does not put the start id in `visited` (`pool.rs:74-88`). A cycle back to the root puts the root in the descendant list, and the second `remove_single_orphan` returns `RejectMissingOrphanTransaction` (`orphan_pool.rs:228-229`) after the earlier ids are already gone. `remove_redeemers_of` and `remove_double_spends` propagate that with `?` (`orphan_pool.rs:246`, `handle_new_block_transactions.rs:100-102`). This is pre-existing `remove_orphan(..., true)` behavior. The new cleanup calls it on more orphans. No cyclic case is in the suite.
- **Partial removal.** `try_for_each` commits earlier ids before a later `Err`. Callers that pass `remove_redeemers = false` still leave orphan redeemers on purpose: revalidate `RejectMissingOutpoint` (`manager.rs:819-825`), template `MissingTxOutpoints` (`manager.rs:200-205`), orphan `MakingRoom` (`orphan_pool.rs:99`). Expiry does pass `true` (`manager.rs:652`), so that path now uses the new redeemer walk. That caller is not in the draft’s trigger list and was not targeted by the suite.
- **`0.2` and `80%` mass.** Draft lines 31–32 locate that policy at `processor.rs:1502-1505`. Those lines only branch on `is_successful()` and `TemplateBuildMode`. The threshold lives in the selector, which is not in this bundle. The Finding 3 result still shows the Ok path: stock left `25` ghosts in the mempool (`scale-suite-stock.log:21`), which the pre-existing `InvalidTransactionsInNewBlock` arm would have deleted. Patched dropped them to `0` and `mempool_after_tpl1` from `225` to `200`.
- **Other `build_block_template` callers.** The hook is a default no-op (`src/block.rs:112`). Only `MiningManager::get_block_template` installs `ReportingTransactionSelector` (`manager.rs:119-122`). Callers outside these files are not in the bundle.

## Section 4: Patch & Log Integrity Check

### Patch equivalence

`patches/03-build-block-template-report-invalid-txs.patch` + `02-mempool-remove-double-spends-orphans.patch` + `01-orphan-pool-remove-redeemers-of.patch` equals `patches/step5-unified-3findings-tn14.patch` byte for byte (`14,501` bytes). Counted body lines: `+93/−46`, `+13/−2`, `+18/−4`, total `+124/−52`. That matches the draft line 77 and `git-checks/wt-patched-verify.txt` lines 6–10. The empty section under `diff wt-patched vs unified patch` is consistent with no residual hunks on the tn14 tree that was checked. `w21-repopulate-only.patch` is a separate `manager.rs` hunk (`+19/−4`) and is not part of that concatenation.

### `pool.rs` diamond dedup

`get_redeemer_ids_in_pool` (`src/pool.rs:71-93`) is a BFS over `chained()` that records ids in `visited` before enqueue. Duplicate edges inside one call collapse. The root is not inserted into `visited` first (section 3). `OrphanPool::remove_redeemers_of` does not use that BFS to find direct redeemers. It scans `0..outputs.len()` through `outpoint_owner_id` (`orphan_pool.rs:236-242`) and then `remove_orphan(id, true)` so grandchildren are walked. No new `unwrap` / `expect` in that function. `update_orphans_after_transaction_removed` passes the `&MempoolTransaction` only when `remove_redeemers` is true (`:256-257`).

### `remove_double_spends`

Self-guard is `orphan.id() != transaction_id` before the `HashSet` insert (`handle_new_block_transactions.rs:90-94`). Duplicate ids collapse in the set. Call order in the block loop is line 36 then line 37, with `remove_orphan(..., false)` on the block tx itself. The function takes `&mut Mempool` and adds no lock. `MiningManager::handle_new_block_transactions` holds `mempool.write()` only for that call (`manager.rs:627`) and drops it before unorphan validation (`:630`).

The new test is not tautological: `B` is still in `orphan_pool` when `remove_double_spends(&B)` runs, which is the comparison the guard exists for. Stock’s old `f2` print of `10/10` is a different, weaker setup and is correctly absent from the draft table.

### Template rejection, locks, partial template

- `virtual_read` is dropped at `processor.rs:1508` before the hook at `1512-1514`.
- `Standard + is_successful() == false` returns at `1503` with the map inside the error, before the hook. No double report.
- The hook writes a local `parking_lot::Mutex` (`manager.rs:39`, `:1198-1199`). It does not take `mempool`.
- Eviction takes `mempool.write()` at `manager.rs:188` while `cache_lock` from `get_block_template` (`:88`) is still held. The pre-existing `InvalidTransactionsInNewBlock` arm calls the same helper under the same lock. `get_realtime_feerate_estimations_verbose` drops `mempool.read()` at `:251` before `get_block_template` at `:272`. No reverse order appears in `manager.rs`.
- Clean path: no hook, no `mempool.write()`. The `Arc` and `Box` are still built on every cache miss.
- A successful build is cached after the eviction attempt (`:138`). Removal errors are logged and ignored (`:219-221`), same as the old arm.
- `build_block_template_from_virtual_state` (`processor.rs:1536-1599`) ends in `Ok` and uses `unwrap` / `assert` rather than returning the invalid map. A panic there skips eviction. Those `unwrap`s are pre-existing.

### Table vs log

| Draft cell | Raw log | Match |
| --- | --- | --- |
| F1 stock / w21 / patched orphans `200 / 200 / 0` | `orphans_left_after_parent_removal` 200, 200, 0 | yes |
| F1 lockouts `100/100`, `100/100`, `0/100` | `honest_orphan_lockouts` 100, 100, 0 with `n_parents` 100 | yes |
| F1 ghosts `200 / 0 / 0` | `total_ghosts` 200, 0, 0 | yes |
| F1 bg & canaries `300/300`, `15/15` | `bg_mined/bg_total` 300/300, `canaries` 15/15 on all three | yes |
| F2 orphans `200 / 200 / 0` | `double_spent_orphans_left` | yes |
| F2 lockouts `100/100`, `100/100`, `0/100` | `honest_orphan_lockouts` 100, 100, 0; `n_orphans` 100 | yes |
| F2 ghosts `200 / 0 / 0` | `total_ghosts` | yes |
| Self-guard `10/10` (`b_in_orphans_before=10`) | selfguard log line 16 | yes |
| Diamond `0/3` | `diamond_orphans_left:0` over the three ids at harness `:947` | yes |
| F3 ghosts `25/25` vs `0/0` | `ghosts_after_tpl1` / `ghosts_after_tpl25` | yes |
| F3 mempool `225` vs `200` | `mempool_after_tpl1` | yes |
| F3 latency stock `22.69 / 0.17 / 22.81 / 22.91 ms` | `22694 / 167 / 22809 / 22914` µs | yes, half-up to 2 decimals |
| F3 latency patched `22.87 / 0.17 / 22.98 / 23.34 ms` | `22868 / 168 / 22976 / 23335` µs | yes |
| Clean `1,030/0/0`, `44.59 ms` / `44.80 ms` | `mined_txs` 1030, `rejects` 0, `remaining_mempool` 0, `tpl_p50_us` 44594 and 44800 | yes |
| Live window `04:04:22–04:04:31` | stock start line 1, patched cleanup line 30 | yes, union of the two runs |
| Live `100/100`, `0`, `0` both | `ok 60` + `ok 40`, `err 0`, drains `non_cb_txs` 60 and 40, final `mempool_txs 0` | yes |
| Maturity stock `0.56 / 0.69 (2,818 ms)` | `tpl_p50_ms=0.56 tpl_p95_ms=0.69 elapsed_ms=2818` | yes |
| Maturity patched `0.57 / 0.70 (2,852 ms)` | `0.57`, `0.70`, `2852` | yes |
| Std stock `113 / 28 (4.84)` | `SUBMIT_STD_60_MS=113`, `elapsed_ms=28`, `tpl_p95_ms=4.84` | yes |
| Std patched `112 / 30 (6.09)` | `112`, `30`, `6.09` | yes |
| Heavy stock `94 / 36 (9.20)` | `94`, `36`, `9.20` | yes |
| Heavy patched `99 / 36 (9.18)` | `99`, `36`, `9.18` | yes |
| RSS / CPU `124.5 MB / 5 s`, `124.7 MB / 5 s` | `rss_kb=124548` and `124736`, `cpu_time=00:00:05` | yes, decimal MB |
| Mining `52 passed`, `0.97 s` | `cargo-test-patched-mining.log:131` | yes |
| consensus-core `67 passed, 1 ignored`, `0.01 s` | line 222 | yes |
| virtual_processor `25 passed`, `1.73 s` | vp log line 208 | yes |
| SHA-256 pair | `results/kaspad-binaries.sha256` | yes, text match; binaries not rehashed |
| `+124 / −52`, 5 files | unified patch and git-checks | yes |

`11.1%` is `25/225`. Stock `tpl2_25_mean_us` `10490` and patched `8608` are still in the logs and are correctly absent from the draft.

Line citations checked against stock hunks or the patched file: `orphan_pool.rs:233-235` is the whole stock no-op function (signature, `get_redeemer_ids_in_pool`, brace). `handle_new_block_transactions.rs:82-92` is the stock function. `processor.rs:1502-1505` is the `is_successful` match in both trees (the hook is inserted at stock line 1507). `pool.rs:74-85` contains `visited.insert`. Stock `manager.rs:808` is the `.remove_transaction(` of the revalidate `false` call after a `+12` line shift (patched `:820`, `false` at patched `:822`).

