# GHSA-hgp8-hvrg-f3vj — P2P-triggerable kaspad panic on mempool byte-cap eviction due to orphan_pool/transaction_pool dual membership (validate_and_insert_transaction.rs:123)

> **PRIVATE ARCHIVE — DO NOT PUBLISH.** This file reproduces an unpatched, unpublished private GitHub security advisory. It must stay in this private repository until upstream maintainers patch and publish the advisory.

Snapshot fetched live from GitHub at 2026-12-27 17:40:48 Brussels (UTC+1) via `gh api /repos/kaspanet/rusty-kaspa/security-advisories/GHSA-hgp8-hvrg-f3vj`.

## Live GitHub fields

| Field | Value |
| --- | --- |
| GHSA ID | `GHSA-hgp8-hvrg-f3vj` |
| Advisory URL | https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-hgp8-hvrg-f3vj |
| Title (summary) | P2P-triggerable kaspad panic on mempool byte-cap eviction due to orphan_pool/transaction_pool dual membership (validate_and_insert_transaction.rs:123) |
| Severity | medium |
| State | `triage` |
| Submission accepted | false |
| CVE | — (null) |
| CVSS vector / score | — (null) / — (null) |
| CWEs | CWE-617 (Reachable Assertion) |
| Author / reporter | `STP-KAS` |
| Created (submitted) | 2026-12-24 21:33:50 Brussels (UTC+1) · source `2026-12-24T20:33:50Z` |
| Updated | 2026-12-24 21:33:50 Brussels (UTC+1) · source `2026-12-24T20:33:50Z` |
| Published | — (null) |
| Closed | — (null) |
| Withdrawn | — (null) |
| Thread comments | 1 |

## Affected packages

| Ecosystem | Package | Vulnerable range | Patched versions |
| --- | --- | --- | --- |
| rust | `kaspa-mining` | `<= 2.3.0` | — (null, no patched version recorded) |

## Cross-references

- Public Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — state `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) · source `2026-12-25T12:15:14Z`, 0 comments.
- Public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — state `closed`, merged `true` at 2026-12-27 13:15:12 Brussels (UTC+1) · source `2026-12-27T12:15:12Z`, base `tn14`.
- Relation: No reference to Issue #1215 or PR #1233 appears in this advisory's body or thread comments. (The body and follow-up reference open upstream PR #1150, *mempool: remove orphan copy on tx pool insert*, which is still open and unmerged as of this snapshot.)

## Description (exact body from GitHub)

<!-- BEGIN EXACT GITHUB DESCRIPTION -->
### Description and Potential Impact

Under sustained mempool byte-cap pressure, `kaspad` can hit the fatal `assert!` in `mining/src/mempool/validate_and_insert_transaction.rs:123:13` and terminate.

**Mechanism:** When a transaction initially enters `orphan_pool` and later enters `transaction_pool` without clearing its stale entry in `orphan_pool`, the transaction exists in both pools simultaneously. Later, when `transaction_pool` reaches `mempool_size_limit` and `MakingRoom` eviction selects that ready transaction, `remove_transaction` removes only the orphan copy and returns early. As a result, `transaction_pool` remains above `mempool_size_limit` and hits the fatal size assertion.

**Potential impact:** Node availability / remote crash via ordinary P2P transaction relay under mempool byte-cap pressure. On Kaspa Testnet-10 (TN10), a node receiving zero transactions via RPC (`in: 0 via RPC`, 100% P2P relay) hit the same panic 19.2 seconds after our primary desk node. We make no consensus claim and no mainnet claim.

*(Note: Technical analysis, reproduction, and report drafting were performed by TN10 ops / Grok Bot on stp's Kaspa Testnet-10 hosts.)*

---

### Affected Revision, Component, and Configuration

- **Revision:** `v2.3.0` / current `master` commit `2607c4629fe3eddad4e957247c6955358fc96e04`
- **Component:** `kaspa-mining` (`mining/src/mempool/validate_and_insert_transaction.rs:123:13`, `mining/src/mempool/remove_transaction.rs`, `mining/src/mempool/orphan_pool`)
- **Configurations observed crashing on TN10 (24 Dec 2026, Windows 11 Pro hosts, times in UTC+1 Brussels local time):**
  1. **Desk node (`--ram-scale=1.0`, `1,000,000,000` B cap), morning `06:54:52.340`:**
     `panicked at mining\src\mempool\validate_and_insert_transaction.rs:123:13`
     `Transactions in mempool: 5974, max: 1000000, mempool bytes size: 1000056112, max: 1000000000`
  2. **Mini PC node (`--ram-scale=0.4`, `400,000,000` B cap, `in: 0 via RPC`, 100% P2P relay), morning `06:55:11.586` (`19.2 s` after desk):**
     `panicked at mining\src\mempool\validate_and_insert_transaction.rs:123:13`
     `Transactions in mempool: 1737, max: 400000, mempool bytes size: 400083566, max: 400000000`
  3. **Desk node (`--ram-scale=1.0`, `1,000,000,000` B cap), evening `18:27:54.969`:**
     `panicked at mining\src\mempool\validate_and_insert_transaction.rs:123:13`
     `Transactions in mempool: 6057, max: 1000000, mempool bytes size: 1000143961, max: 1000000000`

*(Because live node logs do not log the individual evicted txid, our claim for the three live TN10 aborts is: same assert, same magnitude, mechanism reproduced deterministically in a unit test on stock `v2.3.0`.)*

---

### Steps / Minimal Example to Reproduce

Reproduced deterministically on unmodified `v2.3.0` (`2607c4629fe3eddad4e957247c6955358fc96e04`) via a `kaspa-mining` unit test:

1. Insert a transaction `T1` whose parent UTXO is missing so `T1` is placed in `orphan_pool`.
2. Make `T1`'s parent available and insert `T1` again into `transaction_pool` (leaving `T1` present in both `orphan_pool` and `transaction_pool`).
3. Set `mempool_size_limit` to the estimated byte size of `T1` (e.g. `514` B) while `maximum_transaction_count` remains well above `1`.
4. Insert a higher-fee transaction `T2` that triggers `MakingRoom` byte-cap eviction, selecting `T1`.
5. `remove_transaction` removes only the `orphan_pool` copy of `T1` and returns early; `transaction_pool` stays over `mempool_size_limit` and panics at `mining/src/mempool/validate_and_insert_transaction.rs:123:13`.

A self-contained shell reproduction script (cloning `v2.3.0` and running this exact unit test) is available at:
`https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-24-v230-mempool-byte-cap-repro.sh`

---

### Suggested Mitigation or Fix

- **Preferred upstream fix (already open):** Existing PR `https://github.com/kaspanet/rusty-kaspa/pull/1150` (*"mempool: remove orphan copy on tx pool insert"* by `atharaldsen`, opened 14 Oct 2026, updated 19 Dec 2026, still OPEN) already fixes this exact dual-membership root cause cleanly:
  - Unconditionally calls `self.orphan_pool.remove_orphan(&transaction_id, false, TxRemovalReason::Unorphaned, "")?` before `add_transaction` in `mining/src/mempool/validate_and_insert_transaction.rs`.
  - Adds an owner check in `mining/src/mempool/model/utxo_set.rs` (`MempoolOutpointSpenders::remove_transaction`).
  - Adds three regression tests in `mining/src/manager_tests.rs`.
- **What this report adds to PR #1150:** PR #1150 and its earlier reference focus on the transaction-count side (`maximum_transaction_count`). Our 24 Dec 2026 TN10 observations show the exact same assert firing on the **byte-cap** side (`mempool_size_limit`) on stock `v2.3.0`, including on a P2P-only node (`0` RPC inflow).
- **Local validation work:** Before noticing PR #1150, we also tested a local 3-file patch sketch clearing the orphan copy on `transaction_pool` insert plus a byte-cap regression test (`53 passed; 0 failed` in `kaspa-mining` lib tests), and we are currently running a private patched-binary mixed-rails validation run on TN10 (which we are keeping private and not pushing to public GitHub).

---

### Prior / External Disclosure

Yes — for full transparency, related details were already public before we were pointed to `SECURITY.md`:

1. **Open upstream PR `#1150`:** `https://github.com/kaspanet/rusty-kaspa/pull/1150` has been publicly visible since 14 Oct 2026 (addressing the same dual-membership bug on the transaction-count cap, referencing `STP-KAS/what-limits-tx-rate`).
2. **Public TN10 notes in `STP-KAS/tn-master`:** Earlier today (24 Dec 2026), before being pointed to `SECURITY.md`, we published our TN10 investigation notes and repro script in `https://github.com/STP-KAS/tn-master` (`history-of-runs/2026-12-24-v230-mempool-byte-cap-investigation.md`, `docs/2026-12-24-v230-mempool-byte-cap-upstream-draft.md`, `docs/2026-12-24-v230-mempool-byte-cap-repro.sh`) and sent a short Telegram note to Ori Newman.
3. We have **not** opened any public GitHub issue, discussion, or PR on `kaspanet/rusty-kaspa`, have paused pushing any further material on this issue to public repositories, and will submit any future suspected `kaspad` vulnerabilities privately through GitHub Security Advisories first.
<!-- END EXACT GITHUB DESCRIPTION -->

## Advisory thread comments (1)

### Comment 1 — `STP-KAS` — 2026-12-24 21:47:57 Brussels (UTC+1) · source `2026-12-24T20:47:57Z`

<!-- BEGIN EXACT GITHUB COMMENT 1 -->
Follow-up verification (24 Dec 2026, run with Grok Bot on Linux, no commits/pushes to any repo):

We checked out open PR #1150 (`3550f8d5beb385cfe444230efd1915e33175e441`) and ran our byte-cap dual-membership regression test (`test_repro_orphan_pool_duplicate_eviction_panic`) directly against it:

- **Unmodified PR #1150 (`cargo test -p kaspa-mining --lib`):** `56 passed; 0 failed` (`0.99s`)
- **With our byte-cap test added unchanged at the end of `mining/src/manager_tests.rs`:**
  - `After 2nd insert: res=Ok("Ok"), orphans=0, txs=1, est_size=514, limit=514`
  - `After high-fee insert: res=Ok("Ok"), orphans=0, txs=1, est_size=514, limit=514`
  - Full suite: `57 passed; 0 failed` (`1.03s`)

This confirms PR #1150 closes the byte-cap eviction panic as well as the transaction-count and RBF cases.
<!-- END EXACT GITHUB COMMENT 1 -->

## Raw snapshots

- [`raw/GHSA-hgp8-hvrg-f3vj.json`](raw/GHSA-hgp8-hvrg-f3vj.json) — advisory JSON as returned by the GitHub API
- [`raw/GHSA-hgp8-hvrg-f3vj.comments.json`](raw/GHSA-hgp8-hvrg-f3vj.comments.json) — thread comments JSON

---
[Disclaimer](../DISCLAIMER.md)
