# Track B results — isolated local devnet audit (2026-12-26)

Run with Grok Bot. Strictly local: isolated devnet only (loopback loopback, `--devnet --nodnsseed --disable-upnp`), no public peers, nothing committed to a shared branch, pushed, or posted. All times are Brussels local time, to the second.

Trees: master `2607c462`, PR #1150 `3550f8d5`, PR #1221 `6b616f70`, PR #1229 `46ace47e`, origin/tn14 `423664c5`. Local throwaway merge of #1221 + #1150: `88f5eef0` (not for push).

## 1. PR #1229 (verbose fee estimate, fixes #1220)

**Real-consensus integration test** (TestConsensus, devnet params), logs `logs/1229-itest-master.log` (finished 10:41:43) and `logs/1229-itest-pr1229.log` (finished 10:41:49):

| step | master | PR #1229 |
|---|---|---|
| coinbase-only template | -1 / -1 / -1 | -1 / -1 / -1 |
| three 1-in/1-out txs, storage mass 0 | **inf / inf / inf** | 307.8817733990148 / 615.7635467980296 / 1231.527093596059 (finite) |
| mixed template, 5 non-coinbase txs | min 264.0070401877383, median **inf**, max **inf** | 197.39439399921042 / 307.8817733990148 / 1231.527093596059, exact match to calculated_feerate |
| after mining, ready 0 | -1 / -1 / -1 | -1 / -1 / -1 |

**Live isolated kaspad, master, first run** (`logs/1229-node-master.log`, 11:12:46–11:32:20): empty mempool 11:12:47 gave -1/-1/-1. After 1100 blocks (11:32:14), three small txs at 11:32:16 gave 20000000 / 20166666.666666668 / 20333333.333333332; mixed at 11:32:17 gave the same; after drain at 11:32:20, -1/-1/-1. Rerun with template inspection (`logs/1229-node-master-rerun.log`, 11:34:32–11:34:46) showed those txs had template storage_mass 3, so master divided by 3 and stayed finite. That run did not reach the zero-storage-mass case.

**Live isolated kaspad, zero-storage-mass txs** (fees lowered to 1,000,000–1,200,000 for the small txs and 8,000,000–8,500,000 for the 20 KB payload txs; every non-coinbase template tx had storage_mass 0):

| step | master `2607c462` (`logs/1229-node-master-lowfee.log`) | PR #1229 `46ace47e` (`logs/1229-node-pr1229-lowfee.log`) |
|---|---|---|
| coinbase-only | 11:35:22: -1 / -1 / -1 | 11:35:40: -1 / -1 / -1 |
| 3 small txs, storage mass 0 | 11:35:24: **inf / inf / inf** | 11:35:42: 615.7635467980296 / 677.3399014778325 / 738.9162561576354 |
| mixed, 5 txs, storage mass 0 | 11:35:26: **inf / inf / inf** | 11:35:44: 197.39439399921042 / 615.7635467980296 / 738.9162561576354 |
| after drain | 11:35:32: -1 / -1 / -1 | 11:35:49: -1 / -1 / -1 |

Both nodes listened only on loopback:<port>–<port>, with 0 non-loopback connections. Master stopped 11:35:32, PR #1229 stopped 11:35:50.

**All-or-nothing** (unit test on #1229, `logs/1229-unit-pr1229.log`, 11:39:22–11:39:23): all good gives Some((1.0638, 2.1277, 3.1915)); one zero-mass tx among three gives None, so all three verbose fields stay -1. The 4 `feerate_stats_*` tests pass.

Result: master reproduces inf on zero-storage-mass templates, both in the integration test and on a live local node. PR #1229 returns finite values that match calculated_feerate. Empty and drained templates return -1 on both. One bad tx makes all three fields -1 on #1229.

## 2. PR #1221 + PR #1150

Merge: production files merged cleanly; the only conflict was `mining/src/manager_tests.rs`, resolved locally. Merged suite 60 passed, 0 failed (10:44:36–10:45:47). Recheck of merged `88f5eef0` with probes: 67 passed, 0 failed (11:39:31–11:39:32).

High-priority grandchild protection (probes 10:42:40–10:43:55, merged 10:45:50, recheck 11:39:25):
- master and #1150: count cap and byte cap both evict gp, p and the high-priority grandchild, keep filler.
- #1221 and merged: both caps keep gp, p and g(high), evict filler, accept newcomer. **Protection works under both caps.**

**Gap A** (root_fr 149253.73, child_fr 148.51, newcomer_fr 49751.24; byte limit 21541):
- count cap and byte cap, master, #1150, #1221, merged: `RejectMempoolIsFull`, root and child stay, newcomer rejected. **Gap A reproduces on #1221 and on the merge.**
- variant (second root): master and #1150 accept the newcomer and evict r1+c1; #1221 and merged reject, everything stays.

**Shared child, dual parent** (limit 22778, newcomer 22514; shared logs 10:44:00–10:44:08, merged 10:45:50, recheck 11:39:25):
- both parents below newcomer (B feerate 9950.25 < 13512.90): master and #1150 `RejectMempoolIsFull` (master counts only root bytes); #1221 and merged Ok, a/b/c removed, newcomer accepted.
- expensive second parent (B feerate 199004.98 > newcomer): all four `RejectMempoolIsFull`, a/b/c stay. On #1221 the Gap A early return happens to protect expensive B.

Candidate fixes, staged locally only:
- Naive (`patches/gapA-candidate-fix-on-1221.diff`, remove the early return), 10:44:16–10:44:19: Gap A count/byte become Ok, but shared expensive-B becomes Ok and evicts a, b and expensive B. **Harmful side effect; not recommended.**
- Marginal (`patches/gapA-marginal-candidate-fix-on-1221.diff`: remove the early return, skip ids already in `evicted_ids` when summing the combined fee/mass, and `continue` if total_mass == 0), 10:44:27–10:44:30, recheck 11:39:25, full suite 67 passed, 0 failed 11:39:29–11:39:31: Gap A count and byte Ok (root and child removed, newcomer accepted); variant Ok with r2/c2 evicted and r1/c1 kept; grandchildren still protected under both caps; shared both-below Ok; shared expensive-B still `RejectMempoolIsFull` with a/b/c kept. `cargo fmt` differs only in the appended probe tests, not in production code. **Cleaner local candidate, tested on these probes only; not posted.**

## 3. Issue #1212 (`OrphanPool::remove_redeemers_of`)

Real-consensus repro, rechecked 11:38:01–11:38:19 on #1150, clean master and tn14 (`logs/1212-*-recheck.log`): after RBF of P, G still in orphan_pool = true; inserting X returns accepted [X, G]; G is not in the mined block (StatusUTXOValid); G stays in the tx pool across 5 template rounds; congested low-rejection leaves G; high-rejection and high-priority revalidation clear it. **Bug present on master, #1150 and tn14.**

Candidate fix on master (`patches/issue1212-candidate-fix-on-master.diff`): step C G still in orphan_pool = false; the fixed-expectation test passes: accepted only X, G in tx_pool false, G in orphan false (recheck 11:38:19–11:38:25). Edge probes 10:47:14–10:47:15: to52a and to52b chain fixed; to52c resubmit dual membership (tx_pool and orphan both true) remains, which is the #1150 issue, not #1212. kaspa-mining suite with the fix: 59 passed, 0 failed (10:46:49–10:46:52).

## 4. Four private local-only items

| item | current master `2607c462` | origin/tn14 `423664c5` | local patch staged and tested |
|---|---|---|---|
| GHSA-hgp8-hvrg-f3vj (dual orphan/tx pool membership, byte-cap panic) | **still applies**: panic at `validate_and_insert_transaction.rs:123:13`, "mempool bytes size: 1028, max: 514" (11:36:14–11:36:56) | **still applies**: same panic at :123 (11:36:56) | **yes**: PR #1150 head passes, orphans 0 after second insert (11:36:56–11:36:57). The #1212/W2-1/finding2 local patches do not fix it (master with those patches still panics, line moved to :135, 11:36:57). |
| GHSA-f7g8-7mq5-3hq4 (finding 2, self/ancestor RBF ghost) | **still applies**: direct Ok, P removed, R stays; descendant Ok, P and C removed, R stays (11:36:14–11:36:56) | **still applies**: same (11:36:56) | **yes**: `finding2-self-rbf-ancestor-conflict.patch` on master, both cases `RejectImpossibleOutpoint`, P/C stay, R not inserted (11:36:57). #1150 alone does not fix it (11:36:56). |
| GHSA-gfj4-jqfp-c899 (W2-1, confirmed-UTXO spend, stale orphan unorphaned) | **still applies**: o_in_tx_pool=true o_in_accepted=true (11:37:02–11:37:31) | **still applies**: true/true (11:37:31–11:37:47) | **yes**: `w2-1-orphan-stale-utxo-unorphan-repopulate.patch` on master, false/false, test passes (11:37:47–11:38:01). |
| GHSA-c8wc-jm6v-x83p (OpSigHash unpriced hashing) | not applicable: OpSigHash absent on master (0 definitions) | **still applies**: scenario A 649.86 ms, used_script_units 2,340,041, 615.0 MB hashed; scenario B 1507.35 ms, 1501.8 MB hashed per block (11:38:32–11:39:13) | **staged, partly green**: `patches/0001-txscript-price-opsighash-uncached-hashing.patch`, scenario A used_script_units 5,834,340,041; scenario B 324,879,323 per tx (11:39:15–11:39:17). txscript lib tests 175 passed, 1 failed (11:39:17–11:39:18): `test_sighash_opcode_matches_checksig_for_each_flag` expects a 33-unit budget and now gets `ExceededCommittedScriptUnits { used: 2400, limit: 33 }`. That test's budget needs updating for the new charge. |

## Notes

- Incidental, from the existing wave2 test file, not one of the four items and not claimed as new: `wave2_f2_sequence_lock_unaccepted_daa_score_wraparound` accepted a child with a 50-block relative lock on an unconfirmed parent (pov_daa_score 1010, insert Ok) on clean master, tn14 and patched master (11:37:02–11:38:01). Not investigated further here.
- Temporary local devnet kaspad processes: none running at 11:39:32.
- No new finding is proposed for disclosure from this track.
