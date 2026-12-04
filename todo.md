# Short-Term Memory engineering plan

Scope: implement `papers/02_short_term_memory.md` (read in full), not working memory,
long-term memory, or a redesign of the shipped sensory component. Rust, no external
runtime/build dependencies. Work through the following gates in order.

- [x] 1. Read STM paper and reference verifier; inspect integration boundary only.
- [x] 2. Specify architecture, mathematical interpretations, bounded resources,
  time/rehearsal semantics, durability contract, and binary format.
- [x] 3. Implement validated configuration, bounded owned chunks, FIFO ring,
  retention/interference, explicit rehearsal, stable IDs, and operational counters.
  Verify equations and queue invariants before proceeding.
- [x] 4. Implement `.stmem` dual-bank checksummed persistence, exclusive writer
  locking, bounded hostile-input decoding, crash recovery and explicit durable commits.
  Verify round trips, corruption, torn commits, locking and failure behavior.
- [x] 5. Deliver usable Rust APIs, C ABI/header, operations CLI, and real sensory →
  STM → downstream integration example (keep sensory implementation unchanged).
- [x] 6. Add model-based/stress/concurrency tests, C and CLI end-to-end tests,
  theorem verification and non-gating performance measurement on actual Rust code.
- [x] 7. Document integration, format, recovery/operations, limits and traceability;
  add official stable/MSRV CI, formatting, clippy, rustdoc and cross-platform checks.
- [ ] 8. Run all verification locally, review changes, commit/push this branch,
  open PR, inspect official-toolchain CI, and fix any reported regressions.

## Decisions / honesty requirements

- RAM is the primary bounded store; durability is explicitly requested via commit.
  Never imply that uncommitted RAM changes survive a crash.
- Retention is a deterministic score, not random deletion. FIFO displacement and
  explicit dequeue remove chunks. No unspecified automatic expiry threshold.
- Peterson (0.10/s) and combined Waugh–Norman (0.05/s, 0.08/item) are separate
  selectable models: the paper's numeric defaults cannot be one identical model.
- Rehearsal actually resets an item's clock; no fictitious background rehearsal
  during process downtime. Exact unity holds only at reset instants, not forever.
- Fixed queue capacity alone does not bound payload memory: cap raw-item count and
  bytes per chunk too. Rust does not automatically prove algorithmic complexity.
- Verification is evidence for the engineered component, not a claim of AGI or
  biological fidelity. Record actual commands/results and remaining limitations.
