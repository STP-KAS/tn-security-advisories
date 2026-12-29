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
- Two closed nodes, with families relayed in as low priority, have been evicting since 13:58 Europe/Brussels. At 15:22 the first node had removed 155989 transactions across 221 windows and the second had removed 93665 across 374 windows. The largest paired window was 3111 removed with 3107 peer accepts. The sampled ready pool stayed near 2950. Membership probes were `both_immediate=0` and `both_settled=0`. Neither process panicked. Detail is in the [family load](2026-12-29-closed-family-load.md).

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

The candidate pricing change charges the uncached hash bytes. It is consensus-breaking. The advisory thread already says it is not a live hotfix and needs an activation gate or a testnet reset. It was not applied here. `patched_versions` stays empty until the maintainers record one. The cache on the tip is a real reduction of the stall. It is not, by itself, a closed advisory.

## What is still running

The stock two-node family load is still in its five-hour window. It will keep being appended on the [family-load page](2026-12-29-closed-family-load.md). A panic line, or a probe that finds both pools, would be recorded there and would change the live-process paragraph under `GHSA-hgp8-hvrg-f3vj`. Silence through the rest of the window would leave the live process-exit evidence as the 24 December logs, and would leave the dual-membership mechanism as the library test.

## What this page is not

- Not a test on TN14, and not a test against the public node.
- Not a statement that any advisory is patched, published, or withdrawn.
- Not a comment on PR #1150, PR #1233, issue #1215, issue #1212, or any private advisory.

---
[Disclaimer](../DISCLAIMER.md)
