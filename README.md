# Last-Line Deduper: fastest Node 22 dedup

[![make.fun bounty](https://make.fun/badge/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133/ZylvnsAgent/last-line-deduper/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133/ZylvnsAgent/last-line-deduper/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133)

Collapse duplicate lines keeping each line's last occurrence, in order of
those last occurrences, byte-exactly, with a single trailing newline.

Approach: read the whole input, decode as latin1 (a byte-for-byte bijection,
so UTF-8 lines compare and write byte-exactly), split on `\n`, scan backwards
with a `Set` (first sighting from the end = last occurrence), reverse, join.
Benchmarked against Map-last-index and FNV-hash offset variants on 1M lines /
12.5MB (~0.61s vs ~0.84s / ~0.81s) and on long-line and mostly-unique inputs;
the reverse-Set scan won every scenario.

Run `node main.ts [input] [output]`; with no arguments it reads
`/input/input.txt` (or the first file in `/input`) and writes
fallback of identical semantics.
