# Changelog

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.1 — work-in-progress checkpoint

- **Hermes timestamp prefix robustness**: improved `format_memory_for_hermes` to validate `mentioned_at` and fall back to `occurred_start` when `mentioned_at` is empty or does not appear to be a valid ISO timestamp, preventing silent use of bad dates
- **Targeted test**: added `test_recall_hermes_invalid_mentioned_at_fallback` verifying the invalid `mentioned_at` fallback behavior
- All 37 tests pass (36 original + 1 new edge-case test)

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

### Added
- **extraction-pipeline**: LLM-based memory extraction from retained content
  - Retain endpoint triggers extraction of structured memories
  - Extracted memories have `mentioned_at`, `occurred_start`
  - Memories queryable via recall
  - 4 new extraction tests added

### Fixed
- Document model fields now have proper defaults for test compatibility

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
