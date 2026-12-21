# Proposal: a check that keeps private data out of a public repo (TODO T-32)

Written 2026-12-21 at the request of the `server` session. **A proposal: nothing is built.**
First user: `investment-research`, a public code repo whose private data sits in a
separate private repo cloned at the gitignored `data/raw/private/`. Its `CLAUDE.md` bans
the owner's money data from tracked files, commit messages and PR text; no check
enforces that.

## Recommendation

**Put the check in the template, switched on by the project.** It does nothing in a
project that hasn't opted in. Several projects share the public-code, private-clone
layout, so a fork in one of them would be copied by hand to the rest. Opting in must be
explicit: in a project whose private clone holds collected public text, matching against
all of it would flag ordinary words and numbers.

Convention followed: gitleaks and git-secrets, which scan staged changes in a git hook
and take a list of allowed exceptions. Described from memory, not checked for this
proposal. Neither is used directly, because they look for patterns known in advance, and
here the values themselves are the secret.

## Design

**Files**
- `scripts/check_private_data.py`: standard library only, and able to run on Python 3.6
  (the server's system `python3`).
- `.githooks/pre-commit` and `.githooks/commit-msg`: new, a few lines each.
- `.githooks/pre-push`: calls the check on the commits being pushed, from the ref lines
  git passes on stdin. This is the last gate before publication, and it catches a commit
  made with `--no-verify`. The current hook reads `HEAD` instead (T-12 step 3), so do that
  fix first.
- `private-data-check.json`, tracked, in the project only: turns the check on, and lists
  allowed exceptions as path plus reason. It never holds a private value.

**What counts as private data.** Three layers, the most certain first:
1. **Files.** Anything staged under `data/raw/private/`, or a file identical to one in the
   private clone (compare git blob hashes).
2. **Names.** A list kept in the private repo, `leak_terms.txt`: institutions, account
   nicknames, client names. Matched as whole words, ignoring case. People keep it up to
   date, so a name nobody added is not caught.
3. **Amounts.** Numbers read at run time from the private files, with `$` and commas
   removed, matched only when distinctive: 5 or more digits, or 4 or more including cents.

**Output.** Path, line number and layer, for example `docs/x.md:12: matches a private
amount`. Never the value, the matched line or the private file it came from. If the path
itself matches, the path is withheld too. Nothing is cached or logged.

**When the private clone is missing**
- A worktree looks in the main clone, found with `git rev-parse --git-common-dir`.
- If it still isn't there, layers 2 and 3 can't run. The check prints
  `SKIPPED: private clone not found; names and amounts were NOT checked`, and never "OK".
- A clone that is present but has no readable files or an empty `leak_terms.txt` fails.
  Otherwise the check would pass having compared against nothing.
- CI has no private clone, so it runs layer 1's path rule and prints the same SKIPPED line.
  CI also runs after the push, when the data is already public, so the hooks are the real gate.

**Tests**, all with made-up data in a temporary repo:
- one planted leak per layer is refused, in a file, in a commit message and at push;
- the made-up value never appears in stdout or stderr;
- a missing clone prints SKIPPED; an empty one fails;
- a worktree finds the main clone's private data;
- a project that hasn't opted in gets no output;
- each planted-leak test is shown to go red with its layer disabled, before merge.

## What it will not catch

- A rounded or reworded figure ("about 40k"), a percentage or a derived total.
- Text inside images, PDFs or other binary files, unless the whole file is identical.
- **PR titles, bodies and comments.** They go through `gh`, not git, so no git hook sees
  them. A Claude Code hook on `gh pr create`, `gh pr edit` and `gh pr comment` could.
- Pushes from a clone where `core.hooksPath` isn't set. The SessionStart notice reports that.
- Anything already in the history. Run the check once over every commit when it is turned on.

Rejected: a hashed list of values in the public repo or CI (amounts are short enough to
guess every one and compare hashes); a GitHub secret holding the values (a second copy to
keep current, for a check that runs too late).

## Not measured

How often layer 3 would flag an innocent number. A script that compared the private and
public files and printed only counts was blocked by this session's permissions, so no
private file was read for this proposal. The 5-digit threshold is a guess. The session
that owns each project should measure it, printing counts only, before layer 3 can block.

## Open choices for the owner

1. **No private clone at push time: allow or refuse?** Recommended: allow, with the
   SKIPPED line. A cloud session loses unpushed work, and one without the clone has no
   private files to copy from, though it may still know figures from the chat.
2. **Amounts: block from day one, or warn until the false alarms are counted?**
   Recommended: warn first. Files and names block from the start.
3. **Cover PR text in the first version?** Recommended: yes for `investment-research`,
   as a separate second PR, since its rule names PR text.

## Order of work

1. T-12 step 3 (`pre-push` reads the pushed refs).
2. The check, hooks and tests in the template, switched off by default.
3. `investment-research` takes the update, adds `leak_terms.txt` to its private repo,
   turns the check on and scans its history.
4. PR text. Then offer it to the other projects with this layout, one at a time.
