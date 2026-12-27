# STP-KAS rusty-kaspa security advisories

> **Public disclosure notice (updated 2026-12-27 18:37 Brussels, UTC+1):**
> - **No upstream response to date:** All four advisories below (`GHSA-hgp8-hvrg-f3vj`, `GHSA-f7g8-7mq5-3hq4`, `GHSA-gfj4-jqfp-c899`, `GHSA-c8wc-jm6v-x83p`) and public issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) have received **zero maintainer replies** to date. Re-checked live via GitHub API at `2026-12-27 18:37` Brussels: all four GHSAs remain `state: triage`, `submission.accepted: false`, `published_at: null`, with no patched versions recorded. (PR [#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) merged into `tn14` on `2026-12-27 13:15:12` Brussels without any reply on `GHSA-c8wc-jm6v-x83p`.)
> - **Proceeding to scaled TN14 testing:** Because there has been no response to date, this repository was switched to **public** (keeping its original repository name `STP-KAS/tn-security-advisories-private`), and we are proceeding to test at scale on public **Kaspa Testnet-14 (TN14)**. All testing is **testnet-only** (never mainnet; `tKAS` has no value).

Initial live GitHub snapshot taken 2026-12-27 17:40:48 Brussels (UTC+1); advisory status re-verified live at 2026-12-27 18:37 Brussels (UTC+1). All four advisories were submitted by `STP-KAS`.

## Summary

| Advisory | Severity | Live state | Submitted | Published | Patched versions | Package / vulnerable range | File |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [GHSA-hgp8-hvrg-f3vj](advisories/GHSA-hgp8-hvrg-f3vj.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-hgp8-hvrg-f3vj)) | medium | `triage` | 2026-12-24 21:33:50 Brussels (UTC+1) | — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-hgp8-hvrg-f3vj.md](advisories/GHSA-hgp8-hvrg-f3vj.md) |
| [GHSA-f7g8-7mq5-3hq4](advisories/GHSA-f7g8-7mq5-3hq4.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-f7g8-7mq5-3hq4)) | medium | `triage` | 2026-12-25 13:15:12 Brussels (UTC+1) | — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-f7g8-7mq5-3hq4.md](advisories/GHSA-f7g8-7mq5-3hq4.md) |
| [GHSA-gfj4-jqfp-c899](advisories/GHSA-gfj4-jqfp-c899.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-gfj4-jqfp-c899)) | high | `triage` | 2026-12-25 15:37:05 Brussels (UTC+1) | — | — (null) | `kaspa-mining` / `<= 2.3.0` | [advisories/GHSA-gfj4-jqfp-c899.md](advisories/GHSA-gfj4-jqfp-c899.md) |
| [GHSA-c8wc-jm6v-x83p](advisories/GHSA-c8wc-jm6v-x83p.md) ([GitHub](https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-c8wc-jm6v-x83p)) | high | `triage` | 2026-12-25 16:09:23 Brussels (UTC+1) | — | — (null) | `kaspa-txscript` / `v2.3.0-tn14.1 (origin/tn14, origin/pq)` | [advisories/GHSA-c8wc-jm6v-x83p.md](advisories/GHSA-c8wc-jm6v-x83p.md) |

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

## Public cross-references

- Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) by `STP-KAS`, 0 comments. None of the four advisory bodies or threads reference #1215; it is listed here only as the requested cross-reference.
- PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — `closed`, merged 2026-12-27 13:15:12 Brussels (UTC+1) into `tn14` (merge commit `546fd3cd`, current `origin/tn14` tip). It changes `OpSigHash` to use a cached signature hash, the same opcode GHSA-c8wc-jm6v-x83p reports, but that advisory is still `triage` with no patched version recorded, and we have not re-verified whether #1233 fully resolves it. See [advisories/GHSA-c8wc-jm6v-x83p.md](advisories/GHSA-c8wc-jm6v-x83p.md).

## Layout

- `DISCLAIMER.md` — standardized disclaimer (Standing Rule 24)
- `advisories/GHSA-*.md` — one file per advisory with live fields, exact description, thread comments and cross-references
- `advisories/raw/` — verbatim GitHub API JSON snapshots

---
[Disclaimer](DISCLAIMER.md)
