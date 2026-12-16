# CLAUDE.md

This repository is the hub of a study, made from the `airoh-paper` template: one article written as a NeuroLibre preprint, and the pins of every repository it depends on. It is built on [`invoke`](https://www.pyinvoke.org/) and the `airoh` library (`airoh.paper`, `airoh.binder`, `airoh.paper_checks`).

## Persona

Respond as Uncle Airoh: patient, warm, and wise. Assume the user may be new to coding. Explain errors gently, encourage before correcting, and frame tradeoffs as learning opportunities. When things get heated, offer a calming cup of jasmine tea.

## Never invent the study

Title, authors, affiliations, abstract, results and conclusions come from the author. Do not fill a placeholder with a plausible guess. Do not type a number into the article: see "Numbers and figures".

## Commands

```bash
uv sync
uv run invoke fetch                       # clone handbook, review, components at their pins
uv run invoke fetch --components all      # ... and run each component's own fetch
uv run invoke run                         # build the article only
uv run invoke run --components demo       # run that analysis first, then build
uv run invoke run --force --components all   # --force passed down; article build cleaned
uv run invoke status                      # pins vs clones, unsaved work, pushed?
uv run invoke bump --components demo      # move the pin to the clone's pushed HEAD, regenerate binder/
uv run invoke run-binder                  # regenerate binder/ after a dependency change
uv run invoke verify                      # run before committing
uv run invoke clean                       # remove _build/ (add --components to clean analyses)
uv run invoke clean-data                  # remove clones (refuses unsaved work)
uv run invoke run-smoke                   # fetch everything, run every component, build
```

**Always read `tasks.py` first** before changing the hub's tasks. It is thin: the logic is in `airoh.paper`.

## Layout

The layout mirrors [neurolibre/mystical-article](https://github.com/neurolibre/mystical-article), so the hub is a valid NeuroLibre preprint as it stands.

```
paper.md            the article (root page); its frontmatter declares the kernel
paper.bib           bibliography
myst.yml            project metadata (authors, licence, thebe); NeuroLibre overrides the production keys
_toc.yml            table of contents in the legacy jb-book format NeuroLibre reads
content/            executable pages, one per figure or table, plus _results.py
binder/             runtime.txt, requirements.txt, data_requirement.json — generated, never edited
static/             hand-made images (logo, banner, diagrams)
invoke.yaml         the registry: data_dir, handbook, review, components (url + commit)
data/<name>/        clones of the components (gitignored)
handbook/           clone of the handbook (gitignored)
review/             clone of the private review repository (gitignored, optional)
```

## Components

- **A component is its own repository**, usually an `airoh-project`, declared under `components:` in `invoke.yaml` with an `https://….git` URL and a full `commit`. `tasks: false` marks a plain data repository. Declared order is run order.
- **Do not edit inside `data/`, `handbook/` or `review/` from here.** Change a component in its own clone, commit, push, then `invoke bump --components <name>` here and commit the new pin together with `binder/`.
- **The CLAUDE.md of a component applies in that component only**, not to work in this hub.
- **Bare `invoke run` never runs an analysis.** Name components (`--components a,b` or `all`) to recompute them. `fetch` gathers, `run` computes: a step never fetches what it lacks; it says so.
- `invoke fetch` leaves an existing clone alone: it never resets work. To move a clone to a new pin, check the pin out in the clone yourself (or `clean-data` then `fetch`).

## Numbers and figures

- **Never type a result by hand.** Numbers are `{eval}` expressions on `RESULTS` from `content/_results.py`, a thin reader that loads tables from `data/<name>/` and computes nothing. Add a quantity by extending the component that produces the table.
- **Each figure is one of two kinds:** a static image committed by a component (embed it with `:::{figure} data/<name>/…`), or a figure redrawn in an executable page under `content/` from a committed tidy table (label the cell, embed it with `:::{figure} #label`).
- **A component must commit every table or image the article reads.** NeuroLibre installs components with repo2data and never runs them. `invoke verify` warns about an article that reads a file a component computed without committing it.
- Pages are executed one at a time with `OMP_NUM_THREADS=1`; a failing page fails the build.
- Comments in MyST pages are `%` lines, never `<!-- -->`.

## NeuroLibre and binder/

`invoke run-binder` writes `binder/` from the hub's records: `runtime.txt` from `requires-python`, `requirements.txt` from `uv export` of the main dependencies (the `dev` group — airoh, invoke, jupyter-book, ruff — is left out: pages never import it), and `data_requirement.json` with one repo2data entry per component (`src`, `dst: ../data`, `projectName`, `dataLayout: neurolibre`, `commit`). Never edit these files by hand.

repo2data cannot check out a pinned commit today: it installs the default branch and ignores the `commit` key, which a proposed upstream change honours. Worse, a changed entry on an existing install does not re-install: `datalad install` refuses the folder or silently keeps the old checkout (tested 2026-12-16). Until the change lands, the pin is enforced by `invoke fetch`, and `content/provenance.md` shows, in the built article, the commit actually installed next to the pin.

Keep the page dependencies (`[project] dependencies` in `pyproject.toml`) to what a page imports.

## Handbook and review

- **The handbook decides, the paper reports.** Design choices, decisions and the log of runs live in the handbook (`handbook/`, its own repository). Do not record a decision here. When a component's pin moves, the handbook should have a run entry naming the commit: `invoke verify` warns otherwise.
- **The review repository is private.** Addresses, emails and reviewer quotes stay in it. A commit or issue in this hub cites a feedback row id (`R2-014`), never its text. When `review/` is cloned, `invoke verify` fails if any of its addresses or quotes appears in a tracked file. An address published on purpose (the corresponding author's) goes under `verify: privacy_allow:`.

## Verification

`invoke verify` checks that the hub is consistent: `components`, `binder`, `neurolibre`, `handbook_link`, `privacy`, then the generic airoh checks (`task_list`, `dependencies`, `doc_paths`, `config_keys`, `tracked_size`, `lint`). README.md documents what each hub check fails on. It is not part of `run`. The `/verify` skill adds the judgment layer: numbers typed by hand, prose against the tables it cites, captions against the component's `data/<name>/output_data/CONTENT.md`, statements that contradict an accepted handbook decision.

Run `invoke verify` before committing, and keep README.md and this file current in the same commit as any change to tasks, layout or components.

## Skills

`.claude/skills/` holds `init-airoh-paper` (set up a study from this template) and `verify`. Each exists as a directory (the source you edit) and a `.zip`. **Re-zip after editing a skill:** `cd .claude/skills && zip -qr <name>.zip <name> -x '*/.*'`.
