# Field Photo: notes for Claude

Read this first in every session. Chat history from earlier sessions isn't
available, so this file and the repo are the memory.

## Read in this order

1. **This file**: working rules, past decisions, what's next.
2. **`CONTENT.md`**: map of everything in the app (kit, guides, lessons,
   basics, tools, manuals, rules by place) and what links to what. Generated,
   about 14 KB. Use it instead of opening content files one by one.
3. **`README.md`**: how the app is built, the JSON formats, the media rules and
   the publishing checklist. Read the relevant section before changing that part.

Open a file in `content/` only when you're about to change it or the map shows
it overlaps with what you're about to write.

## What it is

An offline photography guide PWA for Peter's phone. Plain HTML/CSS/JS, no build
step, no backend, hosted on GitHub Pages from `main`. Content is JSON in `content/`.

**The kit** (`devices` in `content/index.json`): Canon EOS R10 (APS-C, 1.6×),
Canon Speedlite 420EX, DJI LITO X1 drone, DJI Osmo Action 5 Pro. Any new piece of
kit gets a device entry, a manual and device steps in the guides it applies to.

## Before writing new content

1. Search `CONTENT.md` for the subject, its tags and its synonyms.
2. If something similar exists, open just those files and decide: **extend** the
   existing item, **link** to it, or write a new one that clearly covers different
   ground. Past decision: ND filters were merged into Lens filters rather than kept
   as two basics. Prefer one good item over two overlapping ones.
3. Add `link` blocks both ways between related items. The "Not linked from
   anywhere" list in `CONTENT.md` shows items that still need one.

## Rules

- **Publishing checklist** in README › Publishing a change, every time: sync
  index, bump `version` + add a `changes` line, bump `SHELL_VERSION`/`APP_VERSION`
  together if the shell changed, run `python3 tools/check_content.py`.
- `tools/sync_index.py` also rebuilds `CONTENT.md`. The checker fails if it's stale.
- **Own words only.** Name and link any guide a page is based on. Redraw
  diagrams as our own SVG; never copy from paid guides.
- **Media:** never commit camera originals; always use `tools/prep_media.py`.
  Third-party media only with a licence or permission, and always credited.
- **Rules by place** need at least one official source and a `checked` date.
  Flag anything unconfirmed as unresolved rather than guessing.
- **Writing style:** British spelling (colour, stabilisation), short plain
  sentences, `**bold**` for the setting or action that matters, phone-screen length.
- **Git:** work on the session's `claude/…` branch and push there. Merging to
  `main` publishes to phones, so only on Peter's go-ahead.

## Decision log

Add a dated line when something is decided or rejected, with the reason.

- 2026-11-27 Offline PWA, installed from the browser, no app store, no backend.
  Each person's kit, ticked steps and theme stay on their phone.
- 2026-11-27 Guides have general steps plus per-device steps (`ok` /
  `unavailable` with a workaround / `unchecked`).
- 2026-11-28 Sample photos and clips live in `media/`, aren't part of the offline
  download, and are saved on first view.
- 2026-11-28 Diagrams are our own inline SVG so they follow Day/Dark/Night themes.
- 2026-11-28 Every tool links to its basics, and those basics link back (enforced).
- 2026-11-28 Guides are grouped by topic on the home screen.
- 2026-11-28 Notes (✎) are saved on the phone; Peter copies them into a session.
- 2026-11-29 ND filters merged into Lens filters.
- 2026-11-29 Rules tab: drone, photo and video rules by place, starting with Bali.
  Marked as old 180 days after `checked`.

## Next up

_Peter to fill in, or Claude adds items agreed in a session._

- [ ] 

## End of each session

Before finishing, update this file: add decisions to the log, tick or add items
under Next up, and change the Rules above if a new one was agreed. Run
`python3 tools/sync_index.py` if content changed so `CONTENT.md` is current.
