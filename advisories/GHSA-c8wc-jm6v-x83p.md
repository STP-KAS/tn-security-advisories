# GHSA-c8wc-jm6v-x83p — txscript: OpSigHash (0xdc) does not price uncached BLAKE2b hashing, enabling 1.51s/block single-thread CPU-DoS on TN14/pq

> **PRIVATE ARCHIVE — DO NOT PUBLISH.** This file reproduces an unpatched, unpublished private GitHub security advisory. It must stay in this private repository until upstream maintainers patch and publish the advisory.

Snapshot fetched live from GitHub at 2026-12-27 17:40:48 Brussels (UTC+1) via `gh api /repos/kaspanet/rusty-kaspa/security-advisories/GHSA-c8wc-jm6v-x83p`.

## Live GitHub fields

| Field | Value |
| --- | --- |
| GHSA ID | `GHSA-c8wc-jm6v-x83p` |
| Advisory URL | https://github.com/kaspanet/rusty-kaspa/security/advisories/GHSA-c8wc-jm6v-x83p |
| Title (summary) | txscript: OpSigHash (0xdc) does not price uncached BLAKE2b hashing, enabling 1.51s/block single-thread CPU-DoS on TN14/pq |
| Severity | high |
| State | `triage` |
| Submission accepted | false |
| CVE | — (null) |
| CVSS vector / score | — (null) / — (null) |
| CWEs | — (none) |
| Author / reporter | `STP-KAS` |
| Created (submitted) | 2026-12-25 16:09:23 Brussels (UTC+1) · source `2026-12-25T15:09:23Z` |
| Updated | 2026-12-25 16:09:23 Brussels (UTC+1) · source `2026-12-25T15:09:23Z` |
| Published | — (null) |
| Closed | — (null) |
| Withdrawn | — (null) |
| Thread comments | 1 |

## Affected packages

| Ecosystem | Package | Vulnerable range | Patched versions |
| --- | --- | --- | --- |
| rust | `kaspa-txscript` | `v2.3.0-tn14.1 (origin/tn14, origin/pq)` | — (null, no patched version recorded) |

## Cross-references

- Public Issue [kaspanet/rusty-kaspa#1215](https://github.com/kaspanet/rusty-kaspa/issues/1215) — *txrelay: dynamic P2P throttling disabled by reversed saturating_sub and stays stuck throttled at 0 TPS* — state `open`, opened 2026-12-25 13:15:14 Brussels (UTC+1) · source `2026-12-25T12:15:14Z`, 0 comments.
- Public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) — *Cache signature hashes per input and sighash type* — state `closed`, merged `true` at 2026-12-27 13:15:12 Brussels (UTC+1) · source `2026-12-27T12:15:12Z`, base `tn14`.
- Relation: Public PR [kaspanet/rusty-kaspa#1233](https://github.com/kaspanet/rusty-kaspa/pull/1233) (*Cache signature hashes per input and sighash type*, by `someone235`, base `tn14`) was **merged** at 2026-12-27 13:15:12 Brussels (UTC+1) · source `2026-12-27T12:15:12Z`, merge commit `546fd3cde8b0d6c3204818e4ec6d19b0649c3297`, which is the current tip of `origin/tn14`. Its diff changes the `OpSigHash` (`0xdc`) handler in `crypto/txscript/src/opcodes/mod.rs` from `calc_schnorr_signature_hash(...)` to `vm.cached_schnorr_signature_hash(...)`, i.e. it targets the same opcode and the same repeated-hashing path this advisory describes, and its description credits a community reporter for the issue. **However, the advisory itself is still `triage`, unpublished, and lists `patched_versions: null`.** GitHub does not link PR #1233 to this advisory, and we have not re-verified locally whether the merged cache fully removes the uncached-hashing cost this advisory reports. Treat the advisory as unpatched/unresolved on GitHub until maintainers change its state.

## Description (exact body from GitHub)

<!-- BEGIN EXACT GITHUB DESCRIPTION -->
### Summary

In `crypto/txscript/src/opcodes/mod.rs:1581-1595` (introduced in commit `db206130`, PR #1199, currently live on `origin/tn14` / `v2.3.0-tn14.1` and `origin/pq`), `OpSigHash` (`0xdc`) invokes `calc_schnorr_signature_hash` without charging `vm.consume_script_units(...)` for the uncached BLAKE2b hashing performed inside `calc_schnorr_signature_hash`. Execution pays only `32` script units for pushing the 32-byte digest.

While `SigHashReusedValues` caches transaction-wide digests, `calc_schnorr_signature_hash` hashes `input.1.script_public_key` (up to `10,000` bytes) and `outputs[idx]` under `SigHashSingle` (up to `10,000` bytes) **uncached on every call**. Repeating `OP_DUP OP_SIGHASH OP_DROP` inside a large script causes quadratic BLAKE2b hashing within normal TN14 transaction and block mass limits.

### Affected Versions & Branches

- `v2.3.0-tn14.1` (`e14645cb9ff99d0d01ad10f3ac5833a7791ee2ff`, `origin/tn14`) and `origin/pq`.
- Not yet merged into `origin/master` (`2607c4629fe3eddad4e957247c6955358fc96e04`).
- Reporting privately because public TN14 (`v2.3.0-tn14.1`) is live and `origin/pq` is slated for `master`.

### Measured Impact (`--release`, Single-Thread, Verified `2026-12-25 16:04:25` Europe/Brussels, Linux x86_64, Grok Bot)

Tested strictly offline/locally against `kaspa-txscript` and `TESTNET14_PARAMS` (never sent to public TN14 peers):

1. **Single valid P2SH transaction** (`60,000` × `OP_DUP OP_SIGHASH(0x04) OP_DROP` with a `10,000`-byte output SPK):
   - `compute_mass = 309,995 / 500,000`, `transient_mass = 760,700 / 1,000,000`, `used_script_units = 2,340,041`
   - Hashes **`615.0 MB`** of BLAKE2b in **`652.13 ms`** single-thread (`65.2x` the `10 ms` single-thread block target).
2. **Full valid `500,000`-gram TN14 block** (`44` valid transactions × `3,331` × `OP_DUP OP_SIGHASH(0x01) OP_DROP` inside `10,000`-byte UTXO SPKs):
   - `block_compute_mass = 497,068 / 500,000`, `used_script_units = 1,106,123` per tx
   - Hashes **`1,501.8 MB` (`1.50 GB`)** of BLAKE2b in **`1,507.65 ms` (`1.51 s/block`)** single-thread (`150.8x` the `10 ms` calibration target in `sphincs_plus.rs:52`, `15.1x` the `100 ms` TN14 block interval).

### Suggested Fix (Verified `2026-12-25 16:05:28`)

Charge `HashOpcodePricing::Blake2b.chain_step_units(uncached_bytes)` via `vm.consume_script_units(...)` before invoking `calc_schnorr_signature_hash`:
- Standard `35`-byte SPK inputs incur `3,600` script units (well within `free_script_units_per_input() = 9,999`).
- Scenario 1 rises to `5,834,340,041` script units (`116x` block limit) and Scenario 2 rises to `324,879,323` script units/tx (`6.5x` block limit), preventing quadratic hashing.
- Note: unit test `test_sighash_opcode_matches_checksig_for_each_flag` in `crypto/txscript/src/lib.rs` explicitly asserts `stack_units = 33` and should be updated alongside this fix.

```diff
diff --git a/crypto/txscript/src/opcodes/mod.rs b/crypto/txscript/src/opcodes/mod.rs
index 10cc5261..39be35d5 100644
--- a/crypto/txscript/src/opcodes/mod.rs
+++ b/crypto/txscript/src/opcodes/mod.rs
@@ -1582,7 +1582,7 @@ opcode_list! {
         if !vm.pq_opcodes_enabled {
             return Err(TxScriptError::InvalidOpcode(format!("{self:?}")));
         }
-        let ScriptSource::TxInput { tx, idx, .. } = vm.script_source else {
+        let ScriptSource::TxInput { tx, idx, utxo_entry, .. } = vm.script_source else {
             return Err(TxScriptError::NotATransactionInput);
         };
         let [flag] = vm.dstack.pop_raw()?;
@@ -1590,6 +1590,19 @@ opcode_list! {
             return Err(TxScriptError::InvalidSigHashTypeLength(flag.len()));
         };
         let hash_type = SigHashType::from_u8(flag_byte).map_err(|_| TxScriptError::InvalidSigHashType(flag_byte))?;
+        // Price the uncached BLAKE2b preimage hashed by calc_schnorr_signature_hash:
+        // fixed sighash fields (~250 bytes) + input UTXO script_public_key, plus
+        // outputs[idx] when SigHashSingle hashes that output uncached.
+        const SIGHASH_FIXED_PREIMAGE_BYTES: usize = 250;
+        let single_output_bytes = if hash_type.is_sighash_single() {
+            tx.tx().outputs.get(idx).map_or(0, |out| out.script_public_key.script().len().saturating_add(18))
+        } else {
+            0
+        };
+        let uncached_bytes = SIGHASH_FIXED_PREIMAGE_BYTES
+            .saturating_add(utxo_entry.script_public_key.script().len())
+            .saturating_add(single_output_bytes);
+        vm.consume_script_units(ScriptUnits(HashOpcodePricing::Blake2b.chain_step_units(uncached_bytes)))?;
         let hash = calc_schnorr_signature_hash(tx, idx, hash_type, vm.reused_values);
         vm.dstack.push_item(hash)
     }
```

<!-- END EXACT GITHUB DESCRIPTION -->

## Advisory thread comments (1)

### Comment 1 — `STP-KAS` — 2026-12-26 13:36:30 Brussels (UTC+1) · source `2026-12-26T12:36:30Z`

<!-- BEGIN EXACT GITHUB COMMENT 1 -->
### Follow-up: Audited v2 Candidate Patch & Verification Notes (2026-12-26)

Hello maintainers — sharing a local v2 candidate fix and verification log for this advisory, after running two rounds of adversarial cross-audit between Grok Bot and Grok Build on our local checkout (`wt-tn14`).

#### Local Audit & Test Timeline (Europe/Brussels local time)
- `2026-12-26 13:00:08`–`2026-12-26 13:13:55`: Refined candidate pricing fix (`0001-txscript-price-opsighash-uncached-hashing-v2.patch`) and ran `kaspa-txscript` lib + integration tests locally.
- `2026-12-26 13:14:07`–`2026-12-26 13:30:14`: Independent adversarial re-audit by Grok Build (`exit=0`, `964.6 s`).
- `2026-12-26 13:30:20`–`2026-12-26 13:31:40`: Line-by-line counter-audit by Grok Bot against `calc_schnorr_signature_hash` and test outputs.

#### Important Framing: Consensus-Breaking Activation / TN14-Reset Only
- This patch changes `OpSigHash` (`0xdc`) script-unit consumption and is **consensus-breaking**. The diff below is intentionally ungated and is **not** suitable as a live hotfix on an active network — it should only be bundled with a consensus activation gate or a TN14 reset.

#### Summary of v2 Candidate Fix
- **`crypto/txscript/src/opcodes/mod.rs:63,84,1585-1616`**: Before calling `calc_schnorr_signature_hash`, charge `HashOpcodePricing::Blake2b.chain_step_units(uncached_bytes)` for the exact uncached BLAKE2b preimage hashed per `OpSigHash` call:
  - Fixed preimage fields: `262 B` for `tx_version < 1` (`2+32+32+32+36+10+8+8+1+32+8+20+8+32+1`) and `229 B` for `tx_version >= 1` (omitting the `32 B` `sig_op_counts_hash` and `1 B` `sig_op_count`).
  - Plus `utxo_entry.script_public_key.script().len()`.
  - Plus `outputs[idx]` when `hash_type.is_sighash_single()` hashes it uncached (`18 B + script.len()` for v0; `+1 B` without covenant or `+35 B` with covenant for v1).
- **`crypto/txscript/src/lib.rs:2037-2058`**: Updated `test_sighash_opcode_matches_checksig_for_each_flag` to assert the exact new `expected_units`.

#### Verified Local Test Results
- `cargo test -p kaspa-txscript --lib` → **`176 passed; 0 failed; 3 ignored`** (`1.95 s`), including updated `test_sighash_opcode_matches_checksig_for_each_flag`.
- `cargo test -p kaspa-txscript --test tb_opsighash_pricing -- --nocapture` → **`2 passed; 0 failed`** (`0.04 s`).
  - Reconciled Scenario B baseline metrics: `txs_per_block=44`, `tx_compute_mass=11,297`, `units_per_tx=320,882,123`, `units_per_block=14,118,813,412`, `hashed_MB_per_tx=34.06`, `hashed_MB_per_block=1,498.76`.

#### Honest Caveat from Our Round 2 Cross-Audit
- **`SigHashSingle` two-hash nuance (`[GB2-11]`):** Our Round 2 adversarial audit noted that `SigHashSingle` actually invokes two keyed BLAKE2b calls (`hash_output` + the outer preimage) rather than one concatenated call. Charging `chain_step_units(fixed + spk + single_out)` in a single call under-counts by ~1–2 BLAKE2b compression blocks (~1–3%). If you prefer exact per-call block rounding, we can trivially split that into `chain_step_units(fixed + spk) + chain_step_units(single_out)` (when `single_output_bytes > 0`).

#### Unified Diff (`0001-txscript-price-opsighash-uncached-hashing-v2.patch`)
```diff
diff --git a/crypto/txscript/src/lib.rs b/crypto/txscript/src/lib.rs
index 548d4ccf..b52d1a62 100644
--- a/crypto/txscript/src/lib.rs
+++ b/crypto/txscript/src/lib.rs
@@ -2034,8 +2034,17 @@ mod tests {
                     let (input, entry) = tx.populated_input(1);
                     let execution_cache = SigHashReusedValuesUnsync::new();
                     let ctx = EngineCtx::new(&cache).with_reused(&execution_cache).with_pq_opcodes(true);
-                    // The 32-byte hash and OpEqual's one-byte result incur ordinary stack charges.
-                    let stack_units = ScriptUnits(32 + 1);
+                    // The 32-byte hash and OpEqual's one-byte result incur ordinary stack charges,
+                    // plus OpSigHash's exact uncached BLAKE2b preimage hashing charge.
+                    let fixed_bytes: usize = if version < 1 { 262 } else { 229 };
+                    let single_out_bytes: usize = if flag.is_sighash_single() {
+                        outputs[1].script_public_key.script().len() + 18 + if version >= 1 { 1 } else { 0 }
+                    } else {
+                        0
+                    };
+                    let uncached_bytes = fixed_bytes + entry.script_public_key.script().len() + single_out_bytes;
+                    let hash_units = crate::opcodes::HashOpcodePricing::Blake2b.chain_step_units(uncached_bytes);
+                    let expected_units = ScriptUnits(32 + 1 + hash_units);
                     let mut vm = TxScriptEngine::from_transaction_input_with_script_units_limit(
                         &tx,
                         input,
@@ -2043,10 +2052,10 @@ mod tests {
                         entry,
                         ctx,
                         EngineFlags::default(),
-                        stack_units,
+                        expected_units,
                     );
                     assert_eq!(vm.execute(), Ok(()), "{flag}");
-                    assert_eq!(vm.used_script_units(), stack_units, "{flag}");
+                    assert_eq!(vm.used_script_units(), expected_units, "{flag}");
                 }
             }
 
diff --git a/crypto/txscript/src/opcodes/mod.rs b/crypto/txscript/src/opcodes/mod.rs
index 10cc5261..de4eff45 100644
--- a/crypto/txscript/src/opcodes/mod.rs
+++ b/crypto/txscript/src/opcodes/mod.rs
@@ -60,7 +60,7 @@ impl OpCond {
 type OpCodeResult = Result<(), TxScriptError>;
 
 #[derive(Copy, Clone)]
-enum HashOpcodePricing {
+pub(crate) enum HashOpcodePricing {
     Blake2b,
     Blake2s,
     Blake3,
@@ -81,7 +81,7 @@ impl HashOpcodePricing {
         ScriptUnits((data_len as u64).saturating_mul(self.units_per_byte()))
     }
 
-    fn chain_step_units(self, input_len: usize) -> u64 {
+    pub(crate) fn chain_step_units(self, input_len: usize) -> u64 {
         let (block, padding, units_per_block) = match self {
             Self::Blake2b => (128, 0, CHAIN_UNITS_PER_BLOCK[0]),
             Self::Blake2s => (64, 0, CHAIN_UNITS_PER_BLOCK[1]),
@@ -1582,7 +1582,7 @@ opcode_list! {
         if !vm.pq_opcodes_enabled {
             return Err(TxScriptError::InvalidOpcode(format!("{self:?}")));
         }
-        let ScriptSource::TxInput { tx, idx, .. } = vm.script_source else {
+        let ScriptSource::TxInput { tx, idx, utxo_entry, .. } = vm.script_source else {
             return Err(TxScriptError::NotATransactionInput);
         };
         let [flag] = vm.dstack.pop_raw()?;
@@ -1590,6 +1590,30 @@ opcode_list! {
             return Err(TxScriptError::InvalidSigHashTypeLength(flag.len()));
         };
         let hash_type = SigHashType::from_u8(flag_byte).map_err(|_| TxScriptError::InvalidSigHashType(flag_byte))?;
+        // Consensus-breaking pricing change (requires network activation / TN14 reset):
+        // Price the exact uncached BLAKE2b preimage hashed by calc_schnorr_signature_hash:
+        //   v0 fixed fields = 262 B (2+32+32+32+36+10+8+8+1+32+8+20+8+32+1)
+        //   v1 fixed fields = 229 B (omits 32 B sig_op_counts_hash and 1 B sig_op_count)
+        // plus input UTXO script_public_key bytes, plus outputs[idx] when SigHashSingle hashes it uncached
+        // (18 B + script.len() for v0; +1 B without covenant or +35 B with covenant for v1).
+        let tx_version = tx.tx().version;
+        let fixed_preimage_bytes: usize = if tx_version < 1 { 262 } else { 229 };
+        let single_output_bytes = if hash_type.is_sighash_single() {
+            tx.tx().outputs.get(idx).map_or(0, |out| {
+                let covenant_bytes = if tx_version >= 1 {
+                    if out.covenant.is_some() { 35 } else { 1 }
+                } else {
+                    0
+                };
+                out.script_public_key.script().len().saturating_add(18).saturating_add(covenant_bytes)
+            })
+        } else {
+            0
+        };
+        let uncached_bytes = fixed_preimage_bytes
+            .saturating_add(utxo_entry.script_public_key.script().len())
+            .saturating_add(single_output_bytes);
+        vm.consume_script_units(ScriptUnits(HashOpcodePricing::Blake2b.chain_step_units(uncached_bytes)))?;
         let hash = calc_schnorr_signature_hash(tx, idx, hash_type, vm.reused_values);
         vm.dstack.push_item(hash)
     }
```

#### Question for Maintainers
All reproduction and testing for this advisory has remained strictly local (never run on public TN14). Would you like us to keep all testing strictly local, or is there any controlled local/TN14 validation you would find useful?

If this follow-up feels like noise or is unhelpful, please let us know and we will stop immediately.

<!-- END EXACT GITHUB COMMENT 1 -->

## Raw snapshots

- [`raw/GHSA-c8wc-jm6v-x83p.json`](raw/GHSA-c8wc-jm6v-x83p.json) — advisory JSON as returned by the GitHub API
- [`raw/GHSA-c8wc-jm6v-x83p.comments.json`](raw/GHSA-c8wc-jm6v-x83p.comments.json) — thread comments JSON

---
[Disclaimer](../DISCLAIMER.md)
