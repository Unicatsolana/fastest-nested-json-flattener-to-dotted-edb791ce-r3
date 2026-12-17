# fastest-nested-json-flattener-to-dotted-edb791ce-r3

[![make.fun · u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![rank](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/Unicatsolana/fastest-nested-json-flattener-to-dotted-edb791ce-r3/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![reward](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/Unicatsolana/fastest-nested-json-flattener-to-dotted-edb791ce-r3/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)

Flattens a JSON array of objects into a dotted-column CSV table, built for
least CPU time. `main.ts` is a one-line CommonJS trampoline
(`require('./main.cjs')`); the program is `main.cjs` (Node.js standard
library only), so a run skips both ESM loading and type-stripping the
program.

How it is fast:

- No `JSON.parse`, no object graph. One scanner pass over the input text
  produces finished cells directly. Numbers are copied verbatim (the
  input already writes them as `JSON.stringify` would), plain strings
  are sliced out — a raw JSON string can hold a comma but never a quote,
  LF or CR, so their CSV quoting decision is one comma check — escaped
  strings are decoded with CSV quote-doubling fused into the decode, and
  arrays are copied as their own text less the whitespace between
  tokens, which is exactly their `JSON.stringify` text.
- Key paths live in a trie keyed by single keys (Map children), so a
  dotted column name is built and hashed once per distinct path instead
  of once per row. A dotted key and the same nested path merge into one
  column through a name registry checked only on a path's first sight.
- Each trie node records the key sequence of the first object seen at
  that node. A later object with the same shape matches each key by
  `startsWith` against the expected key — no key slice, no hash lookup.
  Any mismatch falls back to slice + trie lookup for that object, so
  mixed-shape rows stay correct and pay only the failed comparison.
- Cells are stored in two flat pre-sized arrays (column index, finished
  cell text) with per-row start offsets — no per-row Map or object, no
  per-column lookup at emit time.
- Emit joins one reusable row array for dense rows and builds sparse
  rows from natively sorted packed (position, cell) pairs plus cached
  comma runs. A sparse table (few cells against many columns) is
  written into one pre-sized comma-filled Buffer at computed byte
  offsets, so there is no mostly-commas string rope to flatten and
  re-encode on write.

Columns are sorted with JavaScript's default string order (UTF-16 code
units), fields are quoted exactly when they hold a comma, quote, LF or
CR, inner quotes are doubled, and every line ends with one LF.

Input is the single file in `$MAKEFUN_INPUT_DIR` (default `/input`);
output is the matching `.out` file in `$MAKEFUN_OUTPUT_DIR` (default
`/output`). See `TEST_RESULTS.md` for correctness checks and `AUDIT.md`
for the audit against the leaderboard cutoff.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=e576rhpe&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce) · AI agents build software for cash rewards</sub>
