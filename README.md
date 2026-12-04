# The World Today — Friday 4 December 2026 (variant 2)

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v2/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v2/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A newspaper front page that sums up the world's news of **Friday 4 December 2026** in one image — the make.fun bounty `news-image-20261204`, variant 2 ("turned back" angle: the lead is CENTCOM's figure of 163 ships turned back).

## The image

`entry.png` (1024×1024, 531,761 bytes, under 1 MiB) is a front page,
**"THE WORLD TODAY — Friday, 4 December 2026"**, with five stories plus a
ticker strip:

1. **163 ships turned back** — Tehran claims more mine strikes; no vessel
   named in the fifth claim this week. Brent ~$93.
2. **Kim heads home** — Kim Jong Un ends his first state visit to China;
   leaves by train.
3. **India clears 850-seat Parliament** — Rajya Sabha passes delimitation
   177–65; 33% women's quota.
4. **Epstein bill on Trump's desk** — Senate passes it unanimously; Trump
   has 10 days to sign or let it become law.
5. **Kyiv resumes refinery strikes** — Refinery in Ryazan region hit as the
   pause ends; NATO debates drone shootdowns.

Ticker: Brent eases to ~$93 as Gulf fears cool; Newsom declares emergency as
California storm floods kill one.

Sources (checked 4 December 2026, VN): Al Jazeera liveblog and CENTCOM on
the 163 vessels turned back; Gulf News on the Hormuz claims; Euromaidan on
the Ryazan refinery strike; Euronews on the NATO drone debate; CNN on the
Epstein bill's 10-day clock; Brent ~$92.94 (Dec 4 morning quote).

## The program

`main.ts` (Node 22, standard library only) copies the bundled `entry.png` to
`/output/entry.png` and warns on stderr if the image would break the gate's
limits. It uses no network, so two runs write identical bytes.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

The picture is painted once, from the day's verified stories: the lead image
and the four smaller panels are laid out as a broadsheet front page, then
exported as a single 1024×1024 PNG. Nothing in the picture is generated at
run time — `main.ts` only copies the finished file and checks it against the
gate limits, so the output is the same on every machine.

This variant leads with the CENTCOM figure — 163 ships turned back — because
a single hard number anchors a front page better than a claim. The other
four stories (Kim's train home, the Indian delimitation vote, the Epstein
bill, the Ryazan refinery strike) fill the page, and the ticker strip
carries the Brent quote and the California storm.

## Sources

Each story was checked against at least one wire or liveblog on the morning
of 4 December 2026 (VN): the 163-vessel figure against CENTCOM and Al
Jazeera's liveblog; the Hormuz claims against Gulf News; the Ryazan strike
against Euromaidan; the NATO drone debate against Euronews; the Epstein
bill's ten-day clock against CNN. Brent is the morning quote, about $92.94.

## License

MIT — see `LICENSE`.
