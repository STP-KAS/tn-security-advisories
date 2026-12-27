# Private audit dossier — mempool byte-cap panic, PR #1150, and the RBF orphan bug (21–25 Dec 2026)

**LOCAL / PRIVATE ONLY.** This file stays on our Linux box. Do not copy it, or parts of it, to `STP-KAS/tn-master`, `STP-KAS/kaspa-master-file`, or any other public place while `GHSA-hgp8-hvrg-f3vj` is in private triage.

- Compiled: 25 Dec 2026, around 12:00, by TN10 ops, run with **Grok Bot**.
- All times are Brussels local time unless a line says otherwise. GitHub API times arrive in UTC (`Z`) and are converted here (UTC+1 in December).
- Every number below was re-read from the file named next to it on 25 Dec 2026. Where a number could only be taken from an earlier summary, the text says so.

---

## 0. The short version

1. On 24 Dec 2026 our 12-hour rails runs stopped twice because `kaspad v2.3.0` hit a fatal `assert!` in the mempool byte-cap path. We traced it to one transaction living in both `orphan_pool` and `transaction_pool` at the same time.
2. We reproduced it with a unit test, checked upstream, and found that open PR #1150 ("mempool: remove orphan copy on tx pool insert") fixes the cause. We reported it privately as `GHSA-hgp8-hvrg-f3vj` at **24 Dec 21:33:50**, following `kaspanet/rusty-kaspa/SECURITY.md`.
3. While auditing PR #1150 we found a separate, non-crashing bug in the orphan pool after RBF. We filed it as the standalone public issue [kaspanet/rusty-kaspa#1212](https://github.com/kaspanet/rusty-kaspa/issues/1212) at **24 Dec 23:07:10**. It does not mention the advisory or PR #1150.
4. On 25 Dec 2026 we ran two sustained mixed-rails passes on the desk PC with a patched node. Both were stable, but neither reached the byte cap, because blocks drained the mempool faster than it filled.
5. Later on 25 Dec we forced the cap on an isolated two-node local devnet on the Linux box. The `100 MB` cap held, `973` low-fee transactions were evicted during the flood, a low-fee parent and child were evicted together, and the mempool drained back to `0`. No panics.
6. One open question: the devnet node's memory (RSS) grew to about `5.18 GB` while its mempool stayed under `100 MB`. We have not isolated the cause.
7. Status at **25 Dec 11:54:16**: the advisory is still `triage` (`submission.accepted: false`), with one comment (ours). PR #1150 is still open and unmerged. Issue #1212 is open with no comments.

---

## 1. Timeline, 21–25 Dec 2026

| When (Brussels) | What happened | Where the evidence is |
|---|---|---|
| 21 Dec | TN10 `v2.3.0` mixed-workload Phases 3A–5B and the Phase 6A/6B runs (Findings 246–258), logged publicly in `tn-master`. | `tn-master` git log, 21 Dec |
| 22 Dec 03:11 | Phase 6C, 3-hour hold of all 6 rails plus P2PK (Finding 259, Grok Bot). | `tn-master` `005b536` |
| 22–23 Dec | Quiet-load hour, fee rounds, scale holds (Findings 263–266, Grok Build). | `tn-master` history-of-runs |
| 24 Dec 06:54:52.340 | Desk node (`--ram-scale=1.0`, `1 GB` cap) panics at `validate_and_insert_transaction.rs:123:13`. The 12-hour rails run stops at minute 416. | advisory report `/tmp/rusty-kaspa-advisory-report.json`; `tn-master` `113e575` |
| 24 Dec 06:55:11.586 | Mini PC node (`--ram-scale=0.4`, `400 MB` cap, `0` RPC submissions, all P2P) panics at the same assert, `19.2 s` later. | same |
| 24 Dec 18:27:54.969 | Desk node panics again at the same assert. The repeat 12-hour run stops at minute 597. | `tn-master` `1aa0c23` |
| 24 Dec 19:37:35 | Root-cause investigation page committed to `tn-master` (`5ef9e37`). | public repo |
| 24 Dec 20:20–21:06 | Upstream draft, repro script, follow-up validation page, and PR #1150 link committed to `tn-master` (`945ea2f`, `f98c8ff`, `fd5d486`). | public repo |
| 24 Dec 21:33:49 | Advisory report JSON written locally. | `/tmp/rusty-kaspa-advisory-report.json` |
| 24 Dec 21:33:50 | `GHSA-hgp8-hvrg-f3vj` created (API `created_at` `2026-12-24T20:33:50Z`). | GitHub API, read 25 Dec 11:54 |
| 24 Dec 21:46:25–21:46:38 | PR #1150 head `3550f8d5` checked: unmodified suite `56 passed`; our byte-cap dual-membership test passes on it; suite with the test `57 passed`. | `unmodified-suite.log`, `bytecap-test.log`, `patched-suite.log` |
| 24 Dec 21:47:57 | Our follow-up comment on the advisory (comment `477602`). | `/tmp/ghsa-comment.json`; API `created_at` `20:47:57Z` |
| 24 Dec 21:53–21:57 | Wider audit test set on PR #1150 and on stock `v2.3.0`. Stock baseline: `60 passed; 11 failed`. PR #1150 full suite with audit tests: `75 passed; 0 failed`. | `audit-run1..5.log`, `audit-full-suite.log`, `baseline-v230-with-audit-tests.log` |
| 24 Dec 22:07–22:10 | Hunt tests `to49`. `hunt_s11` and `hunt_s13` fail on **both** trees, but the failure is a setup insert rejected as `RejectNonStandard` (fee under the required amount), so these two are test-setup failures, not node defects. | `to49/hunt*.log` |
| 24 Dec 22:19:35 | Independent read-only Grok Build review of PR #1150 saved. Verdict: PR #1150 is the right upstream fix; no high or medium defect in the diff; two low items. | `grok-build-pr1150-audit.txt` / `.pdf` |
| 24 Dec 22:22:57 | Real-consensus test of the stale-orphan-after-RBF behaviour (`TestConsensus` + `MiningManager`). | `to51/real-consensus-test.log` |
| 24 Dec 22:48–23:02 | `to52`: issue draft, review prompts, independent review report, three candidate fixes compared, refined draft. | `<local>/to52-orphan-audit/` |
| 24 Dec 22:58:16 | Generic playbook `docs/BUG-AUDIT-AND-DISCLOSURE-PLAYBOOK.md` committed to `tn-master` (`7a72de8`). Shared skill saved at 22:58:00. | public repo; skill folder |
| 24 Dec 23:07:10 | Public issue #1212 filed by `STP-KAS` (API `created_at` `2026-12-24T22:07:10Z`). The saved body `/tmp/orphan-pool-issue.md` (23:07:09) matches the published body except for one trailing blank line. | GitHub |
| 25 Dec 00:01:32–01:01:33 | Desk PC Pass 1, patched node, `--ram-scale=0.4`. | `pass1-phase6c-qlhour.json` |
| 25 Dec 01:03:44–01:18:44 | Desk PC Pass 2, patched node, `--ram-scale=0.1`. | `BYTECAP-VALIDATION-LOG.md` only (see section 4) |
| 25 Dec 07:42:09–08:02:46 | Devnet maturity mining, `1,250` blocks, finished at DAA `1255`. | `devnet-100mb-evidence/mine1.log` |
| 25 Dec 08:04:18–08:06:19 | First try with a custom P2P injector delivered `0` transactions and ended with a `ConnectionClosed` panic **in our helper**, not in `kaspad`. We switched to the two-node feeder setup. | `devnet-100mb-evidence/inject.log` |
| 25 Dec 08:22:38–08:46:32 | Live `100 MB` P2P eviction test. | `devnet-100mb-eviction-result.json`, `devnet-100mb-evidence/` |
| 25 Dec 08:52:45 | Advisory monitor check: still triage, PR #1150 open, no release newer than `v2.3.0`. | `/tmp/ghsa-hgp8-watch-state.json` |
| 25 Dec 09:01:24 | Consolidated local validation log written. Desk PC patched datadir database deleted earlier that morning (about `115.65 GB` freed, per our chat report). | `BYTECAP-VALIDATION-LOG.md` |
| 25 Dec 11:54:16 | Re-check for this dossier: advisory `triage`, `submission.accepted: false`, `updated_at` unchanged since creation; PR #1150 `OPEN`, `mergedAt: null`, head `3550f8d5`; issue #1212 `OPEN`, 0 comments. | GitHub API |

---

## 2. From discovery to private disclosure

### 2.1 What broke
Both 12-hour rails runs on 24 Dec stopped on the same fatal line, `mining/src/mempool/validate_and_insert_transaction.rs:123`. The desk node stopped at `06:54:52.340` and again at `18:27:54.969`. The Mini PC node stopped at `06:55:11.586`, and it had received no transactions over RPC, so the trigger came in over P2P.

### 2.2 Root cause, as recorded
Two things combine:
- A transaction can end up in `orphan_pool` and later also in `transaction_pool`, because the duplicate check looks only at `transaction_pool` and the insert path does not clear the stale orphan copy.
- `Mempool::remove_transaction` returns early when the id is in `orphan_pool`, so it removes only the orphan copy. When byte-cap eviction picks that transaction, its bytes are not freed from `transaction_pool`, the pool stays over `mempool_size_limit`, and the `assert!` ends the process.

### 2.3 Why private
A panic that ordinary P2P relay can trigger is a node-availability problem. `SECURITY.md` asks for private reporting of that kind of issue. The advisory was created at 24 Dec 21:33:50 with the summary "P2P-triggerable kaspad panic on mempool byte-cap eviction due to orphan_pool/transaction_pool dual membership".

**Honest note on public history.** Before the private report, five `tn-master` commits on 24 Dec (19:37:35 to 21:06:17) had already published the investigation, an upstream draft, and a repro script for this panic. Those pages are still in the public repo today. This dossier does not change them; removing public history would need a force-push, which we do not do. From the private report onward, nothing new about the advisory or the byte-cap tests has been pushed.

### 2.4 PR #1150 check (24 Dec, 21:46–21:57)

| Check | Result | File |
|---|---|---|
| PR #1150 unmodified `cargo test -p kaspa-mining --lib` | `56 passed; 0 failed` | `unmodified-suite.log` |
| Our byte-cap dual-membership test on PR #1150 | passed; orphan copy gone after the 2nd insert (`orphans=0, txs=1, est_size=514, limit=514`) | `bytecap-test.log` |
| PR #1150 suite with that test added | `57 passed; 0 failed` | `patched-suite.log` |
| Stock `v2.3.0` with the audit test set | `60 passed; 11 failed` | `baseline-v230-with-audit-tests.log` |
| PR #1150 with the audit test set, full suite | `75 passed; 0 failed` | `audit-full-suite.log` |

`audit-run5.log` shows `16 passed; 2 failed` (`audit_n`, `audit_q`). The later `audit-full-suite.log` (21:56:06) shows `75 passed; 0 failed`. We did not find a note explaining what changed between those two runs, so we record both as they are.

The Grok Build read-only review (22:19:35) agreed that PR #1150 is the right fix. Its two low items: the new promotion call can return an error after the orphan is already deleted, but only if the orphan index was already wrong; and an orphan that spends an in-pool transaction plus an unknown input can survive removal of that in-pool transaction. The second item is the pre-existing bug that became #1212.

---

## 3. The standalone public RBF bug (#1212)

- **Issue:** [kaspanet/rusty-kaspa#1212](https://github.com/kaspanet/rusty-kaspa/issues/1212), "mempool: OrphanPool::remove_redeemers_of is a no-op for transaction-pool parents, leaving stale cached UTXOs in orphans after RBF". Filed 24 Dec 2026 23:07:10 by `STP-KAS`. Open, no comments as of 25 Dec 11:54.
- **Separation:** the published body contains no mention of the advisory, PR #1150, or the byte cap. It does use the word "panic" once, to say there is none.

### 3.1 Root cause
When a transaction is removed from `transaction_pool` together with its descendants (`remove_redeemers = true`, as in RBF), `OrphanPool::update_orphans_after_transaction_removed` calls `remove_redeemers_of`. That function looks the removed id up **inside the orphan pool**. A parent that lived only in `transaction_pool` is not found there, so the call returns an empty list and removes nothing. Orphans that spent the removed parent stay in `orphan_pool` with cached UTXO entries for its outputs.

When the orphan's other missing parent arrives, unorphaning fills only entries that are `None`, and validation keeps entries that are already filled. So the orphan is promoted into `transaction_pool` on a stale entry and is returned among the accepted transactions.

### 3.2 What the real-consensus test showed
From `to51/real-consensus-test.log` (same output in `to52-orphan-audit/real-consensus-test.log`):

| Step | Observation |
|---|---|
| A–B | Parent `P` in `transaction_pool`; orphan `G` spends `P:0` and a missing input, and caches `P:0`. |
| C | RBF replaces `P`. `G` is still in `orphan_pool`: `true`. |
| D | The missing parent `X` arrives. Accepted list returned for broadcast: `[X, G]`. |
| E | Mined block 1 is `StatusUTXOValid`, contains `P_rbf` and `X`, and does **not** contain `G`. |
| F | Over 5 template rounds, `G` stays in `transaction_pool` and is never in the template. |
| 2a | Congested, high rejection (`>= 20%`): `G` is removed from `transaction_pool`. |
| 2b | Congested, low rejection (`< 20%`): `G` stays in `transaction_pool`. |
| 3 | High priority: revalidation removes `G`. |

So consensus stays safe: no invalid block and no panic. The cost is mempool hygiene: a stale transaction can sit in `transaction_pool` and be re-selected and re-rejected until low-priority expiry or high-priority revalidation clears it.

### 3.3 Fix we proposed and tested
Look up orphan redeemers by outpoint, as the `remove_redeemers == false` branch already does, and remove each one together with its orphan descendants through `remove_orphan(&orphan_id, true, ...)`.

Three candidate fixes were compared in `to52`:

| Candidate | Removes orphan descendants (chain `G1 -> G2`)? | File |
|---|---|---|
| Draft fix: `remove_single_orphan` per direct orphan | No, leaves descendants behind | `draftfix.rs`, `log-draftfix.txt` |
| Reviewer fix: scan `outpoint_owner_id` | Yes, uses `remove_orphan(..., true)` | `grokfix.rs`, `log-grokfix.txt` |
| Our fix: `outpoint_orphan` per output, then `remove_orphan(..., true)` | Yes | `ours.rs`, `log-ours.txt` |

Each candidate passed the 3 edge-case tests (`to52_a` two outputs of `P`, `to52_b` chain, `to52_c` resubmitted orphan). The suite was `55 passed; 0 failed` on stock (`suite-stock.txt`) and `55 passed; 0 failed` with our fix (`suite-ours.txt`). The issue offers our fix and a small PR if maintainers want it.

---

## 4. Desk PC sustained mixed-rails validation (25 Dec 2026)

Patched `kaspad v2.3.0` (`2607c462` plus the 3-file mempool patch), Windows 11 Pro desk PC, TN10, run with Grok Bot.

### Pass 1 — `--ram-scale=0.4` (400 MB cap), 00:01:32–01:01:33
Read directly from `pass1-phase6c-qlhour.json`:

| Field | Value |
|---|---|
| Name | Quiet-load hour: 6 rails at one fee, 200 sompi/g, pipe 1, 3600 s |
| Workers | `9` |
| Duration | `3600.51 s` |
| Blue blocks | `16,821` |
| DAA span | `32,408` |
| Evidence A mined non-coinbase | `2,451,156` = `680.78 tx/s` |
| Of which ours (six rails) | `2,400,843` = `666.81 tx/s` |
| Peak mempool | `1,898` |
| End mempool | `0` |
| Total fees | `19,137.7184 tKAS` (`318.92 tKAS/min`) |

Per rail (submitted / rejected / mined):

| Rail | Submitted | Rejected | Mined |
|---|---:|---:|---:|
| `bulk_32kb` | 28,320 | 0 | 28,320 |
| `argent` | 1,042,251 | 0 | 1,041,800 |
| `ksd_swap` | 654,352 | 0 | 653,848 |
| `tictactoe` | 671,817 | 0 | 671,307 |
| `ksd_mint` | 5,568 | 0 | 5,568 |
| `agenc` | 0 | 0 | 0 |
| **Sum** | **2,402,308** | **0** | **2,400,843** |

Note: the `agenc` rail submitted nothing in this pass, so five rails were active, not six. Submitted minus mined is `1,465`.

From `BYTECAP-VALIDATION-LOG.md` (not in the JSON): peak mempool about `3.56 MB` estimated at `00:14:35`, peak working set `5,833 MB`, 0 panics, errors or evictions; sweep `01:02:22`–`01:02:28`, `4,644.7577 tKAS` over `13` txs, `0 / 16` roles left non-zero.

### Pass 2 — `--ram-scale=0.1` (100 MB cap), 01:03:44–01:18:44
**The Pass 2 result file is not on this box.** A search for `591509` and `20,538.5372` found nothing under `/workspace` or `/tmp`. The numbers below come only from `BYTECAP-VALIDATION-LOG.md` (written 25 Dec 09:01:24) and could not be re-checked against raw data here:
- 15 min, 14 workers.
- Evidence A mined non-coinbase `591,509` in `900.63 s` (`656.77 tx/s`; `576,398` ours, 0 rejections).
- Peak mempool `3,055` txs (about `5.08 MB` estimated at `01:12:34`), 0 panics, errors or evictions.
- Sweep `01:20:00`–`01:20:06`: `20,538.5372 tKAS` over `31` txs, `0 / 16` roles non-zero.

### Caveat for both passes
Neither pass reached its cap (about `3.56 MB` and `5.08 MB` peak against `400 MB` and `100 MB`). Blocks drained the mempool faster than it filled. These passes show the patched node is stable under sustained mixed rails; they do **not** exercise byte-cap eviction. That is why the devnet test in section 5 was run.

---

## 5. Linux box: live 100 MB P2P byte-cap eviction on an isolated devnet (25 Dec 2026)

- Binary: `kaspad v2.3.0-3550f8d5` (PR #1150 head).
- Setup: two local devnet nodes, local loopback only, no DNS seeds, no UPnP. Node B (feeder, `--ram-scale=1.0`) received the transactions over RPC and relayed them over P2P to Node A (target, `--ram-scale=0.1`, `100,000,000` B cap). Node A received `0` transactions over RPC.
- Why P2P matters: RPC `submitTransaction` inserts as high priority, and byte-cap eviction removes low-priority transactions, so the P2P path is the one that exercises eviction.

### 5.1 Flood and eviction, 08:22:38–08:24:07

| Item | Value | Checked against |
|---|---|---|
| Large txs submitted to Node B | `2,081`, `0` errors, `08:22:38` to `08:24:07` | `submit-flood.log` |
| Size | `90,394` B estimated each, `188,109,914` B total, fees `60,000,000`–`476,000,000` sompi ascending | result JSON |
| Relayed over P2P into Node A | `2,077` | result JSON |
| First eviction | `08:23:26.152` | `kaspad-stdout.log` |
| Evictions in the flood window | `973` "making room" removals, `08:23:26`–`08:24:07` | counted from `kaspad-stdout.log` |
| Mempool stats eviction lines | `61 + 240 + 228 + 228 + 216 = 973` | `kaspad-stdout.log` |
| Node A plateau | `1,104` txs, `99,794,976` B, held `08:23:30`–`08:25:37` | `samples.log` |
| Evicted set | lowest-fee indices `0..972`; survivors `973..2076` | result JSON |

### 5.2 After the flood, 08:25:39–08:46:32

| Time | Event |
|---|---|
| 08:25:39–08:25:44 | 5 blocks mined, DAA `1291 -> 1296`; Node A `1,098` txs, `99,252,612` B |
| 08:27:03 | Fresh transaction submitted to Node B |
| 08:30:52–08:30:54 | Chain attempt: `3` ok, `3` rejected as "orphan where orphan is disallowed" (RPC does not allow orphans) |
| 08:32:13–08:32:22 | `40` high-fee transactions submitted, `0` errors, to force more eviction |
| 08:32:15.136 | Low-fee parent and child removed together: `Removed 2 transactions (making room)` |
| 08:32:36 | Node B shut down |
| 08:33:14.486 | Fresh transaction accepted in a block |
| 08:34:29–08:45:16 | Drain mining, `700/700` blocks, DAA `2154` |
| 08:46:32 | Node A: `0` txs, `0` orphans, `0` estimated bytes; Node A shut down |

Errors: `0` lines matching panic, fatal or error in Node A's `kaspad-stdout.log`, and `0` in Node B's `relay-stdout.log`.

Later eviction waves after the flood (from the per-second counts in `kaspad-stdout.log`): `16` at `08:25:40`, `83`, `198`, `170`, `159`, `162` between `08:28` and `08:30`, and `36` removed transactions between `08:32:15` and `08:32:21` (counting both members of each `Removed 2` line).

### 5.3 Open question: process memory
The earlier summary said the peak came "during the later drain mining and repeated mempool RPC polling". The samples show the growth started much earlier:

| Time | Node A RSS (kB) | Mempool txs | Mempool est. bytes |
|---|---:|---:|---:|
| 08:22:37 (before flood) | 117,296 | 0 | 0 |
| 08:23:29 | 1,339,232 | 1,104 | 99,794,976 |
| 08:24:08 (flood done) | 2,812,512 | 1,104 | 99,794,976 |
| 08:25:37 | 3,128,448 | 1,104 | 99,794,976 |
| 08:33:00 | 4,903,832 | 1,072 | 96,902,368 |
| 08:34:29 | 5,106,580 | 906 | 81,896,964 |
| 08:45:16 (mempool empty) | 5,183,288 | 0 | 0 |
| 08:46:32 (shutdown) | 5,183,344 | 0 | 0 |

What we can say: `--ram-scale=0.1` held the mempool estimate under `100 MB`, but Node A's resident memory rose to about `2.8 GB` by the end of the flood and to `5,183,344 kB` at shutdown, and it did not fall after the mempool emptied. `rss_kb` in `samples.log` is current RSS; the `5,183,344 kB` peak matches the `VmHWM` recorded in the result JSON.

What we cannot say yet: the cause. Candidates include allocator retention of freed transaction buffers, debug-level logging of every removal, and the repeated mempool RPC polls, but none has been isolated. This is a follow-up measurement, not a finding. It is also not, on its own, a security claim.

---

## 6. Method we kept for reuse
- Shared skill `rusty-kaspa-bug-audit-and-disclosure` (saved 24 Dec 22:58:00): evidence discipline, real-consensus reproduction, panic-site sweep, independent read-only review, isolated live-node checks, and the private-vs-public disclosure split.
- Public generic playbook `docs/BUG-AUDIT-AND-DISCLOSURE-PLAYBOOK.md` in `tn-master`, commit `7a72de8` (24 Dec 22:58:16). It is generic and names no advisory.
- Weekday advisory monitor `watch-ghsa-hgp8-hvrg-f3vj-pr-1150`. Its last saved state on the box is `/tmp/ghsa-hgp8-watch-state.json` (25 Dec 08:52:49): triage, not accepted, PR #1150 open.

---

## 7. Public repo gap check (25 Dec 2026, after `git pull --rebase`)

| Item | `STP-KAS/tn-master` | `STP-KAS/kaspa-master-file` |
|---|---|---|
| Public issue #1212 | Not mentioned | Already logged on the Now board (`README.md` line 53 and `master.json`), added by the 25 Dec sweep `64072eb` (07:52:33). Not in `RECEIPTS.md`. |
| Playbook `7a72de8` | Present | Not mentioned |
| `RECEIPTS.md` | — | Last receipt is 24 Dec 18:41 (`9e94126`). `AGENTS.md` says: "`RECEIPTS.md` holds the older README sections. It is frozen. Do not add to it." |

Decision recorded here: we did not add #1212 to either public repo in this pass. It is already on the `kaspa-master-file` Now board, so that repo needs nothing. Also, `kaspa-master-file`'s own rule freezes `RECEIPTS.md`. In `tn-master`, #1212 was found during the PR #1150 audit, and the repo already holds the 24 Dec byte-cap pages, so a new note placed beside them could invite readers to connect the public issue with that work. #1212 is already public on `kaspanet/rusty-kaspa`, so nothing is lost by waiting. If stp wants it logged, a one-line standalone entry after coordinated disclosure is the safer moment.

---

## 8. Open items and suggested next steps
1. **Memory growth (section 5.3).** Repeat the devnet flood with debug logging off, without mempool RPC polling, and with allocator stats, and compare RSS curves. Only then decide whether it is retention, logging, or polling.
2. **Pass 2 raw data.** Copy the Pass 2 result JSON from the desk PC to the box if it still exists, so the Pass 2 numbers can be re-checked.
3. **`audit-run5` vs full suite.** Record what changed between the `2` failures in `audit-run5.log` and the clean `audit-full-suite.log`.
4. **Disclosure.** Keep waiting for maintainers on the advisory. No follow-up comment unless they ask or new evidence changes the conclusion.

---

## 9. Inventory of local evidence

Directory sizes: `pr1150-bytecap-test` `11G` in total, of which `rusty-kaspa` checkout `6.7G`, `v230-baseline` checkout `2.0G`, `devnet-tools` `1.3G`, `devnet-100mb-evidence` `372M` (44 files). `to52-orphan-audit` `2.0G`, mostly build output (`target` `2.0G`, `scratch` `29M`). `mempool-panic-repro` `2.0G`. Files under `/tmp` may be cleared on a box restart. `devnet-tools/helper/src/main.rs` was being edited by another worker while this dossier was compiled (mtime moved to 11:57), so its size and time in the table are only a snapshot.

Paths below are relative to `<local>/` unless they start with `/`.

| Modified (Brussels) | Bytes | Path |
|---|---:|---|
| 2026-12-25 09:01:24.0740328080 | 3729 | `pr1150-bytecap-test/BYTECAP-VALIDATION-LOG.md` |
| 2026-12-24 21:56:06.8325848570 | 325822 | `pr1150-bytecap-test/audit-full-suite.log` |
| 2026-12-24 21:53:32.3019802430 | 225257 | `pr1150-bytecap-test/audit-run1.log` |
| 2026-12-24 21:55:13.9054681740 | 220709 | `pr1150-bytecap-test/audit-run2.log` |
| 2026-12-24 21:55:26.5292449170 | 223032 | `pr1150-bytecap-test/audit-run3.log` |
| 2026-12-24 21:55:39.1010305440 | 221594 | `pr1150-bytecap-test/audit-run4.log` |
| 2026-12-24 21:55:57.0647376580 | 224690 | `pr1150-bytecap-test/audit-run5.log` |
| 2026-12-24 21:56:24.8603144340 | 2731 | `pr1150-bytecap-test/audit-s-pr1150.log` |
| 2026-12-24 21:53:21.5338595650 | 20984 | `pr1150-bytecap-test/audit_tests_snippet.rs` |
| 2026-12-24 21:57:21.6115561010 | 335463 | `pr1150-bytecap-test/baseline-v230-with-audit-tests.log` |
| 2026-12-24 21:46:32.8217969890 | 4308 | `pr1150-bytecap-test/bytecap-test-added.diff` |
| 2026-12-24 21:46:37.1538310690 | 2513 | `pr1150-bytecap-test/bytecap-test.log` |
| 2026-12-25 08:46:49.3541485210 | 3692 | `pr1150-bytecap-test/devnet-100mb-eviction-result.json` |
| 2026-12-24 21:55:12.6454909100 | 2525 | `pr1150-bytecap-test/edit_fix.py` |
| 2026-12-24 21:55:25.2732667660 | 925 | `pr1150-bytecap-test/edit_fix2.py` |
| 2026-12-24 21:55:34.3011114670 | 952 | `pr1150-bytecap-test/edit_fix3.py` |
| 2026-12-24 21:56:03.7766321820 | 493 | `pr1150-bytecap-test/edit_fix4.py` |
| 2026-12-24 21:54:48.3419456830 | 1315 | `pr1150-bytecap-test/edit_h.py` |
| 2026-12-24 21:54:55.7098044990 | 510 | `pr1150-bytecap-test/edit_h2.py` |
| 2026-12-24 21:55:03.7776532290 | 604 | `pr1150-bytecap-test/edit_h3.py` |
| 2026-12-24 21:56:23.4203354950 | 2733 | `pr1150-bytecap-test/extra2.rs` |
| 2026-12-24 21:55:55.4167638850 | 8886 | `pr1150-bytecap-test/extra_tests.rs` |
| 2026-12-24 22:19:35.1049888440 | 26593 | `pr1150-bytecap-test/grok-build-pr1150-audit.pdf` |
| 2026-12-24 22:19:35.7129930170 | 33322 | `pr1150-bytecap-test/grok-build-pr1150-audit.txt` |
| 2026-12-24 21:46:32.6737958310 | 533 | `pr1150-bytecap-test/insert_test.py` |
| 2026-12-24 21:50:45.5241640760 | 4308 | `pr1150-bytecap-test/local-worktree.diff` |
| 2026-12-24 21:56:23.5603334430 | 116405 | `pr1150-bytecap-test/manager_tests.before_s.rs.bak` |
| 2026-12-24 21:53:24.1338886680 | 85035 | `pr1150-bytecap-test/manager_tests.with-repro.rs.bak` |
| 2026-12-25 07:39:48.1803523830 | 41823 | `pr1150-bytecap-test/pass1-phase6c-qlhour.json` |
| 2026-12-24 21:46:38.4338411980 | 7018 | `pr1150-bytecap-test/patched-suite.log` |
| 2026-12-24 21:56:30.2762360700 | 38992 | `pr1150-bytecap-test/pr1150-audit-scratch-tests.diff` |
| 2026-12-24 21:50:45.5201640340 | 8927 | `pr1150-bytecap-test/pr1150-vs-2607c462.diff` |
| 2026-12-24 21:46:25.9777437790 | 8441 | `pr1150-bytecap-test/unmodified-suite.log` |
| 2026-12-25 08:32:30.7985142640 | 77280 | `pr1150-bytecap-test/devnet-100mb-evidence/a-after-highfill.txt` |
| 2026-12-25 08:25:21.9061278430 | 71695 | `pr1150-bytecap-test/devnet-100mb-evidence/a-ids.txt` |
| 2026-12-25 08:32:08.0944755890 | 77000 | `pr1150-bytecap-test/devnet-100mb-evidence/a-now.txt` |
| 2026-12-25 08:31:09.0263824380 | 540939 | `pr1150-bytecap-test/devnet-100mb-evidence/chain-children.txs` |
| 2026-12-25 08:31:09.0263824380 | 540939 | `pr1150-bytecap-test/devnet-100mb-evidence/chain-parents.txs` |
| 2026-12-25 08:30:54.0423606370 | 842 | `pr1150-bytecap-test/devnet-100mb-evidence/chain-submit.log` |
| 2026-12-25 08:26:53.7301357780 | 1081878 | `pr1150-bytecap-test/devnet-100mb-evidence/chain3.txs` |
| 2026-12-25 08:31:09.9463838020 | 98 | `pr1150-bytecap-test/devnet-100mb-evidence/child-submit.log` |
| 2026-12-25 08:30:35.4143346280 | 133 | `pr1150-bytecap-test/devnet-100mb-evidence/drain150.log` |
| 2026-12-25 08:45:16.4830560060 | 469 | `pr1150-bytecap-test/devnet-100mb-evidence/drain700.log` |
| 2026-12-25 08:06:19.1890264930 | 20 | `pr1150-bytecap-test/devnet-100mb-evidence/flood-end.txt` |
| 2026-12-25 08:22:36.2462638320 | 20 | `pr1150-bytecap-test/devnet-100mb-evidence/flood-start.txt` |
| 2026-12-25 08:27:21.7861480000 | 61 | `pr1150-bytecap-test/devnet-100mb-evidence/fresh-mine3.log` |
| 2026-12-25 08:27:37.9541569470 | 61 | `pr1150-bytecap-test/devnet-100mb-evidence/fresh-mine5b.log` |
| 2026-12-25 08:26:51.9261351390 | 180313 | `pr1150-bytecap-test/devnet-100mb-evidence/fresh1.txs` |
| 2026-12-25 08:26:16.5301263910 | 25321 | `pr1150-bytecap-test/devnet-100mb-evidence/helper-main.rs.before-fresh` |
| 2026-12-25 08:32:22.0184991280 | 101 | `pr1150-bytecap-test/devnet-100mb-evidence/highfill-submit.log` |
| 2026-12-25 08:31:39.1344285250 | 7212520 | `pr1150-bytecap-test/devnet-100mb-evidence/highfill.txs` |
| 2026-12-25 08:06:19.1810267220 | 943 | `pr1150-bytecap-test/devnet-100mb-evidence/inject.log` |
| 2026-12-25 08:18:09.1950618750 | 40406 | `pr1150-bytecap-test/devnet-100mb-evidence/kaspad-stdout-run4-diag.log` |
| 2026-12-25 08:20:36.3905165820 | 19722 | `pr1150-bytecap-test/devnet-100mb-evidence/kaspad-stdout-run5-diag.log` |
| 2026-12-25 08:46:34.3382851810 | 1969298 | `pr1150-bytecap-test/devnet-100mb-evidence/kaspad-stdout.log` |
| 2026-12-25 08:22:33.4142681440 | 177679 | `pr1150-bytecap-test/devnet-100mb-evidence/large.txs.meta` |
| 2026-12-25 08:22:33.0062687710 | 375229154 | `pr1150-bytecap-test/devnet-100mb-evidence/large.txs` |
| 2026-12-25 08:31:56.9824572220 | 180313 | `pr1150-bytecap-test/devnet-100mb-evidence/lowpair-child.txs` |
| 2026-12-25 08:31:56.9824572220 | 180313 | `pr1150-bytecap-test/devnet-100mb-evidence/lowpair-parent.txs` |
| 2026-12-25 08:31:56.9504571700 | 360626 | `pr1150-bytecap-test/devnet-100mb-evidence/lowpair.txs` |
| 2026-12-25 08:25:21.9061278430 | 135265 | `pr1150-bytecap-test/devnet-100mb-evidence/m-ids.txt` |
| 2026-12-25 08:25:21.9021278440 | 144560 | `pr1150-bytecap-test/devnet-100mb-evidence/meta-ids.txt` |
| 2026-12-25 08:02:46.5967528820 | 883 | `pr1150-bytecap-test/devnet-100mb-evidence/mine1.log` |
| 2026-12-25 08:27:56.2341686740 | 75810 | `pr1150-bytecap-test/devnet-100mb-evidence/nodeA-mempoolids-0828.txt` |
| 2026-12-25 08:30:42.9743450340 | 76440 | `pr1150-bytecap-test/devnet-100mb-evidence/nodeA-mempoolids-0830.txt` |
| 2026-12-25 08:26:03.7661250540 | 76860 | `pr1150-bytecap-test/devnet-100mb-evidence/nodeA-mempoolids-after-mine5.txt` |
| 2026-12-25 08:25:19.8941282640 | 77280 | `pr1150-bytecap-test/devnet-100mb-evidence/nodeA-mempoolids-before-mine.txt` |
| 2026-12-25 08:25:44.2821249560 | 61 | `pr1150-bytecap-test/devnet-100mb-evidence/post-eviction-mine5.log` |
| 2026-12-25 08:25:21.9061278430 | 135200 | `pr1150-bytecap-test/devnet-100mb-evidence/r-ids.txt` |
| 2026-12-25 08:30:44.3743469840 | 122920 | `pr1150-bytecap-test/devnet-100mb-evidence/relay-mempoolids-0830.txt` |
| 2026-12-25 08:26:06.4181252500 | 144970 | `pr1150-bytecap-test/devnet-100mb-evidence/relay-mempoolids-after-mine5.txt` |
| 2026-12-25 08:25:21.8741278500 | 145670 | `pr1150-bytecap-test/devnet-100mb-evidence/relay-mempoolids-before-mine.txt` |
| 2026-12-25 08:32:38.4985277220 | 42407 | `pr1150-bytecap-test/devnet-100mb-evidence/relay-stdout.log` |
| 2026-12-25 08:07:57.0744987420 | 15933 | `pr1150-bytecap-test/devnet-100mb-evidence/samples-run1.log` |
| 2026-12-25 08:46:32.8382990350 | 101441 | `pr1150-bytecap-test/devnet-100mb-evidence/samples.log` |
| 2026-12-25 08:03:30.9108430570 | 206 | `pr1150-bytecap-test/devnet-100mb-evidence/split.log` |
| 2026-12-25 08:24:07.9461620170 | 1269 | `pr1150-bytecap-test/devnet-100mb-evidence/submit-flood.log` |
| 2026-12-24 22:08:12.9534411850 | 5717 | `pr1150-bytecap-test/to49/hunt-pr1150.log` |
| 2026-12-24 22:08:41.0295192260 | 4120 | `pr1150-bytecap-test/to49/hunt-rusty-kaspa.log` |
| 2026-12-24 22:08:42.7255242150 | 4120 | `pr1150-bytecap-test/to49/hunt-v230-baseline.log` |
| 2026-12-24 22:07:45.1213725740 | 9707 | `pr1150-bytecap-test/to49/hunt.rs` |
| 2026-12-24 22:09:11.6256138160 | 3878 | `pr1150-bytecap-test/to49/hunt2-rusty-kaspa.log` |
| 2026-12-24 22:09:11.8976147000 | 3878 | `pr1150-bytecap-test/to49/hunt2-v230-baseline.log` |
| 2026-12-24 22:08:11.1054363540 | 6820 | `pr1150-bytecap-test/to49/hunt2.rs` |
| 2026-12-24 22:09:22.7496505650 | 2380 | `pr1150-bytecap-test/to49/hunt3-rusty-kaspa.log` |
| 2026-12-24 22:09:24.1816553830 | 2380 | `pr1150-bytecap-test/to49/hunt3-v230-baseline.log` |
| 2026-12-24 22:08:38.7215124880 | 4227 | `pr1150-bytecap-test/to49/hunt3.rs` |
| 2026-12-24 22:10:08.2818133590 | 5387 | `pr1150-bytecap-test/to49/hunt4-rusty-kaspa.log` |
| 2026-12-24 22:10:09.7778190320 | 5387 | `pr1150-bytecap-test/to49/hunt4-v230-baseline.log` |
| 2026-12-24 22:09:04.5535910980 | 5174 | `pr1150-bytecap-test/to49/hunt4.rs` |
| 2026-12-24 22:09:21.2336454840 | 4755 | `pr1150-bytecap-test/to49/hunt5.rs` |
| 2026-12-24 22:10:06.4978066190 | 5485 | `pr1150-bytecap-test/to49/hunt6.rs` |
| 2026-12-24 22:07:36.3693528770 | 119138 | `pr1150-bytecap-test/to49/manager_tests.pr1150.with-audit.rs` |
| 2026-12-24 22:07:36.3733528850 | 109770 | `pr1150-bytecap-test/to49/manager_tests.v230.with-audit.rs` |
| 2026-12-24 22:10:06.6858073280 | 155306 | `pr1150-bytecap-test/to49/pr.rs` |
| 2026-12-24 22:10:17.2938478400 | 75762 | `pr1150-bytecap-test/to49/rusty-kaspa.scratch-tests.diff` |
| 2026-12-24 22:10:19.3218556990 | 71886 | `pr1150-bytecap-test/to49/v230-baseline.scratch-tests.diff` |
| 2026-12-24 22:10:06.6858073280 | 145938 | `pr1150-bytecap-test/to49/v230.rs` |
| 2026-12-24 22:11:48.5942354910 | 8764 | `pr1150-bytecap-test/to50/run-audit.ps1` |
| 2026-12-24 22:22:57.4824309370 | 1908 | `pr1150-bytecap-test/to51/real-consensus-test.log` |
| 2026-12-24 22:22:57.2304290830 | 16796 | `pr1150-bytecap-test/to51/real_consensus_stale_utxo.rs` |
| 2026-12-24 23:01:48.4391141080 | 340 | `to52-orphan-audit/apply_fix.py` |
| 2026-12-24 22:49:14.2187320100 | 5689 | `to52-orphan-audit/audit-prompt-v2.md` |
| 2026-12-24 22:48:28.5788043460 | 5509 | `to52-orphan-audit/audit-prompt.md` |
| 2026-12-24 23:01:48.0751134870 | 806 | `to52-orphan-audit/draftfix.rs` |
| 2026-12-24 22:59:59.5029397490 | 23153 | `to52-orphan-audit/grok-report.md` |
| 2026-12-24 23:01:48.1751136580 | 868 | `to52-orphan-audit/grokfix.rs` |
| 2026-12-24 23:02:31.8271897820 | 7066 | `to52-orphan-audit/issue-draft-refined.md` |
| 2026-12-24 22:48:09.3308401390 | 4591 | `to52-orphan-audit/issue-draft.md` |
| 2026-12-24 23:01:55.6351264320 | 10308 | `to52-orphan-audit/log-draftfix.txt` |
| 2026-12-24 23:01:56.9671287230 | 10311 | `to52-orphan-audit/log-grokfix.txt` |
| 2026-12-24 23:01:58.2471309280 | 10311 | `to52-orphan-audit/log-ours.txt` |
| 2026-12-24 23:01:48.4391141080 | 12512 | `to52-orphan-audit/orphan_pool.stock.rs` |
| 2026-12-24 23:01:48.2871138490 | 993 | `to52-orphan-audit/ours.rs` |
| 2026-12-24 22:48:09.4748398600 | 1908 | `to52-orphan-audit/real-consensus-test.log` |
| 2026-12-24 22:48:09.4748398600 | 16796 | `to52-orphan-audit/real_consensus_stale_utxo.rs` |
| 2026-12-24 23:02:05.9031441750 | 7332 | `to52-orphan-audit/suite-ours.txt` |
| 2026-12-24 23:02:03.7671404690 | 6831 | `to52-orphan-audit/suite-stock.txt` |
| 2026-12-24 23:00:53.4910231830 | 5782 | `to52-orphan-audit/to52_tests.rs` |
| 2026-12-25 07:38:26.8242526010 | 1016 | `pr1150-bytecap-test/devnet-tools/helper/Cargo.toml` |
| 2026-12-25 07:38:27.6722530020 | 112161 | `pr1150-bytecap-test/devnet-tools/helper/Cargo.lock` |
| 2026-12-25 11:56:51.3237257930 | 29383 | `pr1150-bytecap-test/devnet-tools/helper/src/main.rs` |
| 2026-12-25 07:00:16.8854135850 | 864 | `bytecap/rpc-status.cjs` |
| 2026-12-24 20:30:37.5659116650 | 1022 | `mempool-panic-repro/script-build/edit.py` |
| 2026-12-24 20:28:09.2668910870 | 2164 | `mempool-panic-repro/script-build/fix.diff` |
| 2026-12-24 20:28:30.2269012480 | 4161 | `mempool-panic-repro/script-build/head.sh` |
| 2026-12-24 20:28:35.4669038680 | 13131 | `mempool-panic-repro/script-build/repro.sh` |
| 2026-12-24 20:29:29.1988372570 | 119059 | `mempool-panic-repro/script-build/run1.log` |
| 2026-12-24 20:30:18.6301570190 | 14778 | `mempool-panic-repro/script-build/run2.log` |
| 2026-12-24 20:30:23.1660975030 | 107987 | `mempool-panic-repro/script-build/run3.log` |
| 2026-12-24 20:28:35.3429038060 | 2190 | `mempool-panic-repro/script-build/tail.sh` |
| 2026-12-24 20:28:09.2628910850 | 4482 | `mempool-panic-repro/script-build/test.diff` |
| 2026-12-24 20:20:15.5708534730 | 2164 | `to44/patch.diff` |
| 2026-12-24 20:20:15.5668534750 | 4195 | `to44/test.rs` |
| 2026-12-24 21:33:49 | 6811 | `/tmp/rusty-kaspa-advisory-report.json` |
| 2026-12-24 21:47:57 | 835 | `/tmp/ghsa-comment.json` |
| 2026-12-25 08:52:49 | 810 | `/tmp/ghsa-hgp8-watch-state.json` |
| 2026-12-24 23:07:09 | 5737 | `/tmp/orphan-pool-issue.md` |
| 2026-12-25 07:39:41 | 20065 | `/tmp/bytecap-build-patched.log` |
| 2026-12-24 22:58:00 | 4431 | `<local-home>/agent-data/workflows/rusty-kaspa-bug-audit-and-disclosure/SKILL.md` |


---

## Addendum — Deep Scale Audit & Verified Fixes (2026-12-25, `11:53:48`–`12:20:00`)

- **Full Audit Report:** `<local>/pr1150-bytecap-test/DEEP-SCALE-AUDIT-2026-12-25.md`
- **Verified Patches (`git apply --check CLEAN` on `3550f8d5`):** `<local>/pr1150-bytecap-test/audit-patches/`
  1. `finding2-self-rbf-ancestor-conflict.patch` — **Private GHSA Candidate** (Self-RBF / Ancestor-RBF inserts permanently unmineable ghost tx into `ready_transactions`, reachable via P2P `RbfPolicy::Allowed` and RPC `RbfPolicy::Mandatory`; reproduced failing & fixed, `98/98` `kaspa-mining` tests pass).
  2. `finding3-txrelay-throttling-sub-order.patch` — Regular Public Issue / PR candidate (`protocol/flows/src/v10/txrelay/flow.rs:153` reversed `older - newer` `saturating_sub` disables P2P dynamic throttling + stuck throttled at `0` TPS; `30/30` `kaspa-p2p-flows` tests pass).
  3. `finding4-limit-tx-count-redeemers-and-high-priority.patch` — Regular Public Issue / PR (`mining/src/mempool/model/transactions_pool.rs:220-290` evicts `Priority::High` children and undercounts redeemer bytes/slots; reproduced failing & fixed, `98/98` `kaspa-mining` tests pass).
  4. `finding5-block-body-estimate-mem-bytes-payload.patch` — Regular Public Issue / PR (`consensus/src/model/stores/block_transactions.rs:27-41` omits `tx.payload.len()`, ~300x undercount in `DbBlockTransactionsStore` LRU cache; `1/1` unit test pass).
- **Workstream 1 (`~4.94 GB` `VmHWM` solved live, `12:01:20`–`12:09:47`):** `TransactionPool` is tight (`40.2 MB` -> `+41.9 MB` RSS = `1.04x`). High `VmRSS`/`VmHWM` came from `get_mempool_entries` ~5x hex/protobuf amplification + `mi_option_purge_decommits = false` (`MADV_FREE` leaving `78%` `LazyFree`).
- **Public PR #1150 Comment Posted (`2026-12-25 12:22:28`):** `https://github.com/kaspanet/rusty-kaspa/pull/1150#issuecomment-8064568146` (strictly non-advisory: live 100 MB devnet validation, RSS/`LazyFree` proof, and Finding 4 `limit_transaction_count` fix suggestion; zero mention of `GHSA-hgp8-hvrg-f3vj` or Finding 2).
- **Staged Sanitized `tn-master` Report:** `<local>/pr1150-bytecap-test/STAGED-TN-MASTER-REPORT-2026-12-25.md` (held locally; zero public commits to `STP-KAS/tn-master` while private advisories are in triage).

### GitHub Submissions Logged (`2026-12-25 13:15:24`)
- **PR #1150 follow-up reply observed (`2026-12-25 12:53:17`):** `cleond415-prog` implemented our Finding 4 `limit_transaction_count` fix + regression tests in `https://github.com/atharaldsen/rusty-kaspa/pull/2` (`https://github.com/kaspanet/rusty-kaspa/pull/1150#issuecomment-8065231536`).
- **Private GHSA for Finding 2 (`GHSA-f7g8-7mq5-3hq4`):** `https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-f7g8-7mq5-3hq4` (`state: triage`)
- **Public Issue for Finding 3 (`#1215`):** `https://github.com/kaspanet/rusty-kaspa/issues/1215`
- **Public Issue for Finding 5 (`#1216`):** `https://github.com/kaspanet/rusty-kaspa/issues/1216`
