# Rusty-Kaspa PR #1150 Byte-Cap Validation, RSS Profiling & Scale Audit (2026-12-25)

> **Status:** Staged locally (sanitized for `STP-KAS/tn-master/history-of-runs/`). Contains zero private security advisory details, zero hostnames/IPs/ports, zero wallet addresses, zero txids, and zero secrets.

- **Date:** `2026-12-25` (all timestamps in `Europe/Brussels`, `UTC+1`)
- **Runner:** Grok Bot (Linux x86_64, isolated local `--devnet --nodnsseed --disable-upnp`)
- **Target:** `kaspanet/rusty-kaspa` PR #1150 (`3550f8d5`) and upstream `v2.3.0` (`2607c462`)
- **Public PR Comment:** [kaspanet/rusty-kaspa#1150 (comment)](https://github.com/kaspanet/rusty-kaspa/pull/1150#issuecomment-8064568146) (posted `2026-12-25 12:22:28`)

---

## 1. Live `100 MB` (`--ram-scale=0.1`) P2P `LowPriority` Byte-Cap Eviction Run

- **Window:** `2026-12-25 08:22:38` – `08:46:32`
- **Setup:** Two isolated local `kaspad v2.3.0-3550f8d5` nodes on loopback. Target Node A ran with `--ram-scale=0.1` (`100,000,000` B cap, `0` direct RPC txs); Feeder Node B ran with `--ram-scale=1.0`.
- **Verified Results:**
  - `08:22:38` – `08:24:07`: `2,081` valid `90,394` B transactions (`188.11 MB`, ascending fees) submitted to Node B (`0` errors); `2,077` relayed via P2P into Node A.
  - `08:23:26.152` – `08:24:07.745`: Node A hit the `100,000,000` B cap and logged `973` `making room` evictions (`61 + 240 + 228 + 228 + 216 = 973`, evicting lowest-fee indices `0..972`), plateauing at `1,104` txs / `99,794,976` estimated bytes.
  - `08:32:15.136`: Low-fee parent + chained child evicted together cleanly.
  - `08:33:14.486`: Fresh post-eviction transaction (submitted `08:27:03`) mined and accepted cleanly.
  - `08:45:16` – `08:46:32`: Drained `700` blocks (`DAA 2154`); Node A returned to `0` txs, `0` orphans, `0` estimated bytes.
  - `0` panics, `0` fatal errors, `0` errors on both nodes.

---

## 2. Four-Phase `VmRSS` / `smaps_rollup` Memory Proof

- **Window:** `2026-12-25 12:01:20` – `12:09:47` (`--ram-scale=0.1`, `MIMALLOC_SHOW_STATS=1`)
- **Findings:**
  - `12:03:26` (**Phase 1**, `445 x 90 KB = 40.2 MB` P2P flood, zero `get_mempool_entries` polls): `VmRSS` rose from `70,868 kB` to `112,736 kB` (`+41.9 MB` = `1.04x`), proving `TransactionPool` is tight and leak-free.
  - `12:03:30` – `12:03:39` (**Phases 2a/2b**, 10x `get_mempool_entries` polls): `VmRSS` rose to `976,764 kB` (`VmSize = 10.63 GiB`, `9` mimalloc arenas).
  - `12:09:40` – `12:09:47` (`/proc/<pid>/smaps_rollup` on `300 x 90 KB = 27 MB` mempool): 6 fresh `get_mempool_entries` polls increased `Rss` by `+724 MB`, of which `566,372 kB` (`553 MB`, `78%`) was `LazyFree`.
  - **Root cause:** `get_mempool_entries` (~5x payload clone + hex `String` + prost `BytesMut` amplification in `rpc/service/src/service.rs:641-655` & `rpc/grpc/core/src/convert/tx.rs:17`) + `kaspa-alloc` setting `mi_option_purge_decommits = false` (`utils/alloc/src/lib.rs:55`, `MADV_FREE`).

---

## 3. Non-Security Code Findings & Verified Local Patches (`12:13`–`12:19`)

1. **`limit_transaction_count` (`mining/src/mempool/model/transactions_pool.rs:220-290`):**
   - Can cascade-evict `Priority::High` children when evicting a `Priority::Low` root, and undercounts chained redeemers' bytes/slots (falsely returning `RejectMempoolIsFull`).
   - Reproduced failing before fix; verified `98/98` `kaspa-mining` tests pass with deduplicated `evicted_ids` + `Priority::High` redeemer guard. Shared on PR #1150.
2. **P2P Tx-Relay Throttling (`protocol/flows/src/v10/txrelay/flow.rs:153, 335-349`):**
   - Reversed subtraction (`curr_snapshot - &newer_snapshot` with `saturating_sub`) pins `curr_p2p_tps` to `0`, disabling dynamic overage throttling; `check_tx_throttling` also never un-throttles at `0` TPS.
   - Verified `30/30` `kaspa-p2p-flows` tests pass with fix + unit tests.
3. **`BlockBody::estimate_mem_bytes()` (`consensus/src/model/stores/block_transactions.rs:27-41`):**
   - Omits `tx.payload.len()`, undercounting large-payload blocks by ~300x in `DbBlockTransactionsStore` LRU cache.
   - Verified `1/1` `kaspa-consensus` unit test pass with fix.
