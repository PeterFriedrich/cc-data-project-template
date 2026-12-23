# When a session writes its handoff, and what fills its context

Measured 2026-12-22 (S33) from the Claude Code transcripts on the owner's server,
sessions of 15 or more model calls, main thread only. The oldest transcript kept is from
2026-11-20.

## Handoffs asked for after an idle hour

- 273 short owner messages mention a handoff (nearly all are the `/handoff` command;
  matched by text, so a few are not requests). 79 came more than an hour after the
  session's last reply. By then the prompt cache has expired: the median one rewrote
  127K tokens of context just to write the handoff, 9.7M in all.
- A handoff a session ran itself added a median 7K tokens (30 cases, quartiles 5K and 10K).
- Context size at those 79 requests: 57 were at 120K or more, 36 at 150K or more.

**So:** a session writes the handoff itself when it finishes a big chunk, because the owner
may walk away then, or once it passes about 120K tokens. Size alone would miss 22 of the 79.

120K is a cost setting, not a quality cliff. No source found gives a token count where
quality drops: Chroma's 18-model study (https://www.trychroma.com/research/context-rot)
shows a gradual decline, and the one local measure (the "check the PR before every push"
rule followed 85% of the time under 100K tokens, 76% at 100-150K, 70% above) rests on 27
pushes in its first group.

## Why sessions end up near 150-200K

| Median per session | this template | edmonton-tax-viz | redtabs-manager |
|---|---|---|---|
| Growth after the first call | 105K | 109K | 133K |
| of it, model output (thinking included) | 44K | 44K | 32K |

`redtabs-manager` has no template files and ends up in the same place, so the template
isn't the cause. The rest of the growth is tool output and messages.

## How much of that reading wasn't needed: about 10K of 110K

Measured 2026-12-23 over 272 sessions (all projects, same rules as above; median growth
111K). Tool output is a median 44K tokens per session, about the same as model output.

| Tool output | Mean per session | Share |
|---|---|---|
| Docs other than `TODO.md` and handoffs | 10.9K | 24% |
| Code | 10.6K | 23% |
| Search | 5.2K | 11% |
| Handoffs | 3.8K | 8% |
| `TODO.md` | 1.7K | 4% |
| Git, tests, Python one-offs, web, other tools | 13.4K | 29% |

Each command is counted once, under the first kind it matches.

- **Not needed: about 26%** (95% sampling range 19-33%) of results of 2,000 characters or
  more, which is about 10K tokens a session (7-13K). This is one session's judgment of 40
  results, drawn by size, from the command, short excerpts and the next few steps. No
  second reader checked it.
- It is spread thin: 1 of the 40 was wholly wasted, and 9 were half or more. Typical cases
  are a whole file read for one part of it, and a wide `grep` over docs.
- **Repeats are small:** 4% of tool output (1.7K) is lines already in the context.
- **`TODO.md` is almost never read whole.** Matched against its real lines, a session holds
  a median 2.5K tokens of it here (the file is 18K) and 1.8K in `edmonton-tax-viz` (128K).
  Sessions already search it for one item. Projects with a short file (3-6K) do often read
  most of it.
- An automatic test (does a result's rare wording turn up in later work?) was dropped: a
  random other session scored nearly as well.

**So:** no reading rule would save much. Cutting all of it would take about a tenth off the
growth. Model output and needed reading are the rest.

## The startup load: about 48K tokens before any work

First call of one session in each of two projects (48.2K and 47.8K). Token figures per
part are estimates, from characters at the measured 2.7 characters per token; the first
row is what the first call read from cache, taken to be the shared prefix.

| Part | Tokens (about) | Who can shrink it |
|---|---|---|
| Claude Code's system prompt and tool definitions (cached) | 19.8K | mostly fixed |
| Skill descriptions: built-in (18) | 3.3K | mostly fixed |
| Skill descriptions: synced from claude.ai (15) | 4.1K | owner; used 5 times in 368 transcripts |
| Skill descriptions: the owner's and the project's (9) | 0.9K | - |
| `CLAUDE.md` files: server 3.3K, project 2.2K, user 1.5K | 7.0K | `server`, each project |
| MCP server instructions (8) | 3.1K | owner: connectors |
| Deferred tool names (171) and 3 definitions | 3.4K | owner: connectors |
| Agent types, permission rules, the rest | 6.6K | mostly fixed |

The connectors for Microsoft 365, Slack, Miro and Google Calendar were never called in
those transcripts; Gmail and Claude Docs twice each. Turning off the synced skills and
those six connectors would save roughly 6K, about an eighth of the load.
