# SESSION.md — news-image-20261203

Bounty: make.fun "Sum up 3 December's world news in one image" ($100, 50 places).
Deadline: 2026-12-05 00:00 UTC (2026-12-05 08:00 CST).
Official page: https://make.fun/bounty/news-image-20261203

## News used (all verified 2026-12-04 against reporting of 3 December 2026)

1. **Kyiv mall strike; Germany summons Russia's ambassador** — Kyiv mayor Vitali
   Klitschko confirmed at least 4 killed in a Russian strike on a shopping centre
   in Obolon; the German embassy front was damaged and Germany summoned Russia's
   ambassador. Sources: BBC and Reuters, via Just Security "Early Edition:
   December 3, 2026" (https://www.justsecurity.org/166729/early-edition-december-3-2026/).
2. **Tanker hits a sea mine in the Strait of Hormuz** — Iran's IRGC Navy said an oil
   tanker exploded and caught fire after hitting a sea mine while leaving the strait
   by the southern route. Source: Reuters, via the same Just Security Early Edition.
3. **Nepal declares ~4,000 flood missing dead** — Nepal's Disaster Authority said
   nearly 4,000 people missing since the August floods were confirmed dead, lifting
   the toll to 5,366. Sources: BBC, via the same Just Security Early Edition.
4. **Eisenkot back on track in Israel** — PM-elect Gadi Eisenkot's coalition bid
   recovered after all six of Naftali Bennett's faction partners broke with Bennett
   and said they would negotiate directly with Eisenkot. Source: Reuters, via the
   same Just Security Early Edition.
5. **US Supreme Court doubts AR-15 bans** — after about 2.5 hours of arguments
   (heard Wed 2 Dec, reported 3 Dec), the conservative majority signalled scepticism
   that state bans on AR-15-style rifles are constitutional; cases concern
   Connecticut and Cook County, Illinois. Sources: ABA Journal
   (http://www.abajournal.com/syndicated/article/supreme-court-appears-skeptical-that-bans-on-ar-15-rifles-are-constitutional),
   Bloomberg Law, NPR Illinois.
6. **Europa Clipper swings past Earth** — NASA's Europa Clipper completed its Earth
   gravity assist at 3:14 p.m. EST on 3 Dec, passing 2,006 miles (3,228 km) up, on
   course to arrive at Jupiter in 2030. Source: NASA
   (https://science.nasa.gov/blogs/europa-clipper/2026/12/03/nasas-europa-clipper-successfully-completes-earth-gravity-assist/).

No story was invented. The Supreme Court arguments took place on 2 December and
were reported as 3 December news; the image's footer says "as reported on the day".

## Build

Pure Python 3 standard library only (`main.py`): a stroke-font renderer draws a
1024x1024 newspaper front page (2 columns x 3 stories) and writes `entry.png`.
No network, no randomness, no clock — two runs are byte-identical (verified by
sha256 comparison; see self-test below).

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Self-test (2026-12-04)

- Ran `main.py` twice into separate output dirs; sha256 hashes identical.
- `entry.png` is 1024x1024 and under 1 MiB.
- Opened the image and checked: masthead date "THURSDAY 3 DECEMBER 2026", all six
  headlines and summaries legible, no overlapping text, icons render in their tinted
  panels, footer sources line fits on one line.

## Status

Local repo complete and committed. NOT pushed to GitHub and NOT submitted on
make.fun: submission needs the user to first create the empty public GitHub repo
`news-image-20261203` (owner `jimingkuang-glitch`); a later run pushes and submits.
