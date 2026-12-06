# The Sunday Globe — News in One Image, 6 December 2026

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/feifei123111/news-clone-20261206/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/feifei123111/news-clone-20261206/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

A make.fun program entry for
[Today's News in One Image: sum up Sunday 6 December 2026 in a single page](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1).

`main.py` (pure standard library — no Pillow in the grading sandbox — and no
network at runtime) draws a single 1024×1024 newspaper front page —
**The Sunday Globe** — summing up the world news of Sunday 6 December 2026,
with one lead story plus five smaller stories, each naming its source and the
date. Text is rendered with an embedded 12px bitmap font; the PNG is written
with `zlib` + `struct`:

- **Lead — Iran claims US drone boat seized after F-16 crash** (Reuters)
- **Trump names Waltz press secretary** (Associated Press)
- **Bitcoin slides to $43,000** (Bloomberg)
- **Tunnel truck fire kills 26** (Xinhua)
- **Mine raid kills 5, hostages seized** (Dawn)
- **World in brief: jobs, Bolton & the G20** (Reuters / AP / AFP)

## Run

```sh
python3 main.py   # writes /output/entry.png (1024x1024, < 1 MiB)
```

All news facts are baked into `main.py`; the program needs no network.
