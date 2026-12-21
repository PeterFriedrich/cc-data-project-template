# Proposal: a check that keeps private data out of a public repo (TODO T-32)

Written 2026-12-21 at the request of the `server` session. **Built 2026-12-21; the script's docstring is the current description.**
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
- `private-data-check.json`, tracked, in the project only: turns the check on. It never
  holds a private value.
- `leak_allow.txt`, in the private repo: values cleared as false alarms, each with a reason.
  It is private because listing a cleared amount in the public repo would point at it.

**What counts as private data.** Three layers, the most certain first:
1. **Files.** Anything staged under `data/raw/private/`, or a file identical to one in the
   private clone (compare git blob hashes).
2. **Names.** A list kept in the private repo, `leak_terms.txt`: institutions, account
   nicknames, client names. Matched as whole words, ignoring case. People keep it up to
   date, so a name nobody added is not caught.
3. **Amounts.** Numbers read at run time from the private files, with `$` and commas
   removed, matched only when distinctive: 5 or more digits, or 4 or more including cents.

**Output.** Path, line number and layer, for example `docs/x.md:12: matches a private
amount`. A refusal names the layer and says how to clear a false alarm: add the value to
`leak_allow.txt`, only after the owner agrees it is one.
Never the value, the matched line or the private file it came from. If the path
itself matches, the path is withheld too. Nothing is cached or logged.

**When the private clone is missing**
- A worktree looks in the main clone, found with `git rev-parse --git-common-dir`.
- If it still isn't there, layers 2 and 3 can't run. **A push is refused**, with a message
  saying the private clone is missing and where to clone it. A commit goes through, printing
  `SKIPPED: private clone not found; names and amounts were NOT checked`, never "OK".
  So a cloud session without the clone can't push in a project that opted in.
- A clone that is present but has no readable files or an empty `leak_terms.txt` fails.
  Otherwise the check would pass having compared against nothing.
- CI has no private clone, so it runs layer 1's path rule and prints the same SKIPPED line.
  CI also runs after the push, when the data is already public, so the hooks are the real gate.

**Tests**, all with made-up data in a temporary repo:
- one planted leak per layer is refused, in a file, in a commit message and at push;
- the made-up value never appears in stdout or stderr;
- with the clone missing, a push is refused and a commit prints SKIPPED; an empty one fails;
- a value in `leak_allow.txt` passes, and a different one is still refused;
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
private file was read for this proposal. The 5-digit threshold is a guess. The owner chose
to block from the start and handle false alarms as they come up.

## Owner's choices (2026-12-21, relayed by `server`)

1. **No private clone at push time:** refuse the push.
2. **Amounts:** block from the start, and fail loudly.
3. **PR text:** covered, as a second PR.

## Order of work

1. T-12 step 3 (`pre-push` reads the pushed refs).
2. The check, hooks and tests in the template, switched off by default.
3. `investment-research` takes the update, adds `leak_terms.txt` to its private repo,
   turns the check on and scans its history.
4. PR text. Then offer it to the other projects with this layout, one at a time.

## Review after the merge (2026-12-21, S30)

#143 merged before its fixes commit (`0991294`) was re-reviewed. `/code-review medium` on
that commit gave 10 findings; a security read by hand gave no vulnerability and two gaps
(R4, R12). No project has the check switched on. **Nothing here is fixed.** All values are
made up. "Reproduced" means the script's own functions were called with that input, not a
full commit or push.

| # | Finding | Effect | Status |
|---|---|---|---|
| R1 | A short number and a space join the amount after them: `2026-03-04 219.36` reads as 4219.36 | leak | reproduced, regression |
| R2 | The same cuts a large amount: `2026-03-04 148,213.77` reads as 4148 and 213.77 | leak | reproduced, regression |
| R3 | Comma lists outside `.csv` get one reading: `[7,219.36]` reads only as 7219.36 | leak | reproduced, regression |
| R4 | A letter suffix hides the amount: `7,319.42CR`, `7,319.42DR`, `7319.42EUR`, in private and public files | leak | reproduced |
| R5 | `on_remote` runs `git ls-remote <name>`, which asks the fetch URL. With a separate `pushurl`, commits only on the fetch side count as public | leak | not tested |
| R6 | A broken link in the private clone is skipped silently, so its data isn't compared | leak | not tested; older than `0991294` |
| R7 | When the remote is ahead of this clone, its unknown tip is dropped, so old public matches block a clean push | false alarm | not tested |
| R8 | A linked folder walked before the real one records files under the link's path, so an allow entry for the real path does nothing | false alarm | not tested |
| R9 | A link in the private clone that points into the public repo makes public files count as private | false alarm | not tested |
| R10 | A quoted CSV cell with a sign or currency code (`"-48,213.77"`, `"CAD 48,213.77"`) also registers 213.77 | false alarm | reproduced |
| R11 | Allow entries `CAD 73,190`, `73,190 CAD` and `-73190` are ignored without a message | false alarm | reproduced |
| R12 | `strip_message` drops lines starting with `#`, which `git commit -m` keeps | missed at commit | stripping reproduced; that the push check catches it was only read in the code |

**Proposed fix, not agreed yet.** Read public text every plausible way, because a false
alarm is cheaper than a leak; give private text split readings only where the format is
ambiguous. Fix the rest one by one, each with a test that goes red without its fix, then
review the new diff again: the last round of fixes caused R1 to R3.

Question first: the number pattern has been patched repeatedly. Decide whether one regex
should keep doing this, or whether a small tokenizer that yields every reading is simpler
to get right.
