# Independent audit read, and closed recheck, 29 December 2026

Europe/Brussels. This page records two things.

1. A read of two local desk documents dated 28 December 2026: a defensive study of the four advisories, and an independent audit of that study. Neither document ran a node. The audit's judgment was that the study is conditionally reliable as a source-level review and is not proof of live impact.
2. A closed recheck, run after that read, on commit `546fd3cd` (`origin/tn14` and `origin/pq`). No second `kaspad` process was started. The public TN14 node and its miner were not stopped, restarted, or used as a peer.

Nothing in this page was posted to a `kaspanet/rusty-kaspa` pull request or to the private advisory threads.

## What the independent audit got right

Checked again against GitHub on 29 December 2026, before the runs below.

- Master is still `2607c462`. Tag `v2.3.0` points at that commit. Tag `v2.3.0-tn14.1` is still `e14645cb`, published 25 December 2026. `origin/tn14` and `origin/pq` are both `546fd3cd`, the merge of PR #1233.
- The seven mempool files named for the first three advisories are the same blob on master, on `v2.3.0-tn14.1`, and on `546fd3cd`: `validate_and_insert_transaction.rs`, `remove_transaction.rs`, `replace_by_fee.rs`, `handle_new_block_transactions.rs`, `manager.rs`, `model/orphan_pool.rs`, and `model/tx.rs`. `sighash.rs` is the same blob on all three as well.
- `utxo_validation.rs` is not the same blob. The "prefer a previously populated entry" shortcut is at master lines 400–402. On `v2.3.0-tn14.1` and on `546fd3cd` it is at lines 412–414. The study cited 405–415 in one place and 412–415 in another. Those two citations do not match each other. The advisory file's master citation, lines 400–403, matches master. The TN14 evidence that cites line 412 matches the TN14 revisions.
- On `546fd3cd`, `OpSigHash` calls `cached_schnorr_signature_hash`. On `v2.3.0-tn14.1` it calls `calc_schnorr_signature_hash` directly. On master, opcode `0xdc` is not `OpSigHash`.
- PR #1150 is still open, head `3550f8d5`. PR #1233 is merged and is not linked to `GHSA-c8wc-jm6v-x83p`. Issue #1215 is still open with 0 comments. Issue #1212 is still open with 0 comments. Its scope is still `OrphanPool::remove_redeemers_of`, which does not cover `GHSA-gfj4-jqfp-c899`.
- All four advisory objects are still `triage`, `submission.accepted: false`, `published_at` null, `closed_at` null, `withdrawn_at` null, and no patched version. Comment counts are unchanged: 1, 1, 2, 1. Each `updated_at` is still the submission time. No maintainer reply is implied by those counts. Comment bodies were not re-read on 29 December.

## What to treat as judgment, not as a new measurement

- The study's severity column is qualitative. None of the four objects has a CVSS vector. This archive keeps the filed ratings: medium, medium, high, high. The study's own view, medium-to-high for `GHSA-gfj4-jqfp-c899`, is a reasonable impact judgment because the effect it describes is ghost transactions and mining degradation. High remains defensible because that path needs no RBF. This page does not change the filed rating.
- TN10 panic lines show that the byte-cap side of the assert in `validate_and_insert_transaction.rs` fired, with the transaction count far below its maximum. Those lines do not record the evicted transaction id. They do not, by themselves, prove dual membership was the cause. The mechanism evidence is the deterministic mempool test. The advisory body already says this. The study's wording sometimes goes further than the logs.
- The 1.51 s block figure and the 652 ms transaction figure remain earlier reporter measurements on the uncached path. They were not remeasured on the `v2.3.0-tn14.1` binary in this recheck.
- PR #1233 removes repeated hashing. It does not add script-unit pricing. Its own test still expects 12 `OpSigHash` calls to cost `12 * 32` script units. Caching is on the branch tips. It is not in the tagged TN14 binary. GitHub has not recorded it as a fix.

## Closed recheck on `546fd3cd`

Host: 13th Gen Intel Core i7-13700K, 32 GB RAM, Windows. Source commit `546fd3cde8b0d6c3204818e4ec6d19b0649c3297`. The public node was not a party to any run.

### `GHSA-hgp8-hvrg-f3vj`

In-process `kaspa-mining` tests, test profile. A transaction was left in both pools, then selected for byte-cap eviction.

- One dual-member transaction, limit 514 bytes. The fatal assert fired: `Transactions in mempool: 2, max: 1000000, mempool bytes size: 1028, max: 514`. The count in that message is the pool length plus the transaction being inserted. The count cap was not the side that failed.
- Forty-eight ordinary fillers plus the dual-member transaction, limit 25186 bytes. The fatal assert fired: `Transactions in mempool: 50, max: 1000000, mempool bytes size: 25700, max: 25186`. Same assert, same byte-cap side, with a fuller pool.

Both tests passed only because they required that panic. The panic is still the one at `validate_and_insert_transaction.rs:123`.

### `GHSA-f7g8-7mq5-3hq4`

Same in-process harness.

- A replacement that spends an output of the transaction it evicts was accepted. The replaced parent was gone. The replacement was in the ready pool.
- The ancestor case did the same: the parent and the child were gone, and the replacement was in the ready pool.

### `GHSA-gfj4-jqfp-c899`

Real `TestConsensus`, skip-proof-of-work devnet config, debug profile, one test, 100 orphan pairs plus 300 background transactions and 15 canaries. Debug wall time for the whole test was 1382 ms. That number is harness time, not a release block-validation time.

| Result | Count |
| --- | ---: |
| Orphan pairs | 100 |
| Double-spent orphans still present | 200 |
| Honest orphan lockouts | 100 |
| Ghosts in the ready pool | 200 |
| Background transactions mined | 300 / 300 |
| Canaries mined | 15 / 15 |

On this stock tip, block arrival did not clear the orphans that spent a now-spent confirmed outpoint, and unorphaning then placed those transactions in the ready pool. Honest spends of the same missing-parent outputs were rejected while those orphans held the outpoints.

### `GHSA-c8wc-jm6v-x83p`

Release `sighash_density` bench from this commit, 3 samples, the upstream harness. This is the cached path. It is not a measurement of `kaspad` `v2.3.0-tn14.1`.

| Workload | Median ms | Min ms | Max ms |
| --- | ---: | ---: | ---: |
| single_tx_max_calls | 39.748 | 32.920 | 45.615 |
| block_max_calls | 58.238 | 49.289 | 64.020 |
| block_four_flags | 73.550 | 70.040 | 86.300 |
| block_six_flags | 89.637 | 75.990 | 99.673 |
| large_spk_fixed | 36.744 | 36.229 | 39.758 |
| large_spk_six_flags | 45.990 | 44.522 | 46.455 |
| legacy_block_max_calls | 93.040 | 70.056 | 93.696 |
| block_prime_six | 87.138 | 79.812 | 90.509 |
| legacy_prime_six | 82.682 | 72.813 | 88.363 |
| legacy_six_flags | 79.781 | 74.286 | 106.377 |

TN14's target block interval is 100 ms. On this host the cached block workloads sit under that median, and one sample of `legacy_six_flags` went over it (106 ms). That is not the 1.51 s class reported for the uncached path. The first uncached hash for each sighash flag is still charged only as the 32-unit push. This bench does not mark the advisory patched.

## Scale pass, same day

Same host. Still no public TN14 peer, and the running public `kaspad` was not restarted. These runs raise the counts above the first pass.

### Mempool, commit `546fd3cd`

- **GHSA-hgp8**, 1000 ordinary fillers plus one dual-member transaction. The fatal assert fired: `Transactions in mempool: 1002, max: 1000000, mempool bytes size: 515028, max: 514514`. The count in that message includes the transaction being inserted. The count cap was not the side that failed.
- **GHSA-f7g8**, 250 independent self-RBF replacements in one mempool. All 250 were stored in the ready pool after the parent each one spent had been removed. Ready-pool count at the end was 250.
- **GHSA-gfj4**, the same `TestConsensus` harness with 1000 orphan pairs, 300 background transactions, and 15 canaries. Debug wall time 3455 ms.

| Result | n=100 (first pass) | n=1000 |
| --- | ---: | ---: |
| Double-spent orphans still present | 200 | 499 |
| Honest orphan lockouts | 100 | 260 |
| Ghosts in the ready pool | 200 | 397 |
| Background transactions mined | 300 / 300 | 300 / 300 |
| Canaries mined | 15 / 15 | 15 / 15 |

The stock orphan pool cap is 500 transactions. The n=100 run sits under that cap and every pair became a ghost. The n=1000 run fills the cap: 499 double-spent orphans remained, and 397 ghosts still entered the ready pool. The defect does not need a larger pool than the cap in order to fire.

### `GHSA-c8wc` on tag `v2.3.0-tn14.1`

Commit `e14645cb`. `OpSigHash` on that commit calls `calc_schnorr_signature_hash` directly. The density harness is not in the tag. The same harness used for the cached tip was built against this commit and run as a release bench, 3 samples. This is a local build of that commit. It is not the public node, and it is not a run of the installed `kaspad` process.

| Workload | Uncached median ms | Cached tip median ms |
| --- | ---: | ---: |
| single_tx_max_calls | 1992.691 | 39.748 |
| block_max_calls | 332.954 | 58.238 |
| block_four_flags | 272.278 | 73.550 |
| block_six_flags | 264.530 | 89.637 |
| large_spk_fixed | 1797.764 | 36.744 |
| large_spk_six_flags | 1806.250 | 45.990 |
| legacy_block_max_calls | 605.369 | 93.040 |
| block_prime_six | 321.368 | 87.138 |
| legacy_prime_six | 624.627 | 82.682 |
| legacy_six_flags | 493.007 | 79.781 |

On this host the large-script workloads take about 1.8 s, and the densest single transaction takes about 2.0 s. `block_max_calls` takes about 333 ms. TN14's target interval is 100 ms. The cached tip, measured earlier on the same host with the same harness, is in the tens of milliseconds for these workloads. The tag build is the 1.5 s class. The tip cache removes that class and does not change the 32-unit price. The advisory is still not marked patched.

## Closed kaspad process

Same day, after the in-library scale pass. One extra `kaspad` process, built from `546fd3cd`, on loopback only: `--devnet --ram-scale=0.1 --nodnsseed --disable-upnp --outpeers=0`, with a fresh data directory. `--ram-scale=0.1` puts the mempool byte cap at 100,000,000. This binary exits the process if any thread panics. The public TN14 node was not a peer and was not restarted. These advisories were not tested on TN14.

- **GHSA-hgp8.** A child submitted while its parent was unknown entered the orphan pool only. Submitting the parent then left the child in the transaction pool only. The orphan copy was gone. Submitting the child again was rejected as already in the mempool. The pool was filled until another equal-feerate transaction was rejected because the mempool was full of higher-priority transactions. A higher-feerate transaction was accepted after that. The process was still running, and the log has no panic line. The in-library assert was not reached by this submit order.
- **GHSA-f7g8.** A self-replacement and an ancestor replacement were both accepted. In each case the replaced transaction was gone and the replacement was in the ready pool. Block template requests still returned a template. The process did not exit. The log recorded no template error at info level.
- **GHSA-gfj4 and GHSA-c8wc.** This process run did not repeat those two classes. The `546fd3cd` binary includes the sighash cache, so it is not an uncached measurement.

The in-library results above still stand. This process run narrows the live claim: on this closed node, filling the byte cap and accepting both RBF ghost shapes did not stop the process. None of the four advisories is marked patched.

The RPC-only fill and the later two-node family load are recorded in [2026-12-29-closed-family-load.md](2026-12-29-closed-family-load.md). Eviction selection only removes low-priority transactions, which are the P2P arrivals. A mempool filled by RPC does not enter that path.

## What was not done

- No comment and no new post on PR #1150, PR #1233, issue #1215, issue #1212, or any of the four private advisories.
- No crash or resource test against the public TN14 node, and no test against TN10.
- The installed public `kaspad` binary was not the process under the bench. The uncached numbers are from a local release build of commit `e14645cb`.
- Candidate fix diffs from the study were not compiled in this recheck. PR #1150 was not re-run today.

---
[Disclaimer](../DISCLAIMER.md)
