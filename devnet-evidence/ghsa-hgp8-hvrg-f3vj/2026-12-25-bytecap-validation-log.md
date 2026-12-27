# Local Private Validation Log — Mempool Byte-Cap & PR #1150 (Dec 25, 2026)

Status: **LOCAL / PRIVATE ONLY** (do not push to `STP-KAS/tn-master` or any public channel while `GHSA-hgp8-hvrg-f3vj` remains in private triage).
Runner: **Grok Bot**
All times: Europe/Brussels local time.

## 1. Desk PC Sustained Mixed-Rails Validation (Isolated Patched `kaspad v2.3.0`)
- Binary: `kaspad v2.3.0` (`2607c462` + 3-file mempool patch + regression test; `cargo test -p kaspa-mining --lib`: 53 passed, 0 failed).
- **Pass 1 (`--ram-scale=0.4`, 400 MB cap, 00:01:32–01:01:33, 60 min):**
  - Evidence A mined non-coinbase txs: `2,451,156` in `3,600.51 s` (`680.78 tx/s`; `2,400,843` ours = `666.81 tx/s`).
  - Peak mempool: `1,898` txs (~`3.56 MB` est. at `00:14:35`), WS peak `5,833 MB`, 0 panics/errors/evictions.
  - Clean sweep (`01:02:22`–`01:02:28`): `4,644.7577 tKAS` over `13` txs, `0 / 16` roles non-zero.
  - Artifact copy: `<local>/pr1150-bytecap-test/pass1-phase6c-qlhour.json`.
- **Pass 2 (`--ram-scale=0.1`, 100 MB cap, 01:03:44–01:18:44, 15 min, 14 workers):**
  - Evidence A mined non-coinbase txs: `591,509` in `900.63 s` (`656.77 tx/s`; `576,398` ours, 0 rejections).
  - Peak mempool: `3,055` txs (~`5.08 MB` est. at `01:12:34`), 0 panics/errors/evictions.
  - Clean sweep (`01:20:00`–`01:20:06`): `20,538.5372 tKAS` over `31` txs, `0 / 16` roles non-zero.
- Caveat: Neither Pass 1 nor Pass 2 reached the `400 MB` / `100 MB` cap because blocks drained the mempool faster than it filled.

## 2. Linux Box Live 100 MB P2P LowPriority Byte-Cap Eviction (Isolated Local Devnet)
- Binary: `kaspad v2.3.0-3550f8d5` (PR #1150 HEAD: `fix(mining): only unindex outpoints a removed transaction owns`).
- Topology: Two-node isolated local devnet (`loopback` only, `--nodnsseed --disable-upnp`):
  - Node B (feeder): `--devnet --ram-scale=1.0` (1 GB cap).
  - Node A (target): `--devnet --ram-scale=0.1` (`100,000,000` B cap, `100,000` tx cap).
- **Flood & eviction (`08:22:38`–`08:24:07`):**
  - Submitted `2,081` valid large txs (`90,394` B est. each, `188.11 MB` total, ascending fees) via RPC to Node B (`0` errors); Node B relayed `2,077` over P2P to Node A (`0` RPC txs on Node A).
  - First eviction at `08:23:26.152`, last flood eviction at `08:24:07.745`: `973` `making room` evictions (`61+240+228+228+216 = 973`, lowest-fee indices `0..972`).
  - Node A plateau: `1,104` txs, `99,794,976` est. bytes (held `08:23:30`–`08:25:37`).
- **Parent-child eviction, post-eviction tx & full drain (`08:25:39`–`08:46:32`):**
  - Low-fee parent + child evicted together at `08:32:15.136` (`Removed 2 transactions (making room)`).
  - Fresh post-eviction tx submitted `08:27:03`, mined and accepted at `08:33:14.486`.
  - Full drain (`700/700` blocks finished `08:45:16`, DAA `2154`): Node A returned cleanly to `0` txs, `0` orphans, `0` est. bytes at `08:46:32`.
- **Errors & memory:**
  - `0` panics, `0` fatal errors, `0` errors on both nodes.
  - Caveat: Node A `VmHWM` reached `5,183,344 kB` (~`4.94 GB`) during drain mining and repeated `get_mempool_entries` RPC polling (`--ram-scale=0.1` bounds mempool bytes at `100 MB`, not total process RSS).
- Raw evidence: `<local>/pr1150-bytecap-test/devnet-100mb-eviction-result.json` and `<local>/pr1150-bytecap-test/devnet-100mb-evidence/`.

## 3. Disclosure Status (Checked `08:52`)
- `GHSA-hgp8-hvrg-f3vj`: still `triage` (`submission.accepted: false`, single comment `477602` by `STP-KAS`).
- `PR #1150`: still open and unmerged.
- Public RBF-only issue `#1212`: filed `24 Dec 2026, 23:06` (`https://github.com/kaspanet/rusty-kaspa/issues/1212`).
- `STP-KAS/tn-master`: intentionally untouched for byte-cap/advisory details until coordinated disclosure.
