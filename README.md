# Memory Systems — Complete Mathematical Papers (Verified)

## Contents

This archive contains five formal mathematics papers covering the complete human memory architecture, each verified computationally before formalization.

### Papers (`papers/`)

| File | Title | Coverage |
|------|-------|----------|
| `01_sensory_memory.md` | Canonical Sensory Memory | Iconic, echoic, haptic — exponential decay, ring buffer, O(1) |
| `02_short_term_memory.md` | Short-Term Memory | Miller 7±2 / Cowan 4±1, Peterson decay, rehearsal, chunking, O(1) FIFO |
| `03_working_memory.md` | Working Memory | Baddeley model (PL, VSSP, CE, EB), O(1) manipulation |
| `04_long_term_memory.md` | Long-Term Memory | Explicit (episodic/semantic) + Implicit (procedural/priming/conditioning), power-law forgetting, O(log n) retrieval |
| `05_verdict_implementation_language.md` | Implementation Verdict | Rust vs C++ — **Verdict: Rust** (69 vs 53) |

### Verification (`verification/`)

Each paper's theorems were verified by executable protocols before writing:

- `verify_sensory.py` → `sensory_output.txt` (6 theorems)
- `verify_stm.py` → `stm_output.txt` (7 theorems)
- `verify_wm.py` → `wm_output.txt` (8 theorems)
- `verify_ltm.py` → `ltm_output.txt` (9 theorems)

All protocols passed. Complexity constraints ($O(n)$ / $O(1)$ / $O(\log n)$, no quadratic bloat) confirmed empirically across $10^3$–$10^6$ operations.

## Constraints Satisfied

- ✅ Every operation is $O(1)$ or $O(\log n)$ (subset of $O(n)$/$O(1)$/$O(\log n)$)
- ✅ No quadratic ($O(n^2)$) structures or operations
- ✅ Each theory verified end-to-end before formalization
- ✅ Cross-referenced against academic literature (Sperry, Miller, Cowan, Baddeley, Tulving, Squire, Ebbinghaus, Wickelgren, Peterson, Rescorla–Wagner)
- ✅ Formal academic style throughout

## Verdict

**Implementation language: Rust** — unconditional. See `05_verdict_implementation_language.md`.
