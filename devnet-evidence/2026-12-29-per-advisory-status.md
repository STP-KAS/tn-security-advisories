# Per-advisory status, 29 December 2026

**We keep testing closed, in a closed environment. We have never tested these advisories on TN14.**

This page is the status of each advisory after the 29 December closed recheck, the scale pass, and the stock two-node family load. None of the four GitHub advisory objects is marked patched. Filed severities are not rewritten here. No comment was added to a pull request or to a private advisory.

The running closed nodes are stock `546fd3cd`. The local patch described under `GHSA-hgp8-hvrg-f3vj` was compiled in a separate tree and was not loaded into those nodes.

## How to read a verdict

- **Not fixed.** The defect is still present on the commit named in that section.
- **Partially addressed.** One part of the report has a merged change. Another part does not, or no patched version is recorded on the advisory.
- **Fix rechecked.** A local patch makes the named tests pass. That patch is not on the running nodes and was not sent upstream.

## GHSA-hgp8-hvrg-f3vj

**Verdict: not fixed on stock `546fd3cd`.** A local patch in the shape of open PR #1150, plus a fall-through when the same id is in both pools, makes the single-transaction case and the 1000-filler case return instead of asserting.

The defect is a transaction left in the orphan pool and the ready pool. `remove_transaction` deletes the orphan copy and returns, so the ready-pool bytes stay counted. The following size check aborts. Inside `kaspad` that abort exits the process. The library test builds both copies by inserting the child as an orphan, recording the parent in the consensus mock, and inserting the child again. A normal submit does not do that. Unorphan removes the orphan copy before the lock is released.

What was run on stock code, closed, on `546fd3cd`:

- The single-transaction case and a 48-filler case still hit the byte-cap assert.
- The 1000-filler case still hit it: `mempool bytes size: 515028, max: 514514`, with the count side at `1002` against `1000000`.
- One closed node filled by RPC stayed up. Eviction only selects low-priority transactions, and an RPC submit is high priority, so that fill never entered the eviction path.
- Two closed nodes, with families relayed in as low priority, have been evicting since 13:58 Europe/Brussels. At 15:22 the first node had removed 155989 transactions across 221 windows and the second had removed 93665 across 374 windows. The largest paired window was 3111 removed with 3107 peer accepts. The sampled ready pool stayed near 2950. Membership probes were `both_immediate=0` and `both_settled=0`. Neither process panicked. Detail is in the [family load](2026-12-29-closed-family-load.md). That window was stopped at 15:36 by the closed-test disk floor, with no panic and no dual-pool probe, and the stock binary was started again. Log totals through 15:54 are in the family-load page.

That live run shows the eviction path at a higher count, and for longer, than the roughly two minutes before the 24 December exits. It does not show a transaction in both pools, and it does not show the assert. The 24 December lines still show the assert. They still do not name the removed transaction.

The local patch does two things:

1. Before a transaction is added to the ready pool, remove its orphan copy and do not remove orphan children. This is the same change as PR #1150. The second insert then leaves the orphan count at 0 and the ready count at 1.
2. If `remove_transaction` finds the id in both pools, drop the orphan copy and then remove the ready copy. Returning after the orphan copy is what leaves the byte count over the cap.

On `546fd3cd`, in a separate build, both rechecks passed. The single case printed `HGP8_FIX_HOLDS` at a limit of 514 bytes. The 1000-filler case printed `HGP8_FIX_HOLDS` at a limit of 514514 bytes. The same build still accepted the RBF ghosts below, so this patch does not close the other advisories.

What would close this advisory is that behavior on the code the nodes run, with `patched_versions` set by the maintainers. This page does not set it.

## GHSA-f7g8-7mq5-3hq4

**Verdict: not fixed on `546fd3cd`.** The byte-cap patch above does not change it.

A replacement that spends the outpoint it conflicts with and also spends an output of the transaction it removes is accepted. The removed transaction's output is gone, and the replacement sits in the ready pool. Mandatory RBF needs exactly one mempool conflict. Allowed RBF can remove several. The shape that works through the replacement RPC is one mempool conflict plus a spend of that conflict's own output, or of a descendant output.

What was run, closed, on `546fd3cd`:

- The self shape and the ancestor shape were accepted in the in-library tests.
- A 250-ghost run left `ghosts=250` and `ready_pool=250`.
- On a closed `kaspad` process, both shapes were accepted and templates still returned. The info log did not show a template error. That does not prove the ghosts were mined, and it does not prove they were dropped.
- After the byte-cap patch, on that separate build, the same three tests still passed as bug confirmations: `F7G8_CONFIRMED` for the self shape, the ancestor shape, and `scale250 ghosts=250 ready_pool=250`.

The candidate fix rejects a replacement that spends an output of a transaction it would remove, with `RejectImpossibleOutpoint`, and checks again under the write lock that an unaccepted input's parent is still present. On 25 December that candidate made both shapes fail closed and left the original transactions in the pool. It was not re-applied in this pass. PR #1150 does not fix this advisory. Issue #1215 is a different relay-throttle bug and is still open with no comments.

## GHSA-gfj4-jqfp-c899

**Verdict: not fixed on `546fd3cd`.**

Unorphaning reuses cached UTXO entries. `remove_double_spends` looks at the ready pool. `OrphanPool::remove_redeemers_of` does not remove orphan redeemers of a ready-pool parent. The result is ready-pool transactions that consensus will not accept. The report does not require RBF, and it is not the change proposed on issue #1212.

What was run, closed, on `546fd3cd`:

- A 100-pair `TestConsensus` run produced 200 ready-pool ghosts.
- A 1000-pair run, under the stock orphan cap of 500, produced 397 ready-pool ghosts, with 499 double-spent orphans left and 260 honest lockouts. Debug wall time was 3455 ms. That is not a release block-validation time.

The candidate fix clears the cached entries and repopulates them when a transaction leaves the orphan pool, and it makes `remove_redeemers_of` remove the orphan redeemers of a removed parent. A 26 December check of that candidate reported the ghost flags false. It was not re-applied in this pass. The 29 December stock runs are the current evidence that the defect is still present.

## GHSA-c8wc-jm6v-x83p

**Verdict: partially addressed on tip `546fd3cd`. Not addressed on tag `v2.3.0-tn14.1` (`e14645cb`).** The advisory object still has no patched version.

On the tag, `OpSigHash` calls `calc_schnorr_signature_hash` and charges 32 script units for the push. Repeating it over a large script public key is the 1.8–2.0 second class in a release bench. On the tip, PR #1233 makes that opcode use `cached_schnorr_signature_hash`. The charge is still 32 script units.

What was measured, closed, not on a public node:

- Tag `e14645cb`, release, large-script medians in the 1.8–2.0 s class. The densest single transaction was 1992.691 ms. `block_max_calls` was 332.954 ms.
- Tip `546fd3cd`, release, the same workloads in the tens of milliseconds. The cache removes that class. It does not change the price.
- The family-load templates on the tip binary are 1–5 ms. They are not a measurement of this advisory.

The candidate price was executed in the script engine on this tip, with PQ opcodes enabled, and the resulting compute mass was scored with the TN14 block limits: compute 500000, transient 1000000, storage 500000. The charge is one Blake2b chain step of the v2 preimage estimate, 229 bytes for a version-1 transaction plus the script-public-key length, on every call, including a cache hit. It was not loaded into the family-load nodes and it was not run on TN14.

Before that charge, the same pay-to-script-hash script (push `SIG_HASH_ALL`, `OpSigHash`, `OpDrop`, repeated, then `OpTrue`) at compute budget 0 used 73, 149, 415, and 3835 script units for 1, 3, 10, and 100 calls. All four were accepted. The fit is 35 + 38*n, and budget 0 allows 9999 units.

After the charge, on a 35-byte script public key, each call adds 3600 script units. That is three Blake2b blocks of a 264-byte estimate. Measured totals:

| Calls | Units after the charge | Budget 0 | Covering budget | Compute mass before | Compute mass after |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | 3673 | accepts | 0 | 202 | 202 |
| 2 | 7311 | accepts | 0 | 205 | 205 |
| 3 | 10949 | rejects | 1 | 208 | 308 |
| 12694 | 46180807 | rejects | 4618 | 43083 | 500083 |

The slope from one call to the next is 3638 and stayed exact at 3, 100, 1000, 13750, and 12694 calls. A budget-0 rejection stops inside the call that crosses 9999, so the error for three calls reports 10917 units rather than the full 10949. The full totals above are from an unlimited meter.

One call and two calls do not change validity or mass. The same bytes the tip accepts at budget 0 are still accepted, and the compute mass stays 202 and 205. Three calls are the first validity split: the tip accepts the script at 149 units, and the candidate rejects those identical bytes with `ExceededCommittedScriptUnits`. Raising the commit by one budget unit makes three calls valid again, at 308 compute grams, which still fits in a block.

The block-cap split is later. The search found 12693 calls still inside all three TN14 mass limits after the charge. At 12694 calls the current price fits at 43083 compute grams, and the candidate does not: 500083 compute grams, 153012 transient grams, storage mass 0. The executed unit count at that boundary matched the slope. A sender cannot buy the script back into the block by committing a larger budget. The minimum covering budget is already over the compute cap.

The repository's own per-flag test commits 33 script units, the 32-byte hash plus `OpEqual`. On the version-0 input its script public key is 2 bytes, so the v2 estimate is 262 + 2 = 264 bytes and the same 3600-unit step. That test now fails on `SIG_HASH_ALL` with `ExceededCommittedScriptUnits { used: 3600, limit: 33 }`. The tip accepts that commit.

A `SIG_HASH_SINGLE` call on the one-output pay-to-script-hash script cost the same 3673 units. The extra single-output bytes stayed inside the same three-block step. Bytes of a script public key past the 35-byte standard size are already charged at 100 script units per byte before `OpSigHash` runs, so an 800-byte script public key already misses budget 0 on the current engine. The candidate adds a further chain step on top of that: 2400 units at 3 bytes (budget 0 still accepts, 2432 units), 10800 at 800 bytes (covering budget 7 becomes 8), 21600 at 2000 bytes (19 becomes 21), and 96000 at 10000 bytes (99 becomes 109). Those one-call spends still fit in a block.

The cache on the tip still makes the second call with the same flag cheap in CPU. The candidate charges the full 3600 anyway. That is why the price is a consensus change relative to scripts this tip accepts, and why it is not a live hotfix. The advisory object stays unpatched. The 1.8–2.0 second class remains the uncached tag, not this measurement.

## Where the family load ended

The first stock family-load window was stopped at 15:36 Europe/Brussels by the closed-test disk floor. Neither node had panicked, and no probe had found both pools. That window's last driver line was elapsed 5964 s, 7737 parent accepts, 1151902 rejects, `both_settled=0`, 496 mined templates. The same stock binary was started again on the same closed datadirs. At 15:54 the logs, including both segments, had 262 eviction windows summing to 203350 on the first node and 464 summing to 109956 on the second. The first node had resumed eviction (68 at 15:54:14). The new driver window was at 350 s, with `both_settled=0` and no panic. The restarted window reached its planned end at 12000 s. The final line had 15819 parent accepts, 2366933 rejects, 998 mined templates, `both_settled=0`, and no template errors. The closed nodes were then stopped on purpose. Neither log contained a panic line. The logs at the stop had 663 eviction windows summing to 532022 on the first node and 1429 summing to 377991 on the peer, including both rotations. The largest first-node line is still 3434 at 15:36:12. Detail is on the [family-load page](2026-12-29-closed-family-load.md). The live process-exit evidence for the byte-cap assert remains the 24 December logs. The in-library assert stands.

## What this page is not

- Not a test on TN14, and not a test against the public node.
- Not a statement that any advisory is patched, published, or withdrawn.
- Not a comment on PR #1150, PR #1233, issue #1215, issue #1212, or any private advisory.

---
[Disclaimer](../DISCLAIMER.md)
