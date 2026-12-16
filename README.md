# airoh-paper

The hub of a study: one article, written as a [NeuroLibre](https://neurolibre.org) preprint, and every repository it depends on pinned to a commit. Part of the airoh family of templates:

| Template | A project made from it | Visibility | Role |
|---|---|---|---|
| [`airoh-project`](https://github.com/airoh-pipeline/airoh-project) | `<study>.<analysis>` | project's choice | One analysis: fetch, run, clean, verify |
| `airoh-paper` (this one) | `<study>.paper` | public (NeuroLibre needs it) | The article, and the pins of everything else |
| `airoh-handbook` | `<study>.handbook` | project's choice | Design, decisions, roadmap, log of runs |
| `airoh-paper-review` | `<study>.paper.review` | **always private** | Co-authors, emails, reviewer feedback |

To start a study from this template, ask Claude Code to run the `init-airoh-paper` skill (`.claude/skills/init-airoh-paper/`): it asks for the study's details, proposes the companion repositories, and creates nothing without your explicit yes.

## Quick start

Requirements: [uv](https://docs.astral.sh/uv/), and Node.js 22 or later (`.nvmrc` pins 24: run `nvm use` first).

```bash
uv sync
uv run invoke fetch    # clone the handbook, the review repository and each component at its pin
uv run invoke run      # build the article in _build/html (no analysis runs)
uv run invoke verify   # check pins, binder/, NeuroLibre layout, handbook log, privacy, docs
```

## Tasks

| Task | Bare | With `--components a,b` or `all` |
|---|---|---|
| `invoke fetch` | Clone the handbook, the review repository and every component at its pin. A clone already present is left alone. A repository you cannot access is skipped with a warning. `--source name=/path` symlinks an existing clone instead. | Also run `invoke fetch` inside each selected component. |
| `invoke run` | Build the article (`run-paper`). | First run `invoke run` in each selected component, in declared order. `--force` is passed down, and the article's build is cleaned first. |
| `invoke clean` | Remove the article's build (`clean-paper`). | Also run `invoke clean` inside each selected component. |
| `invoke clean-data` | Remove the clones. Refuses a clone holding uncommitted or unpushed work; a symlink is only unlinked. | Only the named clones. |
| `invoke run-paper` | Build the article, executing its pages. | — |
| `invoke clean-paper` | Remove `_build/`. | — |
| `invoke run-binder` | Regenerate the three files of `binder/`. | — |
| `invoke status` | Per repository: its pin, the commit checked out, unsaved work, whether HEAD is pushed. | — |
| `invoke bump` | — | Move each named pin to its clone's HEAD (pushed and clean only), then regenerate `binder/`. `handbook` is accepted as a name. |
| `invoke run-smoke` | Fetch everything, run every component, build the article. | — |
| `invoke verify` | Check the hub against its own rules (see below). | — |

## How the pieces fit

```
paper.md  paper.bib  myst.yml  _toc.yml   the article, as in neurolibre/mystical-article
content/                                  executable pages; content/_results.py reads committed tables
binder/                                   runtime.txt, requirements.txt, data_requirement.json — generated
static/                                   hand-made images
invoke.yaml                               the registry: each component's url and pinned commit
data/<name>/  handbook/  review/          clones made by `invoke fetch`, gitignored
```

- **The article computes nothing.** Every number is an `{eval}` expression and every figure is drawn from a table that a component committed. `content/_results.py` is the only reader.
- **Components are pinned in `invoke.yaml`**, not as git submodules. `invoke bump --components demo` moves a pin once the component's work is pushed.
- **NeuroLibre installs the same components** through repo2data, from `binder/data_requirement.json`, into the same `data/<name>/` folders. repo2data does not check out a pinned commit yet (an upstream change is drafted): the pin is enforced by `invoke fetch`, and the article's provenance page shows the commit actually installed next to the pin.
- **A component must commit the tables the article reads.** NeuroLibre installs components without running them. `invoke verify` warns about an article that reads a file a component computed but did not commit.

## Verification

`invoke verify` runs the generic airoh checks (task list, doc paths, config keys, tracked sizes, lint) and five of its own:

| Check | Fails when |
|---|---|
| `components` | a component has no pin, is checked out at another commit, or (with tasks) lacks `fetch`, `run` or `clean`. Not fetched, or uncommitted changes: a warning. |
| `binder` | a file of `binder/` differs from what `invoke run-binder` would write. |
| `neurolibre` | `paper.md`, `paper.bib`, `myst.yml` or `_toc.yml` is missing; a component URL is not `https://….git`; no page is executable; the article quotes a `data/…` path missing from a fetched component. |
| `handbook_link` | there is no `handbook:` entry, or a run entry of the handbook names a commit found in no repository here. |
| `privacy` | an address or a reviewer quote from `review/` appears in a tracked file (runs only where `review/` is cloned). |

## Prototype status

- airoh's paper-family modules are not released: `pyproject.toml` takes airoh from `../airoh`. The deploy workflow needs the release.
- The demo component (`airoh-project` at `9d72a7a`) does not commit the table the article reads, so `invoke run` needs `invoke run --components demo` first, and `invoke verify` warns. Its `invoke fetch` downloads from figshare, which refused the download (HTTP 403) on 2026-12-16.
- `myst.yml` uses `book-theme`: the `article-theme` renderer crashed at startup here (see the comment in `myst.yml`).

## Licence

Code: MIT (see `LICENSE`). Article text: CC-BY-4.0, as declared in `myst.yml`.
