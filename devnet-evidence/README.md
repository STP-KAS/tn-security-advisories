# Closed-environment and devnet evidence

This directory collects the closed-environment, local devnet, real-`TestConsensus`, and isolated loopback `kaspad` work we ran for the four `rusty-kaspa` advisories archived in this repository, plus public issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) and public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233).

Compiled 2026-12-27 (Europe/Brussels, UTC+1) by TN10 ops, run with Grok Bot. All testing described here was local and isolated (unit tests, real `TestConsensus` harnesses, or loopback-only `--devnet` nodes). Nothing here is a mainnet result. tKAS has no value.

## 29 December 2026

- [Independent audit read and closed recheck](2026-12-29-independent-audit-and-closed-recheck.md). The four advisory objects were still `triage`. On `546fd3cd`, in-process tests still hit the byte-cap assert, still accepted both RBF ghost shapes, and a 100-pair `TestConsensus` run still produced 200 ready-pool ghosts. A later scale pass on the same commit used 1000 fillers, 250 self-RBF ghosts, and 1000 orphan pairs (397 ready-pool ghosts once the 500-orphan cap was full). A release bench of commit `e14645cb` measured the uncached `OpSigHash` path in the 1.8–2.0 s class for the large-script workloads. A later loopback `kaspad` at `--ram-scale=0.1` filled the 100 MB byte cap and stayed up. Orphan-then-parent submit did not leave dual membership. Both RBF ghost shapes were accepted and the process did not exit. The public node was not used.
- [Per-advisory status](2026-12-29-per-advisory-status.md). Stock `546fd3cd` still has the byte-cap assert, the RBF ghosts, and the unorphan ghosts. A local patch in a separate build makes the single-tx and 1000-filler byte-cap cases return, and the same build still accepts 250 RBF ghosts. `OpSigHash` caching on the tip removes the 1.8–2.0 s class and leaves the 32-unit price unchanged. Tag `e14645cb` is still uncached. None of the four advisory objects is marked patched. These advisories were not tested on TN14.
- [Closed family load](2026-12-29-closed-family-load.md). RPC submits are high priority, and eviction only removes low-priority P2P transactions, so the RPC-only fill never entered the eviction path. A second loopback node then relayed families. Both nodes evicted. A scan at 15:22 Europe/Brussels counted 155989 evictions on the first node and 93665 on the second. The largest paired window was 3111, lined up with 3107 P2P accepts. The sampled ready pool stayed near 2950. Neither process panicked. Probes found no transaction in both pools. The nodes running that load are the stock binary. The disk floor stopped that window at 15:36, with no panic, and the same stock binary was started again. Through 18:51 the logs had 518898 evictions on the first node and 357571 on the second. The peer log rotated again at 18:10 and the process did not restart. Its 18:51:42 window removed 1218. The restarted driver window was at 10978 s of 12000 s. These advisories were not tested on TN14. The OpSigHash price measurement is in the per-advisory status.

## What was already in this repository

The advisory bodies and every thread comment were already archived verbatim under [`../advisories/`](../advisories/). Those texts already contain the original reproduction descriptions, measured results, and the candidate-fix diffs posted as follow-ups:

| Advisory | Body | Thread comments (all by `STP-KAS`) |
| --- | --- | --- |
| [`GHSA-hgp8-hvrg-f3vj`](../advisories/GHSA-hgp8-hvrg-f3vj.md) | yes | 1 (2026-12-24 21:47:57 Brussels) |
| [`GHSA-f7g8-7mq5-3hq4`](../advisories/GHSA-f7g8-7mq5-3hq4.md) | yes | 1 (2026-12-26 13:36:32 Brussels) |
| [`GHSA-gfj4-jqfp-c899`](../advisories/GHSA-gfj4-jqfp-c899.md) | yes | 2 (2026-12-26 13:36:21 and 2026-12-27 09:06:09 Brussels) |
| [`GHSA-c8wc-jm6v-x83p`](../advisories/GHSA-c8wc-jm6v-x83p.md) | yes | 1 (2026-12-26 13:36:30 Brussels) |

Re-checked live against the GitHub API on 2026-12-27 at 18:38 Brussels: the stored advisory JSON and comment JSON are byte-identical to the live responses. No new thread comment, and no maintainer comment, has appeared. Issue #1215 is still `open` with 0 comments.

The files below are the underlying local reports, dossiers, cross-audits and raw test logs that were **not** previously in this repository. They add the full working detail behind the summaries posted upstream.

## `GHSA-hgp8-hvrg-f3vj` — mempool byte-cap panic from orphan/transaction pool dual membership

- [2026-12-24 root-cause investigation](ghsa-hgp8-hvrg-f3vj/2026-12-24-v230-mempool-byte-cap-investigation.md) — TN10 aborts, root cause, deterministic unit-test reproduction, local fix sketch.
- [2026-12-24 upstream draft](ghsa-hgp8-hvrg-f3vj/2026-12-24-v230-mempool-byte-cap-upstream-draft.md) — the draft that preceded the private advisory.
- [2026-12-24 patched mempool validation run](ghsa-hgp8-hvrg-f3vj/2026-12-24-v230-patched-mempool-validation-run.md).
- [2026-12-25 byte-cap validation log](ghsa-hgp8-hvrg-f3vj/2026-12-25-bytecap-validation-log.md) — desk-host sustained mixed-rails passes on the patched node, and the isolated 100 MB devnet eviction run.
- [2026-12-25 private audit dossier](ghsa-hgp8-hvrg-f3vj/2026-12-25-private-audit-dossier-bytecap-pr1150-rbf-orphan.md) — full 21–25 Dec timeline, PR #1150 check, devnet eviction detail, local evidence inventory, and the submissions log that records `GHSA-f7g8-7mq5-3hq4` and issue #1215.
- [2026-12-25 staged PR #1150 byte-cap, RSS and scale report](ghsa-hgp8-hvrg-f3vj/2026-12-25-staged-pr1150-bytecap-rss-scale-report.md).
- [2026-12-25 devnet 100 MB eviction result (JSON)](ghsa-hgp8-hvrg-f3vj/2026-12-25-devnet-100mb-eviction-result.json) — isolated two-node loopback devnet.
- Raw logs: [stock reproduction run](raw-logs/hgp8-mempool-panic-repro-run2.log) (stock `v2.3.0` panics at `validate_and_insert_transaction.rs:123`, `mempool bytes size: 1028, max: 514`), [byte-cap test log](raw-logs/hgp8-bytecap-test.log), [patched suite log](raw-logs/hgp8-patched-suite.log) (`57 passed; 0 failed`), [PR #1150 audit log](raw-logs/hgp8-audit-s-pr1150.log).

## `GHSA-f7g8-7mq5-3hq4` and issue #1215 — self/ancestor RBF ghost transaction, and P2P tx-relay throttling

- [2026-12-25 deep scale audit and verified fixes](ghsa-f7g8-7mq5-3hq4-and-issue-1215/2026-12-25-deep-scale-audit-verified-fixes.md) — Finding 2 (later `GHSA-f7g8-7mq5-3hq4`) and Finding 3 (later public issue #1215), with the isolated devnet RSS benchmark, reproductions and tested candidate fixes.
- Track B recheck on 2026-12-26 (master, PR #1150 and `origin/tn14`): [isolated devnet results, section 4](ghsa-gfj4-jqfp-c899/2026-12-26-track-b-isolated-devnet-results.md).
- Raw logs: [private-master.log](raw-logs/trackb-private-master.log), [private-master-clean.log](raw-logs/trackb-private-master-clean.log), [private-pr1150.log](raw-logs/trackb-private-pr1150.log), [private-tn14.log](raw-logs/trackb-private-tn14.log).

## `GHSA-gfj4-jqfp-c899` — orphan unorphaning skips re-verifying cached confirmed UTXO entries

- [2026-12-25 wave 2 audit report](ghsa-gfj4-jqfp-c899/2026-12-25-wave2-audit-report.md) — Finding W2-1, later filed as `GHSA-gfj4-jqfp-c899`.
- [2026-12-26 Track B isolated local devnet results](ghsa-gfj4-jqfp-c899/2026-12-26-track-b-isolated-devnet-results.md) — section 4 rechecks all four advisories on master and `origin/tn14`, stock and patched.
- [2026-12-26 local `origin/tn14` orphan, RBF and PQ audit](ghsa-gfj4-jqfp-c899/2026-12-26-local-tn14-pq-orphan-rbf-audit.md).
- [2026-12-26 real-`TestConsensus` verification of `OrphanPool::remove_redeemers_of`](ghsa-gfj4-jqfp-c899/2026-12-26-local-remove-redeemers-of-real-consensus.md) — sibling later included in follow-up comment 2.
- [2026-12-26 local mempool/orphan sibling sweep](ghsa-gfj4-jqfp-c899/2026-12-26-local-mempool-orphan-sibling-sweep.md) — the other siblings later included in follow-up comment 2.
- [2026-12-26 local `origin/tn14` eviction audit](ghsa-gfj4-jqfp-c899/2026-12-26-local-tn14-eviction-audit.md).
- Cross-audits of the unified follow-up (Grok Build vs Grok Bot): [round 14](ghsa-gfj4-jqfp-c899/2026-12-27-round14-step5-security-cross-audit.md), [round 15](ghsa-gfj4-jqfp-c899/2026-12-27-round15-step5-security-cross-audit.md), [round 16](ghsa-gfj4-jqfp-c899/2026-12-27-round16-step5-security-cross-audit.md), [round 17](ghsa-gfj4-jqfp-c899/2026-12-27-round17-step5-security-cross-audit.md), [round 18 final sign-off](ghsa-gfj4-jqfp-c899/2026-12-27-round18-step5-security-cross-audit.md). The posted comment itself is verbatim in the advisory file as comment 2; the local draft differed from it only by a header and a local-artifact-path appendix that was omitted before posting.
- Raw logs: [w21-master-clean.log](raw-logs/trackb-w21-master-clean.log), [w21-master-patched.log](raw-logs/trackb-w21-master-patched.log), [w21-master-patched-recheck.log](raw-logs/trackb-w21-master-patched-recheck.log), [w21-tn14.log](raw-logs/trackb-w21-tn14.log), [w21-tn14-recheck.log](raw-logs/trackb-w21-tn14-recheck.log), [step5 scale suite stock](raw-logs/step5-scale-suite-stock.log), [patched](raw-logs/step5-scale-suite-patched.log), [W2-1 only](raw-logs/step5-scale-suite-w21-only.log), [self-guard diamond](raw-logs/step5-scale-suite-selfguard-diamond.log), [live loopback bench stock](raw-logs/step5-live-bench-stock.log), [patched](raw-logs/step5-live-bench-patched.log).

## `GHSA-c8wc-jm6v-x83p` and PR #1233 — `OpSigHash` uncached hashing

- [2026-12-27 PR #1233 sighash-cache audit, benchmarks and cross-audit](ghsa-c8wc-jm6v-x83p/2026-12-27-tn14-pr1233-sighash-cache-audit.md). This is the local verification behind our comment on PR #1233 (2026-12-27 12:30:08 Brussels). PR #1233 was approved with an empty review body and merged into `tn14` at 2026-12-27 13:15:12 Brussels. That approval is not a reply on the advisory thread, and `GHSA-c8wc-jm6v-x83p` is still `triage`.
- Track B `OpSigHash` measurement on `origin/tn14`: [isolated devnet results, section 4](ghsa-gfj4-jqfp-c899/2026-12-26-track-b-isolated-devnet-results.md).
- Raw logs: [opsighash tn14 clean](raw-logs/trackb-opsighash-tn14-clean.log), [opsighash tn14 patched](raw-logs/trackb-opsighash-tn14-patched.log), [opsighash tn14 patched lib](raw-logs/trackb-opsighash-tn14-patched-lib.log).

## What is not copied here

- Standalone reproduction scripts and reproduction test sources stay in our local working directories. The observed outputs are included above, and the advisory bodies already describe the reproduction steps. The `GHSA-hgp8-hvrg-f3vj` body already links the public repro script in `STP-KAS/tn-master`.
- Bulk devnet transaction dumps (hundreds of MB) are not copied; the summarized result JSON and the reports are.
- Candidate fix patches that were posted upstream are already verbatim inside the advisory follow-up comments.

## Sanitization

Copies were checked and adjusted for a public repository: local absolute paths are shown as `<local>/...`, loopback addresses as `loopback`, local listen ports as `<port>`, and transaction ids as `<txid>`. No hostnames, Windows usernames, wallet addresses, keys, seeds, tokens, or public node operator names are included. Historical labels such as "LOCAL / PRIVATE ONLY" are kept as written, because they record the status at the time each file was produced; the repository was switched to public on 2026-12-27.

---
[Disclaimer](../DISCLAIMER.md)
