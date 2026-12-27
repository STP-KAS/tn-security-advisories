I'll audit the Step 5 bundle read-only: patches, source, the draft, the scale harness, and the raw logs, then cross-check every claimed number and edge case.

The draft and the three patches are in. Next I’ll read the patched sources and the scale harness against those claimed edge cases.

The three patches are logically sound for every edge case the bundled source can prove. The follow-up draft’s functional TestConsensus table matches the logs. The draft still has evidence and methodology errata, so this is not a clean pass.

## Overall Verdict

**PASS WITH ERRATA**

## Numbered Errata / Findings

1. **HIGH** — Stock live-daemon row is not supported by `bundle/logs/live-bench-stock.log`.  
   The draft (`GHSA-gfj4-jqfp-c899-unified-followup-draft.md` lines 65–69) says stock accepted and mined `100 / 100` gRPC transactions with `0` rejects, std-submit `117 ms`, and `0` crashes. The stock log’s std phase is torn: `thread 'main' panicked at src/main.rs:133:73` with `template: General("Not connected to server")`, plus `submit_block err: Not connected to server` and `submit_block error at 6`. Timestamps `03:48:08`, `03:48:41`, and `03:48:54` are earlier than the run start `03:49:07`. There is no `SUBMIT_STD_60_MS` line anywhere in the bundle, so `117 ms` is not in the evidence. The heavy phase (`SUBMIT_HEAVY_40_MS=99`, `err 0`) and final `mempool_txs 0` / `blocks 1128` are present; the std submit is not a clean measurement.  
   **Fix:** Drop `117 ms` and stock `crashes = 0` until a clean log contains `SUBMIT_STD_60_MS` and no panic. Report the client disconnect explicitly.

2. **MEDIUM** — The `−17.9%` template-latency claim is not a rebuild speedup. `cache_lifetime=Some(0)` does not force a fresh build.  
   Draft line 57: stock `10,490 µs` vs patched `8,608 µs` (`−17.9%`). Those means match `tpl2_25_mean_us` in `scale-suite-stock.log` line 21 and `scale-suite-patched.log` line 21, and `(10490−8608)/10490 = 17.9%`. The same rows show a bimodal series: stock `p50=167`, `p95=22809`, `max=22914`; patched `p50=168`, `p95=22976`, `max=23335`. Template 1 is a real build (`22694 µs` / `22868 µs`). On 24 samples, about 13 stock calls are ~`167 µs` and about 11 are ~`23 ms`; patched is about 15 fast and 9 slow. The full-build tail is slightly slower patched. Both suites were `unoptimized + debuginfo` (`scale-suite-stock.log` line 11, `scale-suite-patched.log` line 11), run as `running 4 tests` with no `--test-threads=1`. The harness comment at `bundle/step5_scale_suite.rs:724` is contradicted by its own `p50`.  
   **Fix:** Publish `p50` / `p95` / max, or disable the cache with an API that cannot hit. Do not call the mean ratio a build speedup. Label the profile as debug.

3. **MEDIUM** — “Zero lock/allocation overhead on the clean path” is false.  
   Draft line 33. Every `get_block_template` attempt allocates the wrapper before it knows whether anything was rejected:

```120:122:bundle/src/manager.rs
            let reported_invalid: Arc<Mutex<Option<kaspa_consensus_core::HashMap<TransactionId, TxRuleError>>>> = Arc::new(Mutex::new(None));
            let selector: Box<dyn TemplateTransactionSelector> =
                Box::new(ReportingTransactionSelector { inner: selector, reported_invalid: reported_invalid.clone() });
```

   The hook call itself is skipped when `invalid_transactions` is empty (`bundle/src/processor.rs:1512-1514`). The `Arc<Mutex<_>>` and extra `Box` are not skipped.  
   **Fix:** Say the clean path does not take `mempool.write()` and does not call the hook. Remove the allocation claim, or build the wrapper only after a rejection is known.

4. **MEDIUM** — The self-guard `10 / 10` does not exercise `orphan.id() != transaction_id`.  
   Draft line 54. Stock, w21-only, and patched all print `self_guard_children_unorphaned: 10`. In `bundle/step5_scale_suite.rs:572-588`, missing parent `A` is mined to completion, and `MiningManager::handle_new_block_transactions` (`bundle/src/manager.rs:617-620`) unorphans before `B` is mined. By the time `B` is in a block, `B` is already out of `orphan_pool`, so `remove_double_spends` never sees `orphan.id() == transaction_id`. Stock has the same `10/10` without patch 2, so the number does not discriminate.  
   **Fix:** Put `B` and its child in a block while `B` is still an orphan (do not unorphan `B` in a prior block). A guard-removed control should drop the children; the guarded build should keep `10/10`.

5. **MEDIUM** — `kaspa-consensus --lib virtual_processor` `25/25` in `1.80 s` has no log.  
   Draft line 40. `bundle/logs/` has mining and consensus-core cargo logs only. Nothing contains `virtual_processor`, `25 passed`, or `1.80`. The patched scale suite did compile and call `get_block_template`, so the patch links. The unit-test count and time are unsupported.  
   **Fix:** Attach the cargo log, or delete the sentence.

6. **LOW** — `kaspa-consensus-core --lib` is not `67/67`.  
   Draft line 40. `bundle/logs/cargo-test-patched-consensus-core.log` lines 152 and 222: `running 68 tests`, then `67 passed; 0 failed; 1 ignored` in `0.01s`. The ignored test is `config::bps::tests::gen_ghostdag_table`. `0.01 s` matches. Mining `52/52` in `0.97 s` matches `cargo-test-patched-mining.log` lines 77 and 131.  
   **Fix:** Write `67 passed, 1 ignored`.

7. **LOW** — Diamond descendants inside one `remove_orphan(..., true)` are not proven safe. The duplicate-direct-redeemer case is safe.  
   `bundle/src/orphan_pool.rs:171-173` returns `Ok(vec![])` when the id is already gone, so the loop at lines 245–247 does not see `Err` if `direct_redeemer_ids` contains the same orphan twice (one orphan spending two outputs of the removed parent). `remove_single_orphan` at line 229 returns `Err(RuleError::RejectMissingOrphanTransaction)`, and `remove_orphan` lines 175–180 feed `get_redeemer_ids_in_pool` into that function with no second-chance guard. `pool.rs` is not in the bundle, so descendant dedup is unknown. A diamond under one orphan would abort `remove_redeemers_of` via `?` (line 250) and `remove_double_spends` via `try_for_each` (`bundle/src/handle_new_block_transactions.rs:100-102`) after a partial removal. The harness has only linear chains (`O2` spends `O1:0`).  
   **Fix:** Dedup `transaction_ids_to_remove` before `remove_single_orphan`, and add one diamond orphan to the suite.

8. **NIT** — `handle_new_block_transactions.rs:80-92` starts two lines early.  
   Draft line 25. The hunk `@@ -80,14` starts on the previous function’s closing brace. Stock `remove_double_spends` is lines 82–92. Patched source still starts the function at `bundle/src/handle_new_block_transactions.rs:82`.  
   **Fix:** Cite `82-92`.

9. **NIT** — `remove_invalid_template_transactions` drops the MissingTxOutpoints rationale.  
   `bundle/patches/03-build-block-template-report-invalid-txs.patch` lines 81–120 delete the comment that `TxRuleError::MissingTxOutpoints` must use `remove_redeemers = false` because of the consensus/mempool race. The helper (`bundle/src/manager.rs:190-207`) keeps that `false` / `true` split and the same error swallow. Behavior matches the old Err arm.  
   **Fix:** Move that comment into the helper.

10. **LOW** — `w2-1` clock window cannot cover the w21 log.  
    Draft line 42: `03:49:34–03:49:47` (13 s). `scale-suite-w21-only.log` line 47 is a `19.47 s` compile and line 57 is `finished in 12.41s`. Only the test phase fits. Scale-suite stamps `03:33:39–03:34:30` are also absent from the logs; `1.26+23.86+1.21+24.41 = 50.74 s` is consistent with that 51 s window, but the clocks are not in the files. Live-bench `03:49:07–03:49:17` does match stock start and patched cleanup.

## Verified Clean Checks

**Patch 1.** `remove_redeemers_of` walks `0..outputs.len()` and resolves redeemers through `outpoint_owner_id` (`bundle/src/orphan_pool.rs:233-248`). A second `remove_orphan` of the same id returns `Ok(vec![])`, not `RejectMissingOrphanTransaction`. Chained removal is `remove_orphan(id, true)`, and patched Finding 1 leaves `0` orphans. No new `unwrap` / `expect` / `panic`. Stock bug citation `orphan_pool.rs:233-235` matches the pre-image hunk. `update_orphans_after_transaction_removed` passes the `MempoolTransaction` only when `remove_redeemers` is true.

**Patch 2.** The self-guard is `orphan.id() != transaction_id` before the `HashSet` insert (`bundle/src/handle_new_block_transactions.rs:90-94`). Duplicate ids collapse in the `HashSet`. If a chained child is removed with its parent and then passed to `remove_orphan` directly, the `!has` guard returns `Ok(vec![])`. Call order in the block loop is line 36 then line 37, as the draft says. The function runs on `&mut Mempool` with no extra lock. Linear-chain Finding 2 goes from `200` stranded orphans to `0`.

**Patch 3.** `virtual_read` is dropped at `bundle/src/processor.rs:1508` before `report_invalid_transactions` at 1512–1514. The hook only stores into a local mutex. `mempool.write()` runs later in `remove_invalid_template_transactions` (`bundle/src/manager.rs:188`), after `build_block_template` returns. That write is still under `cache_lock`, and the existing `InvalidTransactionsInNewBlock` arm calls the same helper, so this is not a new lock order. `get_realtime_feerate_estimations_verbose` drops `mempool.read()` before `get_block_template` (lines 237–262). The Err return at processor line 1503 happens before the hook, so there is no double report. `ReportingTransactionSelector` delegates `select_transactions`, `reject_selection`, and `is_successful`, so it wraps every selector `build_selector` returns. Finding 3 actually evicts (`ghosts_after_tpl1: 0`, `mempool_after_tpl1: 200`), which shows the override ran. `processor.rs:1502-1505` and stock `manager.rs:808` (`remove_transaction(..., false)`, patched line 810 after a `+2` shift) match the draft.

**Numbers that match the logs.**

| Claim | Evidence |
| --- | --- |
| Finding 1 stock / w21 / patched orphans, lockouts, ghosts, `300/300`, `15/15` | `200/100/200`, `200/100/0`, `0/0/0` |
| Finding 2 same, plus self-guard printed `10/10` on all three | logs as printed (see finding 4 for what it does not prove) |
| Finding 3 stock `25/25`, mempool `225`, mean `10490`; patched `0/0`, mempool `200`, mean `8608` | both f3 JSON lines |
| Clean regression `1030/0/0`, p50 `44.59 ms` and `44.80 ms` | `44594` and `44800` µs |
| Patched live: `114 ms`, drain `29 ms` / `4.75 ms`, heavy `92 ms` / `35 ms` / `9.04 ms`, maturity `0.59/0.70` and `2917 ms`, RSS `133.5 MB`, CPU `5 s`, `non_loopback_conns=0`, final `1128` blocks and mempool `0` | `live-bench-patched.log` |
| Stock heavy `99 ms` / `36 ms` / `9.91 ms`, maturity `0.60/0.76` and `2993 ms`, RSS `129.1 MB` (`129068` KB), CPU `5 s` | `live-bench-stock.log` |
| Patch stat `5 files, +114 / −52` | counted on `step5-unified-3findings-tn14.patch` |
| Mining tests `52/52` in `0.97 s` | mining log |

**Disclosure.** The word `ceiling` does not appear in the draft. Finding 3 is labeled Low / non-security, which matches a linger-and-reselect hygiene bug. Findings 1 and 2 are described as stranded orphans and `RejectDoubleSpendOrphan` lockout of orphans that share the locked outpoint, not as coin loss or a consensus split. The stop line is present at draft line 79. `SECURITY.md` is not in the bundle, so that check is against the draft text only. The w21 repopulate patch and the unified patch touch different `manager.rs` regions (unorphan loop vs template build), so “applies alongside” is consistent with the hunks.


---

## Round 14 Errata Resolution Addendum (`2026-12-27 04:05`, Grok Bot)

All 10 errata raised by local Grok Build CLI above were verified and fixed:
1. **HIGH (#1 — torn `live-bench-stock.log`):** Killed stray background `bytecap-helper` process from earlier aborted run, rebuilt `kaspad-stock` and `kaspad-patched`, and re-ran both isolated loopback benchmarks cleanly (`04:04:22–04:04:31`; `LIVE_LOGS_100PCT_CLEAN`, `0` panics/errors). Updated draft Table B with the clean `04:04:22–04:04:31` figures.
2. **MEDIUM (#2 — `-17.9%` rebuild claim & `dev` profile):** Dropped the `-17.9%` speedup claim, published exact `tpl1` / `p50` / `p95` / `max` latencies with an explicit note on `BlockTemplateCache(Some(0))` sub-ms caching, and labeled the Rust build profile as `dev` (`unoptimized + debuginfo`).
3. **MEDIUM (#3 — "zero allocation" claim):** Replaced with exact wording: clean path never calls `report_invalid_transactions` and never acquires `mempool.write()`, incurring only the small `Arc<Mutex<Option<...>>>` + `Box` wrapper per template build.
4. **MEDIUM (#4 — true self-guard test):** Added `scale_true_self_guard_and_diamond_orphan` where all `10` `B` transactions are verified still in `orphan_pool` (`b_in_orphans_before=10`) when `handle_new_block_transactions` processes `B`'s block; confirmed `10/10` legitimate children `C` preserved (`scale-suite-selfguard-diamond.log`).
5. **MEDIUM (#5 — missing `virtual_processor` log):** Re-ran `cargo test -p kaspa-consensus --lib virtual_processor` and archived `cargo-test-patched-consensus-vp.log` (`25 passed, 0 failed, 1.73 s`).
6. **LOW (#6 — `67/67` vs `67 passed, 1 ignored`):** Corrected to `67 passed, 0 failed, 1 ignored`.
7. **LOW (#7 — diamond orphan dedup):** Verified `mining/src/mempool/model/pool.rs:74-85` deduplicates BFS descendants via `visited: TransactionIdSet`, and added a 2-output diamond orphan case (`O1a`, `O1b`, `D`) to `scale_true_self_guard_and_diamond_orphan` (`diamond_orphans_left=0`).
8. **NIT (#8 — line range):** Corrected citation to `mining/src/mempool/handle_new_block_transactions.rs:82-92`.
9. **NIT (#9 — missing comment):** Restored the `TxRuleError::MissingTxOutpoints` rationale comment inside `MiningManager::remove_invalid_template_transactions` and re-exported `03-*.patch` + `step5-unified-3findings-tn14.patch` (`5 files, +124 / -52`, `MASTER_APPLY_CLEAN_OK`).
10. **LOW (#10 — clock windows):** Aligned all reported timestamps strictly to timestamps recorded in the saved log files (`04:04:22–04:04:31` for live loopback bench; removed unlogged clock bounds from Table A).
