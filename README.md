# Coding Journal

Leo's notebook for everything coding: SSQRD, side projects, competitions, classes,
experiments. One entry per coding session, written in Markdown so it diffs, searches and
renders on GitHub, instead of a PDF per session.

## How to add an entry

1. Copy [`TEMPLATE.md`](TEMPLATE.md) to `entries/<year>/<YYYY-MM-DD>-<project>-<topic>.md`
   (for example `entries/2026/2026-12-22-ssqrd-taste-profile.md`).
2. Fill in what applies and delete the rest. Short entries are fine.
3. Add a line to the index below, newest first.
4. Commit and push: `git add -A && git commit -m "Journal: <date> <topic>" && git push`.

Or ask Claude at the end of a session: "add today's session to my coding journal". The
[`CLAUDE.md`](CLAUDE.md) here tells it how.

## Layout

| Path | What lives there |
|---|---|
| `entries/<year>/` | One Markdown file per session, named `YYYY-MM-DD-<project>-<topic>.md` |
| `entries/<year>/originals/` | Older PDFs kept as they were, next to their Markdown version |
| `TEMPLATE.md` | The skeleton for a new entry |

## Projects

Tag each entry with a project in its header. Current ones:

- **ssqrd**: the SSQRD app, website, partner portal and infra
- **personal**: side projects and experiments
- **competitions**: hackathons and contests
- **ta-job**: teaching-assistant work

Add a project here when a new one starts.

## Index

Newest first.

| Date | Project | Entry |
|---|---|---|
| 2026-12-23 | ssqrd | [The SSQRD app: everything built so far (March to December 2026)](entries/2026/2026-12-23-ssqrd-app-the-whole-build.md) |
| 2026-12-22 | ssqrd | [Personalization (taste-1): a taste profile for every shopper](entries/2026/2026-12-22-ssqrd-taste-profile.md) |
| 2026-12-20 | ssqrd | [Search parity, partner rules, the Holidays tab and Brand of the day (app 1.4.8 and 1.4.9)](entries/2026/2026-12-20-ssqrd-search-parity-holidays-1-4-9.md) |
| 2026-12-14 | ssqrd | [December redesign and the second test round (app 1.4.6)](entries/2026/2026-12-14-ssqrd-dec-redesign.md) |
| 2026-12-09 | ta-job | [CS1113 Fall 2026: all 13 labs, their autograders and the lab index](entries/2026/2026-12-09-ta-job-fall-2026-semester.md) |
| 2026-12-04 | ta-job | [CS1113 Lab 13 redo (2D lists and list comprehensions) and the final review link](entries/2026/2026-12-04-ta-job-lab-13-and-final-review.md) |
