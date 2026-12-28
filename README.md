# Open Data Radar 🇦🇹

ODMM-based openness rating for Austrian open data.

## What it is

Open Data Radar is a listing of open data with relevance to Austria. Each entry is assessed for its **technical** and **legal** openness using ODON's [ODMM](https://odon.at/en/open-data/#odmm) — a model for rating how freely a dataset can actually be used, not just whether it's labeled "open".

More about the project on the ODON Lab: [odon.at/en/lab/open-data-radar](https://odon.at/en/lab/open-data-radar/)

## What's inside

The current batch covers 33 entries on Austrian traffic and mobility data (more categories are expected to follow). For each one, [`index.html`](index.html) shows:

- A searchable, sortable table of all entries
- Technical openness rating (T1–T4, ODMM) with a plain-language explanation for each level
- Legal openness rating (L1–L4, ODMM) with a plain-language explanation for each level
- Filter dropdowns to narrow down by either rating
- A German/English toggle for the page's intro and footer text

## Data & methodology

The ratings and their justifications live in [`data/datasets.md`](data/datasets.md) — that's the source of truth the site is built from. The rating scale itself comes from ODON's [ODMM](https://odon.at/en/open-data/#odmm).

## Running it locally

The site is a single static page, no build step or server required:

```
open index.html
```

(On Linux/Windows: double-click the file, or use `xdg-open index.html` / `start index.html`.)

## Origin & credits

This version was built during an [internship](https://odon.at/en/internships/) at ODON by [Michael Ebalukhe](https://www.linkedin.com/in/michael-ebalukhe-639b90421).

## License & contributing

This project is published under the CC BY 4.0 license. If you're interested in contributing, send us an email at [info@odon.at](mailto:info@odon.at).

Bootstrap 5.3.3 and Bootstrap Icons 1.11.3 (both MIT-licensed) are stored locally in [`vendor/`](vendor/), so the page loads nothing from other servers.

---

[odon.at](https://odon.at)
