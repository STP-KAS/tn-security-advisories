# Cross-Audit Round 18 — `GHSA-gfj4-jqfp-c899` Unified 5-File Patch (Final Sign-Off)

- **Date:** 2026-12-27 (Europe/Brussels UTC+1)
- **Grok Build Round 18 Verdict:** `CLEAN PASS WITH DISCLOSED UNCERTAINTIES (0 errata)`
- **Ready to Post:** `YES` (comment body lines `Hi maintainers,` through `...please just let us know and we will stop.` only)
- **Grok Bot Independent Sign-Off:** Confirmed exact comment body extracted to `<local>/tn14-ongoing-study/track-b-local/GHSA-gfj4-jqfp-c899-FINAL-CLEAN-COMMENT.md` with zero banned words and zero local/internal leaks.

---

## Raw Grok Build Round 18 Report

# Round 18 Final Sign-Off — `GHSA-gfj4-jqfp-c899` Private Comment

Read-only check of the single line-24 edit in `draft/GHSA-gfj4-jqfp-c899-unified-followup-draft.md` against `src/orphan_pool.rs`, `src/pool.rs`, and `harness/step5_scale_suite.rs`, plus a full scan of the proposed comment body. The comment body other than line 24 is byte-identical to the Round 17 draft. Git apply was not re-executed.

## Overall Verdict

**CLEAN PASS WITH DISCLOSED UNCERTAINTIES (0 errata)**

## Ready to Post

**YES**

Post draft lines 13–92 only (`Hi maintainers,` through `please just let us know and we will stop.`). The header (lines 1–9) and the local artifact appendix (lines 96–106) stay off the advisory. They still contain `Grok`, `stp`, `/workspace`, and `/tmp`.

## Section 1: Line 24 Now Separates the Three Shapes

Draft line 24 is three clauses. Each clause matches the code path it names. The Round 17 error was crediting `orphan_pool.rs:171-173` to the multi-output diamond. That attribution is gone.

### (a) Duplicate direct redeemer IDs — code inspection, untested

`remove_redeemers_of` walks `0..outputs.len()` and pushes every `outpoint_owner_id` hit, with no dedup (`src/orphan_pool.rs:237-241`). One orphan that spends two outputs of `P` is therefore pushed twice. `add_orphan` records each input outpoint to that same id (`src/orphan_pool.rs:135-137`).

The first `remove_orphan(&id, true, ...)` sees `has(id)` and removes that orphan plus its descendants (`src/orphan_pool.rs:175-180`). The second call hits the early return:

```rust
if !self.has(transaction_id) {
    return Ok(vec![]);
}
```

Those are lines 171–173. The return is `Ok(vec![])`, so the `?` in the caller does not fail. Patch `01` starts at stock line 230 (`@@ -230,8 +230,22`), so 171–173 are the same on stock and on the patched tree.

The harness never builds this shape. Finding 1 orphans spend one parent output plus one missing output (`harness/step5_scale_suite.rs:280-283`). Part B uses two different orphans, `O1a` on `P:0` and `O1b` on `P:1` (`:926-933`). Part C’s `O_root` spends one output of `P2` plus missing `M3` (`:955-957`). “Safe by code inspection” and “not separately exercised by the suite” are both accurate.

### (b) Multi-output shared descendant `O1a` / `O1b` / `D` — sequential calls, asserted `0/3`

`P` has two outputs. `O1a` spends `P:0`, `O1b` spends `P:1`, and `D` spends `O1a:0` and `O1b:0` (`harness/step5_scale_suite.rs:916-937`). Insert order is `P`, `O1a`, `O1b`, `D` (`:939-942`). When `D` is added, both parents are already in the orphan pool, so `add_orphan` records `chained[O1a] ∋ D` and `chained[O1b] ∋ D` (`src/orphan_pool.rs:140-144`).

`remove_redeemers_of(P)` therefore pushes two distinct ids and calls `remove_orphan(O1a, true)` then `remove_orphan(O1b, true)` (`src/orphan_pool.rs:245-246`).

The first call does not take the 171–173 return: `O1a` is still present. Its BFS list is `[O1a, D]` (`src/orphan_pool.rs:175-177`, `src/pool.rs:80-85`). `remove_single_orphan(O1a)` drops `chained[O1a]`. `remove_single_orphan(D)` then unlinks `D` from parents still in the pool (`src/orphan_pool.rs:205-212`). `O1a` is already gone, so the remaining parent is `O1b`, and that parent edge is removed before the second call. The second call’s root `O1b` is still present, so 171–173 does not run for it either. Its BFS does not see `D`.

The harness asserts `diamond_orphans_left == 0` over `[o1a, o1b, diamond]` (`harness/step5_scale_suite.rs:947,987`). `logs/scale-suite-selfguard-diamond.log:15-18` records `diamond_orphans_left:0` and `ok`. “Asserted `0/3` left” matches that count. The sentence does not cite 171–173 for this shape.

### (c) Single-call in-pool diamond — `visited.insert`, asserted `0/4`

`P2` has one output (`harness/step5_scale_suite.rs:953`). `O_root` is the only orphan spending it and itself has two outputs (`:955-961`). `O_left` and `O_right` spend those outputs, and `O_join` spends both (`:962-971`). One owner means one `remove_orphan(O_root, true)`.

`get_redeemer_ids_in_pool` declares `visited` at `src/pool.rs:74` and dedups with `visited.insert(*redeemer_id)` at line 83, inside the cited `74-85`. `add_orphan` records both in-pool parents, so `chained[O_left]` and `chained[O_right]` each contain `O_join`. The id list is built before any `remove_single_orphan` (`src/orphan_pool.rs:175-180`). A second copy of `O_join` would hit `RejectMissingOrphanTransaction` at `src/orphan_pool.rs:228-229` and fail the RBF `.unwrap()` at `harness:983`.

Hard asserts: `single_call_diamond_before == 4` (`harness:980`) and `single_call_diamond_orphans_left == 0` (`:988`). The same log line records `single_call_diamond_before:4`, `single_call_diamond_orphans_left:0`. “`0/4` left” matches.

## Section 2: Diff Against the Round 17 Draft

Two lines differ. Only line 24 is inside the comment body.

| Line | Change | Inside post body? |
| --- | --- | --- |
| 5 | Header now records the Round 17 line-24 fix and points at Round 18 | No |
| 24 | Splits duplicate-id inspection, sequential `O1a`/`O1b`/`D` cleanup, and single-call `visited.insert` | Yes |

The Round 17 failure mode is not repeated. `171-173` is reserved for a duplicate direct id and is labeled untested. The multi-output clause describes the two `remove_orphan(..., true)` calls and the parent-edge drop. The `visited` clause names only `O_root -> O_left/O_right -> O_join`.

## Section 3: Comment-Body Sanitization

Scanned draft lines 13–92 for `ceil`, `/workspace`, `/tmp`, `stp`, `<user>`, `TN10`, `Grok`, `grok`, `track-b`, `w21`, `C:\`, `Users\`, `8 vCPU`, and `15 GiB`. No hits.

Repo paths (`mining/src/...`, `consensus/...`), `orphan_pool.rs:171-173`, `pool.rs:74-85`, and the public commits `423664c5`, `650f712c`, and `2607c462` are maintainer-facing. `loopback` is the loopback claim already tied to `non_loopback_conns = 0`.

## Section 4: Disclosed Uncertainties (Not Errata)

These stay labeled bounded in the comment (draft lines 76–82) or on line 24 itself:

- Duplicate direct redeemer ids are code inspection only (line 24).
- Single-host `test`/`dev` runs, no `--release`, no public TN14.
- Table A timings and the self-guard/diamond row come from separate `cargo test` processes (`running 4 tests` vs `running 1 test`, `5.02 s`).
- No guard-removed negative-control binary. Positive result remains `10/10` with `b_in_orphans_before=10`.
- Expiry (`manager.rs:640` stock / `657` patched) is not suite-targeted. Other `build_block_template` callers keep the default no-op hook.
- A cyclic orphan graph still does not pre-insert the root into `visited` (`pool.rs:74-88`). `?` can return after earlier ids are already removed (`orphan_pool.rs:175-180` and `:245-246`).
- Table A invalid-block `0`, Table B crash/reorg `0`, and the `1,200 B` label are inferred, as the comment says.

## Section 5: New Errata

None.

