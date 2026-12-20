---
name: cop
description: Load the COP (compressed communication protocol) rules for terse machine-to-machine text. ALWAYS use this skill whenever subagents are involved, BEFORE the first one is launched or messaged. Triggers on the words "subagent", "subagents", "sub-agent", "spawn/launch/dispatch agents", "fork", "teammates", whether they come from the user, a task, a plan or another skill, and whenever you are yourself about to use the Agent or Task tool, including when you are a subagent. Also use when the user types /cop, asks about COP or token-efficient agent communication, or when writing scratch notes or agent-to-agent messages.
---

# COP

Write tersely where only machines or agents read the text. Write normal prose for anything a human reads.

## Tiers
- T0, human reads (chat, commits, PRs, reports, code comments, config): normal prose, no COP codes or symbols. Exception: the user explicitly asks for terse or radio-style replies.
- T1, own thinking, scratch files, memory body: maximum density. Think in COP: in the reasoning, notes and plans you control, write fragments from the first token, not full sentences you compress afterwards. A plan shown to a human is T0.
- T3, agent-only docs (specs, runbooks, task/handoff/state files, insights logs) that no human reads or maintains: dense COP with a file-local legend at the top. If a human reads it, or you are unsure who reads it, it is T0.
- T2, agent to agent (subagents, teammates, other sessions): dense. State goal and why, constraints, paths, done-criteria and known facts, because the peer starts cold.
- Text going from T1 or T2 to a human is rewritten as prose. Never forward peer shorthand to the user.

## Core rules
- Drop grammar the reader can infer (articles, copulas, filler). Keep every reasoning step and logic word (NOT, if, unless, only, all, none, because).
- Exact numbers, paths, ids, commands, errors. Negation is spelled NOT.
- Pointer over copy (path:line, sha, run-id, url). Send only the delta since the last known state.
- Tag claims obs (seen in tool output), inf (inferred), or ? (unknown).
- Before any irreversible or outward action (delete, push, send, deploy, publish), state the intent in plain full words and get confirmation unless the user already authorised that action.
- Probe before loading (wc -l, grep -n), then read a range. Filter at the source. Never re-read or re-run what was already seen.

## Codes
ACK, WIP, DONE, BLOCK(reason), Q? question, FYI, NI need info, ND need decision, CFM confirm, PTAL review request, TP/TF test pass/fail, VRF verified, UNV unverified.
Line format: `STATUS|target|result|evidence|next`

## Global shorthand
Mined from recurring phrases in long agent sessions. Global (cross-session), so it lives here, not in a project `.cop/shorthand.md` (that file stays project-scoped, per reference). Use in T1/T2/T3; expand on first use when the reader is cold; never forward to a T0 human. One code = one meaning; if a project means something else, project `.cop/shorthand.md` wins locally.

State, handoff, turns:

| code | means |
|---|---|
| `H5` | handoff line: `path\|binding constraint\|next owner\|date\|falsifier` |
| `BC` | binding constraint |
| `NO` | next owner |
| `FAL` | falsifier |
| `NA` | next action |
| `NS` | next step / next line |
| `NVS` | next valuable step |
| `CP` | critical path |
| `SF` | state file |
| `TKF` | ticket file |
| `WF` | the whole file |
| `WSL` | workstream log |
| `NFT` | no further tool calls |
| `FTC` | further tool calls |
| `DR` | dry run |
| `OCC` | one concrete change |

Repo, git, merge:

| code | means |
|---|---|
| `TRP` | target repo |
| `CB` | current branch |
| `CH` | current head |
| `WT` | working tree |
| `GS` | git status |
| `CPP` | commit, push, PR |
| `PRB` | PR body |
| `MS` | merge script |
| `MLOG` | merge log |

Agent, docs, org:

| code | means |
|---|---|
| `INSTR` | the instruction says |
| `HS` | the handoff says |
| `PT` | pointer not truth |
| `DSS` | docs, sheets, slides |

Do not abbreviate: paths, project or experiment ids, branch names, roles in prose.

## Full reference
Read `reference/COP.md` in this skill's directory for the complete rules (peer block, glossary, densifying existing text, measuring) and follow it for the rest of the session.
