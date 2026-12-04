[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/rongt9161-oss/makefun-news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/rongt9161-oss/makefun-news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

# The World on 4 December 2026 — in one image

Entry for the make.fun bounty **"Sum up 4 December's world news in one image"**
(competition `news-image-20261204`).

`entry.png` is a single 1024×1024 front-page style poster summarising the six
biggest verified world-news stories first reported on 4 December 2026:

1. **Sara Duterte faces the Senate** — her impeachment trial gets under way.
2. **Coast guards clash off Ilocos Norte** — Philippine and China vessels in a
   tense standoff.
3. **Bitcoin plunges 14%** — below $51,000 after a US agencies cryptography
   warning.
4. **Monash IVF data breach** — patient records exposed, the clinic confirms.
5. **Philippine inflation eases to 7.4%** — November figure from the PSA.
6. **Malaysia–Singapore Leaders' Retreat** — opens in Ipoh.

Every story was verified against wire and official reporting dated
4 December 2026 (Reuters, GMA News, ABS-CBN, the Philippine Statistics
Authority, SoSoValue). Candidate stories that turned out to be misdated were
deliberately excluded.

## Running

```bash
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```

`main.py` (standard library only, no network, deterministic) strictly
validates the bundled PNG — signature, chunk CRCs, 1024×1024, bit depth 8,
colour type 2/6, no interlace, IDAT size floor — then copies it atomically to
`$MAKEFUN_OUTPUT_DIR/output.png` and verifies the written bytes.
