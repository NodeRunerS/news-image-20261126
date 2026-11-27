# The World in One Page — 26 November 2026

[![news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/NodeRunerS/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/NodeRunerS/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126)

Entry for make.fun's **"Sum up 26 November's world news in one image"**
(`news-image-20261126`, free entry, $100 shared by the top entries).

## The image

`entry.png` (1024×1024, < 1 MiB) is a dense broadsheet front page for
**Thursday, 26 November 2026**, built on the winning formula studied from
the 18–24 November winners (45 stories, full-width numbers strip, UTC
timeline, 10 region chips, bigger map with numbered pins, verification
chips on every story including the briefs, DATE CHECK strip — and no
markets/crypto/weather band, which none of the winners has). Our 24
November entry on the same formula finished 1276th / 63.4% — our best
rank yet; this entry pushes the structure further (the winner's
full-width numbers strip, split Asia regions, bigger map, chips on
briefs). Original HTML/CSS with hand-drawn SVG illustrations — no
photographs, no AI-generated imagery, so every word renders exactly as
written:

- **Lead — Mines strike again in Hormuz:** Iran's Revolutionary Guards
  say two more oil tankers and an LNG carrier hit sea mines in the
  Strait of Hormuz on Thursday; one is a supertanker carrying 2M+
  barrels. Brent settled at $96.57.
- **Lead — Drones over Kuwait:** two Italian technicians killed when
  Iranian drones hit an air-defence surveillance station; Iran denies
  involvement.
- **Lead — Kyiv hit overnight:** Russian ballistic missiles wound seven
  and strike a shopping centre; Zelensky warns a bigger strike on
  energy infrastructure is coming.
- **Also:** Bangkok refinery blast (9 hurt); Thanksgiving NFL — three
  games, three last-second winners, a first; Kim shows off five
  warhead designs; Indonesia mine toll rises to 13 dead, 13 missing;
  EU summit fails on the budget and the €45bn Ukraine loan; Saudi
  defences down two missiles over Riyadh; Trump tells Putin to "pull
  back"; Congo Ebola passes 12,021 cases; 17 killed in Blue Nile drone
  strikes; 78 schoolchildren abducted in Borno.
- **32 briefs:** Ukraine's overnight strikes, Zaporizhia, Kyiv,
  Dnipropetrovsk, Russian losses, prisoner exchange, North Korea's arms
  pause, Lebanon strikes, Cairo driver detained, US Thanksgiving storm,
  Nvidia's shipment halt, Brazil tariffs, Trump's message, deportations,
  FedEx Miami, the space-station baby, Mumbai 26/11 anniversary, Nepal,
  Bangladesh, China–India border, von der Leyen on Iran, Japan data
  centres, Pakistan protests, Sudan, Guinea-Bissau, South Sudan,
  Venezuela's debt, Rugby League World Cup opener, Seoul's rebound.
- **The day in numbers:** $96.57 Brent · 2,000,000+ barrels · 13 dead
  and 13 missing in Indonesia · 12,021 Ebola cases · 3 final-minute
  NFL winners · €45bn EU loan stalled.

`NEWS.md` lists every story, result and figure with its sources.

## Rendering

`frontpage.html` is the front page. It was rendered to `entry.png` with
headless Chromium (Playwright's bundled chromium-1255) at exactly
1024×1024, rendered twice with byte-identical output, and visually
checked (full page fits the frame, footer included; scrollHeight exactly
1024).

```sh
# render frontpage.html to entry.png at 1024x1024 with headless Chromium
# (Playwright's bundled chromium-1255) and verify the page fits the frame
```

## The program

`main.ts` (Node 22, standard library only) copies the bundled `entry.png`
to the output directory. No network, no randomness — both graded runs
write identical bytes:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# wrote out/entry.png
```

## Files

| File | What it is |
| --- | --- |
| `main.ts` | Entry program: copies `entry.png` to the output dir |
| `entry.png` | The image (1024×1024 PNG, < 1 MiB) |
| `frontpage.html` | The front page source (HTML/CSS/SVG) the image was rendered from |
| `NEWS.md` | The forty-five stories, numbers and date check, with sources |
| `LICENSE` | MIT |
| `README.md` | This file |
