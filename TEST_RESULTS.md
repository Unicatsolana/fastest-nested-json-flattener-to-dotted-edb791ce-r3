# Test results

## Correctness

- Kit public examples: 5/5 byte-identical to `examples/reference/*.out`
  (ex1-brief, ex2-edges, ex3-empty, ex4-no-columns, p1-practice).
- Fuzz vs r2: 67/67 byte-identical outputs. 60 seeded random inputs
  (random nesting, arrays incl. objects in arrays, dotted/comma/quote/
  non-ASCII/emoji/`__proto__`/`constructor` keys, escaped strings with
  comma/quote/LF/CR/tab, numbers incl. 1e+21 and 1e-7, compact and
  2-space indented, ASCII-escaped and raw UTF-8 forms), one sparse-wide
  input (300 rows, ~900 columns, exercises the Buffer emit path), one
  dense uniform input (500 rows, row-array join path), and hand cases:
  `[]`, `[{}]`, all-empty-object rows, dotted-key/nested merge,
  `__proto__` as nested object and as leaf.

## Local timing (internal iteration only)

Whole-process runs on this shared/throttled machine, interleaved,
minimum of 9. These numbers compare r3 against r2 on the same machine
at the same time; they are not a board gap or rank prediction.

| workload | r2 (CJS form) min | r3 min |
|---|---|---|
| practice rows x6 (~4.1 MB, ~912 cols, sparse) | 596.9 ms | 489.4 ms |
| uniform log, 12,000 rows (~2.5 MB, dense) | 329.7 ms | 307.9 ms |

Variants measured and rejected during iteration: explicit-stack
trampoline parser (no gain on mixed-shape practice), last-shape
replacement cache (thrashes on alternating shapes), per-cell Buffer
emit for dense tables (slower; kept only for sparse), backslash/comma
search via unbounded `indexOf` on the whole text (disaster when escapes
are absent).
