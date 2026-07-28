# Open Data Radar

**Rating how open Austrian open data really is**

*ODON Internship · 2–3 weeks*

How reusable is Austrian open data, really — legally and technically? Nobody's put both sides in one place before. This project explores turning ODON's ODMM rating model into something public and searchable, so that question gets an actual answer instead of a guess.

Details below are a starting point, not a fixed spec — scope, exact datasets, and deliverables get shaped along the way.

## Roughly, the project involves

- Picking a batch of Austrian datasets and rating them for legal and technical openness
- Turning that rating process into something more repeatable — a script, a checklist, maybe a small API
- Making the results visible — a simple page or mockup where the ratings can be browsed

## Possible shape over 2–3 weeks

Something like: start by selecting and logging datasets, then rate them and look for ways to automate parts of the check, then pull it together into a small prototype and a way to present it. The exact split of work (data vs. engineering vs. presentation) depends on who's involved and what's interesting to dig into.

## Skills that help

Some Python/scripting, an interest in data licensing, basic HTML/CSS, and a knack for noticing when something's off.

## What might come out of it

A set of rated datasets, a rough pipeline for doing more of this, and some form of public-facing register — shaped by whatever turns out to be worth building.

## Local development

The current prototype is a single static page: [index.html](index.html). No build step or server is required — just open it directly in a browser:

```
open index.html
```

(On Linux/Windows, double-click the file or use `xdg-open index.html` / `start index.html`.)

---

[odon.at](https://odon.at)
