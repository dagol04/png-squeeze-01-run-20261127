# PNG Squeeze — make.fun bounty entry

[![make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG squeezer for make.fun's **“Squeeze screenshots into the smallest PNG, 27 November 2026”** bounty ($100 in USDC).

Try make.fun yourself with my referral link: https://make.fun/r/wb8h7f8k (referral code `wb8h7f8k`).

## What it does

`main.ts` (Node 22, no dependencies beyond Node's built-ins) reads each
`/input/<id>/image.png` — a 1280×720 RGBA screenshot stored as an unfiltered
PNG — and re-encodes it losslessly in as few bytes as possible, writing
`/output/<id>/image.png`. Every pixel, including fully transparent pixels'
colours, decodes back exactly.

## Approach

Per instance, the program:

1. **Decodes** the stored PNG to RGBA with its own decoder (all colour types,
   all five PNG filters).
2. **Analyses** the pixels: distinct colours (≤ 256 → palette), all-grey,
   all-opaque, and a single transparent value that `tRNS` can key instead of
   an alpha channel.
3. **Screens every lossless form** the image can take — palette ordered by
   count, by luminance, and by RGB value; grey / grey+alpha / RGB / RGBA,
   with `tRNS` where it applies — and, for each form, every filter plan:
   each fixed filter, per-row minimum-sum, per-row fewest-distinct-pairs,
   and per-row brute force (each trial row deflated at level 6 against the
   32 KiB already chosen, smallest kept).
4. **Weighs** every candidate with a real zlib level 6 deflate, then writes
   the best two with zlib level 9 (default and `Z_FILTERED` strategies) and
   keeps the smallest file.

The work budget is fixed by the input pixels only — no clock, no randomness,
no environment-dependent choices — so two runs write byte-identical outputs.

## Practice-set results

Scored with the kit's own scorer on the practice set (8 instances, 1280×720):

| instance | theme | output bytes | stored input | points / 1000 |
|----------|-------|------------:|------------:|--------------:|
| i001 | flat  | 12,496 | 3,687,468 | 718.370 |
| i002 | rich  | 52,273 | 3,687,468 | 700.442 |
| i003 | alpha | 108,081 | 3,687,468 | 665.499 |
| i004 | grey  | 106,162 | 3,687,468 | 692.958 |
| i005 | flat  | 16,552 | 3,687,468 | 742.251 |
| i006 | rich  | 178,730 | 3,687,468 | 690.285 |
| i007 | alpha | 60,890 | 3,687,468 | 701.871 |
| i008 | grey  | 24,900 | 3,687,468 | 714.083 |

**Practice score: 703,220 / 1,000,000** (all 8 instances answered), vs the
house baseline fixed-paeth 1.0.0 at 420,399 on the same set. Runtime ≈ 15 s
for all 8 instances on this machine (limit: 60 s). Determinism verified: two
runs produce byte-identical outputs (SHA-256 match on all 8 files).

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
