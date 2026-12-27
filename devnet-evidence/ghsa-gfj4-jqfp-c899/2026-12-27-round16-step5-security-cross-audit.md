# Cross-Audit Round 16 — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch (Independent Two-Way Audit)

- **Date:** 2026-12-27 (Europe/Brussels UTC+1)
- **Methodology:** Strict two-way independence; bounded/inconclusive items explicitly kept `UNCERTAIN`.
- **Grok Build Round 16 Verdict:** `ERRATA FOUND (3 errata: 3 LOW, wording/disclosure only)`; all 6 Round 15 code/test/patch/profile/sanitization fixes `VERIFIED_FIXED`; sanitization `PASS`.
- **Grok Bot Independent Verification & Fix Pass:** Verified all 3 wording/disclosure catches against raw source/logs and updated the draft; staging Round 17 final verification.

## Side-by-Side Position Record (Round 16)

| Item | Grok Build Position | Grok Bot Independent Verification Position | Status |
| --- | --- | --- | --- |
| R15-E1 through R15-E6 + Part C diamond + patch stat + sanitization | All 6 `VERIFIED_FIXED`; Part C genuinely forces single-call `visited.insert` dedup; sanitization `PASS`. | Confirmed directly against logs and patch byte counts (`14,923 B`, `+129/-52`). | **RESOLVED (6/6)** |
| R16-E1 (LOW): `visited` sentence credited multi-output diamond | Multi-output diamond uses two `remove_orphan` calls; only Part C proves `visited.insert`. | Confirmed. Reworded draft line 24 so multi-output diamond cites `orphan_pool.rs:171-173` (`Ok(vec![])`) and only Part C cites `visited.insert`. | **RESOLVED** |
| R16-E2 (LOW): `git diff 650f712c..423664c5` omitted path limiter | Transcript ran `-- mining/ consensus/` (`+1/-6`), not unscoped diff. | Confirmed. Quoted exact path-limited command and `+1/-6` stat in draft line 15. | **RESOLVED** |
| R16-E3 (LOW): 6 bounded items missing from Uncertainty section | Expiry caller, partial removal on `?`, inferred crashes/reorgs, derived `1,200 B`, assert-only invalid-block `0`, separate self-guard/diamond test process. | Confirmed all 6. Added all 6 explicitly to `Verification Scope & Bounded Evidence (Uncertainties)` and cited expiry in Finding 1 trigger list. | **UNCERTAIN (DISCLOSED)** |

---

## Raw Grok Build Round 16 Report

# Round 16 Adversarial Audit — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch

Read-only check of `draft/GHSA-gfj4-jqfp-c899-unified-followup-draft.md`, `src/`, `harness/step5_scale_suite.rs`, `patches/`, `logs/`, `git-checks/verify-round16.txt`, and `results/kaspad-binaries.sha256`. Git apply was not re-executed (no local `origin/tn14` or `origin/master` tree, no network). Patch byte counts were recomputed on the files in this directory.

## Overall Verdict

**ERRATA FOUND (3 errata)**

The six Round 15 code, test, sanitization, profile, and patch-stat fixes hold. The single-call in-pool diamond does force one `remove_orphan(O_root, true)` whose BFS reaches `O_join` on two edges and needs `visited.insert`. Three wording / disclosure defects remain. None of them reopen the three functional fixes.

## Section 1: Verification of All Round 15 Fixes

| Item | Round 16 | Evidence |
| --- | --- | --- |
| R15-E1 `MakingRoom` | **VERIFIED_FIXED** | `src/validate_and_insert_transaction.rs:98` is `self.remove_transaction(x, true, TxRemovalReason::MakingRoom, ...)`. The same bool is the redeemer flag everywhere else in this bundle: `false` keeps redeemers (`src/manager.rs:200-205`), `true` removes them (`src/manager.rs:199`, `:212-216`). Orphan-pool `MakingRoom` stays `false` at `src/orphan_pool.rs:97-99`. Draft line 23 names the transaction-pool call. |
| R15-E2 asserts + Part C | **VERIFIED_FIXED** | Hard asserts: `harness/step5_scale_suite.rs:911`, `:980`, `:986-988`. Log `logs/scale-suite-selfguard-diamond.log:15-18`: `b_in_orphans_before:10`, `true_self_guard_preserved:10`, `diamond_orphans_left:0`, `single_call_diamond_before:4`, `single_call_diamond_orphans_left:0`, `ok`, `5.02s`. Part C structure below. The parenthetical “both tests” overclaim is erratum 1, separate from this fix. |
| R15-E3 `TN10 ops` | **VERIFIED_FIXED** | Proposed comment is draft lines 13–90. Scan of that span: `TN10`, `<user>`, `Grok`, `stp`, `/workspace`, `/tmp`, `ceil` / `ceiling` = 0. Those strings remain in the header (lines 4–5) and the omit block (lines 94–103). |
| R15-E4 `Some(0)` comment | **VERIFIED_FIXED** | `harness/step5_scale_suite.rs:724` now says a same-millisecond `BlockTemplateCache(Some(0))` hit, with `tpl1` as the fresh build. `new_mm` still passes `Some(0)` at `:107`. Stock `tpl1_us:22694` vs `tpl2_25_p50_us:167` and patched `22868` vs `168` match that note. |
| R15-E5 issue-1553 comment + patch regen | **VERIFIED_FIXED** | Five lines at `src/manager.rs:220-224` match the lines deleted in `patches/03-build-block-template-report-invalid-txs.patch` (the `Original golang comment` / issue 1553 / `NOTE: unlike golang` block). Unified patch on disk: **14,923 bytes**, LF, **+129 / −52**. `03` + `02` + `01` is byte-identical to `patches/step5-unified-3findings-tn14.patch` (part counts +98/−46, +13/−2, +18/−4). `logs/cargo-test-patched-mining.log:388,391,445`: `test` profile, `running 52 tests`, `52 passed; 0 failed; … finished in 0.94s`. |
| R15-E6 profiles | **VERIFIED_FIXED** | Draft lines 40 and 43 say `test` for crate tests and Table A. Draft line 65 says `dev` for Table B. Logs: `scale-suite-stock.log:11`, `scale-suite-patched.log:11`, `scale-suite-selfguard-diamond.log:11`, `cargo-test-patched-mining.log:388`, `cargo-test-patched-consensus-core.log:149`, `cargo-test-patched-consensus-vp.log:67` are `Finished test profile`. `build-kaspad-stock.log:360` and `build-kaspad-patched.log:69` are `Finished dev profile`. |
| Extra: `650f712c..423664c5`, `500`, `0.8/0.2`, apply checks | **SPLIT** | `500` matches `src/config.rs:15` (`DEFAULT_MAXIMUM_ORPHAN_TRANSACTION_COUNT = 500`), which `build_default` installs and `src/orphan_pool.rs:89` enforces. `0.8` / `0.2` match `src/selectors.rs:227-228` inside the cited `226-230` (comment on `:230`; the boolean continues `:231-233`). Apply markers in `git-checks/verify-round16.txt:17-25`: `APPLY_ORIGIN_TN14_OK`, `APPLY_TN14_PLUS_W21_OK`, `APPLY_ORIGIN_MASTER_OK`. Hunks do not overlap: unified `manager.rs` touches stock regions 36, 117, 125, 153, 212, 1164; `w21-repopulate-only.patch` is `@@ -354,10 +354,25`. The “identical across all 5 patched files” half matches the path-limited stat (those five paths are absent). The unscoped “touches only params.rs” sentence does not match the archived command. That half is erratum 2. |

### Part C does force one `remove_orphan(O_root, true)` that needs `visited.insert`

`P2` has one output (`harness/step5_scale_suite.rs:953`). `O_root` is the only orphan spending it (`:955-961`). `O_left` / `O_right` spend `O_root`, and `O_join` spends `O_left` and `O_right` (`:962-971`). Insert order is `P2`, `O_root`, `O_left`, `O_right`, `O_join` (`:973-977`), and `:980` locks all four in `OrphansOnly` before the RBF.

`OrphanPool::add_orphan` records each in-pool parent (`src/orphan_pool.rs:140-144`). When `O_join` is added, both `O_left` and `O_right` are already in the pool, so `chained[O_left]` and `chained[O_right]` each contain `O_join`. `remove_redeemers_of` walks `0..outputs.len()` and calls `remove_orphan(&orphan_id, true)` once per direct owner (`src/orphan_pool.rs:237-247`). One output and one owner means one `remove_orphan(O_root, true)`.

The `remove_redeemers = false` branch only clears entries and returns `Ok(vec![])` (`src/orphan_pool.rs:259-272`). The log’s `single_call_diamond_orphans_left:0` after the RBF `.unwrap()` (`harness:983`) means the `true` branch ran. Inside that call, `get_redeemer_ids_in_pool` (`src/pool.rs:74-88`) enqueues `O_join` from `O_left` and sees it again from `O_right`. The second `visited.insert` (`:83`) drops it. The id list is built before any `remove_single_orphan` (`src/orphan_pool.rs:175-180`). A second copy of `O_join` would hit `RejectMissingOrphanTransaction` (`:228-229`) and fail the RBF unwrap. This run’s `ok` depends on that insert.

Part B is a different shape. `remove_redeemers_of` calls `remove_orphan(O1a, true)` and then `remove_orphan(O1b, true)`. Each BFS has a single edge to `D`. After the first call removes `D`, the second call does not see `D`. That assert still passes if `visited.insert` is deleted.

## Section 2: Any New Errata Found in Round 16

### 1. LOW — The visited-dedup sentence still credits the multi-output diamond

Draft line 24 says diamond descendants inside one `remove_orphan(..., true)` are deduped by `visited` in `pool.rs:74-85`, “verified with hard assertions on both a multi-output diamond test and a single-call in-pool diamond test.”

The single-call test is the one that depends on `visited.insert` (Section 1). The multi-output assert (`harness/step5_scale_suite.rs:987`, `diamond_orphans_left:0`) proves `O1a`, `O1b`, and `D` are gone. It does not prove a second edge inside one BFS.

**Fix:** Keep the `0/3` and `0/4` rows. Change the sentence so only the single-call in-pool diamond (`O_root -> O_left/O_right -> O_join`) is the `visited.insert` evidence. Describe the multi-output case as two `remove_orphan(..., true)` calls plus `Ok(vec![])` when the id is already gone (`src/orphan_pool.rs:171-173`).

### 2. LOW — `git diff 650f712c..423664c5` is stated without the path limiter

Draft line 15: `423664c5` is “identical to `650f712c` across all 5 patched mining/consensus files” and “`git diff 650f712c..423664c5` touches only `consensus/core/src/config/params.rs`”.

`git-checks/verify-round16.txt:27-29` is:

```
git diff --stat 650f712c..423664c5 -- mining/ consensus/
consensus/core/src/config/params.rs | 7 +------
1 file changed, 1 insertion(+), 6 deletions(-)
```

The five patched paths are absent from that stat, so the “identical across all 5 patched files” clause holds. The archived command is limited to `mining/` and `consensus/`. An unscoped diff is not in the transcript.

**Fix:** Quote the path-limited command and the `+1/−6` stat. Keep the five-file identity claim. Drop “touches only” until an unscoped diff is archived.

### 3. LOW — The new uncertainty section drops bounded items the comment still relies on

Draft lines 76–80 are accurate for the four bullets they contain (Section 3). They are not the full set.

- Transaction expiry calls `remove_transaction(tx, true, ...)` at patched `src/manager.rs:657`. Stock line is 640 (every manager.rs line after stock 217 is patched line − 17; hunk arithmetic is in Section 3). Draft line 23’s “via on-chain double-spend, MakingRoom, or RBF” list does not include it, and the suite does not target it. On stock the callee is a no-op, so this call starts removing orphan redeemers only after the patch.
- Draft line 80 names `RejectMissingOrphanTransaction` for a cycle. `remove_orphan` builds the full id list, then `?` on `remove_single_orphan` (`src/orphan_pool.rs:175-180`). Earlier ids are already gone when the error returns. `remove_redeemers_of` has the same `?` per direct redeemer (`:245-246`).
- Table B `0` / `0` crashes and reorgs have no counter field. Support is `CLEAN_SHUTDOWN_AND_CLEANUP` (`live-bench-stock.log:30`, `live-bench-patched.log:30`) and no `panic` or `reorg` line in `live-bench-*.log` or `live-kaspad-*.log`.
- `1,200 B` is not printed. `mempool_est_bytes` is `23640` for 60 txs and `63760` for 40 (`live-bench-stock.log:13,23`; patched twin at the same lines). `(63760/40) − (23640/60) = 1200`.
- Table A invalid-block `0` is not a JSON field. `mine_block` asserts `status.is_utxo_valid_or_pending()` (`harness/step5_scale_suite.rs:91`). The green runs mean that assert did not fire.
- The self-guard / diamond row is its own process: `logs/scale-suite-selfguard-diamond.log:14,18` is `running 1 test`, `4 filtered out`, `5.02s`. Table A timings are the other processes (`running 4 tests` at `scale-suite-stock.log:14` and `scale-suite-patched.log:14`).

**Fix:** Add those six bullets to `Verification Scope & Bounded Evidence (Uncertainties)`. Leave them labeled bounded.

### Checked, no further erratum

- **Stock `manager.rs:808` survived the +5 comment lines.** Manager hunks before stock line 217 net **+17** (`@@ -36,7 +36,7` delta 0; `@@ -117,6 +117,9` +3; `@@ -125,6 +128,13` +7; `@@ -153,51 +163,7` −44; `@@ -212,6 +178,57` +51). Patched `.remove_transaction(` for revalidate-with-missing-outpoint is `src/manager.rs:825`; `false` is `:827`. Stock lines are 808 and 810. Draft line 33 cites the call. `processor.rs:1502-1505`, `pool.rs:74-85`, `handle_new_block_transactions.rs:36-37`, and stock `82-92` / `orphan_pool.rs:233-235` are unchanged by the comment restore. Patched guard is `src/handle_new_block_transactions.rs:90-94`, matching draft line 79.
- **Lock order.** `get_block_template` takes `cache_lock` (`src/manager.rs:88`) and later `mempool.write()` inside `remove_invalid_template_transactions` (`:188`), then drops that guard at `:228`. `get_realtime_feerate_estimations_verbose` drops `mempool.read()` at `:256` before `get_block_template` at `:277`. `handle_new_block_transactions` holds `mempool.write()` only for the mempool call (`:632`) and drops it before unorphan validation. The hook locks `reported_invalid` only (`src/manager.rs:1203-1204`) and does not take `mempool`. `virtual_read` is dropped at `src/processor.rs:1508` before the hook at `:1512-1514`. Standard + `is_successful() == false` returns at `:1503` before the hook.
- **Panic window.** `build_block_template_from_virtual_state` (`src/processor.rs:1546-1588`) still `unwrap` / `assert`s after the hook has stored the map. A panic there skips `remove_invalid_template_transactions`. Those `unwrap`s are pre-existing. The `Ok` path evicts when the build returns (`src/manager.rs:130-137`). Removal errors are logged and the template is still cached (`:219-226`, `:138`).
- **Tables A and B.** Every numeric cell matches the raw lines cited in Section 1 and the live-bench lines below. Half-up µs→ms: stock `22694 / 167 / 22809 / 22914` → `22.69 / 0.17 / 22.81 / 22.91`; patched `22868 / 168 / 22976 / 23335` → `22.87 / 0.17 / 22.98 / 23.34`. Clean `p50` `44594` / `44800` → `44.59` / `44.80`. RSS `124548` and `124736` KB / 1000 → `124.5 MB` and `124.7 MB`. Live window is stock start `live-bench-stock.log:1` `04:04:22` through patched cleanup `live-bench-patched.log:30` `04:04:31`.

| Draft cell | Raw log | Match |
| --- | --- | --- |
| F1 orphans `200 / 200 / 0` | `orphans_left_after_parent_removal` stock `:17`, w21 `:52`, patched `:17` | yes |
| F1 lockouts `100/100`, `100/100`, `0/100` | `honest_orphan_lockouts` with `n_parents:100` | yes |
| F1 ghosts `200 / 0 / 0` | `total_ghosts` | yes |
| F1 bg & canaries `300/300`, `15/15`, invalid `0` | `bg_*`, `canaries_*`; invalid via `harness:91` | yes |
| F2 orphans `200 / 200 / 0` | `double_spent_orphans_left` | yes |
| F2 lockouts `100/100`, `100/100`, `0/100` | `honest_orphan_lockouts`, `n_orphans:100` | yes |
| F2 ghosts `200 / 0 / 0` | `total_ghosts` | yes |
| Self-guard `10/10` (`b_in_orphans_before=10`) | diamond log `:15` | yes |
| Multi-output `0/3`, single-call `0/4` | `diamond_orphans_left:0`, `single_call_diamond_before:4`, `single_call_diamond_orphans_left:0` | yes |
| F3 ghosts `25/25` vs `0/0` | `ghosts_after_tpl1` / `ghosts_after_tpl25` | yes |
| F3 mempool `225` vs `200` | `mempool_after_tpl1` | yes |
| `11.1%` | `25/225` | yes |
| Clean `1,030/0/0`, `44.59` / `44.80 ms` | `mined_txs:1030`, `rejects:0`, `remaining_mempool:0`, `tpl_p50_us` | yes |
| Live `100/100`, `0`, `0` | `ok` path is `SUBMIT_STD_60` + `SUBMIT_HEAVY_40` with `err` absent and final `mempool_txs 0`; accepts `60` and `40` | yes |
| Maturity `0.56/0.69 (2,818)` and `0.57/0.70 (2,852)` | `live-bench-stock.log:6`, `live-bench-patched.log:6` | yes |
| Std `113/28 (4.84)`, `112/30 (6.09)` | stock `:12,:16`; patched `:12,:16` | yes |
| Heavy `94/36 (9.20)`, `99/36 (9.18)` | stock `:22,:26`; patched `:22,:26` | yes |
| RSS / CPU `124.5 MB / 5 s`, `124.7 MB / 5 s` | `rss_kb=124548` / `124736`, `cpu_time=00:00:05` (`:29`) | yes |
| Mining `52 passed`, `0.94 s` | `cargo-test-patched-mining.log:445` | yes |
| consensus-core `67 passed, 1 ignored`, `0.01 s` | `cargo-test-patched-consensus-core.log:222` | yes |
| virtual_processor `25 passed`, `1.73 s` | `cargo-test-patched-consensus-vp.log:208` | yes |
| `+129/−52`, 5 files | unified patch count and `verify-round16.txt:6-7` | yes |

w21 column is only F1 and F2. `scale-suite-w21-only.log:51` runs 2 tests. F3 and clean stay `—`. SHA-256 lines in the omit block match `results/kaspad-binaries.sha256`. The binaries are not in this workspace, so the hashes were not recomputed.

## Section 3: Disclosed UNCERTAIN / Bounded-Evidence Check

The four bullets at draft lines 77–80 are accurate:

- Single-host loopback, `test`/`dev`, no `--release`, no public TN14. Live logs are `loopback`, `non_loopback_conns=0`, `MINE_NOPOW_OK`. `8 vCPU` and `15 GiB` are gone from the comment.
- Table A **timings** come from `running 4 tests` under cargo’s default pool. `p50` `167` / `168` µs is the same-millisecond cache hit. This bullet does not describe the separate diamond process (erratum 3).
- No guard-removed log exists. The positive `10/10` with `b_in_orphans_before=10` is real. Negative control stays **UNCERTAIN**.
- `src/pool.rs:74-88` does not insert the root into `visited`. A cycle that returns the root as its own descendant yields `RejectMissingOrphanTransaction` (`src/orphan_pool.rs:229`). No cyclic test is in the harness. Other `build_block_template` callers: the only `ReportingTransactionSelector` construction in this bundle is `src/manager.rs:121-122`. The trait default is empty (`src/block.rs:112`).

Items that stay **UNCERTAIN** and are missing from that section are erratum 3. Do not mark them resolved.

`execute_replace_by_fee`’s body is not in this bundle. Part C does not need it: the `false` branch cannot zero the four orphan ids, and one `P2` output yields one `remove_orphan(O_root, true)`.

## Section 4: Final Comment Sanitization & Ready-to-Post Check

**Sanitization of the post body: PASS.** Draft lines 13–90 (`Hi maintainers,` through `we will stop.`) contain no `ceil…` word, no `/workspace` or `/tmp`, and no `stp`, `<user>`, `TN10 ops`, or `Grok`. Repo paths (`mining/src/...`, `consensus/...`) and the public commits `423664c5`, `650f712c`, and `2607c462` are maintainer-facing. `loopback` is the loopback isolation claim, backed by `non_loopback_conns=0`.

**Ready to post: NO.** Errata 1–3 are inside that same span (lines 15, 23–24, and 76–80). The omit block at lines 94–103 correctly holds `/workspace`, `/tmp`, and `stp`, and it sits after the stop line. Post only after the three wording fixes, and post lines 13–90 only.

