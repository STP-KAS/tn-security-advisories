# Local origin/tn14 mempool-eviction, RBF, orphan and fee-estimator audit (2026-12-26)

Run with Grok Bot on the Linux box only. Desk PC and Mini PC were not touched. Strictly local and isolated: in-process tests plus one loopback-only `--devnet` node (`loopback`, `--nodnsseed --disable-upnp`). Nothing was posted, pushed or commented on GitHub; the upstream check was read-only. All times are Brussels local time, to the second.

Target tree: `wt-tn14-clean` at `423664c5` (origin/tn14 before #1222). `423664c5..650f712c` only changes `consensus/core/src/config/params.rs` (adds a DNS seeder), so the mempool code audited here is identical on `650f712c`.

## 1. Read-only upstream check

Checks at 14:47:55–14:48:46, again at 15:15:05–15:15:13 and 15:40:00–15:40:08 (`git fetch`, `gh api` GET only).

| item | state at 15:40:08 | activity since 13:36 |
|---|---|---|
| origin/tn14 | `650f712c` "Second testnet-14 DNS seeder (#1222)", committed 13:26:11 | none after 13:36. Note: the local ref was stale at `423664c5`; #1222 was merged by someone235 at **13:26:12**, i.e. 10 minutes *before* 13:36, so the earlier "origin/tn14 = 423664c5" baseline was already out of date at 13:36 |
| origin/master | `2607c462` (2026-12-16) | none |
| origin/pq | `2833a3dd` (2026-12-25 14:03:52) | none |
| PR #1229 | open, updated 04:16:03, 0 comments, 0 reviews | none |
| PR #1221 | open, updated 2025-12-25 19:36:22, 7 comments | none |
| PR #1150 | open, updated 2025-12-25 18:42:18, 5 comments | none |
| PR #1222 | merged/closed 13:26:12 (approved by someone235 13:26:00) | none after 13:36 |
| GHSA-hgp8-hvrg-f3vj | triage, 1 comment (last 2026-12-24 21:47:57, STP-KAS) | none |
| GHSA-f7g8-7mq5-3hq4 | triage, 1 comment (last 13:36:32, STP-KAS) | none after our 13:36 follow-up |
| GHSA-gfj4-jqfp-c899 | triage, 1 comment (last 13:36:21, STP-KAS) | none after our 13:36 follow-up |
| GHSA-c8wc-jm6v-x83p | triage, 1 comment (last 13:36:30, STP-KAS) | none after our 13:36 follow-up |

Repo-wide: no issue or PR in kaspanet/rusty-kaspa was updated after 13:26:12 (#1222). (GitHub UTC timestamps converted to Brussels by adding 1 h.)

## 2. Code inspection (origin/tn14 423664c5)

- Limits (`mining/src/mempool/config.rs`): `maximum_transaction_count = 1,000,000`, `mempool_size_limit = 1,000,000,000` bytes, both scaled by `--ram-scale` (CLI minimum 0.1, so the live floor is 100,000 txs / 100 MB). Orphans: `maximum_orphan_transaction_count = 500`, `maximum_orphan_transaction_normalized_mass = 500,000`.
- Eviction (`model/transactions_pool.rs::limit_transaction_count`): walks **ready** transactions by ascending feerate, only `Priority::Low` ones, skips candidates whose redeemer set is a parent of the newcomer, stops when the newcomer feerate is below the candidate (`>` comparison, so equal feerate can be evicted). Removing a candidate also removes its redeemers.
- Priority: RPC `submitTransaction` inserts with `Priority::High`, `RbfPolicy::Forbidden` (`protocol/flows/src/flow_context.rs:687`); P2P txrelay uses `Priority::Low`, `RbfPolicy::Allowed` (`protocol/flows/src/v10/txrelay/flow.rs:233`); RPC `submitTransactionReplacement` uses High + Mandatory. **High-priority transactions are never evicted to make room**, so a mempool filled through RPC cannot evict by fee.
- Known documented edge (`validate_and_insert_transaction.rs` lines 84–90): RBF removal runs before `limit_transaction_count`; if the replacement is then rejected as full, the replaced tx is already gone. The code comment says this rare case is ignored.
- `mining/src/mempool` on tn14 differs from master only in `check_transaction_standard.rs`.

## 3. Builds

- No tn14 `kaspad` binary was cached (only master and PR #1229 binaries existed). `cargo build --release -p kaspad` in `wt-tn14-clean`: 14:52:24–14:58:13, exit 0, `kaspad 2.3.0-tn14.1`.
- `cargo test -p kaspa-mining` baseline on tn14: 14:49:59–14:50:47, **52 passed, 0 failed** (`eviction-audit/mining-suite-tn14.log`).
- The existing `bytecap-helper` (built against master crates) could not deliver transactions over P2P to the tn14 node (see 6.1), so it was rebuilt against the tn14 crates in `/tmp` (15:27:25–15:28:28). The rebuilt helper also got no transaction requests, so the live saturation used RPC.

## 4. Mock-consensus probes (kaspa-mining unit tests, ConsensusMock)

Probe file saved at `eviction-audit/probes/to85_eviction_tests.rs` (was temporarily included from `mining/src/lib.rs`; both removed afterwards). Final run 14:52:47: **8 passed, 0 failed** (`eviction-audit/to85-mock-probes.log`). ConsensusMock does not execute scripts, sets storage mass 0 and mass = serialized size.

| probe | result |
|---|---|
| Count cap 40, lanes 1x/5x/25x/100x of min feerate (100 sompi/gram), P2P path | 1x newcomer at full pool: `RejectMempoolIsFull`, count stays 40. 5x newcomer: accepted, evicted one 1x. 100x newcomer: accepted, evicted another 1x. evicted counter 2. 25x/100x lanes untouched. **Clean.** |
| Earlier variant: newcomer fee equal to the lowest 1x fee | accepted and evicted the equal-feerate 1x (comparison is `>`). Policy detail, not a bug. |
| Byte cap 429,325 bytes, 6 × 64 KB payload txs at 5x (66,050 est. bytes each) | 7th big tx at 2x: `RejectMempoolIsFull`. Three small 100x txs fit in slack. Big 64 KB high-fee tx accepted, evicted one big 5x, all three small 100x kept, bytes ≤ limit. **Clean.** |
| Pool of 20 RPC-style High-priority min-fee txs, 1000x-fee newcomer | rejected via P2P and via RPC with `RejectMempoolIsFull`; nothing evicted. **By design**, but it means RPC-submitted load cannot be fee-evicted. |
| RBF under full count-capped pool (20) | lower-fee replacement rejected (`RejectDoubleSpendInMempool`), victim stays. 5x replacement of 1x accepted, victim removed, pool stays 20, other 19 untouched. RPC mandatory RBF ~25x accepted. **Clean.** |
| RBF followed by size rejection (byte limit 15,397; victim 514 bytes; replacement 20,514 bytes, feerate below the rest) | replacement rejected `RejectMempoolIsFull`, **victim already removed**, count 29 → 28. Reproduces the documented edge: both the original and the replacement are lost. Known/documented, low impact (needs a larger replacement with low feerate relative to the pool). |
| High-priority child of a low-fee low-priority parent, count cap 10 | 50x newcomer accepted; parent and the **High-priority child both removed**, count 9. This is the known PR #1221 issue ("do not evict high-priority redeemers when making room"), present on tn14 as expected. |
| Orphan pool pressure | 700 low-priority orphans: all accepted, orphan count capped at 500 (random low-priority eviction). 600 high-priority orphans: 500 accepted, displacing low ones; orphan count 500. Further low orphan and 64 KB orphan: `RejectOrphanPoolIsFull(500, 500)`. Tx pool stayed 0. **Clean** (no leak past the cap). |
| Fee estimator | With count cap 3000 but only 750–1250 small txs (ready mass ≤ 251,250 < 500,000 per block), estimates stayed at the 100 minimum, as expected. Mock template path returned only the coinbase (mock cannot resolve inputs of stored txs), so drain was tested with real consensus instead. |

## 5. Real-consensus probe (TestConsensus, devnet params with `pq_activation = always`)

Crate `eviction-audit/itest` (target dir was in `/tmp`, removed). Source saved at `eviction-audit/probes/real-consensus-eviction.rs`. Final run 15:03:41–15:04:14, passed (`eviction-audit/real-consensus-eviction.log`). `ram_scale = 0.0004` → count limit 400, byte limit 400,000.

Rails through the P2P path (Low, Orphan allowed, RBF allowed), lanes 1x/5x/25x/100x: P2PK (compute 1,624), 64 KB payload (transient 263,200), OpBlake2s P2SH spend (compute 22,569, transient 80,836; tx version 1, compute budget 20). Mining paused during submission.

- 240 submissions: 155 accepted, 85 rejected with `RejectMempoolIsFull` (P2PK 7, Payload64k 54, Blake2s 24); evicted counter 137; pool ended at 18 txs, ready mass ~779,912 (mass units), orphans 0.
- Survivors: 16 × 100x, plus one Blake2s 1x and one P2PK 5x. Trace shows the low-fee survivors entered while the byte total had slack after a large eviction and later arrivals also fit; they are removed once a large high-fee tx needs the space (e.g. submit #115, 64 KB 100x, left only 100x txs). Not a bug.
- Fee estimator under saturation: priority 5,373.66 → 8,139.34, normal 635.97 → 963.68, low 162.45 → 246.16 sompi/gram; all finite and ordered priority > normal > low.
- Verbose template feerates: min ~7.7M, median ~15.9M, max sometimes `inf`. `feerate_stats` divides fee by **storage mass**, which is 0 or tiny for these txs. This is the known issue addressed by PR #1229, reproduced here on tn14.
- RBF under saturated pool: lower-fee replacement rejected (`FeerateTooLow`), victim kept. 50x replacement of the 5x victim accepted, victim removed, pool 18 → 18. RPC mandatory 80x replacement accepted.
- Resume mining: first block took 11 non-coinbase txs (10 tracked 100x); drained in 2 blocks, 18 mined non-coinbase, pool 0, orphans 0, estimates back to 100/100/100, template feerates -1.
- Harness notes (not node bugs): OpBlake2s spends first failed with "script units exceeded" until inputs used compute budget 20 on tx version 1.

Not covered: OpWotsC and OpSphincs spends (need real PQ signatures) and covenant transactions. Blake2s stands in for the PQ-opcode mass path.

## 6. Live isolated --devnet node (tn14 kaspad, loopback)

Command: `kaspad --devnet --nodnsseed --disable-upnp --utxoindex --enable-unsynced-mining --ram-scale=0.1 --override-params-file=override.json` with `{"pq_activation": 0, "skip_proof_of_work": true}`, RPC `loopback:<port>`, P2P `loopback:<port>`, appdir under `/tmp/tn14-local-eviction-audit`. Started 15:04:27 (PID 2198235). Non-loopback connections of the node: 0. Blocks were produced through RPC `submitBlock` by the helper (about 1 block/s).

### 6.1 P2P injection attempt
15:26:45 and 15:28:30: helper connected (protocol version 11) and sent `InvTransactions` for 3 × 64 KB txs, but the node never sent `RequestTransactions` (30 s timeout, delivered 0). Cause not investigated further; live saturation therefore used RPC, which means **High-priority** entries.

### 6.2 Funding and saturation
- Maturity mining to DAA 1130 (15:25:46), `splitmany` 129 coinbases × 12 outputs (15:25:54), confirmed by 15:26:41: 1,578 spendable outputs.
- Built 1,570 txs with 64 KB payloads (65,930 est. bytes each), fee 30,000,000 + 100,000 × index sompi (index 0 lowest, index 1569 highest).
- Submitted via RPC 15:29:16–15:29:18, no mining during submission: **ok 1,512, err 58**. First reject at index 1512: "transaction could not be added to the mempool because it's full with transactions with higher priority".
- 15:29:20: `mempool_txs 1512`, `mempool_est_bytes 99,686,160` (limit 100,000,000 at ram-scale 0.1), orphans 0. Txid reconciliation: all 1,512 of indexes 0..1511 present, **0 of indexes 1512..1569 present**. So the 58 rejected txs were the highest-fee ones, and no low-fee tx was evicted. This is the High-priority rule, not a fee-ordering failure.
- Fee estimate at saturation (15:29:20): template feerate min 71,159.48 / median 75,094.34 / max 79,577.46 (storage-mass based, see #1229), ready_count 1,512, ready_mass 198,979,200. Node RSS 572,304 KB just after saturation (sampled before 15:29:31) and 818,812 KB at 15:29:31.

### 6.3 Drain
- Resume mining 15:29:31. After 40 blocks (15:30:13, DAA 1200): mempool 1,392, 91,774,560 bytes.
- Continued from 15:30:19; the helper stopped at 15:37:46 after 404 blocks (DAA 1604), mempool 180, 11,867,400 bytes (15:38:15).
- Resumed 15:38:25; **mempool_txs 0, orphans 0 at 15:39:31**, DAA 1665. About 505 blocks for 1,512 × 64 KB txs (~3 txs/block, consistent with the block transient-mass limit).
- After drain: fee estimate template feerates -1/-1/-1, ready_count 0, ready_mass 0. Node RSS 1,225,232 KB after drain (memory did not drop right away; not investigated, no conclusion drawn).
- `kaspad.log`: 0 panics, 0 errors/warnings other than two P2P "broken pipe" info lines from the helper disconnecting.

Node stopped cleanly with SIGINT at 15:39:48–15:39:49 ("Kaspad has stopped..."). Logs saved in `eviction-audit/live-devnet/`.

## 7. Verdict

- Clean passes: count-cap and byte-cap eviction by ascending feerate on the P2P path; RBF up and down under a full pool; orphan-pool cap and high-priority orphan preference; fee estimator finite and ordered under saturation and reset after drain; drain after resuming mining; no panics.
- Known issues reproduced, not new: high-priority child removed with its low-priority parent (PR #1221 scope); verbose template feerates computed over storage mass, giving huge values or `inf` (PR #1229 scope); RBF victim removed before a later size rejection drops the replacement (documented in code).
- Design point relevant to Stage 6: transactions submitted through RPC are High priority and are never evicted for fees. On the live devnet, a full mempool (1,512 txs, 99.7 MB) rejected 58 later RPC txs even though they paid higher fees, and evicted nothing. If Stage 6 traffic reached the nodes through RPC, "0 evictions" is expected regardless of congestion. Worth checking which path Stage 6 used before reading its eviction count.
- No new bug, panic, deadlock or orphan leak found. Nothing here warrants a new private GHSA. A Grok Build cross-audit is optional; the most useful thing to cross-check is the RPC high-priority explanation for Stage 6's zero evictions.

## 8. Cleanup

- `/tmp/tn14-local-eviction-audit` removed (node data, temp targets, helper build) at 15:39:53.
- `wt-tn14-clean`: `mining/src/lib.rs` restored, `mining/src/to85_eviction_tests.rs` removed. Remaining `git status`: only the pre-existing untracked `crypto/txscript/tests/tb_opsighash_pricing.rs`. HEAD `423664c5`.
- Saved evidence: `eviction-audit/` (probe sources, logs, live-devnet logs), about 1 MB.
