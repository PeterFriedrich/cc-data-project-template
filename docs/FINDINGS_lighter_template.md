# What a lighter template would save (T-30)

Measured 2026-12-23 (S35) for T-30 part 1. Scripts:
`/home/opc/research/cc-data-project-template/lighter_template_2026-12-23/`.

**Short answer: little, so no presets.** The template costs a small project little per
session. Its one real recurring cost is taking updates. Leaving a piece out already works
by deleting it, so a guide to what is safe to delete covers the need.

## Where a small project would save

"Small" is a copier project with 50 commits or fewer.

| Cost | Measured | What a lighter template would change |
|---|---|---|
| Tokens at startup | Median 51K in small projects, 52K in larger ones; `CLAUDE.md` is about 2.5K of it | Dropping the `CLAUDE.md` lines for six optional docs saves about 0.5K |
| Template text read during a session | Median 4.4K of 98K growth (6 sessions in 3 small projects), 2.6K of 110K (118 sessions in 8 larger ones) | Part of it. The largest item in both is `docs/CHANGE_PIPELINE.md`, which a lean version would keep |
| CI | 14 to 55 s per run (48 runs in 4 small projects) | Seconds |
| Template updates | Median about 8K tokens from the first `copier update` to the next push (31 sessions, range 2K to 61K, other work included). The word "conflict" or a conflict marker showed up in 15 of 32 | The one cost that repeats. Fewer files means fewer updates to weigh |
| Files | `edmonton-budget-history` has 58 files, nearly all from the template | Clutter only |

Not measured: whether unused files mislead a session or a reader. Six small-project
sessions is a thin sample, and only one is from `edmonton-budget-history`.

## What small projects leave unused

No project made with copier has deleted any of the six optional files checked
(`WEB_CACHE_BUSTING.md`, `CLAUDE_WEB.md`, `REMOTE_VM.md`, `make_brief.py`,
`retrieval_report.py`, the `project-audit` skill). Many leave the ledgers empty: of 22
projects, 16 have no row in `ASSUMPTIONS.md`, 16 none in `DATA_ISSUES.md`, 16 none in
`AUDIT_LEDGER.md`, and 16 have the fit table wholly unanswered. An empty ledger costs its
`CLAUDE.md` line and nothing else.

Several of the 22 aren't data projects by name (`job-search`, `practice-manager`), though
the 2026-10-30 DECISIONS row says such a repo hand-copies a subset instead.

## Deleting a file, and the drift notice (part 3's open question)

A file a project deletes stays deleted through `copier update`
(`docs/COPIER.md` §"What an update does to a missing or dropped file"). But
`template_drift.py` compares template commits and never looks at the project's own files,
so it keeps listing a deleted file each time the template changes it. Read from the code,
not run. Fixed in PR #161: a changed file the project doesn't have is left out, unless the
template added or renamed it.

## What breaks when a piece is removed (part 2)

Run 2026-12-23: a project rendered from the template (62 files), one piece removed at a
time, then `pytest` and the six guard commands from `tests.yml`. The untouched project
passed everything. The hooks in `.claude/settings.json` were not run.

| Piece removed | What broke | Also edit |
|---|---|---|
| `project-audit` skill + `AUDIT_LEDGER.md` | Nothing | `CLAUDE.md` |
| `CLAUDE_WEB.md`, `make_brief.py` and its test | Nothing | `CLAUDE.md`, `handoff` skill |
| `WEB_CACHE_BUSTING.md` | Nothing | `CLAUDE.md` |
| `DATA_ISSUES.md` | Nothing | `CLAUDE.md` |
| `REMOTE_VM.md` | Nothing | `CLAUDE.md` (two places) |
| `retrieval_report.py`; `CONTRIBUTING.md`; the `steward` skill | Nothing | `CLAUDE.md` for `steward` |
| `todo_archive.py`, `todo_ids.py`, their tests, `TODO_archive.md` | Nothing | `CLAUDE.md` |
| `CHANGE_PIPELINE.md` | Nothing: the fit-table guard passes on a missing doc | `CLAUDE.md` |
| `template_drift.py` and its test | Nothing in CI | Its session-start hook, which would call a missing file |
| `ASSUMPTIONS.md`, its guard and test | Its CI step | `tests.yml`, `CLAUDE.md`, `project-audit`; the doc comes back on update |
| The fit-table guard and test | Its CI step | `tests.yml` |
| The citation guard and test | Its CI step | `tests.yml` |
| `check_private_data.py`, its test and three hook files | Its CI step and 6 or more `pre-push` tests | Not safe to remove: `pre-push` calls it |
| `DECISIONS.md`, its guard and test | Four CI steps and three test files | Not safe to remove: two other guards import `check_decisions_log.py` |
| All of `tests/` | `pytest` fails with no tests | Not safe to remove |

**A pass here doesn't mean nothing is left dangling.** Removing a doc leaves its `CLAUDE.md`
line pointing at a missing file, and the citation guard only warns about that. So the guide
has to name the lines to edit.
