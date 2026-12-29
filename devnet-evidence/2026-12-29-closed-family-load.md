# Closed family load, 29 December 2026

**We keep testing closed, in a closed environment. We have never tested these advisories on TN14.**

This page separates three results that were easy to blur together, and records the closed family load that is still running. None of the four advisories is marked patched.

## The library test

On `546fd3cd`, a transaction left in both the orphan pool and the ready pool, then selected for byte-cap eviction, still trips the fatal assert in `validate_and_insert_transaction.rs`. The 1000-filler case was `mempool bytes size: 515028, max: 514514`, with the count side still far under its maximum (`1002` against `1000000`). `remove_transaction` returns after deleting the orphan copy, so the ready-pool bytes are not freed and the following size check aborts. Inside `kaspad` that abort exits the process. The library test builds both copies directly. It does not show that a normal submit sequence creates them.

## The 24 December TN10 aborts

The desk and Mini logs show that same assert, on the byte-cap side, while eviction was already running. Morning eviction started at 06:52 and the processes died at 06:54:52 and 06:55:11. The evening run evicted from 18:26:51 and died at 18:27:54. Eviction in those windows was hundreds of transactions per 10 seconds. Inflow was payment rails plus a P2P burst of large transactions. The Mini node took that burst entirely from P2P. The lines do not name the transaction that was being removed. They show the assert and the byte counts. They do not, by themselves, prove the removed transaction was in both pools.

## One closed process, RPC only

A later loopback `kaspad` on `546fd3cd`, `--ram-scale=0.1` (100 MB byte cap), took a different path and stayed up.

- A child submitted before its parent entered the orphan pool only. Submitting the parent removed that orphan and left the child in the ready pool only. Submitting the child again was rejected as already in the mempool.
- The pool was then filled with independent large transactions. Further equal-feerate transactions were rejected because the mempool was full of higher-priority transactions. One higher-feerate transaction was accepted. The log had no eviction line and no panic line.
- Both replace-by-fee ghost shapes were accepted into the ready pool. Template requests still returned. The info log showed no template error.
- `getInfo` mempool count stayed at 0 for the whole of that run. That counter is refreshed when a block is processed, and that run mined no blocks. A direct lookup showed the transactions were in the pool. An empty `getInfo` was not an empty mempool.

The process was stopped on purpose after that run. The stop is not a crash. There is no panic line in that log.

## Why that RPC load cannot reach the assert

Eviction only selects ready transactions that arrived at low priority. Low priority is the P2P path. An RPC submit is high priority. `limit_transaction_count` walks low-priority transactions only. If the mempool is full of RPC transactions, a newcomer is rejected with "full with transactions with higher priority" even when its feerate is higher. Nothing is removed, so the byte-cap assert is not on that path.

The first two minutes of a closed family flood, still RPC only, matched that. Parents and children were submitted together, with a grandchild and mixed fees. The high-priority orphan pool sat at its cap of 500, and the node logged that warning. Full-pool rejects and orphan-pool rejects climbed into the thousands. Blocks were accepted. Template time on this build stayed a few milliseconds. This build has the sighash cache, so those times are not a `GHSA-c8wc` measurement. Probes 80 ms after each family found the child in the ready pool only, or in neither pool. Zero probes found it in both. The node log contained no "were evicted" line and no panic.

## Two closed nodes, eviction running

The load was then split. One extra loopback node peered only with the first. Both are devnet, `--ram-scale=0.1`, with proof-of-work skipped so a template can be submitted, and with unsynced mining enabled. The public node was not a peer. Families are submitted to the second node, which relays them. Direct high-feerate transactions are submitted to the first node, which is the one that can evict low-priority transactions. The first node mined 200 blocks before this phase so the earlier high-priority fill was no longer occupying the whole cap.

Eviction on the first node then started. The logger prints a line only in a 10 second window where the eviction counter moved. Counts are the drop in ready-pool length in that window, so a removed parent and its descendants count together. The inflow columns are accepts in the same window, from the throughput line.

| Time (Europe/Brussels) | Evicted | In via RPC | In via P2P |
| --- | ---: | ---: | ---: |
| 13:58:08 | 5 |  |  |
| 13:58:18 | 78 | 71 | 34 |
| 13:58:28 | 154 | 76 | 4 |
| 13:58:38 | 450 | 80 | 233 |

The second node evicts as well. It receives the families by RPC and also receives relayed transactions from the first node, and those relays are low priority on arrival. Its early windows were 14, 57, 34, 72, then 324 at 13:58:29.

## Through 14:02, still no assert

A scan at 14:02 Europe/Brussels counted every eviction line since this phase began: 15 windows on the first node, summing to 3196, and 25 windows on the second node, summing to 6079. Neither log contains `panicked at`, `Exiting`, or the byte-cap assert text. Template submits on the mined node were still accepted. Membership probes were still `both_immediate=0` and `both_settled=0`. Two resubmits were accepted by the RPC, and the later probe still did not see a transaction in both pools.

Eviction is bursty, and the bursts line up with P2P accepts:

| Time | Node | Evicted | In via RPC | In via P2P |
| --- | --- | ---: | ---: | ---: |
| 13:59:29 | second | 1685 | 23 | 1685 |
| 13:59:38 | first | 446 | 86 | 359 |
| 14:00:48 | first | 516 | 4 | 530 |
| 14:00:49 | second | 1711 | 68 | 1711 |
| 14:01:48 | first | 529 | 4 | 515 |
| 14:01:49 | second | 817 | 0 | 817 |
| 14:02:38 | first | 530 | 12 | 530 |

Between those bursts the first node's P2P inflow was 0 and it logged no eviction. The spacing of the ~500-transaction bursts is about a minute. This snapshot records that pattern. It does not yet explain the spacing.

At 320 seconds into this phase the driver had 571 parent accepts and 58755 rejects. The reject buckets were duplicate 606, mempool-full 18215, orphan-pool-full 39152, double-spend 782, fee 0. The child counter was 2963. That counter mixes child accepts on the second node with direct high-feerate accepts on the first, so it is not a population of one pool. Grandchild accepts were 296. Sampled ready-pool size was 2945. Mined templates were 26, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 289.

The orphan-pool warning explains the largest reject bucket. The node that receives the families is still logging that its high-priority orphan pool is at 500 of 500. Chained children past that cap are rejected before they become ready-pool inserts. The ready pool itself is largely high priority, because those transactions were submitted by RPC. Eviction walks low-priority transactions only, so a new RPC transaction cannot clear that occupancy. It is rejected with "full with transactions with higher priority." Mining is removing about 4 transactions per 10 seconds (0.40 unique transactions per second on the throughput line). That is why the sampled pool stays near 3000 while rejects keep climbing: the high-priority fill stays, and the low-priority relays churn.

The 100% e-tps figure on the same throughput line is a mining-efficiency sample for that small mined set. It means those few mined transactions were unique against the sampled demand. It does not mean the node accepted every submission.

This stretch had already run longer than the roughly two minutes of eviction that preceded the 24 December process exits, and both closed processes were still up at 14:02. The library assert is unchanged. The 24 December lines are unchanged. The run is planned for five hours from the start of this phase. Later sections will be appended from the same counters.

## Through 14:22, same picture at a larger count

A scan at 14:22 Europe/Brussels counted 67 eviction windows on the first node, summing to 19047, and 108 windows on the second node, summing to 33091. The first node's largest window was 1224 at 14:21:39, in the same 10 seconds as 1224 P2P accepts and 4 RPC accepts. The second node's largest window was still 1711 at 14:00:49. A later second-node window was 1306 at 14:21:40. The early ~500-transaction bursts were the first minutes of the run. Later bursts are larger, and they still land in the same window as the P2P accepts. Mined output on the throughput line stayed at 4 transactions per 10 seconds.

At 1471 seconds into this phase the driver had 2233 parent accepts and 281201 rejects. The reject buckets were duplicate 10388, mempool-full 97373, orphan-pool-full 164527, double-spend 8913, fee 0. The mixed child counter was 3531. Grandchild accepts were 422. Four resubmits had been accepted by the RPC. Membership probes were still `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 2946, against 2945 at the 320 second mark. Mined templates were 122, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 385.

The family-receiving node was still logging the high-priority orphan pool at 500 of 500 at 14:22. Neither log contained `panicked at`, `Exiting`, or the byte-cap assert text. Both closed processes were still up. Disk space was not under pressure. The sampled pool staying near 3000 while the eviction sums climbed by tens of thousands is the same mechanism as the first minutes: low-priority relays are removed, and the high-priority fill is what mining slowly drains.

## Through 14:51, about one hour in

A scan at 14:51 Europe/Brussels counted 143 eviction windows on the first node, summing to 69075, and 235 windows on the second node, summing to 65202. The first node's largest window was now 2167 at 14:50:50, in the same 10 seconds as 2125 P2P accepts and 3 RPC accepts. The second node removed 1023 in the following window, with 1025 P2P accepts. Its largest window of the whole run was still 1711 at 14:00:49. Mined output stayed at 4 transactions per 10 seconds.

At 3232 seconds into this phase the driver had 4507 parent accepts and 622677 rejects. The reject buckets were duplicate 29272, mempool-full 226003, orphan-pool-full 348923, double-spend 18479, fee 0. The mixed child counter was 4236. Grandchild accepts were 465. Eight resubmits had been accepted by the RPC. Membership probes were still `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 3013, against 2946 at 14:22. Mined templates were 269, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 532.

The family-receiving node was still logging the high-priority orphan pool at 500 of 500. Neither log contained `panicked at`, `Exiting`, or the byte-cap assert text. Both closed processes were still up. About an hour of this eviction has now passed, against the roughly two minutes that preceded the 24 December process exits.

## Through 15:22, still the stock binary

A scan at 15:22 Europe/Brussels counted 221 eviction windows on the first node, summing to 155989, and 374 windows on the second node, summing to 93665. The largest window on the first node was 3117 at 15:18:51. The paired window at 15:20:01 removed 3111 in the same 10 seconds as 3107 P2P accepts and 4 RPC accepts. The second node's largest window of the run was still 1711 at 14:00:49. Mined output stayed at 4 transactions per 10 seconds.

At 5103 seconds the driver had 6534 parent accepts and 985445 rejects. The reject buckets were duplicate 53096, mempool-full 364710, orphan-pool-full 541211, double-spend 26428, fee 0. The mixed child counter was 4924. Grandchild accepts were 515. Ten resubmits had been accepted by the RPC. Membership probes were still `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 2947. Mined templates were 424, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 687.

Neither log contained `panicked at`, `Exiting`, or the byte-cap assert text. This process is still the stock `546fd3cd` binary. A separate in-library recheck of a local patch is recorded in the [per-advisory status](2026-12-29-per-advisory-status.md). That patch was not loaded into these nodes.

## Disk floor at 15:36, then the same stock binary again

At 15:36 Europe/Brussels the closed-test disk floor stopped both closed nodes and the driver. Neither log contained `panicked at`, `Exiting`, or the byte-cap assert text. The last driver line of that window was elapsed 5964 s: 7737 parent accepts, 1151902 rejects, duplicate 65516, mempool-full 430328, orphan-pool-full 626341, double-spend 29717, fee 0. The mixed child counter was 5247. Grandchild accepts were 527. Twelve resubmits had been accepted by the RPC. Membership probes were still `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 2946. Mined templates were 496, with 0 rejects and 0 template errors. Virtual DAA score was 759. The last eviction line before the stop removed 3434 transactions at 15:36:12.

The same stock `546fd3cd` binary was started again on the same closed datadirs. A scan at 15:54, counting every eviction line in the logs, found 262 windows summing to 203350 on the first node and 464 windows summing to 109956 on the second. The first node's new line at 15:54:14 removed 68. The second node's largest window of the whole log was still 1711 at 14:00:49, and its latest line at 15:54:24 removed 2. The new driver window, which starts its own counters, was at 350 s: 475 parent accepts, 65219 rejects, duplicate 567, mempool-full 16343, orphan-pool-full 47726, double-spend 583, fee 0. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1643. Mined templates were 29, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 788.

No panic line appeared in either segment. The local price measurement for `OpSigHash` is in the [per-advisory status](2026-12-29-per-advisory-status.md). That charge was not loaded into these nodes.

## Through 16:21, same processes

The peer node's log rotated at 16:14:49. The process did not restart. The rotated segment holds 555 eviction windows summing to 142973, and its last line removed 1503 at 16:14:45. The live segment, counted at 16:21, holds 28 windows summing to 8831. Together that is 583 windows and 151804 evictions. The largest peer window in the whole history is still 1711 at 14:00:49. The live segment's largest line removed 1487 at 16:15:45, and its latest line at 16:21:25 removed 5.

The first node's log did not rotate. At the same scan it had 310 windows summing to 229873. Its largest line is still 3434 at 15:36:12. Its latest line at 16:21:45 removed 3. Both nodes had an eviction line inside the last minute.

The restarted driver window was at 1961 s: 2269 parent accepts, 381045 rejects, duplicate 11368, mempool-full 97951, orphan-pool-full 263892, double-spend 7834, fee 0. The mixed child counter was 4613. Grandchild accepts were 468. Five resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1647. Mined templates were 163, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 922. Neither log contained `panicked at`.

## Through 16:52, same processes

A scan at 16:52 found 384 eviction windows on the first node, summing to 292360. The largest line is still 3434 at 15:36:12. Two later windows removed 2596 at 16:51:17 and 2592 at 16:52:27. The peer history, rotated segment plus live segment, is 720 windows summing to 196106. The rotated segment is unchanged at 555 windows and 142973. The live segment's latest line at 16:52:47 removed 4. The peer process is the same one that was started at 15:48.

The driver window was at 3853 s: 5397 parent accepts, 755680 rejects, duplicate 28275, mempool-full 207848, orphan-pool-full 505248, double-spend 14309, fee 0. The mixed child counter was 5398. Grandchild accepts were 536. Fourteen resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1650. Mined templates were 320, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1079. Neither log contained `panicked at`.

## Through 17:21, same processes

A scan at 17:21 found 448 eviction windows on the first node, summing to 365522. The largest line is still 3434 at 15:36:12. The 17:20:29 window removed 2594 and the 17:21:19 window removed 2572. The latest line, at 17:21:29, removed 5. The peer history, rotated segment plus live segment, is 864 windows summing to 237018. The rotated segment is unchanged at 555 windows and 142973. The live segment's latest line at 17:21:48 removed 4. The peer process is still the one started at 15:48.

The driver window was at 5584 s: 7497 parent accepts, 1098318 rejects, duplicate 49705, mempool-full 314562, orphan-pool-full 713941, double-spend 20110, fee 0. The mixed child counter was 6124. Grandchild accepts were 613. Sixteen resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1646. Mined templates were 464, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1223. Neither log contained `panicked at`.

## Through 17:51, same processes

A scan at 17:51 found 500 eviction windows on the first node, summing to 431263. The largest line is still 3434 at 15:36:12. The 17:50:40 window removed 1592, and the latest line at 17:50:50 removed 53. The peer history, rotated segment plus live segment, is 1020 windows summing to 278496. The rotated segment is unchanged at 555 windows and 142973. The live segment's latest line at 17:51:29 removed 2. The peer process is still the one started at 15:48.

The driver window was at 7375 s: 9810 parent accepts, 1452611 rejects, duplicate 73244, mempool-full 416533, orphan-pool-full 935447, double-spend 27387, fee 0. The mixed child counter was 6880. Grandchild accepts were 650. Twenty-two resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1647. Mined templates were 613, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1372. Neither log contained `panicked at`.

## Through 18:21, same processes

The peer log rotated again at 18:10:09. The process did not restart. The oldest rotated segment is still 555 windows summing to 142973. The segment that closed at 18:10 is 565 windows summing to 160172, and its last line removed 1 at 18:10:00. The live segment, counted at 18:21, is 61 windows summing to 16117. Together that is 1181 windows and 319262 evictions. The live segment's largest line removed 1343 at 18:15:21, and its latest line at 18:21:51 removed 5.

The first node's log did not rotate. At the same scan it had 555 windows summing to 484806. Its largest line is still 3434 at 15:36:12. Three later windows removed 1507 at 18:19:52, 1487 at 18:20:52, and 1471 at 18:21:52.

The driver window was at 9187 s: 11960 parent accepts, 1810694 rejects, duplicate 94033, mempool-full 506027, orphan-pool-full 1176378, double-spend 34256, fee 0. The mixed child counter was 7664. Grandchild accepts were 692. Twenty-nine resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1646. Mined templates were 764, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1523. Neither log contained `panicked at`.

## Through 18:51, same processes

A scan at 18:51 found 623 eviction windows on the first node, summing to 518898. The largest line is still 3434 at 15:36:12. The latest line at 18:51:33 removed 1. The peer history is 1346 windows summing to 357571. The two rotated segments are unchanged: 555 windows and 142973 through 16:14, and 565 windows and 160172 through 18:10. The live segment's latest line at 18:51:42 removed 1218. The peer process is still the one started at 15:48.

The driver window was at 10978 s of its 12000 s run: 14591 parent accepts, 2165070 rejects, duplicate 111868, mempool-full 580993, orphan-pool-full 1430008, double-spend 42201, fee 0. The mixed child counter was 8492. Grandchild accepts were 755. Thirty-seven resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1646. Mined templates were 913, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1672. Neither log contained `panicked at`.

## Final line at 12000 s

The restarted driver reached its planned end and wrote one final line: elapsed 12000 s, 15819 parent accepts, 2366933 rejects, duplicate 121280, mempool-full 615923, orphan-pool-full 1583303, double-spend 46427, fee 0. The mixed child counter was 8912. Grandchild accepts were 783. Thirty-eight resubmits had been accepted by the RPC. Membership probes were `both_immediate=0` and `both_settled=0`. Sampled ready-pool size was 1639. Mined templates were 998, with 0 rejects, 0 template errors, and 0 templates slower than one second. Virtual DAA score was 1757.

After that line the closed nodes were stopped on purpose. Neither log contained `panicked at`, `Exiting`, or the byte-cap assert text. A scan of the logs at the stop found 663 eviction windows on the first node, summing to 532022. The largest line is still 3434 at 15:36:12. The latest first-node line at 19:07:54 removed 628. The peer history, both rotated segments plus the live file, is 1429 windows summing to 377991. The rotated segments are unchanged at 555 windows / 142973 and 565 windows / 160172. The live segment's latest line at 19:08:43 removed 1143.

This restarted window ran from 15:48 to its planned end with sustained low-priority eviction, a ready-pool sample that stayed near 1640, and no transaction found in both pools. The process-exit evidence for the byte-cap assert remains the 24 December logs. The in-library assert stands. The stock binary was not patched.

## What would change the wording

If either closed process exits on the byte-cap assert, this page will record that line and the counters around it. If this eviction continues for the rest of the run with no assert and no transaction found in both pools, the live process-exit evidence stays the 24 December logs, and the dual-membership mechanism stays the library test.

## What this run is not

- Not a test on TN14, and not a test against the public node.
- Not a measurement of uncached `OpSigHash`. This binary is `546fd3cd`.
- Not a comment on PR #1150, PR #1233, issue #1215, issue #1212, or any private advisory.

---
[Disclaimer](../DISCLAIMER.md)
