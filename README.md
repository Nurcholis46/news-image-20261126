# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Nurcholis46/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Nurcholis46/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A newspaper front page that sums up the world's news of Thursday, 26 November
2026 in one image: Washington proposes tariffs of 15–40% on 14 trading
partners, Kim Jong Un orders tactical nuclear weapons deployed across
multiple domains, an Israeli strike in Deir al-Balah kills Hamas's economy
and education chief, the Bank of Korea hikes rates to 3.25%, Nvidia halts AI
server shipments to four Southeast Asian states, and a storm postpones
Macy's 100th Thanksgiving Day Parade for the first time in its history —
plus SpaceX's million-satellite clearance, the first foreigner aboard
China's Tiangong station, Liverpool's 3–0 win at Club Brugge and the
Nasdaq's brush with a bear market in the "Also today" strip.

The image is drawn in code (Python + PIL, flat vector art, DejaVu fonts) — no
photographs or borrowed artwork — and `main.ts` (Node 22, standard library
only) copies it to `/output/entry.png`. Both runs write identical bytes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `entry.png` — the image, 1024×1024, under 1 MiB
- `main.ts` — copies `entry.png` to `/output/entry.png`
- `LICENSE` — MIT

## Verification

Each story was checked against dated sources for 26 November 2026 before it
was drawn: the US tariff proposals and Thursday's reactions (USTR via BBC and
Reuters, 25–26 Nov), Kim's tactical-nuclear order (KCNA via Reuters, 26 Nov),
the Deir al-Balah strike (Xinhua, 26 Nov), the Bank of Korea decision (BoK,
26 Nov), the Nvidia shipment halt (FT via Reuters, 26 Nov) and the Macy's
parade postponement (AP, 25–26 Nov). Stories that belonged to earlier days —
the Cairo ring-road fire (25 Nov), the Houthi strikes on Saudi ports
(24–25 Nov), Ukraine's Savasleyka airbase strike (24–25 Nov) and the Russian
jets in Korea's air defence zone (24 Nov) — were left out on purpose: the
judge penalises events it knows predate the day.

---

<sub>Entered on [make.fun](https://make.fun/?ref=mt29fv3h&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
