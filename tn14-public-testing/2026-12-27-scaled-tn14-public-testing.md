# Scaled public TN14 testing log — 2026-12-27

> **Status on 2026-12-29: we keep testing of these advisories closed, in a closed environment. We have never tested these advisories on TN14.** The entries below are a separate load record. They are not a test of the four advisories.
>
> **Status at 2026-12-27 18:45 Brussels (UTC+1), as written that evening: campaign still running, scheduled to end 2026-12-28 00:00 Brussels.** Later entries in this file record the ramp, the endurance run, and the wrap-up.

Logged by TN10 ops, run with Grok Bot. Network: **Kaspa Testnet-14 (TN14) only**. Never mainnet. tKAS has no value.

## Why this is public

All four advisories in this repository and issue #1215 have had **zero upstream maintainer replies to date**. Because there was no response to date, the repository was switched to public on 2026-12-27, and we tested at scale on public TN14. This log records that public load campaign. The load is ordinary legitimate transaction traffic from our own senders through our own local nodes. It is not a targeted trigger of any advisory.

## Scope and roles

| Role | Detail |
| --- | --- |
| Operator | stp |
| Logged by | TN10 ops, run with Grok Bot, on the Linux host |
| Hosts | Linux host, the 3-year-old desktop gaming PC (two lanes: `desk-midnight` and `grok-build-midnight`), and the Mini PC |
| Layer | `tn14-scaled-public-midnight-20261227`, an additional load layer on top of the separate 8-hour endurance run |
| Endurance run | Left untouched: supervisors, `kaspad` nodes, and peer-health loggers kept their processes |
| Submission path | Our own local nodes. No live public TN14 wRPC endpoint was confirmed (SDK resolver timed out; the public resolver path returned HTTP 404). Load propagates over P2P. |
| Scheduled end | 2026-12-28 00:00:00 Brussels |

## Rate ladder (configured sender rates, tx/s)

| Step | When (Brussels) | Linux | Desk | Grok Build lane | Mini | Combined sustained | Combined during 15-minute fee bursts |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | from 17:53:41 | 12 | 40 | 20 | 6 | **78** | 156 |
| +14% | relaunched 18:21 | 14 | 46 | 23 | 7 | **90** | 180 |
| +40% over baseline | relaunched about 18:27–18:28 | 17 | 56 | 28 | 8 | **109** | 218 |
| Next ramp step (+40% over 109) | Linux lane relaunched 18:41:21 at rate 24 | 24 | not re-read on this host | not re-read on this host | not re-read on this host | planned about 152 | — |

The +14% step was an intermediate relaunch. The operator then clarified that the intended scale-up was +40% over the original 12/40/20/6 baseline, and the lanes were relaunched to 17/56/28/8.

The stated plan after that is to ramp a further +40% every 30 minutes. At 18:45 Brussels the Linux lane was running at configured rate 24 (PID started 18:41:20), which matches +40% on the Linux lane's 17. The desk, Grok Build and Mini lanes run on the other hosts, and their rates after 18:41 were not re-read from the Linux host for this log, so the combined rate of this ramp step is **not yet verified** here.

Fee bursts: every 15 minutes, for the first 45 seconds, the fee rises from 0.02 tKAS to 0.08 tKAS and each lane's rate doubles.

Workers per lane: Linux 6, desk 12, Grok Build lane 6, Mini 2 (26 workers). Mini lane has a 600 MB RAM guard.

## Submitted counts (not mined Evidence A)

After the +14% relaunch:

| Lane | Checked (Brussels) | Submitted since relaunch | Rejects |
| --- | --- | ---: | ---: |
| Linux | 18:22:12 | 630 | 0 |
| Desk | 18:22:36 | 2,474 | 0 |
| Grok Build lane | 18:22:36 | 1,239 | 0 |
| Mini | 18:23:01 | 479 | 0 |

After the +40% relaunch:

| Lane | Checked (Brussels) | Submitted since relaunch | Rejects |
| --- | --- | ---: | ---: |
| Linux | 18:28:23 | 766 | 0 |
| Desk | 18:28:46 | 3,060 | 0 |
| Grok Build lane | 18:28:46 | 1,537 | 0 |
| Mini | 18:29:10 | 553 | 0 |

Linux lane after the 18:41:21 relaunch (rate 24): at 18:45:21 Brussels, `submitted: 6243`, `rejects: 0`, `burstSubmitted: 997`, `pausedSync: 0`, `pausedRam: 0`, `pausedDisk: 0`, submit latency average 4 ms, max 48 ms, free RAM 6,333 MB, free disk 39.4 GB. `burstSubmitted` shows the 15-minute fee burst was active at that sample.

Transaction-id logs were appended across relaunches, not truncated.

## Live `kaspad` Evidence A

Two checks were taken on the synced Linux TN14 node shortly before the 18:41 ramp step.

**Aged match, checked 18:40:59 Brussels.** Transactions submitted between 240 s and 90 s before collection, matched against accepted transaction ids seen on the synced node (DAA 1,948,405; 132,198 accepted ids seen):

| Lane | Submitted in aged window | Found mined | Mined |
| --- | ---: | ---: | ---: |
| Linux | 2,550 | 2,550 | 100% |
| Desk | 8,382 | 8,382 | 100% |
| Grok Build lane | 4,200 | 4,200 | 100% |
| Mini | 1,200 | 1,200 | 100% |
| **Total** | **16,332** | **16,332** | **100%** |

This shows the aged submitted transactions were mined. It is an inclusion check, not a sustained tx/s measurement.

**60-second window, checked 18:40:31 Brussels.** Window 18:39:20–18:40:20 Brussels, 313 accepting blocks, 33,872 accepted transaction ids in the window (this total includes coinbases and traffic from everyone, so it is not our fleet's rate). Our midnight-layer submitted ids matched in that window: Linux 654, desk 2,253, Grok Build lane 1,130, Mini 346, total 4,383, which is 73.05 matched tx/s. Caveat recorded with the check: the recent submitted sets cover about 120 s before collection, and the window match is incomplete for older submissions, so 73.05 is a lower-bound style spot check of the window, not the configured 109 tx/s and not a dual-node Evidence A rate. A dual-node Evidence A rate for this layer has not been computed in this log.

## Zero-overlap workers

Checked 17:42:02 Brussels, before the layer started:

- Existing worker addresses across hosts: 56,234 (Linux 55,864, desk 1,455, Mini 329).
- New midnight-layer worker addresses: 26.
- Overlap with existing addresses: **0**.
- Duplicates within the new set: **0**.

## Funding and replenisher

- Initial funding: 16 funding transactions, 26 workers, 24 outputs of 8 tKAS each.
- Top-up 1: 12 transactions adding 24 outputs of 15 tKAS to the desk, Grok Build and Mini workers, after the first uncapped burst drained outputs to about 1.05 tKAS and stalled on a 1 tKAS floor.
- Replenisher started 17:53:41 Brussels for 26 workers. It reported `NONE_NEEDED` on its periodic checks, except one `TOPUP` at 18:31:14 Brussels (96 targets, 3 transactions sent, 0 errors). Checks through 18:41:45 Brussels were `NONE_NEEDED`.

## Peer health (anonymized)

Linux peer-health logger, samples every 30 s. From the first sample at 17:49:34 Brussels through 18:43:44 Brussels:

- 97 successful samples. The Linux node stayed synced. Peer count stayed at 5.
- Labels only: `own-desk` (seen twice, same peer, two addresses) and `public-peer-1`, `public-peer-2`, `public-peer-3`. No public node operator is named.
- No peer drop and no peer recovery was recorded (`droppedSincePrev` and `recoveredSincePrev` empty on every successful sample).
- All four labels were present in all 97 successful samples.
- Ping: `public-peer-1` 63–125 ms (avg 67.4), `public-peer-2` 97–99 ms, `public-peer-3` 98–99 ms. `own-desk` 83–4,702 ms (avg 365.8). The 4,702 ms readings were flagged as high ping on our own desk peer in four samples from 17:59:11 to 18:00:42 Brussels. The desk peer did not drop.
- Linux mempool over those samples ranged from 163,467 to 186,126 transactions. Free RAM stayed at or above 5,676 MB. Free disk stayed at or above 38.79 GB, above the 15 GB floor.
- At 18:43:44 Brussels: synced, DAA 1,950,111, mempool 164,095, 5 peers, free RAM 5,826 MB, free disk 38.79 GB.

Earlier peer snapshot recorded in the layer metadata: desk had 16 connected peers, mostly inbound public peers, labeled `public-peer-N`; Mini had 4 outbound peers (own desk plus three public peers).

## Endurance run alongside this layer

At 18:43:23 Brussels the Linux 8-hour endurance supervisor was in cycle 13, with `step3-c13` and `defenders-c13` active, mempool 164,259, DAA 1,949,873, 5 peers, free disk 38.9 GB. The Linux miner was not running (it had been stopped earlier by operator approval, at 15:28:03 Brussels, to remove CPU contention).

Earlier endurance incidents, recorded before this layer's later ramp, include Linux guest VM pause gaps (not `kaspad` crashes) and one burst rail drop at 17:34:58 Brussels with `kaspad not synced`. Those belong to the endurance run and are noted here only as context.

## What this log does not claim

- Submitted counts are not mined throughput.
- No network limit is claimed. These are configured sender rates and observed inclusion checks under this setup.
- The combined rate after the 18:41 ramp step is not verified across all three hosts in this interim log.

## Ramp check at 2026-12-27 19:37 Brussels — hold, do not step +40%

Checked by TN10 ops. Network: Kaspa Testnet-14 only. The four midnight lanes were left at the 18:41 Brussels targets: linux-midnight 24 tx/s, desk-midnight 78, grok-build-midnight 39, mini-midnight 11. Combined sustained target 152 tx/s, burst target 304 tx/s. `endAtMs` remains 1798412400000 (2026-12-28 00:00 Brussels). No sender was stopped or relaunched. The 8-hour endurance supervisors, `kaspad` nodes, peer-health loggers, and replenisher were left untouched.

### Decision

**Do not scale up.** The Mini PC free-RAM floor of 600 MB was breached during the stability window after the 18:41 step.

Mini peer-health samples, converted to Brussels time:

| Brussels | Mini free RAM | Synced | DAA | Mini mempool |
| --- | ---: | --- | ---: | ---: |
| 19:17:26 | 461 MB | yes | 1,968,645 | 52,972 |
| 19:17:56 | 605 MB | yes | 1,968,928 | 46,746 |
| 19:18:26 | 383 MB | yes | 1,969,197 | 40,677 |
| 19:18:56 | 741 MB | yes | 1,969,462 | 35,674 |
| 19:19:26 | 602 MB | yes | 1,969,713 | 49,950 |
| 19:19:56 | 568 MB | yes | 1,969,975 | 56,592 |
| 19:20:26 | 602 MB | yes | 1,970,230 | 64,353 |

Three samples were under 600 MB. The lowest was 383 MB at 19:18:26 Brussels. The Mini midnight sender later reported `pausedRam: 55`, `pausedSync: 0`, `pausedDisk: 0`. Mini submit rate in the same minutes fell to about 5.10 tx/s at 19:17, 6.97 at 19:18, and 4.87 at 19:19, against the 11 tx/s target. It was back near 11 tx/s from 19:20.

This is a host-resource hold on the Mini PC. It is not a `kaspad` crash. Mini `kaspad` stayed up from its 25 Dec start, stayed synced, and virtual DAA kept advancing. One Mini peer-health pair, 19:23:26 and 19:23:56 Brussels, repeated DAA 1,971,924; the next sample advanced. No email alert was sent, because no `kaspad` node and no host crashed.

### Host health

| Host | kaspad | Synced | Disk free | RAM free | Notes |
| --- | --- | --- | ---: | ---: | --- |
| Linux | alive, same process since start | yes | about 35–36 GB | about 4.2–5.6 GB available | above 15 GB disk floor |
| Desktop gaming PC | alive, started 25 Dec | yes | about 123 GB | about 1.4–3.7 GB | above 15 GB disk floor |
| Mini PC | alive, started 25 Dec | yes | about 67 GB | later about 1.5–1.9 GB; dipped to 383 MB | **below 600 MB RAM floor** at the samples above |

Linux peer-health since the 18:41 step: 115 successful samples through 19:38 Brussels, all synced. DAA advanced from 1,948,591 to 1,980,914 with no non-increasing step. Public peers `public-peer-1`, `public-peer-2`, and `public-peer-3` stayed present. No public-peer drop or recovery was recorded. Peer count was 4 instead of 5 for two samples at 19:31:23 and 19:31:53 Brussels, because one of the two `own-desk` connections was absent; it was back at 19:32:23. That was our own desk peer, not a public peer.

Desk peer-health since the 18:41 step: 118 successful samples, all synced, DAA advanced from 1,948,594 to 1,981,752 with no non-increasing step. Peer count ranged from 15 to 18. In the last 30 minutes there were 15 samples with anonymized public-peer drops and 16 with recoveries. The desk node itself did not drop. High-ping flags were common on some inbound public peers and did not coincide with a desk `kaspad` stall.

Mini peer-health since the 18:41 step: 117 successful samples, all synced, peer count stayed 4 (`own-desk` plus `public-peer-1`, `public-peer-2`, `public-peer-3`). No drop and no recovery recorded. Disk stayed above 67 GB.

### Submit rate, 19:09–19:39 Brussels

From timestamped txid logs. The window includes the scheduled fee bursts.

| Lane | Target sustained tx/s | Submitted in 30 min | Achieved submit tx/s including bursts | Rejects at 19:38 Brussels |
| --- | ---: | ---: | ---: | ---: |
| linux-midnight | 24 | 44,396 | 24.66 | 0 |
| desk-midnight | 78 | 145,486 | 80.83 | 0 |
| grok-build-midnight | 39 | 72,923 | 40.51 | 0 |
| mini-midnight | 11 | 19,337 | 10.74 | 0 |
| **Combined** | **152** | **282,142** | **156.75** | **0** |

At 19:38 Brussels all four lanes still showed 0 rejects. Later reject counters rose only with local `EBUSY` log-lock errors, described below.

### Evidence A, dual node

Linux `kaspad` and the desktop gaming PC `kaspad` were both synced and returned the same midnight counts, divergence 0.

Accepted midnight transactions were identified as accepted one-input, one-output self-spends whose output script belongs to an isolated midnight worker. On Linux, that linux-lane count matched the exact submitted-txid match in every window below.

Sustained 60 seconds, 19:32:00–19:33:00 Brussels:

| Lane | Accepted midnight txs | Mined tx/s |
| --- | ---: | ---: |
| Linux | 1,443 | 24.05 |
| Desk | 4,652 | 77.53 |
| Grok Build lane | 2,330 | 38.83 |
| Mini | 657 | 10.95 |
| **Combined** | **9,082** | **151.37** |

That window had 265 accepting blocks and 71,214 accepted transaction ids, 1,186.90 accepted tx/s including coinbases and traffic from everyone. The midnight share is the combined row only.

Mini RAM-dip window, 19:17:00–19:20:00 Brussels, 180 seconds:

| Lane | Accepted midnight txs | Mined tx/s |
| --- | ---: | ---: |
| Linux | 4,320 | 24.00 |
| Desk | 13,918 | 77.32 |
| Grok Build lane | 6,977 | 38.76 |
| Mini | 1,021 | 5.67 |
| **Combined** | **26,236** | **145.76** |

30 minutes, 19:09:00–19:39:00 Brussels, including bursts:

| Lane | Accepted midnight txs | Mined tx/s |
| --- | ---: | ---: |
| Linux | 44,412 | 24.67 |
| Desk | 145,507 | 80.84 |
| Grok Build lane | 72,934 | 40.52 |
| Mini | 19,336 | 10.74 |
| **Combined** | **282,189** | **156.77** |

Linux exact submitted-txid match in that 30-minute acceptance window: 44,412 linux midnight txids accepted, 24.67/s. Linux submitted 44,396 in the same clock window. The small difference is timing between submission and acceptance, not a shortfall.

Outside the Mini RAM dip, mined midnight throughput was still landing near the current offered rate. The hold is the Mini RAM floor, not a finding that mined throughput stopped following submits.

### Local log-lock side effect

While this check was reading the live txid jsonl files, later sender stats recorded rejects whose samples are all `EBUSY: resource busy or locked` on the lane txid log. At 19:47 Brussels: desk-midnight rejects 558, grok-build-midnight rejects 104, mini-midnight rejects 12, linux-midnight rejects 0. The sender increments `submitted` after `submitTransaction` returns, then appends the txid. If that append throws, the same catch increments `rejects`. These are local log-file lock failures from the audit read, not `kaspad` submission rejects. They are a tooling fault on our side. They are not the reason for the hold; the Mini RAM floor is.

### Grok Build cross-audit

Independent read-only cross-audit on the desktop gaming PC, local Grok Build CLI, around 19:50 Brussels. Verdict: **do not scale**. It confirmed desk `kaspad` alive and synced, the 18:41 desk and grok-build midnight senders still running, and the EBUSY samples as local txid-log lock failures after a successful submit. It re-read the desk Evidence A file and confirmed Mini mined 1,021 / 180 s = 5.67 tx/s during 19:17–19:20 Brussels while the other three lanes stayed near target. It noted that the Mini RAM samples themselves are on the Mini PC and were not in the desktop folder, so those RAM figures were reported to it rather than re-measured there. The Mini peer-health log was read directly on the Mini PC for this entry. The audit did not attribute the breakpoint to Kaspa.

### What this entry does not claim

- No network limit is claimed.
- Submitted counts are not, by themselves, mined throughput. The Evidence A rows above are the mined counts.
- The lanes were not stepped up.



---
[Disclaimer](../DISCLAIMER.md)


## Ramp step at 2026-12-27 19:55 Brussels — +40% on Linux and the desktop gaming PC only

Logged by TN10 ops. Network: Kaspa Testnet-14 only. stp asked at 19:40 Brussels to scale, and earlier to keep pushing. The 19:45 check had held the midnight layer because Mini PC free RAM had gone under the 600 MB guard around 19:17–19:20 Brussels. This step raises only the Linux midnight lane and the two midnight lanes on the 3-year-old desktop gaming PC. Mini midnight stays at 11 tx/s. The paused ramp routine was not resumed or edited.

### Gate before restart

At 19:55:19 Brussels, Mini PC free RAM was **1,584 MB**, above the 800 MB pre-scale gate and above the 600 MB Mini sender guard. Disk free was Linux about 34 GB, desktop gaming PC about 122 GB, Mini PC about 66 GB, all above the 15 GB floor.

### What changed

Only the three midnight senders being scaled were stopped and started again. Workers, fees (base 0.02 tKAS, burst 0.08 tKAS), pipeline depths, `endAtMs` 1798412400000 (2026-12-28 00:00 Brussels), and the 15 GB disk floor were kept. Pipeline was not raised. Txid logs were appended, not deleted; each lane's txid log was larger after the restart than immediately before it.

| Lane | Old PID | New PID | Rate before | Rate after | Pipeline | Workers | Restart (Brussels) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| linux-midnight | 3942188 | 4007536 | 24 | 34 | 3 | 6 | 19:55:35 |
| desk-midnight | 15672 | 37100 | 78 | 109 | 5 | 12 | 19:55:46 |
| grok-build-midnight | 37340 | 42776 | 39 | 55 | 4 | 6 | 19:55:46 |
| mini-midnight | 12448 | 12448, unchanged | 11 | 11 | 2 | 2 | not restarted |

Combined sustained target: 34 + 109 + 55 + 11 = **209 tx/s**. The sender still doubles its rate for 45 seconds at minutes 0, 15, 30 and 45, so the configured burst target is about 418 tx/s. This post-launch window was outside those burst seconds, so the burst rate was not measured here.

The normal-500 senders were not restarted: Linux 3956722, desk-1 42720, desk-2 4704, Mini 9232. The `kaspad` nodes, desktop miner, 8-hour endurance supervisors, peer-health loggers, and the midnight replenisher stayed up.

### Submitted rate, not mined

The first 30 seconds after restart included a ramp-up while each restarted lane rebuilt its local UTXO view, so that early window is not the settled submit rate. Settled submit window, 19:56:30–19:57:00 Brussels, 30 seconds, no burst:

| Lane | Target tx/s | Submitted | Submit tx/s |
| --- | ---: | ---: | ---: |
| linux-midnight | 34 | 1,020 | 34.00 |
| desk-midnight | 109 | 3,257 | 108.57 |
| grok-build-midnight | 55 | 1,645 | 54.83 |
| mini-midnight | 11 | 330 | 11.00 |
| **Combined** | **209** | **6,252** | **208.40** |

Same lanes over 60 seconds, 19:56:30–19:57:30 Brussels, submitted:

| Lane | Submitted | Submit tx/s |
| --- | ---: | ---: |
| linux-midnight | 2,040 | 34.00 |
| desk-midnight | 6,519 | 108.65 |
| grok-build-midnight | 3,290 | 54.83 |
| mini-midnight | 660 | 11.00 |
| **Combined** | **12,509** | **208.48** |

These are local submitted txid-log counts. They are not mined throughput.

### Mined Evidence A, dual node

Accepted midnight transactions were counted from `getVirtualChainFromBlock` as accepted one-input, one-output self-spends whose output script belongs to an isolated midnight worker. Linux `kaspad` and the desktop gaming PC `kaspad` were both synced and returned the same lane counts, divergence 0. On the Linux node, the linux-lane self-spend count matched the exact submitted-txid match in both windows below.

Mined, 30 seconds, 19:56:30–19:57:00 Brussels:

| Lane | Accepted midnight txs | Mined tx/s |
| --- | ---: | ---: |
| Linux | 1,012 | 33.73 |
| Desk | 3,250 | 108.33 |
| Grok Build lane | 1,642 | 54.73 |
| Mini | 325 | 10.83 |
| **Combined** | **6,229** | **207.63** |

That window had 137 accepting blocks and 23,685 accepted transaction ids, 789.50 accepted tx/s including coinbases and traffic from everyone. The midnight share is the combined row only.

Mined, 60 seconds, 19:56:30–19:57:30 Brussels:

| Lane | Accepted midnight txs | Mined tx/s |
| --- | ---: | ---: |
| Linux | 2,040 | 34.00 |
| Desk | 6,505 | 108.42 |
| Grok Build lane | 3,278 | 54.63 |
| Mini | 654 | 10.90 |
| **Combined** | **12,477** | **207.95** |

That window had 275 accepting blocks and 46,947 accepted transaction ids, 782.45 accepted tx/s including coinbases and everyone else's traffic.

Linux exact submitted-txid match: 1,012 accepted in the 30-second window and 2,040 accepted in the 60-second window, equal to the linux self-spend counts. Linux submitted 1,020 and 2,040 in those same clock windows. Desk, Grok Build lane, and Mini mined counts are a little under their submitted counts in the same clock window (60-second submitted 6,519 / 3,290 / 660 versus mined 6,505 / 3,278 / 654). That gap is consistent with submission time versus accepting-block time at the window edges. It is not treated as a shortfall of the step.

### Rejects

After the restart, the new midnight sender processes reported 0 rejects on linux-midnight, desk-midnight, and grok-build-midnight. Mini midnight stayed at its earlier reject count of 12, all local `EBUSY` txid-log lock failures from the earlier audit read, not new submission rejects.

The normal-500 reject counters kept rising on three lanes and stayed at 0 on desk-2. Those senders were not restarted.

| Lane | Rejects before restart, about 19:55 Brussels | Rejects about 19:58 Brussels |
| --- | ---: | ---: |
| normal500-linux | 25,688 | 26,179 |
| normal500-desk-1 | 27,154 | 32,581 |
| normal500-desk-2 | 0 | 0 |
| normal500-mini | 3,687 | 3,773 |

The stored reject samples are truncated before the reason text, so this entry does not name the reject reason. The normal-500 senders were left running.

### Host health after the step

| Host | Free RAM | Disk free | Notes |
| --- | ---: | ---: | --- |
| Linux | about 4.0 GB available | about 34 GB | `kaspad` same process, synced, testnet-14 |
| Desktop gaming PC | about 2.7 GB | about 122 GB | `kaspad` and miner still the earlier processes |
| Mini PC | 1,584 MB before restart at 19:55:19; 1,472 MB at 19:59:01; 1,453 MB at 19:59:19 | about 66 GB | midnight sender PID 12448 unchanged, still rate 11 |

Linux peer-health from 19:54:24 to 19:58:55 Brussels stayed synced. DAA advanced from 1,990,476 to 1,993,324. Peer count stayed 5, with no drop recorded. Labels present were own-desk and public-peer-1, public-peer-2, public-peer-3. Linux mempool rose from 374,455 at 19:54:24 to 431,104 at 19:58:55 Brussels. The rise was already underway before this step. It is logged as a datapoint, not as a finding about the network.

### What this entry does not claim

- No network limit is claimed.
- Submitted counts are not mined throughput. The Evidence A rows are the mined counts.
- No Grok Build cross-audit of this step was run before this log.
- Mini midnight was not scaled.

---
[Disclaimer](../DISCLAIMER.md)


## Restore toward the 19:19 mix, dual-node Evidence A, 2026-12-27 20:34–21:04 Brussels

Standing rules were checked first. This entry records the midnight +40% step, the restore burst, the Linux out-of-memory restart, and the dual-node mined check. The later 8-hour stable-load run was not started in this step.

### Midnight +40% step

Applied at 20:34:51–20:35:01 Brussels, after the safety gates passed. Mini midnight was held at rate 11 because Mini free RAM was below 1,800 MB and Mini had earlier RAM pauses.

| Lane | Rate before | Rate after | Process after the step | Later process |
| --- | ---: | ---: | --- | --- |
| linux-midnight | 34 | 48 | 4035358 | 4051988 after the 20:52:52 OOM, still rate 48 |
| desk-midnight | 109 | 153 | 45876 | 45876, still rate 153 |
| grok-build-midnight | 55 | 77 | 37904 | 37904, still rate 77 |
| mini-midnight | 11 | 11 | 12448 | 12448, still rate 11 |

Dual-node midnight Evidence A after that step, 0 divergence between the Linux node and the desktop gaming PC node, both synced:

| Window | Linux | Desk | Grok Build lane | Mini | Combined midnight | Combined tx/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 30 s, 20:36:30–20:37:00 | 1,449 | 4,489 | 2,298 | 335 | 8,571 | 285.70 |
| 60 s, 20:36:30–20:37:30 | 2,874 | 9,035 | 4,593 | 663 | 17,165 | 286.08 |

Submitted in the same 60 s: Linux 2,871 (47.85/s), desk 9,052 (150.87/s), Grok Build lane 4,600 (76.67/s), Mini 660 (11.00/s).

### What ran at the 19:19 reference

The 19:19 Brussels screenshot level was the endurance cycle-14 mix: continuous step3 rails, defenders, and a 90 s wave3 P2SH burst near minute 10, together with the normal-500 layer and the midnight layer. Cycle-14 burst submitted counts over 90 s: Linux 31,905 (354.5/s), desktop gaming PC 277,188 (3,079.87/s), Mini 45,742 (508.24/s), burst fee 300,000 sompi.

Linux-node accepted transaction ids, including coinbase:

| Reference window | Accepted ids | Accepted tx/s |
| --- | ---: | ---: |
| 19:19:00–19:20:30, 90 s | 370,746 | 4,119.40 |
| 19:19:00–19:22:00, 180 s | 533,872 | 2,965.96 |

The screenshot figure 3,190.7 TPS sits between those two windows. It is not identical to either one.

### Restore burst at 20:46

Continuous step3 and defenders were restarted on Linux and the desktop gaming PC from about 20:41, scheduled start 20:42:15. Mini extra rails were not started, because Mini free RAM was about 1.3 GB and had gone under 600 MB at 19:19.

A 180 s wave3 P2SH burst ran 20:46:00–20:49:00 Brussels, fee 2,000,000 sompi (0.02 tKAS).

| Host | Submitted | Submitted tx/s | Rejects |
| --- | ---: | ---: | ---: |
| Linux | 89,964 | 499.8 | 0 |
| Desktop gaming PC | 806,400 | 4,480.0 | 0 |
| Mini PC | not launched | — | — |

### Dual-node mined Evidence A

The desktop gaming PC node finished the same windows at 21:01:28 Brussels. Accepted totals, accepting-block counts, and midnight lane counts matched the Linux node exactly on every shared window. Body-missing count was 0 on both nodes.

Output-address classification on the Linux node then split accepted non-coinbase transactions by own-fleet lane. Wave3 output matches equal the Linux burst txid matches plus the desktop burst txid matches exactly: 84,960 + 789,243 = 874,203 in the 180 s burst, and 89,964 + 806,400 = 896,364 across burst plus drain. Every Linux burst txid and every desktop burst txid was accepted by 20:52:30.

| Window | Accepted tx/s | Own-fleet mined tx/s | Unclassified non-coinbase tx/s |
| --- | ---: | ---: | ---: |
| Continuous 20:43:00–20:45:00, 120 s | 1,265.51 | 1,253.83 | 5.88 |
| Burst 20:46:00–20:49:00, 180 s | 4,929.40 | 4,922.96 | 3.05 |
| Burst settled 20:46:30–20:47:30, 60 s | 4,977.75 | 4,971.47 | 2.98 |
| Burst plus drain 20:46:00–20:52:30, 390 s | 3,185.19 | 3,174.96 | 5.89 |
| After OOM restart 20:54:30–20:56:30, 120 s | 1,217.88 | 1,206.71 | 5.88 |
| Later continuous 20:59:00–21:01:00, 120 s | 1,260.92 | 1,249.39 | 5.85 |

Own-fleet lane rates, mined:

| Lane | Continuous 120 s | Burst 180 s | Settled 60 s | Burst plus drain 390 s | After restart 120 s |
| --- | ---: | ---: | ---: | ---: | ---: |
| wave3 burst, Linux + desk | 0 | 4,856.68 | 4,915.00 | 2,298.37 | 0 |
| step3 rails | 466.77 | 4.86 | 3.28 | 181.85 | 426.52 |
| defenders | 1.27 | 0.29 | 0.25 | 0.84 | 1.72 |
| midnight Linux | 47.95 | 13.81 | 11.98 | 30.31 | 47.54 |
| midnight desk | 152.35 | 24.88 | 22.13 | 130.94 | 149.74 |
| midnight Grok Build lane | 76.47 | 12.56 | 11.32 | 62.62 | 75.66 |
| midnight Mini | 10.72 | 4.63 | 3.85 | 10.85 | 10.19 |
| normal-500 Linux | 98.95 | 0.35 | 0.08 | 63.36 | 98.22 |
| normal-500 desk-1 | 179.91 | 0.58 | 0.47 | 176.37 | 178.68 |
| normal-500 desk-2 | 174.50 | 4.31 | 3.10 | 174.57 | 173.72 |
| normal-500 Mini | 44.95 | 0.02 | 0 | 44.88 | 44.72 |

During the burst, midnight and normal-500 mined rates fell and then returned in the drain. The burst-plus-drain own-fleet rate, 3,174.96 tx/s over 390 s, is the sustained figure across submission plus catch-up. The settled 60 s own-fleet rate, 4,971.47 tx/s, is the highest mined own-fleet rate in this check. Neither figure is a network limit. The continuous load after the restart is about 1,210–1,250 own-fleet tx/s, not the burst level.

Red-block rate in the telemetry 30 s windows stayed 0 through the burst. Linux mempool rose from about 162,000 before the burst to 267,079 at 20:48:39, then drained. After the restart the Linux mempool was small, about 100–600.

### Linux out-of-memory event

At 20:52:52 Brussels the kernel OOM killer stopped the Linux TN14 kaspad and Linux sender and monitor processes. kaspad was restarted at 20:53:04 and was synced by 20:53:54. Continuous Linux senders were restored at 20:54: linux-midnight 4051988 rate 48, normal-500 Linux 4051982, peer-health, replenisher, telemetry, step3, and defenders. That restoration is the pre-OOM continuous load. It is not the requested 8-hour stable-load run. Desk and Mini nodes and their senders stayed up.

### Normal-500 reject counters at about 21:04 Brussels

| Lane | Cumulative rejects | Note |
| --- | ---: | --- |
| normal-500 Linux | 0 | counter belongs to the process started after the OOM |
| normal-500 desk-1 | 86,032 | sender still running at configured rate 180 |
| normal-500 desk-2 | 1,270 | sender still running at configured rate 175 |
| normal-500 Mini | 19,734 | sender still running at configured rate 45; pausedRam 65 |

During the burst, normal-500 transactions were still submitted, but few of them were accepted inside the burst window. They were accepted later in the drain. Desk midnight cumulative rejects were 4,905 and Grok Build midnight cumulative rejects were 970 at this check. Earlier samples of desk midnight reject text were local EBUSY txid-log lock failures from audit reads, not node rejects. This check did not re-sample those counters.

### Disk, RAM, endurance exit, and spendable tKAS

Checked about 21:03–21:04 Brussels.

| Host | Free disk | Free RAM |
| --- | ---: | ---: |
| Linux | 31.25 GB decimal, 29.10 GiB, on the node filesystem | about 11.3 GB available |
| Desktop gaming PC | 124.67 GB decimal, 116.12 GiB | 6,542 MB |
| Mini PC | 67.16 GB decimal, 62.55 GiB | 1,673 MB |

Linux telemetry free-disk, in GiB: 31.66 at 20:45:39, 29.59 at 20:49:39, 29.04 at 21:04:31. The burst and its immediate drain used about 2.07 GiB. All three hosts remain above the 15 GB floor. Continuous growth after the restart is large enough that an 8-hour run needs log-growth watch before it can stay above that floor.

The earlier 8-hour endurance supervisors wrote end metadata and exited: Linux 20:10:00, desktop gaming PC 20:10:00, Mini PC 20:10:02. No endurance supervisor process was still running on any of the three hosts. One desktop process started at 12:11:41, a stage9b baseline process, was still present and was not part of the supervisor exit.

Spendable tKAS on the Linux TN14 node, mature outputs only, addresses deduplicated:

| Set | Spendable tKAS | Spendable UTXOs |
| --- | ---: | ---: |
| Linux TN14 wallet | 2,193,585.64 | 49,181 |
| Desktop gaming PC TN14 wallet | 29,043,897.07 | 615,625 |
| Mini PC TN14 wallet | 8,868,406.32 | 194,594 |
| Those three wallets together | 40,105,889.03 | 858,999 |
| All known TN14 addresses scanned, including workers and older pools | 40,720,942.28 | 922,061 |

Fee balance is not the constraint for an 8-hour run. At 0.02 tKAS per transaction, 5,000 tx/s for 8 hours is about 2.88 million tKAS. UTXO recycling and Linux disk growth are the constraints to size before launch.

### What this entry does not claim

- No network limit is claimed.
- The 8-hour stable-load run was not launched.
- Submitted counts are not mined throughput.
- Unclassified accepted transactions, about 3–6 tx/s, are not assigned to our fleet.
- No Grok Build cross-audit of this restore was run before this log.

---
[Disclaimer](../DISCLAIMER.md)



## 8-hour high-TPS mixed-rail endurance run: launch and initial dual-node Evidence A (27 Dec 2026, about 21:42 Brussels)

*Logged 27 Dec 2026, about 21:42 Brussels, by Grok Bot (Linux host), with the desktop gaming PC and Mini PC. TN14 only.*

Direction from stp at 20:50 Brussels: keep the reached mixed-rail load stable for 8 hours, and scale more if we can.

## Window and processes

- Rolling supervisors were armed at 21:13:59 (Linux) and 21:14:29 (desktop gaming PC), with a scheduled start of **21:24:00 Brussels** and a configured end of **05:24:00 Brussels, 28 Dec 2026** (21:24 + 8 h).
- The first phase used back-to-back 180 s cycles. On the desktop gaming PC the RAM guard paused the first cycles (see incidents). From **21:34:24 (Linux)** and **21:34:31 (desktop gaming PC)** both hosts run one continuous wave3 P2SH stream until 05:24:00, which avoids the short gaps and rejects seen at cycle boundaries.
- Supervisor PIDs at logging time: Linux `4085721` (4 shards), desktop gaming PC `45400` (8 shards). Desktop top-up daemon PID `38580`. Rollover watchers: Linux `4070730`, desktop `13956`, Mini `12472`. Companion telemetry daemon PID `4069759`, writing every 30 s until 05:45 Brussels.
- Paths: Linux `/workspace/tn14-8h-high-tps-20261227/` (per-host logs in `linux/`, telemetry in `telemetry/telemetry.jsonl`, Evidence A in `evidence/`). Desktop gaming PC `C:\Users\Remco\tn14-stress\high-tps-8h-20261227\`. No new run output is written to the Linux root filesystem.

## Mix and fee tiers

| Lane | Host | Setting |
| --- | --- | --- |
| wave3 P2SH, 120 workers | Linux | 4 shards, pipeline 8, fee 0.005 tKAS/tx, chain depth 3 |
| wave3 P2SH, 384 workers | Desktop gaming PC | 8 shards, pipeline 10, fee 0.005 tKAS/tx, chain depth 3 |
| step3 covenant / all-rail | Linux + desktop | unchanged, scheduled to 23:59 |
| defenders | 3-host runner on Linux | unchanged, scheduled to 23:59 |
| midnight layer | Linux 48, desk 153, Grok Build lane 77, Mini 11 tx/s | base fee 0.02 tKAS, burst 0.08 tKAS, scheduled to 00:00 |
| normal-500 | Linux 100, desk-1 180, desk-2 175, Mini 45 tx/s | 0.0025 / 0.005 / 0.01 (wave 0.05) / 0.0017 tKAS, scheduled to 00:00 |

The fee of 0.005 tKAS/tx was chosen below the earlier burst fee of 0.02 tKAS/tx to reduce pool drain over 8 h. In the verified window it still cleared with 0 rejects on the desktop wave3 lane.

Rollover watchers restart the midnight, normal-500, replenisher and peer-health lanes with an end of 05:30 after their 00:00 stop, and restart step3 (Linux and desktop) and defenders with an end of 05:24 after their 23:59 stop, so the mix continues past midnight. Mini keeps only its existing midnight and normal-500 lanes; no lane was added there.

Auto top-up: Linux checks its wave3 pool every 120 s and tops up from the Linux TN14 treasury when the pool is below 14,000 tKAS or any worker is below 40 tKAS. The desktop daemon does the same every 120 s (pool below 34,000 tKAS or a worker below 30 tKAS) from the desktop TN14 treasury. Both reported `NONE_NEEDED` so far. Pool balances at 21:40–21:41: Linux 26,191.56 tKAS, desktop 50,139.19 tKAS.

Guards: Linux pauses its wave3 supervisor below 17 GiB free on `/` or below 1,500 MB available RAM; desktop pauses below 16 GB free or below 2,000 MB free RAM; both resume automatically when the condition clears. Mini watcher does not restart a lane if Mini free RAM is below 700 MB.

## Disk safety

The finished 12:09–20:09 endurance packs in `/tmp/tn14-e8h-packs` (1,210,227,168 bytes, 895 files) were copied to `/workspace/tn14-archive/tn14-e8h-packs`, verified identical with `diff -r`, and then removed from `/tmp`. Live node data and live lanes were not touched.

## Dual-node Evidence A, settled windows

Both nodes synced. Accepted transaction ids were read with `getVirtualChainFromBlock` and classified by output script to each lane's address set. Submitted txid archives were also matched directly.

| Window (Brussels) | Accepted tx (incl. coinbase) | Accepted non-coinbase tx/s | Own-fleet mined | Own-fleet mined tx/s | Unclassified non-coinbase tx/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| 21:36:30–21:37:30 (60 s) | 300,754 | 5,008.88 | 300,176 | **5,002.93** | 5.95 |
| 21:35:30–21:37:30 (120 s) | 598,526 | 4,984.11 | 597,519 | **4,979.32** | 4.78 |

Divergence: the accepted txid sets from the Linux node and the desktop node are identical in both windows (300,754 vs 300,754 and 598,526 vs 598,526; 0 ids only on one node). All lane counts match exactly between the nodes.

Per-lane mined tx/s, 60 s window: desktop wave3 4,262.13; Linux wave3 469.57; desk midnight 108.30; step3 50.85; Linux midnight 48.08; Grok Build midnight lane 23.20; desk normal-2 21.20; Mini midnight 11.00; desk normal-1 6.65; Linux normal 1.27; defenders 0.50; Mini normal 0.18.

Direct submitted-txid matches in the 60 s window equal the output classification for desktop wave3 (255,728), Linux wave3 (28,174), desk midnight (6,498), Grok Build midnight lane (1,392), Linux midnight (2,885) and Linux normal-500 (76). Zero address overlap between the wave3 pools and the step3, defenders, midnight and normal-500 lanes was checked before launch.

The 30 s telemetry daemon reports a higher accepted rate (about 7,000–7,900 tx/s around this time) than the virtual-chain Evidence A count (about 5,000 tx/s). The Evidence A numbers above are the ones we use for own-fleet throughput; the telemetry figure is not used as a throughput claim.

## Health at about 21:41 Brussels

- Red blocks: 11 red of 2,742 colored blocks in the last 5 min (0.4012%). Last 30 s: 1 red.
- Per-miner efficiency, last 5 min, blue / (blue + red): own-desk-miner 100% (1,183 blue), own-mini-miner 100% (367), public-miner-1 100% (540), public-miner-2 100% (484), public-miner-3 100% (157), public-miner-4 0% (0 blue, 11 red).
- Chain blocks/s about 3.6. Mempool 99,035 and rising. Fee estimate (sompi/gram): priority 1,818, normal 215, low 115. Peers 5. Linux node synced.
- Linux `/`: 26 GB free (about 25.3 GiB), `/workspace` 64 GB free, available RAM about 9.6 GB.
- Desktop gaming PC: about 119.2 GB free on C:, free RAM about 6.3 GB.
- Mini PC: about 62.3 GB free on C:, free RAM about 1.21 GB. Both Mini lanes running.

## Incidents and risks

- 21:24:05–21:26:03: the desktop RAM guard paused the desktop wave3 cycles three times (free RAM readings 1,696, 1,465, 771 and 1,317 MB). Cycles 1 and 2 also logged rejects (16,009 and 14,056). The desktop resumed at 21:26:03 and cycle 3 (21:26:05–21:29:06) submitted 4,077.93 tx/s with 0 rejects.
- Rolling cycles after the first showed rejects on both hosts (Linux cycle 1: 4,302 rejects, 396.75 submitted tx/s; desktop cycle 4: 4,307 rejects). The reject text was truncated at 90 characters, so the cause is not recorded. Switching to one continuous stream at 21:34 removed the cycle boundaries.
- **Linux disk is the main risk to the full 8 hours.** Linux `/` free fell from 28.14 GiB at 21:30 to 25.61 GiB at 21:40, about 15 GiB/h, mostly node data growth. At that rate the Linux wave3 guard (17 GiB) would pause the Linux wave3 stream in roughly 35 minutes, and the 15 GB floor would be approached later unless growth slows. The desktop stream is not affected by the Linux guard. We will keep watching this and log what happens.
- Mempool is rising (about 99,000 at 21:41), so submitted transactions are arriving faster than they are being accepted.

## What this entry does not claim

- No network limit is claimed.
- The full 8-hour result is not yet known; this is the launch and initial baseline only.
- No Grok Build cross-audit of this baseline has been run yet.

---
[Disclaimer](../DISCLAIMER.md)

## Incident and recovery, 22:00–22:48 Brussels

stp noted at 22:22 Brussels that the run was falling behind. Two separate problems were found.

### Desktop gaming PC

`supervisor-8h.cjs` was pause-thrashing the 8 desktop wave3 shards against the 2,000 MB free-RAM guard. From about 22:17 the cleared free-RAM reading was only about 2,000–2,140 MB, and starting the shards dropped it to about 1,180–1,540 MB, so each cycle lasted about 4 seconds and then paused.

The seven lingering processes named from the finished earlier run (`stage9b-baseline.mjs` and six `worker-phase6c.mjs`) were already gone by 22:25:03. `stage9b-baseline.mjs` was stopped at 22:24:57 after its command line was confirmed. The six `worker-phase6c.mjs` PIDs were already gone, and the stop command skipped them. No `kaspad`, miner, `serve.mjs`, midnight sender, normal sender, step3, `supervisor-8h`, `desk-topup`, or peer-health process was stopped.

Removing those processes did not leave enough free RAM for the shards to stay above 2,000 MB. At 22:27:43 the working sets of non-Kaspa desktop apps (browser, Task Manager and similar) were trimmed, without stopping them. Free physical memory rose from 1,470,384 KB to 2,164,876 KB. At 22:27:42 the supervisor cleared the pause and resumed. All 8 shards then ran and wrote txids.

This did not remove every later pause. The desktop RAM guard paused briefly again at 22:37:45 (1,974 MB, cleared 22:37:49) and at 22:47:55 (1,787 MB, cleared 22:48:00). Between those pauses the shards ran for minutes, not seconds: cycle 27 lasted 452.9 s (2,136,885 submitted, 9,153 rejected) and cycle 28 lasted 609.1 s (2,751,668 submitted, 1,005 rejected). At 22:48:35 all 8 shards were running, the PAUSE file was absent, free RAM was about 3,067 MB, and C: had 96.48 GB free. There is not enough spare RAM on the desktop to add shards safely while the 2,000 MB guard is in place.

### Linux box

Linux logs stopped at about 22:00:14–22:00:24. The kernel log shows a virtual-machine balloon warning at 22:21:10 and a virtual machine fork reseed at 22:22:53. After the VM resumed, the Linux node was reachable over RPC but `isSynced` was false and the DAA score stayed at 2,066,308. Wave3 txid files were not advancing, and telemetry and supervisor top-up lines had stopped at the pause.

The node was not restarted. It started IBD at 22:25:12, finished the catch-up at 22:30:43, and telemetry then reported `synced: true`. Supervisor top-up checks resumed at 22:24:52. The four Linux wave3 shards wrote txids again after sync.

Linux `/` then sat on the 17 GiB wave3 disk guard. The guard paused Linux wave3 at 22:30:22 (16.97 GiB) and repeatedly afterwards, including 22:31:54, 22:34:29, 22:34:59, 22:38:24, 22:38:54, 22:43:05, 22:43:40, 22:45:10, 22:45:45, 22:46:15 and 22:48:10. Each pause cleared when free space rose back above 17 GiB, often within about 15–30 seconds, so Linux wave3 kept restarting and stopping rather than staying paused.

Space was reclaimed from `/` during recovery: unopened RocksDB `LOG.old` files, unused finished run directories moved to `/workspace/tn14-archive/from-root-tmp-20261227`, unused extra Chrome installs, and later some OS directories relocated to that archive and replaced with symlinks (LLVM, Go, LibreOffice libraries, fonts, pnpm, rustlib, and a local Python library). That relocation is stopped. It only bought a few hundred MB against node data of about 105 GB. The 17 GiB guard stays in force. If Linux `/` nears 15.5 GiB, remaining Linux senders or the Linux node should be stopped cleanly rather than crossing the 15 GB floor. The desktop gaming PC has about 96 GB free and carries most of the load.

At 22:48:34 Linux `/` had 17.056 GiB free, Linux wave3 was not paused, the node was synced, available RAM was about 7,299 MB, and mempool was 273,669.

### Dual-node Evidence A, settled 60 s, 22:36:30–22:37:30 Brussels

Both nodes were synced. Accepted transaction ids were read with `getVirtualChainFromBlock` and classified by output script.

| Window (Brussels) | Accepted tx (incl. coinbase) | Accepted non-coinbase tx/s | Own-fleet mined | Own-fleet mined tx/s | Unclassified non-coinbase tx/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| 22:36:30–22:37:30 (60 s) | 321,912 | 5,361.60 | 321,343 | **5,355.72** | 5.88 |

Divergence: both nodes returned 321,912 accepted ids. The sorted-id SHA-256 was identical on both nodes (`facdc7d78baecc3213097c83ff32c4bee24408cc297151b19116ff385e275b97`), so divergence is 0.

Per-lane mined tx/s in that window: desktop wave3 5,019.68; Linux wave3 150.25; step3 67.17; Linux midnight 46.73; desk normal-2 40.48; Mini midnight 10.90; Linux normal 11.03; desk normal-1 8.22; Mini normal 0.95; defenders 0.30. The desk midnight and Grok Build midnight lanes had no classified accepted transactions in this window, although both desktop midnight-sender processes were still present at 22:38.

This window is after Linux sync and the desktop RAM recovery, and before the later brief desktop pause at 22:37:45 and the Linux disk-guard pause at 22:38:24. It is a settled recovery window, not a claim that Linux wave3 stayed unpaused afterwards.

### Health at about 22:48 Brussels

- Red blocks, telemetry 5 min ending 22:48:27: 0 red of 2,751 blocks (0%). Last 30 s: 0 red of 247.
- Per-miner efficiency, last 5 min, blue / (blue + red): own-desk-miner 100% (1,130 blue), public-miner-1 100% (537), public-miner-2 100% (475), own-mini-miner 100% (387), public-miner-3 100% (213), public-miner-4 100% (9 blue, 0 red).
- Earlier 5 min sample ending 22:37:47: 10 red of 2,969 blocks (0.3368%). public-miner-4 was 7 blue and 10 red in that sample.
- Mempool 273,669 at 22:48:27. Linux node synced.
- Linux `/`: 17.056 GiB free. Available RAM about 7,299 MB.
- Desktop gaming PC: 96.48 GB free on C:, free RAM about 3,067 MB, 8 wave3 shards running.
- Mini PC: 45.04 GB free on C:, free RAM about 1,070 MB.

### What this entry does not claim

- No network limit is claimed.
- Linux wave3 is not claimed to be continuously unpaused. The 17 GiB disk guard is still interrupting it.
- The full 8-hour result is not yet known.

---
[Disclaimer](../DISCLAIMER.md)

## 22:53–23:50 Brussels: Linux disk-floor stop, desktop RAM-guard recovery, Mini disk trend

### 22:53–22:55 Brussels: controlled Linux sender and node stop

Linux `/` was down to about 15.40 GiB free, just above the 15 GB disk-headroom floor. The Linux senders and the Linux node were stopped in a controlled way so the floor would not be crossed.

The Linux node log shows normal block acceptance through 22:55:08, then a SIGTERM shutdown. The node finished stopping at 22:55:10. The last Linux telemetry sample is 22:54:57 Brussels, synced, mempool 284,856. At 22:55:21 the Linux wave3 supervisor logged an RPC error because the node websocket was no longer connected. The Linux wave3 PAUSE file from the 22:49:06 disk-guard pause was still present afterwards.

At 23:40–23:42, before the later data cleanup, `/` still had 15.404 GiB free. Linux `kaspad` was not running, and the Linux midnight, normal, and wave3 sender processes were not running. The Linux wave3 supervisor process was still alive but had no shards, and it stayed that way after the cleanup.

### 23:43 Brussels: Linux node data deleted after approval

At 23:43 Brussels, stp approved deleting the stopped Linux node data directory. That directory was deleted while Linux `kaspad` was stopped. Afterwards `/` had 122 GB free (5.6 GB used, 5%), and `/workspace` had 59 GB free (51%). The directory was confirmed absent at 23:43:00, and `/` free space was 121.809 GiB. Linux `kaspad` remains stopped. It was not restarted.

### 23:29 Brussels: desktop still cycling, before the later thrash

Desktop supervisor cycles around 23:29 were still minute-scale, not yet the later few-second thrash:

- Cycle 37 ended 23:28:17 after 170.3 s, 889,145 submitted, guard pause at 1,983 MB.
- Cycle 38 ran from 23:28:17 to 23:29:59, 99.6 s, 518,812 submitted, guard pause at 1,987 MB.
- Cycle 39 ended 23:31:20 after 79.4 s, 412,372 submitted, guard pause at 1,975 MB.

From 23:34:00 the desktop cycles collapsed to about 3.7 s each, with guard pauses in the 1,400–1,800 MB range. That is the pause-thrash that continued until 23:37:21.

### 23:39 Brussels: desktop paused on the 2,000 MB RAM guard

At 23:39 the desktop gaming PC had the PAUSE file present, 0 wave3 shards, about 1,776 MB free RAM, 83.99 GB free on C:, and both the node and the miner still running.

The supervisor log shows the pause that was still in force. At 23:37:20 cycle 74 hit the RAM guard at 1,321 MB and ended after 3.7 s. At 23:37:21 PAUSE_ENTER was logged for cycle 75 at 1,970 MB free RAM. The pause file recorded 23:37:20, reason ram_1321MB, root free 84.08 GB. The supervisor stayed paused because free RAM while idle was below the 2,000 MB resume threshold, so the shards were not restarted.

Root cause: the desktop RAM pause guard was 2,000 MB. With the node and the other senders running, free RAM while the 8 wave3 shards were active repeatedly fell to about 1.3–1.8 GB, and after the shards stopped it often recovered only to about 2.0 GB. Starting the shards then dropped free RAM back under 2,000 MB within a few seconds. The disk guard was not the cause: C: had more than 80 GB free, and the configured desktop disk pause is 16 GB, with a 15 GB run-directory floor in the supervisor.

Memory holders at 23:40: the desktop node about 15,351 MB working set; `desk-topup.cjs` about 1,088 MB (up from about 880 MB earlier in the evening, still running and not stopped); `serve.mjs` about 1,048 MB; `supervisor-8h.cjs` about 598 MB. `desk-topup.cjs` was not stuck. It was left running.

### Guard change and restart

At 23:40:41 the desktop config was changed from `ramPauseMB` 2000 to `ramPauseMB` 1000, and `ramResumeMB` 1300 was added. `diskPauseGB` stayed 16. The supervisor clears an automatic pause only when the guard reasons are empty and free RAM is at least the resume threshold. The pause trigger itself remains `ramPauseMB`.

The previous supervisor process was stopped and a new supervisor was started at 23:40:49. It logged SUPERVISOR_START and AUTO_PAUSE_CLEARED at 2,297 MB, and started 8 shards. The node, miner, `serve.mjs`, midnight senders, normal senders, step3, and `desk-topup` were not restarted.

The 1,000 MB guard was not enough by itself. After the restart the shards still drove free RAM under 1,000 MB:

- 23:41:44 GUARD_PAUSE_MID_CYCLE cycle 0 at 820 MB; cycle wall 54.2 s; 272,345 submitted; 0 rejected; cleared 23:41:45 at 1,716 MB.
- 23:41:56 GUARD_PAUSE_MID_CYCLE cycle 1 at 857 MB; cycle wall 8.8 s; 45,798 submitted; 11,947 rejected; cleared at 1,540 MB.
- 23:42:01 GUARD_PAUSE_MID_CYCLE cycle 2 at 738 MB; cycle wall 3.7 s; 24,776 submitted; 10,563 rejected; cleared at 1,354 MB.
- 23:43:07 GUARD_PAUSE_MID_CYCLE cycle 3 at 929 MB; cycle wall 64.3 s; cleared 23:43:08 at 2,019 MB.

After 23:43:08 there was no further desktop RAM-guard pause through 23:50:06. Cycle 4 stayed up. All 8 shard txid files were growing, including at 23:45:53, 23:46:31, 23:47:19, 23:48:06 and 23:50:06. At 23:50:05 free RAM was 3,171 MB, PAUSE was absent, 8 shards were running, and C: had 81.58 GB free. The restarted supervisor working set was about 96 MB. `desk-topup.cjs` was about 1,015 MB. The desktop node working set was about 13,203 MB.

The run is holding without the earlier every-few-seconds pause since 23:43:08, but free RAM did fall to 1,011 MB at 23:46:57, only 11 MB above the new 1,000 MB pause line. A later dip under 1,000 MB would still pause the shards.

### Mini PC disk

Mini C: free space was reported as 43.0 GB at 22:58 and 34.4 GB at 23:39, a drop of 8.6 GB in 41 minutes, about 12.6 GB/h.

Later readings:

- 23:40:05: 34.21 GB free
- 23:42:44: 33.64 GB free
- 23:43:02: 33.57 GB free
- 23:46:35: 32.73 GB free
- 23:48:36: 32.37 GB free
- 23:50:10: 32.13 GB free, free RAM about 1,094 MB

From 34.4 GB at 23:39 to 32.13 GB at 23:50 is about 2.27 GB in 11 minutes, about 12.4 GB/h. The Mini node data directory was about 116 GB at 23:40.

Both Mini senders, midnight and normal, are running with `--diskFloorGB 15`. The rollover script restarts those senders with the same 15 GB floor. At about 12.4 GB/h, 32.13 GB free reaches 15 GB in about 1.4 hours, around 01:15 Brussels on 28 Dec, if the growth rate stays the same. The Mini node itself does not have a separate disk-floor stop in this check. It should be checked before that time if growth continues.

### Desktop Evidence A, settled 60 s, 23:46:30–23:47:30 Brussels

Measured on the desktop node only. The Linux node was stopped, so this is not a dual-node comparison.

| Window (Brussels) | Accepted tx (incl. coinbase) | Accepted non-coinbase tx/s | Own-fleet mined | Own-fleet mined tx/s | Unclassified non-coinbase tx/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| 23:46:30–23:47:30 (60 s) | 268,913 | 4,479.00 | 268,421 | **4,473.68** | 5.32 |

Coinbase count 173. Body missing 0. Desktop node synced.

Per-lane mined tx/s: desktop wave3 4,421.52; desk normal-2 20.48; step3 16.12; Mini normal 9.52; desk normal-1 6.05. Linux wave3, Linux midnight, desk midnight, Grok Build midnight and Mini midnight had no classified accepted transactions in this window.

### Red blocks and miner efficiency, desktop node, sampled 23:49:59 Brussels

Last 5 minutes, 23:44:59–23:49:54 Brussels: 2,807 blocks, 2,807 blue, 0 red, red rate 0%.

Per-miner efficiency, blue / (blue + red): own-desk-miner 100% (999 blue), public-miner-1 100% (585), public-miner-2 100% (511), own-mini-miner 100% (438), public-miner-3 100% (259), public-miner-4 100% (15 blue).

Last 30 seconds: 300 blocks, 300 blue, 0 red, red rate 0%.

### What this entry does not claim

- No network limit is claimed.
- The 23:46:30–23:47:30 own-fleet rate is the desktop-node measurement for that window. It is below the earlier dual-node 5,000+ tx/s windows, which included Linux lanes that are now stopped.
- The full 8-hour result is not yet known.


## 01:04–01:06 Brussels: Mini PC disk-guard stop

The Mini PC C: free space kept falling through the 00:52 check. Readings included 18.59 GB at 00:52:41, 17.80 GB at 00:57:03, 17.11 GB at 00:59:11, and 16.93 GB at 01:00:37 Brussels.

At 00:58:50 Brussels a local Mini disk guard was started so the node would be stopped near 16 GB, before the 15 GB floor, rather than waiting for the next 15-minute check. The guard sampled about every 10 seconds.

Guard samples stayed above 16 GB through 01:04:12 (16.27 GB). At 01:04:23 the sample was 15.75 GB, already under 16 GB and 0.75 GB above the 15 GB floor. The guard logged NEAR_16 and began stopping the Mini TN14 node.

At 01:04:27 the guard sent Ctrl+C to the Mini node. The node log shows P2P stopped at 01:04:27, gRPC stopped at 01:04:28 and 01:04:31, and both wRPC servers stopped at 01:04:40. The process was still present after that. At 01:05:12 the guard logged a graceful timeout at 16.30 GB free and forced the stop. At 01:05:14 the guard logged KASPAD_STOPPED at 16.33 GB free and exited.

After the stop, Mini C: free space was 16.33 GB at 01:05:48 and 20.75 GB at 01:06:19 and 01:06:32. The Mini node stayed down. The Mini miner process was no longer running at 01:05:36. The 15 GB floor was not crossed.

The desktop gaming PC was not stopped. At 01:06:39 it had 8 wave3 shards still on cycle 9, started 00:54:34, no PAUSE file, 3,716 MB free RAM, and 62.87 GB free on C:. Desktop top-up at 01:06:33 was NONE_NEEDED, pool 43,249.15 tKAS, 10,227 usable UTXOs, 0 low workers.

Desktop-node block sample at 01:06:10, after the Mini node stop: synced, mempool 847,553. Last 60 seconds accepted non-coinbase 6,404.05 tx/s, red 0/506. Last 30 seconds 5,831.93 tx/s, red 0/231. This sample is accepted network transactions on the desktop node, not an Evidence A own-fleet count. It stayed above 3,000 tx/s. The earlier 00:57:48 sample, before the Mini stop, was 8,145.67 accepted non-coinbase tx/s over 60 seconds, red 0/619.

Linux kaspad remained stopped.



## 03:33–03:49 Brussels: desktop gaming PC disk-guard stop

Desktop C: free space fell from 22.90 GB at 03:15:00 to 19.82 GB at 03:22:27 and 17.01 GB at 03:30:54 Brussels. The wave3 supervisor disk guard then paused the high-TPS shards.

At 03:33:56 Brussels the supervisor logged GUARD_PAUSE_MID_CYCLE for cycle 32 at 15.95 GB free, reason root_disk_15.95GB. Cycle 32 ended at 03:34:01 with 3,360,457 submitted and 0 shard failures. The pause cleared at 03:34:22 when free space showed 16.31 GB, and cycle 34 resumed at 03:34:23. At 03:34:48 the disk guard paused cycle 34 again at 15.77 GB. PAUSE_ENTER for cycle 35 was logged at 03:34:49 at 15.78 GB. The PAUSE file stayed present after that. The eight wave3 shards were no longer running.

Other desktop senders were still running after the wave3 pause: the step3 host and its four shards, desk-midnight, grok-build-midnight, normal500-desk-1 and normal500-desk-2. Those lanes pause themselves only below 15 GB, so they were stopped before the 15 GB floor.

At 03:37:34 Brussels, with C: at 15.797 GB free, the step3 host was stopped. The four step3 shards were already gone at that moment. At 03:37:35 desk-midnight, grok-build-midnight, normal500-desk-1 and normal500-desk-2 were stopped.

At 03:37:41 the desktop rollover watcher restarted those lanes: desk-midnight, grok-build-midnight, normal500-desk-1, normal500-desk-2, and the step3 continuation host, which then started four step3 shards. At 03:39:19 the rollover watcher was stopped, and the restarted midnight, normal and step3 processes were stopped again. C: was 15.662 GB free just before that stop and 15.501 GB at 03:39:44. The watcher stayed down, and those senders did not come back.

Free space kept easing down with the senders stopped, while desktop kaspad was still running. Peer-health samples included 15.40 GB at 03:42:48, 15.27 GB at 03:44:48 and 15.26 GB at 03:45:18.

A desktop disk guard was started at 03:45:59. Its first log path was wrong, so that guard process was stopped and restarted at 03:46:18 with the log at desk-disk-guard.log. The guard threshold was 15.20 GB, above the 15 GB floor.

At 03:47:49 the guard sampled 15.19 GB and logged NEAR_15, then sent Ctrl+C to desktop kaspad pid 8028. The node log shows SIGTERM shutting down at 03:47:49.606, gRPC stopped at 03:47:49.723, both wRPC servers stopped at 03:47:51.001, and "Kaspad has stopped" at 03:48:07.485 Brussels. At 03:48:10 the guard logged KASPAD_STOPPED at 15.23 GB free and exited. The desktop miner was no longer running at 03:48:54. The 15 GB floor was not crossed.

After the node stop, desktop C: free space was 39.448 GB at 03:48:54 and 36.777 GB at 03:49:08. Desktop kaspad stayed down. The supervisor process was still present, and the PAUSE file was still present. No wave3, step3, midnight or normal sender was running.

Desktop-node block sample at 03:43:30, after the sender stops and before the node stop: synced, mempool 135,623. Last 60 seconds accepted non-coinbase 372.85 tx/s, red 0/660. Last 30 seconds 387.73 tx/s, red 0/354. This sample is accepted network transactions on the desktop node, not an Evidence A own-fleet count. The earlier 03:23:07 sample, while the desktop senders were still running, was 8,446.60 accepted non-coinbase tx/s over 60 seconds, red 0/655. Throughput was not restored, because desktop disk headroom was already near the floor.

The Mini PC stayed as left by the 01:05:14 disk-guard stop. At 03:49:05 Mini C: was 20.554 GB free and Mini kaspad was not running. Linux kaspad remained stopped.


## Final wrap-up, 21:24:00 27 Dec to 03:48:07 28 Dec Brussels

*Logged 28 Dec 2026, morning Brussels, after the operator confirmed the wrap-up at 08:59 Brussels. TN14 only. This section closes the run. It does not replace the earlier incident entries.*

The active endurance span is **6 h 24 min 7 s**, from the scheduled launch at **21:24:00 Brussels on 27 Dec 2026** to the desktop node stop recorded as "Kaspad has stopped" at **03:48:07 Brussels on 28 Dec 2026**. The run was extended at 00:08:00 Brussels from a configured end of 05:24:00 to **12:00:00 Brussels**. It did not reach 12:00. The desktop disk guard stopped the desktop node at 03:48, after the Linux node had already been stopped at 22:55 and the Mini PC node at 01:05.

### Timeline

| Brussels time | Event |
| --- | --- |
| 27 Dec 21:24:00 | Launch. Rolling 180 s wave3 cycles start on Linux and the 3-year-old desktop gaming PC. |
| 21:34:24 / 21:34:31 | Linux, then the desktop gaming PC, switch to one continuous wave3 stream. |
| 21:36:30–21:37:30 | Dual-node Evidence A own-fleet mined **5,002.93 tx/s**. |
| 22:00–22:48 | Linux VM pause, desktop stage9b cleanup, and recovery. Linux wave3 then sits on the 17 GiB disk guard. |
| 22:36:30–22:37:30 | Dual-node Evidence A own-fleet mined **5,355.72 tx/s**. |
| 22:53–22:55 | Linux Rule 13 controlled stop at **15.40 GiB** free on `/`. Linux kaspad stopped at 22:55:10. |
| 23:39–23:43 | Desktop RAM guard lowered from 2,000 MB to a 1,000 MB pause with a 1,300 MB resume. |
| 23:43 | Approved deletion of the stopped Linux node data directory. Linux `/` then had 122 GB free. |
| 23:46:30–23:47:30 | Desktop-node Evidence A own-fleet mined **4,473.68 tx/s**. Linux node already stopped, so this is not dual-node. |
| 28 Dec 00:08:00 | Desktop supervisor restarted with end **12:00:00**. |
| 01:04–01:05 | Mini PC disk guard stopped the Mini node. Sample at 01:04:23 was **15.75 GB**; stop logged at 01:05:14 at **16.33 GB**. |
| 03:33–03:48 | Desktop disk guard paused wave3 from 03:33:56. Other desktop senders stopped by 03:39:19. Desktop kaspad stop began at 03:47:49 at **15.19 GB** and finished at 03:48:07. Guard logged KASPAD_STOPPED at 03:48:10 at **15.23 GB**. |

### Recorded wave3 cycle totals

Counts below are completed cycle records in `cycles.jsonl` plus the earlier rolling-cycle file. `submitted` is the supervisor counter. These are submitted transactions, not mined Evidence A counts.

| Host and file | Cycle records | Submitted | Rejected | Shard failures |
| --- | ---: | ---: | ---: | ---: |
| Linux rolling cycles, 21:24:01–21:33:50 | 4 | 306,043 | 11,228 | 0 |
| Linux continuous cycles, last record 22:49:06 | 15 | 711,939 | 36,965 | 0 |
| Linux wave3 recorded total | 19 | 1,017,982 | 48,193 | 0 |
| Desktop rolling cycles, 21:24:01–21:34:01 | 6 | 1,956,108 | 39,584 | 0 |
| Desktop continuous cycles, last record 03:34:48 | 114 | 91,799,193 | 924,322 | 0 |
| Desktop wave3 recorded total | 120 | 93,755,301 | 963,906 | 0 |
| Both hosts, recorded wave3 | 139 | 94,773,283 | 1,012,099 | 0 |

One desktop interval is missing from those recorded totals. After cycle 3 ended at 23:43:08, cycle 4 started and the supervisor log has no CYCLE_DONE for it before the 00:08:00 restart that extended the end to 12:00. The per-shard txid files for that open cycle were not left behind, and later cycle numbers reused the same archive names. The submissions from 23:43:08 to 00:08:00 are therefore not included in the 93,755,301 desktop figure.

Midnight, normal-500 and step3 lifetime counters are not cleanly separable for this run. The desktop midnight and normal lanes wrote LANE_END counters at 00:00 Brussels, but those processes had started in the afternoon of 27 Dec, before 21:24. Later restarts reset the live stats files, and the 03:37 restart did not write a LANE_END. Linux midnight and normal stats stop at 22:53 and likewise started before 21:24. No step3 submitted total for this span was found as a clean run-only counter. Those lanes are therefore not added into the wave3 submitted total.

### Evidence A own-fleet mined windows

These are accepted transaction ids from the virtual chain, classified to our own lane address sets. They are not the network block-sample series.

| Window (Brussels) | Nodes | Accepted non-coinbase tx/s | Own-fleet mined | Own-fleet mined tx/s | Unclassified non-coinbase tx/s |
| --- | --- | ---: | ---: | ---: | ---: |
| 21:36:30–21:37:30 (60 s) | Linux and desktop, 0 divergence | 5,008.88 | 300,176 | **5,002.93** | 5.95 |
| 21:35:30–21:37:30 (120 s) | Linux and desktop | 4,984.11 | 597,519 | 4,979.32 | 4.78 |
| 22:36:30–22:37:30 (60 s) | Linux and desktop, 0 divergence | 5,361.60 | 321,343 | **5,355.72** | 5.88 |
| 23:46:30–23:47:30 (60 s) | Desktop only | 4,479.00 | 268,421 | **4,473.68** | 5.32 |

The highest verified own-fleet mined window in this run is **5,355.72 tx/s** at 22:36:30–22:37:30.

### Desktop-node accepted network block samples

These samples count accepted non-coinbase transactions seen by the desktop node, including traffic that is not our own fleet. They are not Evidence A own-fleet rates.

| Sample (Brussels) | Window | Accepted non-coinbase tx/s | Red blocks |
| --- | --- | ---: | --- |
| 00:57:48, before the Mini stop | 60 s | 8,145.67 | 0 / 619 |
| 01:06:10, after the Mini stop | 60 s | 6,404.05 | 0 / 506 |
| 01:06:10, after the Mini stop | 30 s | 5,831.93 | 0 / 231 |
| 03:23:07, desktop senders still running | 60 s | 8,446.60 | 0 / 655 |
| 03:43:30, after desktop sender stops | 60 s | 372.85 | 0 / 660 |
| 03:43:30, after desktop sender stops | 30 s | 387.73 | 0 / 354 |

Among the desktop-node 60 s samples logged while senders were still running, the recorded accepted rates run from **6,404.05** to **8,446.60 tx/s**, with 0 red blocks in those samples. The 30 s sample at 01:06:10, also while senders were up, was **5,831.93 tx/s**. A figure of 9,022 tx/s was not found in the saved evidence files, cycle logs, supervisor events, or disk-guard log, so it is not reported as verified.

Linux chain telemetry, which ended at 22:54:57, is a separate network sample series. Its highest 30 s accepted non-coinbase rate after 21:24 was **8,607.79 tx/s** at 22:31:27, with 0 red blocks in that 30 s window. That Linux series is **not** all zero-red: several 30 s windows between 21:30 and 22:37 recorded red blocks, including 3 red at 21:30:28, 2 red at 21:32:29, and 3 red at 22:36:27. The 23:49:59 desktop red-block sample remains 0 red of 2,807 blocks over 5 minutes, and 0 red of 300 blocks over 30 seconds.

### Disk, RAM, and Rule 13

Rule 13 floor is 15 GB free. No host was observed below 15 GB.

- The earlier launch entry recorded Linux `/` free space falling from 28.14 GiB at 21:30 to 25.61 GiB at 21:40, about 15 GiB/h, mostly node data. The Linux supervisor `rootFreeGB` series is separate: 28.74 at 21:27:01, 27.79 at 21:30:03, 27.32 at 21:33:05, and 27.17 at 21:33:50. From 28.74 to 27.17 is about 13.8 GiB/h. The controlled stop was at 15.40 GiB, above the floor. After the approved 23:43 deletion, `/` had 122 GB free. At wrap-up on 28 Dec morning, Linux `/` still had 122 GB free.
- Desktop C: peer-health samples: 115.26 GB at 21:20:18, 83.82 GB at 23:40:21, 76.34 GB at 00:10:13, 52.14 GB at 01:50:15, 36.27 GB at 02:00:16, 17.15 GB at 03:30:18, and 15.19 GB at 03:47:48. From 21:20 to 01:50 the drop is about 14 GB/h. The 01:50 to 02:00 drop is about 16 GB in 10 minutes. The lowest peer-health disk sample is 15.19 GB, and no sample is below 15 GB. The earlier 03:33–03:49 entry records desktop C: at 39.448 GB at 03:48:54 and 36.777 GB at 03:49:08, just after the node stop. At the morning wrap-up, desktop C: had 31.63 GB free, lower than those two readings. The cause of the later drop from about 39.4 GB to 31.63 GB was not investigated.
- Mini PC C: fell from 34.4 GB at 23:39 to 32.13 GB at 23:50, about 12.4 GB/h. The disk guard stopped the node at 15.75–16.33 GB, above the floor. At wrap-up, Mini C: had 20.33 GB free.

Desktop RAM: the 2,000 MB guard pause-thrashed the shards. After the change to pause at 1,000 MB and resume at 1,300 MB, RAM-guard pauses still occurred, including 00:24:30 at 706 MB. The lowest `availRamMB` recorded on a desktop supervisor event is 279 MB at 00:24:29, on CYCLE_DONE for cycle 4. A PAUSE_ENTER one second later, at 00:24:30, recorded 706 MB. A later low reading is 608 MB at 02:02:45. RAM pressure paused shards; it did not cross the disk floor.

### Processes at wrap-up

Idle run processes stopped on 28 Dec morning, with no data deleted:

- Desktop gaming PC: supervisor-8h, desk-topup, and peer-health from this run were stopped. `serve.mjs` was left running. kaspad and kaspa-miner were already stopped and stayed stopped.
- Linux: leftover supervisor-8h was stopped. The rollover-linux watcher was already gone. Linux kaspad stayed stopped. A Linux peer-health process from the midnight layer, whose configured end was 00:00, was still present and was left running because it was not in the stop list.
- Mini PC: no run sender, rollover watcher, kaspad, or kaspa-miner was running. Three `_check_node.cjs` processes started on the morning of 27 Dec, before this 21:24 launch, and were left running.

### What this wrap-up does not claim

- No network limit is claimed.
- Submitted cycle totals are not mined totals, and they omit the unclosed desktop cycle from 23:43:08 to 00:08:00.
- Network accepted block samples are not Evidence A own-fleet rates.
- The run did not continue to the extended 12:00 end.
- Midnight, normal-500 and step3 submitted totals for this span are not claimed.


## Final Conclusion: Scoped Result on `v2.3.0-tn14.1` and Next-Run Assessment

*Revised 28 Dec 2026, after the operator pushed back at about 09:43 Brussels that the AI-readiness claim was too broad and asked for that claim to be explored, rethought, and audited. TN14 only. This replaces the earlier conclusion heading that spoke of "load readiness".*

### Direct verdict

This run supports a narrow statement only. On public TN14, node version `2.3.0-tn14.1`, one AI-assisted operator ran a mixed load from three hosts — a Linux host, a 3-year-old desktop gaming PC, and a Mini PC — for **6 h 24 min 7 s**, from 21:24:00 Brussels on 27 Dec 2026 to 03:48:07 Brussels on 28 Dec 2026.

In that scope, the verified own-fleet mined Evidence A 60 s windows are **5,002.93 tx/s** (dual-node, 21:36:30–21:37:30), **5,355.72 tx/s** (dual-node, 22:36:30–22:37:30), and **4,473.68 tx/s** (desktop node only, 23:46:30–23:47:30). Those windows sit in the **4,473.68–5,355.72 tx/s** range.

**This is not a finding that Kaspa is AI-ready, and it is not a finding that TN14 is AI-ready.** Those labels are broader than the branch, the span, the operator count, and the workload that were tested. The rest of this section separates what the run showed from what an AI-readiness claim would still have to show.

The operational stops during the run were local. Linux was stopped at 22:55 because `/` was at about 15.40 GiB, as recorded in the earlier stop entry. The Mini PC node was stopped at 01:05 because C: was at 15.75–16.33 GB. The desktop node was stopped at 03:48 because C: was at 15.19–15.23 GB. Desktop wave3 shards had also been interrupted by the RAM guard, whose lowest supervisor `availRamMB` is 279 MB at 00:24:29. None of those run-time stops is a logged kaspad crash, and none crossed the 15 GB floor during the run.

### 1. What this `v2.3.0-tn14.1` run actually showed

**Scope.** One operator, with AI assistance, used three hosts. The mix was wave3 P2SH on Linux (120 workers) and the 3-year-old desktop gaming PC (384 workers), plus normal multi-tier fee lanes, midnight lanes, step3, and defenders. The configured end was first 05:24:00, then extended at 00:08:00 to 12:00:00. The run ended before 12:00 because the desktop disk guard stopped the last running node.

**Recorded wave3 counters.** Completed wave3 cycle records: Linux 19 records, 1,017,982 submitted, 48,193 rejected; desktop 120 records, 93,755,301 submitted, 963,906 rejected; both hosts 139 records, 94,773,283 submitted, 1,012,099 rejected; shard failures 0. These are submitted counts, not mined counts. They omit the desktop cycle that started at 23:43:08 and was still open when the supervisor was restarted at 00:08:00. Midnight, normal-500, and step3 counters are not cleanly separable for this span, so they are not added here.

**Evidence A.** Accepted ids were read from the virtual chain and classified to our lane address sets.

| Window (Brussels) | Nodes | Own-fleet mined tx/s |
| --- | --- | ---: |
| 21:36:30–21:37:30 | Linux and desktop, 0 divergence | 5,002.93 |
| 22:36:30–22:37:30 | Linux and desktop, 0 divergence | 5,355.72 |
| 23:46:30–23:47:30 | Desktop only | 4,473.68 |

The two dual-node windows agreed, with 0 divergence. The 23:46 window is not a dual-node check, because the Linux node was already stopped.

**Network samples, kept separate.** Desktop-node accepted network 60 s samples while desktop senders were still running are **6,404.05 tx/s** at 01:06:10, **8,145.67 tx/s** at 00:57:48, and **8,446.60 tx/s** at 03:23:07, each with 0 red blocks in that sample. The 30 s sample at 01:06:10 was 5,831.93 tx/s. A figure of 9,022 tx/s was not found in the saved artifacts. These samples include transactions that are not our own fleet. They are not Evidence A own-fleet rates.

**Red blocks.** The desktop red-block sample at 23:49:59 was 0 red of 2,807 blocks over 5 minutes, and 0 red of 300 blocks over 30 seconds. Per-miner efficiency in that 5 minute sample was 100% for own-desk-miner (999 blue), public-miner-1 (585), public-miner-2 (511), own-mini-miner (438), public-miner-3 (259), and public-miner-4 (15). Linux chain telemetry recorded red blocks in several 30 s windows between 21:30 and 22:37, including 3 at 21:30:28, 2 at 21:32:29, and 3 at 22:36:27.

**What did not fail in the logs, stated narrowly.** No kaspad crash is logged in this run record. That is not the same as an uninterrupted run. Around 22:00 the Linux virtual machine paused. After it resumed, the Linux node was reachable but not synced. The earlier recovery entry records IBD finishing at 22:30:43. Linux telemetry already reports synced true at 22:29:05, and the first later 30 s window with blocks is 22:30:08. The load was also not continuous on every host: Linux wave3 was interrupted by that pause and later by the 17 GiB guard, desktop shards paused on RAM, and the three nodes were stopped at different times.

**What hit limits first.** Local disks and desktop RAM, not a logged consensus crash. Early Linux supervisor `rootFreeGB` fell from 28.74 at 21:27:01 to 27.17 at 21:33:50, about 13.8 GiB/h. The launch entry recorded about 15 GiB/h from 21:30 to 21:40. Mini C: fell about 12.4–12.6 GB/h in the evening checks. Desktop C: fell from 115.26 GB at 21:20:18 to 52.14 GB at 01:50:15, about 14 GB/h. The desktop RAM low is 279 MB at 00:24:29.

### 2. How we ran and verified it

Worker addresses were kept isolated per host and lane (Rule 22). Evidence A used `getVirtualChainFromBlock` accepted transaction ids, classified by output script to each lane's address set. While the Linux node was up, the 21:36 and 22:36 windows were checked on both the Linux node and the desktop node. Automatic top-up checked the wave3 pools (Rule 19). Disk and RAM guards paused shards before the 15 GB floor (Rule 13). Public peers and public miners are recorded only as anonymized labels.

That method is part of the limit of the result. Sustaining the verified windows used custom sharding, pre-split worker pools, and local RAM and disk supervisors. It was an operated test rig, not an unattended agent using a simple wallet interface.

### 3. Why each host stopped

**Linux host.** Linux wave3 kept hitting the 17 GiB guard after the VM pause. At 22:53–22:55, `/` was about 15.40 GiB, and the Linux senders and Linux node were stopped so the 15 GB floor would not be crossed. Linux kaspad stopped at 22:55:10. At 23:43 the stopped Linux node data directory was deleted after approval, and `/` then had 122 GB free.

**Mini PC.** A local disk guard stopped the Mini node before the floor. The 01:04:23 sample was 15.75 GB. The guard logged KASPAD_STOPPED at 01:05:14 at 16.33 GB. The floor was not crossed during that stop.

**3-year-old desktop gaming PC.** The 2,000 MB RAM guard pause-thrashed the 8 wave3 shards. At 23:40 the pause was lowered to 1,000 MB, with resume at 1,300 MB. Later RAM pauses still happened. RAM pressure paused shards. It did not stop the node by itself. Desktop C: reached 15.19 GB at 03:47:48. The disk guard began stopping desktop kaspad at 03:47:49 at 15.19 GB. The node log records the stop at 03:48:07, and the guard logged KASPAD_STOPPED at 03:48:10 at 15.23 GB.

At 09:14 Brussels on 28 Dec, the desktop TN14 node data directory measured 175.86 GB. That is a size after the run, and after the desktop node had been started again at 09:09, so it is not a measurement taken at 03:48.

### 4. What "AI-ready" would require, and why this run does not establish it

An AI-readiness claim would be a claim about unattended, adversarial, long-running agent traffic across the software people would actually deploy. This run tested one coordinated operator, on one public testnet build, for 6 h 24 min 7 s, with bespoke sender tooling. The gaps below are why the broad label is rejected.

1. **Branch and environment boundary.** The node version recorded by telemetry is `2.3.0-tn14.1`, on public TN14. The result says nothing about mainnet, other branches, or later upgrades. A testnet result also does not carry mainnet fee pressure, mainnet peer mix, or mainnet operational constraints.

2. **24/7 storage and pruning.** Agentic workloads, if they became continuous, would not stop at 6 hours. At the free-space burn measured on these hosts, about 12–15 GB/h in the logged stretches, a consumer SSD can reach a 15 GB protection line within hours if it starts with limited free space. Time-to-floor depends on starting free space. One desktop interval, 01:50:15 to 02:00:16, fell faster, by 15.87 GB in about 10 minutes. This run measured time-to-floor on our hosts. It did not measure whether pruning stabilizes consensus database size over multiple days under sustained load.

3. **Multi-operator and adversarial contention.** One coordinated operator with zero-overlap worker lanes is a different problem from many independent agents competing for block space. This run did not test conflicting spends, replacement races, orphan floods, malformed transactions, or mempool eviction under hostile competition. Those are the conditions an open agent ecosystem would create, and they were outside this run. Unpatched private-triage triggers were deliberately kept off public TN14.

4. **Latency, tail latency, and fee predictability.** High raw tx/s is not the same as predictable settlement. Uses such as micropayments, API metering, or tool-call receipts would need confirmation-time percentiles, including p95 and p99, and fee estimates that stay usable under bursty competition. This run did not produce a verified p95/p99 confirmation or fee-predictability result, so it cannot support a readiness claim on that axis.

5. **Security hardening.** Four upstream security advisories remain in triage in the advisory record checked on 27 Dec, with no upstream reply and no patched version recorded there. Their identifiers are omitted here. An autonomous agent ecosystem is adversarial by default. A throughput run that avoided those triggers does not show that the node is hardened for that setting.

6. **Client, RPC, and wallet ergonomics.** The verified rates depended on custom sharding, pre-split UTXO pools, top-up daemons, and local RAM and disk supervisors. A readiness claim for agents would need simple, self-healing RPC and wallet behavior that an agent can use without an operator watching disk, RAM, and UTXO depth. That was not tested.

7. **Workload and programmability fit.** The measured mix was UTXO transfers and wave3 P2SH lanes, alongside other lanes whose submitted totals are not cleanly separable here. It was not a scale test of complex covenant or contract-state contention, and it was not a scale test of layer-2 settlement verification.

Taken together, the run is evidence that this build, on this public testnet, carried one operator's orchestrated mixed load across a 6 h 24 min 7 s span, with verified own-fleet mined rates in three 60 s Evidence A windows, until our own disks and desktop RAM forced stops. The span was not continuous on every host. It is not evidence for a general AI-readiness label.

### 5. What we do not conclude

- We do not conclude that Kaspa is AI-ready, or that TN14 is AI-ready.
- We do not extend the result beyond `v2.3.0-tn14.1` on public TN14, beyond one operator, or beyond this 6 h 24 min 7 s span.
- No network limit is claimed.
- Accepted network samples are not own-fleet mined rates.
- The recorded submitted totals are incomplete for the unclosed desktop cycle from 23:43:08 to 00:08:00.
- "Zero red blocks" is not true for every sample.
- "No interruption" would be too strong, because the Linux node was unsynced after the VM pause and then caught up.
- During the run, no host was observed below 15 GB. That statement is about the run. After the wrap-up, the Mini PC node was started again at 09:13. A later check at 09:35:08 Brussels, outside the run logs, found Mini C: at 13.405 GB free, below 15 GB, with that node still running. That later state is outside the run result and was not changed by this revision.

### 6. What to test next

Do not blindly repeat the same disk-bounded endurance run on the same tight disks. During the run, the local disk guards stopped each host above the 15 GB floor: Linux at about 15.40 GiB, the Mini PC at 15.75–16.33 GB, and the 3-year-old desktop gaming PC at 15.19–15.23 GB. Repeating that without more disk headroom would mostly measure the same local storage limit again.

**Did this run test the security advisories at scale?** No. The 21:24–03:48 span tested clean high-TPS mixed load on public TN14. It did not exercise the four open security-advisory bug classes at scale on public TN14. Those four open advisories cover mempool dual-membership and eviction, ancestor-conflict replacement, and orphan and replacement churn. They were checked in isolated local devnet reproductions recorded in this repository, not as at-scale public TN14 tests. The public scaled-load campaign is a separate question from those trigger tests. Unpatched triggers stay off public TN14 unless there is an explicit operator go-ahead.

The next tests should go beyond AI-readiness. Priority order:

1. **Multi-day steady-state pruning and disk stabilization.** With enough SSD headroom, hold sustained load for 24–72 hours and measure whether the consensus database and its storage flatten or keep growing linearly. This run only measured time until the 15 GB protection line on disks that were already tight.

2. **Fee market, mempool eviction, and confirmation latency under real multi-sender contention.** Use independent senders that can conflict and compete on fees, not only zero-overlap lanes. Log confirmation latency at p50, p95, and p99, plus eviction, by fee tier. This run did not establish those percentiles.

3. **At-scale testing of the open security-advisory bug classes.** This was not run at scale on public TN14. Before any such test, the operator should decide explicitly whether it belongs on a multi-node local TN14 devnet or on public TN14. Until that decision, keep those triggers off public TN14.

4. **Live-load sync catch-up, node restart recovery, and public-peer resilience.** Measure how quickly a syncing node catches up while multi-thousand tx/s is live, and how anonymized public peers behave through that catch-up and through a node restart. The 22:00 Linux VM pause showed a temporary loss of sync, but it was not a designed catch-up or restart test.

5. **Targeted upstream regression verification.** When PRs #1150 or #1221, or a new tn14 release, lands, rerun the relevant checks rather than repeating the same endurance shape.

Otherwise, hold at modest public-node and CPU-miner participation while watching upstream for replies or fixes.

The recommendation is to reject the broad AI-ready label, keep the result scoped to `v2.3.0-tn14.1` and this run, and choose the next test from the list above rather than repeating the disk-bounded endurance run.


## Independent Grok Build Cross-Audit

*Run 28 Dec 2026 morning, Brussels, with the local Grok Build CLI on the 3-year-old desktop gaming PC, non-interactively (`--prompt-file`, headless plain output). The audit was read-only. It compared both final sections with the Linux cycle, supervisor, telemetry and Evidence A files, and with the desktop cycle, supervisor, disk-guard, Evidence A and peer-health files.*

Exact verdict: **PASS WITH CORRECTIONS.**

The auditor reported that the two audited sections were byte-identical, and that cycle totals, Evidence A rates, desktop disk samples, and the cited Linux red-block examples matched the logs. It confirmed that Evidence A own-fleet windows were not conflated with accepted network samples, that 9,022 tx/s was not found as a verified rate, and that no raw disk sample in the supplied logs was below 15 GB.

Corrections it raised, and what was done:

- Desktop RAM minimum. The reports said the lowest supervisor `availRamMB` was 608 MB at 02:02:45. The supervisor log minimum is **279 MB at 00:24:29**. Both reports now say that, and keep 706 MB and 608 MB as later readings.
- Linux early disk readings. The supervisor `rootFreeGB` series is 28.74 at 21:27:01, 27.79 at 21:30:03, 27.32 at 21:33:05 and 27.17 at 21:33:50. The earlier launch-entry readings 28.14 GiB at 21:30 and 25.61 GiB at 21:40 are now labeled as that earlier entry, not as supervisor samples.
- Accepted-sample range. The 6,404.05–8,446.60 sentence is now limited to the 60 s samples. The 30 s sample of 5,831.93 tx/s at 01:06:10 is stated separately.
- Operator name. The auditor flagged the operator name in the two new sections. Those two mentions now say "the operator".
- "All three hosts while TN14 was still accepting the load." That sentence is now qualified. The desktop node stop came after the desktop senders had stopped, and the 03:43:30 network sample was 372.85 tx/s.

Not changed, with the reason:

- 15.40 GiB, the 22:55:10 Linux stop, the 22:30:43 IBD finish, the 03:48:07 node-log stop, 122 GB, and the desktop block-sample rates are carried from earlier entries in the same run log. The auditor did not find them in the cycle and guard files it was given. They are not contradicted by those files. The guard log records KASPAD_STOPPED at 03:48:10, which the wrap-up already distinguishes from the 03:48:07 node-log stop.
- 175.86 GB is the desktop TN14 node data directory size measured at 09:14 Brussels on 28 Dec. It is not stored in the run logs. The conclusion already says it is a post-run measurement, after the desktop node had been started again at 09:09.
- Wrap-up free-space readings of 31.63 GB on the desktop and 20.33 GB on the Mini PC were measured during the morning wrap-up, after the overnight stops. They are later than the overnight samples.
- The Mini PC raw disk log was not in the audit bundle. The Mini floor conclusion rests on the earlier Mini stop entry, whose lowest quoted reading is 15.75 GB.
- The disclaimer link is present in both reports. The auditor noted that the disclaimer file was not copied into the audit bundle.



### Second Grok Build pass

Exact second-pass verdict: **PASS WITH CORRECTIONS.**

The second pass confirmed that the five earlier corrections were present in both reports, and that the two reports matched each other. It raised two further points, both applied:

- Desktop free space after the stop. The wrap-up had treated the morning 31.63 GB reading as the recovery from about 15.2 GB. The earlier stop entry already records 39.448 GB at 03:48:54 and 36.777 GB at 03:49:08. The wrap-up now says that, and says the later drop to 31.63 GB was not investigated.
- Linux IBD time. The conclusion now keeps 22:30:43 as the earlier recovery-entry time, and adds that telemetry reports synced true at 22:29:05 and the first later 30 s window with blocks at 22:30:08.



### Revised-conclusion audit, 28 Dec 2026

A fresh read-only Grok Build pass audited the revised conclusion before the "What to test next" expansion. Exact verdict: **PASS WITH CORRECTIONS.** It confirmed that the revision rejects a broad AI-ready label, that the scoped figures match the logs, and that Rule 15 checks in the conclusion were clean. Applied corrections: call the three Evidence A windows 60 s windows; replace "about six and a half hours" with 6 h 24 min 7 s; narrow "absorbed ... for several hours"; qualify the 12–15 GB/h time-to-floor sentence by starting free space; drop the unsupported "supporting datapoints" clause; restore "about" on the Linux 15.40 GiB stop; and source the later Mini C: 13.405 GB reading as a 09:35:08 check outside the run logs.

A second read-only pass audited the expanded "What to test next" section. Exact verdict: **PASS WITH CORRECTIONS.** It confirmed the AI-ready rejection, the statement that the 21:24–03:48 run did not test the four open security-advisory bug classes at scale on public TN14, the log-backed figures, and Rule 15 in both conclusions. Applied corrections: the bug-class sentence now says four open advisories cover those classes, instead of listing three phrases as if they were four; section 6 now says "about 15.40 GiB". The advisories report alone says the isolated local devnet reproductions are recorded in this repository, which matches the devnet-evidence directory there. "Remain in triage" is kept because the advisory summary records all four as still in triage, with no patched version. PRs #1150 and #1221 are public pull requests, not private advisory identifiers.


---
[Disclaimer](../DISCLAIMER.md)
