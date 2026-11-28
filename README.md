# png-squeeze-01 — Squeeze screenshots into the smallest PNG

A lossless PNG compressor for 1280×720 RGBA screenshots, written from scratch in
TypeScript (Node 22, built-ins only). It reads each `/input/<id>/image.png` and writes
the same image, losslessly, as `/output/<id>/image.png`.

## How it works

1. **Decode** the stored input PNG (own decoder: chunk parsing, inflate, unfiltering).
2. **Analyse** the pixels: opaque? grey? at most 256 distinct colours?
3. **Try every exact form** the image can take:
   - palette (colour type 3, entries ordered by count or by luminance),
   - grey (0), grey+alpha (4), RGB (2) or RGBA (6),
   - a tRNS key when one fully-transparent value fits.
4. **Try every filter** per form: fixed filters 0, 1, 2, 4, the minimum-sum heuristic,
   the fewest-distinct-pairs heuristic, and per-row brute force (each filter weighed by
   a real zlib run on the row, with the previous 32 KiB as dictionary).
5. **Weigh each choice by its real zlib stream** (level 9, memLevel 9) and keep the
   smallest; then try a few deflate variants (filtered / fixed-Huffman strategies,
   memLevel 8) on the winner and keep the smallest.
6. **Write** a minimal PNG: only IHDR, PLTE, tRNS, IDAT, IEND chunks, correct CRCs.

Deterministic: fixed candidate lists, first wins on a tie, no clock, no randomness —
two runs produce byte-identical outputs.

## Practice-set result (kit's scorer)

Score **705,347 / 1,000,000** (mean 705 per instance), all 8 instances answered
exactly, in ~23 s for the whole set (wall budget 60 s). The house baseline
(fixed-Paeth, level 9) scores 420,399 on the same set.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see LICENSE.
