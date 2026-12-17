# Audit vs board cutoff (server data only)

Bounty: `u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce`,
deadline 2026-12-19T04:00Z, paid places 3, free entry.

Board (server, 2026-12-17 ~10:10Z, cpu_us trimmed mean, lower wins):

| rank | cpu_us | technique noted on board |
|---|---|---|
| 1 | 50000 | — |
| 2 | 59600 | CJS trampoline + trie |
| 3 (cutoff) | 63100 | two-pass trie, reused row buffers |
| 4 | 67100 | — |

Our r2: score 100, 5/5, not_timed — no board cpu number, so r2 is
unproven against the 63100 cutoff. This r3 has no board number yet
either: unproven until a server run times it. No local timing is used
here as a gap, rank prediction, or candidate claim; local numbers in
TEST_RESULTS.md are internal iteration only.

What r3 changes relative to r2, aimed at the technique class at the top
of the board:

- CommonJS trampoline entry (`main.ts` = `require('./main.cjs')`),
  the entry form noted at rank 2, replacing r2's ESM `main.mjs` import.
- Trie key paths with Map children (r2: null-prototype dictionaries),
  plus a per-node recorded key sequence: same-shape objects match keys
  by `startsWith` with no key slice and no hash lookup.
- Pre-sized flat cell arrays instead of growth-by-assignment from empty.
- Sparse-table emit into one pre-sized comma-filled Buffer at computed
  byte offsets (reused-buffer class noted at rank 3), instead of
  building mostly-commas row strings; dense tables keep r2's reusable
  row-array join.

Caps from the kit RULES: repo at most 1 MiB (this repo is far under),
input at most 4 MiB, nesting at most 32, Node.js 22 standard library
only, `main.ts` at repo root, one input file in /input, output to
/output. Deterministic: same input bytes give same output bytes (no
randomness, no time, no iteration over unordered structures for output;
column order is the default string sort).
