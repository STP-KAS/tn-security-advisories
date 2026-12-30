> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

# STP-KAS rusty-kaspa security advisories

> **No upstream response to date (checked live 2026-12-27 18:38 Brussels, UTC+1).**
>
> There has been **zero upstream response to date** on all four advisories — `GHSA-hgp8-hvrg-f3vj`, `GHSA-f7g8-7mq5-3hq4`, `GHSA-gfj4-jqfp-c899`, `GHSA-c8wc-jm6v-x83p` — and on public issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215). No maintainer has replied in any of the four advisory threads, and issue #1215 has 0 comments. All four advisories are still `state: triage`, `submission.accepted: false`, `published_at: null`, with no patched version recorded.
>
> **We keep testing closed, in a closed environment. We have never tested these advisories on TN14.** This repository, [`STP-KAS/tn-security-advisories`](https://github.com/STP-KAS/tn-security-advisories), is public. All testing is **testnet only, never mainnet**. tKAS has no value.
>
> One related upstream event, stated precisely: public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) was approved with an empty review body and merged into `tn14` on 2026-12-27 13:15:12 Brussels. That is not a reply on `GHSA-c8wc-jm6v-x83p`, which remains `triage` with no patched version recorded.

Initial live GitHub snapshot taken 2026-12-27 17:40:48 Brussels (UTC+1); advisory status re-verified live at 2026-12-27 18:37 Brussels (UTC+1). All four advisories were submitted by `STP-KAS`. The same four objects were read again at 2026-12-28 16:01 Brussels, and again on 2026-12-29. State, severity, comment counts, and `submission.accepted` were unchanged on both later reads. The tables are under [Live recheck, 28 December](#live-recheck-28-december-2026) and [Live recheck, 29 December](#live-recheck-29-december-2026).

## Summary

| Advisory | Severity | Live state | Submitted | Feedback / Published | Patched versions | Package / vulnerable range | File |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [GHSA-hgp8-hvrg-f3vj](advisories/GHSA-hgp8-hvrg-f3vj.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-hgp8-hvrg-f3vj)) | medium | `triage` | 2026-12-24 21:33:50 Brussels (UTC+1) | None (0 replies) / — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-hgp8-hvrg-f3vj.md](advisories/GHSA-hgp8-hvrg-f3vj.md) |
| [GHSA-f7g8-7mq5-3hq4](advisories/GHSA-f7g8-7mq5-3hq4.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-f7g8-7mq5-3hq4)) | medium | `triage` | 2026-12-25 13:15:12 Brussels (UTC+1) | None (0 replies) / — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-f7g8-7mq5-3hq4.md](advisories/GHSA-f7g8-7mq5-3hq4.md) |
| [GHSA-gfj4-jqfp-c899](advisories/GHSA-gfj4-jqfp-c899.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-gfj4-jqfp-c899)) | high | `triage` | 2026-12-25 15:37:05 Brussels (UTC+1) | None (0 replies) / — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-gfj4-jqfp-c899.md](advisories/GHSA-gfj4-jqfp-c899.md) |
| [GHSA-c8wc-jm6v-x83p](advisories/GHSA-c8wc-jm6v-x83p.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-c8wc-jm6v-x83p)) | high | `triage` | 2026-12-25 16:09:23 Brussels (UTC+1) | None (0 replies) / — | — (null) | `kaspa-txscript` / `v2.3.0-tn14.1 (origin/tn14, origin/pq)` | [advisories/GHSA-c8wc-jm6v-x83p.md](advisories/GHSA-c8wc-jm6v-x83p.md) |

> **Column maintenance rule:** The `Feedback / Published` column starts as `None (0 replies) / —` for every advisory. If any upstream feedback or response arrives, update the Feedback side with the reply count and detail; when an advisory is published upstream, replace the em dash with `Published` plus the exact publish date.

| Advisory | Title |
| --- | --- |
| GHSA-hgp8-hvrg-f3vj | P2P-triggerable kaspad panic on mempool byte-cap eviction due to orphan_pool/transaction_pool dual membership (validate_and_insert_transaction.rs:123) |
| GHSA-f7g8-7mq5-3hq4 | Self-RBF / ancestor-RBF inserts permanently unmineable ghost transaction into mempool ready_transactions (P2P & RPC) |
| GHSA-gfj4-jqfp-c899 | Orphan unorphaning skips re-verifying cached confirmed UTXO entries after on-chain spend, allowing zero-RBF ghost transaction injection |
| GHSA-c8wc-jm6v-x83p | txscript: OpSigHash (0xdc) does not price uncached BLAKE2b hashing, enabling 1.51s/block single-thread CPU-DoS on TN14/pq |

## Triage status

All four advisories are in state `triage`, with `published_at`, `closed_at` and `withdrawn_at` all null, `submission.accepted: false`, and no patched version recorded. No maintainer comment appears in any of the four threads; every thread comment is from `STP-KAS`.

- **GHSA-hgp8-hvrg-f3vj**: 1 thread comment(s) by STP-KAS (2026-12-24 21:47:57 Brussels (UTC+1)).
- **GHSA-f7g8-7mq5-3hq4**: 1 thread comment(s) by STP-KAS (2026-12-26 13:36:32 Brussels (UTC+1)).
- **GHSA-gfj4-jqfp-c899**: 2 thread comment(s) by STP-KAS (2026-12-26 13:36:21 Brussels (UTC+1), 2026-12-27 09:06:09 Brussels (UTC+1)).
- **GHSA-c8wc-jm6v-x83p**: 1 thread comment(s) by STP-KAS (2026-12-26 13:36:30 Brussels (UTC+1)).

## Live recheck, 28 December 2026

Read again through the GitHub API at 16:01 Europe/Brussels on 28 December 2026. This pass re-read state, severity, publish and close fields, `submission.accepted`, `updated_at`, and the comment count. It did not re-read comment bodies, so the 27 December author tally above stays the last author tally. Comment counts did not change.

| Advisory | state | severity | comments | submission.accepted | published_at | closed_at | withdrawn_at | updated_at (UTC) |
| --- | --- | --- | ---: | --- | --- | --- | --- | --- |
| GHSA-hgp8-hvrg-f3vj | triage | medium | 1 | false | null | null | null | 2026-12-24 20:33:50 |
| GHSA-f7g8-7mq5-3hq4 | triage | medium | 1 | false | null | null | null | 2026-12-25 12:15:12 |
| GHSA-gfj4-jqfp-c899 | triage | high | 2 | false | null | null | null | 2026-12-25 14:37:05 |
| GHSA-c8wc-jm6v-x83p | triage | high | 1 | false | null | null | null | 2026-12-25 15:09:23 |

Each `updated_at` is still the submission time. No patched version was present. Issue #1215 was still `open`, with 0 comments, and its `updated_at` was still 2026-12-25 12:15:14 UTC (13:15:14 Brussels). PR #1233 was still merged, merge commit `546fd3cd`, merged at 2026-12-27 12:15:12 UTC (13:15:12 Brussels).

The same day's closed-devnet pages in `STP-KAS/tn-master` did not open a fifth advisory and did not re-test these four bug classes. We have never tested these four advisories on TN14. The public high-TPS endurance log already records that its own scale run did not exercise them either. `cargo test -p kaspa-txscript --lib` on `tn14` at `546fd3cd` (177 passed, 0 failed, 3 ignored) is a source-tree result. The running binary on that day was still `kaspad 2.3.0-tn14.1`, which was not rebuilt from `546fd3cd`. That test run does not mark `GHSA-c8wc-jm6v-x83p` patched. The advisory object is still `triage`, with `published_at` null.

## Live recheck, 29 December 2026

Read again through the GitHub API on 29 December 2026 (Europe/Brussels), before the closed recheck linked below. State, severity, publish and close fields, `submission.accepted`, `updated_at`, and comment counts were unchanged from the 28 December table. Comment bodies were not re-read.

| Advisory | state | severity | comments | submission.accepted | published_at | patched versions | updated_at (UTC) |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| GHSA-hgp8-hvrg-f3vj | triage | medium | 1 | false | null | null | 2026-12-24 20:33:50 |
| GHSA-f7g8-7mq5-3hq4 | triage | medium | 1 | false | null | null | 2026-12-25 12:15:12 |
| GHSA-gfj4-jqfp-c899 | triage | high | 2 | false | null | null | 2026-12-25 14:37:05 |
| GHSA-c8wc-jm6v-x83p | triage | high | 1 | false | null | null | 2026-12-25 15:09:23 |

Issue #1215 was still `open` with 0 comments (`updated_at` 2026-12-25 12:15:14 UTC). Issue #1212 was still `open` with 0 comments. PR #1150 was still open, head `3550f8d5`. PR #1233 was still merged at `546fd3cd`. Master was still `2607c462`. `origin/tn14` and `origin/pq` were the same commit.

An independent desk audit of the 28 December study agreed with those source facts and with two corrections that belong next to them. `utxo_validation.rs` line numbers differ by revision: master 400–402, TN14 412–414. TN10 panic lines show the byte-cap assert fired; they do not by themselves identify the evicted transaction. Filed severities are unchanged. The closed recheck, including the later scale pass, is [devnet-evidence/2026-12-29-independent-audit-and-closed-recheck.md](devnet-evidence/2026-12-29-independent-audit-and-closed-recheck.md). That pass stayed off TN14. On `546fd3cd` a 1000-filler pool still hit the byte-cap assert, 250 self-RBF ghosts were accepted, and a 1000-pair run still produced 397 ready-pool ghosts under the 500-orphan cap. A local release build of tag `v2.3.0-tn14.1` (`e14645cb`) measured the uncached `OpSigHash` path in the 1.8–2.0 s class for the large-script workloads. A later closed `kaspad` process on `546fd3cd`, loopback devnet at `--ram-scale=0.1`, filled the byte cap and stayed up. Orphan-then-parent submit did not leave a transaction in both pools. Both RBF ghost shapes were accepted and that process did not exit. Eviction only removes low-priority P2P transactions, so that RPC-only fill did not enter the eviction path. A second closed node then relayed families. Both nodes entered eviction. A scan at 15:22 Europe/Brussels counted 155989 evictions on the first node and 93665 on the second. The largest paired window was 3111, lined up with 3107 P2P accepts. The sampled ready pool stayed near 2950. Neither process panicked, and no probe found a transaction in both pools. A separate in-library build, not loaded into those nodes, cleared the orphan copy before the ready insert: the single-tx and 1000-filler byte-cap cases then returned, while 250 RBF ghosts were still accepted. Per-issue verdicts are in [devnet-evidence/2026-12-29-per-advisory-status.md](devnet-evidence/2026-12-29-per-advisory-status.md). The stock load was later stopped by the closed-test disk floor, with no panic, and started again; the restarted window then ran to its planned end at 12000 s with 15819 parent accepts, 2366933 rejects, `both_settled=0`, and no panic. The logs at the stop had 532022 and 377991 evictions. A separate library run of the OpSigHash hash-byte price, not loaded into those nodes, left one-call and two-call budget-0 scripts valid and at the same compute mass, rejected the three-call script the tip accepts, and put 12694 calls over the TN14 compute-mass cap while the current price still fits. See [devnet-evidence/2026-12-29-per-advisory-status.md](devnet-evidence/2026-12-29-per-advisory-status.md) and [devnet-evidence/2026-12-29-closed-family-load.md](devnet-evidence/2026-12-29-closed-family-load.md). No comment was added to a pull request or to a private advisory.

## Public cross-references

- Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) by `STP-KAS`, 0 comments. None of the four advisory bodies or threads reference #1215; it is listed here only as the requested cross-reference.
- PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — `closed`, merged 2026-12-27 13:15:12 Brussels (UTC+1) into `tn14` (merge commit `546fd3cd`). On 29 December 2026, `origin/tn14` and `origin/pq` were both that commit. The change makes `OpSigHash` use a cached signature hash and does not change the 32-unit push price. Tag `v2.3.0-tn14.1` does not contain it. The advisory is still `triage` with no patched version recorded. A 29 December release bench of the cached path is in the [29 December closed recheck](devnet-evidence/2026-12-29-independent-audit-and-closed-recheck.md). See [advisories/GHSA-c8wc-jm6v-x83p.md](advisories/GHSA-c8wc-jm6v-x83p.md).

## Closed-environment evidence

- [Closed-environment and devnet evidence](devnet-evidence/README.md): local reports, dossiers, cross-audits and raw logs for the four advisories, issue #1215 and PR #1233, sanitized for this public repository.
- [Scaled public TN14 testing log, 2026-12-27](tn14-public-testing/2026-12-27-scaled-tn14-public-testing.md): separate load record. We have never tested these advisories on TN14. Further testing stays in the closed environment. The 29 December recheck was closed and did not use TN14.

## Layout

- `DISCLAIMER.md` — standardized disclaimer (Standing Rule 24)
- `advisories/GHSA-*.md` — one file per advisory with live fields, exact description, thread comments and cross-references
- `advisories/raw/` — verbatim GitHub API JSON snapshots
- [`devnet-evidence/`](devnet-evidence/README.md) — closed-environment, local devnet, real-`TestConsensus` and loopback `kaspad` reports, cross-audits and raw test logs behind the four advisories, issue #1215 and PR #1233
- [`tn14-public-testing/`](tn14-public-testing/2026-12-27-scaled-tn14-public-testing.md) — separate load record. These advisories were never tested on TN14.

---
[Disclaimer](DISCLAIMER.md)

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
