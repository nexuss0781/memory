# Working Memory delivery plan

Scope: `papers/03_working_memory.md`, read completely. Leave shipped sensory and
short-term implementations untouched; consult only their public integration boundary.
Rust, standard library only; no research prototype or placeholder components.

- [x] 1. Read paper and language verdict; resolve capacity/complexity ambiguities.
- [x] 2. Implement bounded values, independent PL/VSSP stores, retention and real
  rehearsal, word-length admission, identities, eviction and bounded manipulation.
- [x] 3. Implement executive focus/switch/inhibit/update/coordination and EB binding,
  including atomic rejection, invalidation and external long-term references.
- [x] 4. Implement versioned `.wmem` dual-bank durable transactions, checksums,
  locking, recovery, semantic validation and bounded hostile-input decoding.
- [x] 5. Deliver operational CLI and STM-to-WM integration using public APIs.
- [x] 6. Verify equations, model invariants, errors, concurrency, durability,
  corruption/torn writes, CLI and million-operation boundedness; measure actual code.
- [x] 7. Finish architecture/format/integration/operations docs and official-toolchain CI.
- [x] 8. Local verification, review, commit/push current branch, open PR, inspect CI,
  repair any failures and report actual shipping status.

## Engineering decisions

- Fixed four slots each for PL, VSSP, EB, no history collection. Each PL/VSSP
  payload has at most four atoms of at most 256 bytes; bounded bytes, not just slots.
- The paper's six-word example contradicts its four-slot definition. Expose raw
  floor(2s/articulation); enforce min(4, raw capacity), with a mixed-word 2s budget.
- Retention is exp(-elapsed/2s); no arbitrary hard expiry at 2s and no autonomous
  rehearsal during downtime. Timestamps are explicit monotonic-within-lineage ns.
- Executive owns only fixed control metadata, not a fourth payload store.
  Inhibition gates writes; same-modality coordination rejects resource conflict.
- EB uses stable references, never unsafe pointers. Evicting a bound source removes
  dependent EB records. External LTM tokens are opaque and resolved by the host.
- RAM is primary. Explicit durable transactions sync an inactive checksummed bank;
  uncertain I/O poisons the handle. Reopen resolves which complete generation won.
- Rust safety alone does not prove runtime complexity or biological/AGI capability.
  Disk latency, locks, caller work, and integration copying are not hard-real-time.

## Delivery result

- Implementation and documentation complete; no deferred WM components.
- Local debug/release: 23 tests plus one executable documentation test passed.
- Official stable Linux/macOS/Windows, official Rust 1.89.0 MSRV, and release/
  measurement jobs all passed on implementation commit `43f3554` (run 47342523891).
- PR: https://github.com/nexuss0781/memory/pull/4 (open for review, not merged).
- Shipped sensory and short-term source trees and workflows are unchanged.
