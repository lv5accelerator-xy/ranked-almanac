# Ranked Almanac: A Gaming Almanac for Fun (上分黄历：游戏娱乐黄历)

[简体中文](README.md) | **English**

[![CI](https://github.com/lv5accelerator-xy/ranked-almanac/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/lv5accelerator-xy/ranked-almanac/actions/workflows/ci.yml)

A gaming almanac for fun, built on the Heavenly Stems and Earthly Branches (干支), the Five Elements (五行), the twelve double-hours (十二时辰, shichen) and basic Life Palace (命宫, minggong) imagery: see which double-hour today is better for ranked, ARAM or TFT. It is front-end only; data is saved only in the browser's localStorage, with no server and no account.

**[▶ Use it online](https://lv5accelerator-xy.github.io/ranked-almanac/)**

> For entertainment and traditional-culture experience only. It is not a scientific prediction and does not guarantee wins or losses in games.

## Features

- Switch the date to see the lunar date, nayin (纳音), day pillar and whole-day scores, all updated together.
- See what the current double-hour is better for: ranked / ARAM / TFT, plus whole-day scores for all twelve double-hours and the three golden double-hours for each mode.
- On first use, enter your birth date and time, and they are converted automatically into a lunar month and double-hour; you can turn off the Life Palace bonus later.
- AI fortune reading (AI 解签) is optional: local rules are used by default, and nothing goes online when no endpoint is configured.
- On desktop, both sides show a local SVG bagua (八卦) pattern background.

## Running locally

No dependencies to install and no build step: run `python -m http.server 8000`, then open <http://localhost:8000/>.

## Data and privacy

- The first-time setup saves only `enabled`, `lunarMonth` and `birthHourIndex`; existing valid profiles can still be read, and old fields are not cleaned up automatically. "Clear local chart data" (清除本地命盘资料) in the chart dialog deletes only this project's `shangfenHuangliProfileV1` key, after which the first-time setup comes back.
- The AI is requested only when `window.SHANGFEN_AI_ENDPOINT` is configured and you click "Re-read fortune" (重新解签). A request is cancelled automatically after 15 seconds and falls back to the local rules; you can also click "Cancel request" (取消请求). Refreshing with the same input keeps the current result; when the input changes, the old request is cancelled and its result cleared. Only a single in-memory result for the current input is kept, with no history cache.
- Dates and double-hours follow the device's local time zone, and the day pillar changes at midnight; leap months are treated as the month of the same name. This version uses only basic Life Palace weights; it is not a full Bazi (八字) or Zi Wei (紫微) chart.

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html`, `styles.css` | Entry page and styles |
| `calendar.js` | Stem-branch, double-hour and relationship calculations (all kept here) |
| `app.js`, `extras.js`, `onboarding.js`, `ai-fortune.js` | Page state, extra panels, first-time setup and optional AI fortune reading |
| `assets/` | Bagua pattern background |
| `tests/` | Node regression tests and frozen score samples |
| `.github/` | PR check and Pages deployment workflows |

## Development and testing

Requires Node.js 24; it is not needed to use the app.

```bash
node --test tests/*.test.cjs
```

- Before committing, run `node --check` on each of `calendar.js`, `app.js`, `extras.js`, `ai-fortune.js` and `onboarding.js`, and run `git diff --check`.
- Regression tests use a mock fetch and a controllable clock and timers, and never contact an AI service; the score samples are frozen from main `cb01f71a200569926475624e8f8e8da90619a430`.
- PR CI is read-only and checks syntax and all tests.

## Releases

GitHub Pages is deployed only on a push to `main` or a manual trigger, and runs the same verification as CI before deploying.

## License

The repository does not currently include an open-source license. Being publicly visible does not mean the code may be freely copied, modified or redistributed; to use it, first contact the repository owner for permission.
