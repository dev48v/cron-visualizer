# ⏰ Cron Visualizer

> **Type a Spring `@Scheduled` cron expression and instantly see what it means, a field-by-field breakdown, and the next 10 times it will fire.** Stop guessing whether `0 0 9 * * MON-FRI` does what you think.

<p align="center">
  <a href="https://dev48v.github.io/cron-visualizer/"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
  <a href="#the-format">The format</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run locally</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-fb7185" />
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-fb7185" />
  <img alt="Spring @Scheduled" src="https://img.shields.io/badge/Spring-@Scheduled-6db33f" />
</p>

---

## Why

Cron expressions are write-once, debug-forever. Spring's flavour adds a **seconds** field (6 fields, not 5), so the cron you copied from a Linux crontab is off by one. This tool parses the **Spring 6-field** format and *shows you the actual fire times* — the only real way to know a cron does what you meant.

## The format

```
 ┌───────────── second (0-59)
 │ ┌─────────── minute (0-59)
 │ │ ┌───────── hour (0-23)
 │ │ │ ┌─────── day-of-month (1-31)
 │ │ │ │ ┌───── month (1-12 or JAN-DEC)
 │ │ │ │ │ ┌─── day-of-week (0-7 or MON-SUN; 0 & 7 = Sunday)
 │ │ │ │ │ │
 0 0 9 * * MON-FRI    →  09:00:00, Monday through Friday
```

Supports `*`, `?`, ranges (`MON-FRI`), lists (`SAT,SUN`), steps (`*/15`, `0/30`), and names.

## Features

- **Plain-English description** of the whole expression.
- **Field breakdown** — each of the 6 fields with its meaning.
- **Next 10 fire times**, computed in your local timezone with relative hints ("in 17h").
- **Presets** for the patterns you actually use.
- **The `@Scheduled` snippet**, ready to paste.
- **Zero dependencies.** One `index.html`, works offline.

## The Spring gotchas it surfaces

- **6 fields, not 5** — Spring's leading `seconds` field trips up everyone coming from crontab.
- **`day-of-month` vs `day-of-week`** — if you restrict *both*, Spring fires when *either* matches; use `?` on the one you don't care about.
- **`0` vs `7` for Sunday** — both mean Sunday.

## Run it locally

```bash
open index.html          # macOS
start index.html         # Windows
python -m http.server 8000   # or serve → http://localhost:8000
```

## Contributing

Ideas: a "describe in words" for every edge case, timezone selector, 5-field (Quartz/Unix) mode toggle, last-day-of-month (`L`) support. PRs welcome.

**If this saved you a misfired job, a ⭐ helps others find it.**

## License

MIT © [dev48v](https://github.com/dev48v)
