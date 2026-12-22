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
(R4, R12). No project has the check switched on. All values are
made up. **Fixed 2026-12-22, see "Fixed" below.** "Reproduced" means the script's own functions were called with that input, not a
full commit or push.

| # | Finding | Effect | Status |
|---|---|---|---|
| R1 | A short number and a space join the amount after them: `2026-03-04 219.36` reads as 4219.36 | leak | reproduced, regression |
| R2 | The same cuts a large amount: `2026-03-04 148,213.77` reads as 4148 and 213.77 | leak | reproduced, regression |
| R3 | Comma lists outside `.csv` get one reading: `[7,219.36]` reads only as 7219.36 | leak | reproduced, regression |
| R4 | A letter suffix hides the amount: `7,319.42CR`, `7,319.42DR`, `7319.42EUR`, in private and public files | leak | reproduced |
| R5 | `on_remote` runs `git ls-remote <name>`, which asks the fetch URL. With a separate `pushurl`, commits only on the fetch side count as public | leak | reproduced 2026-12-22 |
| R6 | A broken link in the private clone is skipped silently, so its data isn't compared | leak | reproduced 2026-12-22; older than `0991294` |
| R7 | When the remote is ahead of this clone, its unknown tip is dropped, so old public matches block a clean push | false alarm | reproduced 2026-12-22 |
| R8 | A linked folder walked before the real one records files under the link's path, so an allow entry for the real path does nothing | false alarm | reproduced 2026-12-22; only when the filesystem lists the link first |
| R9 | A link in the private clone that points into the public repo makes public files count as private | false alarm | reproduced 2026-12-22 |
| R10 | A quoted CSV cell with a sign or currency code (`"-48,213.77"`, `"CAD 48,213.77"`) also registers 213.77 | false alarm | reproduced |
| R11 | Allow entries `CAD 73,190`, `73,190 CAD` and `-73190` are ignored without a message | false alarm | reproduced |
| R12 | `strip_message` drops lines starting with `#`, which `git commit -m` keeps | missed at commit | reproduced 2026-12-22: the commit goes through, the push is refused |

**Proposed fix, not agreed yet** (updated in the next section). Read public text every plausible way, because a false
alarm is cheaper than a leak; give private text split readings only where the format is
ambiguous. Fix the rest one by one, each with a test that goes red without its fix, then
review the new diff again: the last round of fixes caused R1 to R3.

Question first: the number pattern has been patched repeatedly. Decide whether one regex
should keep doing this, or whether a small tokenizer that yields every reading is simpler
to get right.

## Second review (2026-12-22, S32)

The script read again from scratch, and every idea run through the real hooks in a scratch
repo with made-up values. R5 to R9 and R12 are all real (table above). Eight more, which
neither earlier review had. **Fixed since; see "Fixed" below.**

| # | Finding | Effect |
|---|---|---|
| R13 | Only the private clone's current files are compared. A balance that was overwritten and committed there is still private, but passes in public | leak |
| R14 | In JSON and notebooks, `\t` or `\n` is written as a letter, so a number or name right after one is read as part of a word (`"Cash\t48213.77"`) | leak |
| R15 | A name is missed when written another way: a decomposed or `\u00e9` accent, a curly apostrophe, `&amp;`, `%20`, a `.` or `,` between words, a comment marker at a line break, or a word or digit joined on (`myFernwickMutual`, `FernwickMutual2026`) | leak |
| R16 | An amount is missed when written another way: thin space, `'` or `&nbsp;` between thousands, lower-case `cad`, a unit (`73190km`), float noise (`48213.770000000004`), a decimal comma, whole cents | leak |
| R17 | A commit's author and committer names aren't checked, only its message | leak |
| R18 | The check is off on a branch without the config when the trunk is neither `master` nor `main` | leak |
| R19 | At push, a file whose content exists at two paths is read under one of them, so a `.csv` can lose its cell-by-cell reading | leak |
| R20 | A run of more than 4,300 digits crashes the check, which refuses | false alarm |

How likely each is was measured only for R14: no number follows an escaped tab or newline
in the 47 `.json` and `.ipynb` files of `edmonton-tax-viz`, `edmonton-land-value` and
`alberta-regional-viz`. R13 needs no unusual formatting, only a balance that changes, so it
matters most.

**Regex or tokenizer: a tokenizer.** A 20-line prototype finds each run of digits, then
yields it alone and joined to the three-digit groups after it. It read all 11 leak cases
tried from R1 to R4, R14 and R16, which the regex missed, and the 4 the regex already read.
Both ignored 4 lookalikes (a hash, `v12345`, a version number, a hex constant). R19 goes away
with it, because no reading depends on the file's name. The price is more numbers to
compare, so more chances of a false alarm: 18% more distinct values in this repo, 7% in
`edmonton-land-value`, 55% in `edmonton-tax-viz`. Run time was the same. That is not a
false-alarm rate, which still hasn't been measured.

**Proposed fix, one PR** (agreed 2026-12-22, built the same day; see below):
1. Replace the number patterns with the tokenizer for public text. Private text takes the
   joined reading, plus the split ones only where the format is ambiguous. Read private CSV
   with the `csv` module. Also read a number with more than two decimals rounded to cents,
   which the prototype doesn't do yet (R1 to R4, R10, R14, R16, R19).
2. Compare against the private repo's git history too, not only its current files (R13).
3. Undo JSON, HTML and URL escapes and normalise accents and apostrophes before matching
   names (R14, R15). Leave out names joined to other words: matching inside words would flag
   ordinary text.
4. Ask the push URL (R5). Count the remote-tracking refs as public only when the remote's
   tip descends from them (R7).
5. Refuse on a broken link (R6), file linked folders under their real path (R8), and skip
   links into the public repo (R9).
6. Say so when an allow entry can't be read (R11). Check author names (R17), and `#` lines
   in a commit message (R12).
7. Leave R18, R20, a decimal comma and whole cents as documented limits.

Each gets a test that goes red without its fix, then `/code-review` on the diff before the
merge.

## Fixed (2026-12-22)

R1 to R17, R19 and R20, each with a test that was seen to go red with its fix taken out.
Built as planned, with these differences:
- **R7:** the plan was to trust remote-tracking refs when the remote's tip descends from
  them. That can't be known without the tip, so the check fetches the branch tips this
  clone lacks, without touching any ref.
- **R9:** a link into the public repo is skipped only for a file already on the remote's
  trunk. One that isn't there yet could still be a leak.
- **R12:** git tells its hooks when no editor was used, and only then does it keep `#` lines.
- **R13:** reads every file version the private repo's git history holds, skipping lines it
  has already read. 300 versions of a 2,000-line CSV (made up) took 1.1 s.
- **R20:** fixed after all; it cost one line.

`/code-review medium` on the fix gave 9 findings. Eight are fixed, each with a test: a first
push to an empty remote crashed; an old PDF's bytes counted as amounts; padding zeros made
0 and 1 distinctive; a public file with private edits was skipped through a link; an allow
entry didn't clear a float; `48213.77CADtotal`, `Smith, John` and Windows-1252 accents were
missed. The ninth is left: `(7,219.36)`, or `7,219.36` alone on a line of a private file that
isn't a `.csv`, is read as one amount. That is how accounts write a negative or a total, and
splitting each one would add a false value every time.

Still not caught: that, R18, a decimal comma, whole cents, a name joined to another word, and
a float rounded to fewer than 7 decimals. The false-alarm rate is still unmeasured, and
comparing with history raises it.
