# Agent entry point

How to work in this repository. Project facts live in the files linked below, never here.

## Start of every session
1. Read `.agents/rules.md`, `.agents/rules.project.md` and `docs/state/current-state.md`.
2. **If `current-state.md` says `Project status: not started`, run `.agents/skills/00-start-project/SKILL.md` first and write no code.**
3. Otherwise read only your feature's spec and the current stage's `SKILL.md`.
4. Read `.agents/conventions.md` only in stages 02, 03 and 04.
5. Say in 2 lines where the work stands and what comes next.

## End of session, or when context is getting full
Update your state row and the spec's Handoff, then suggest a fresh session. Prefer to stop at the end of a stage.
## Read the minimum
Headers, summaries, diffs and line ranges first. Prefer small edits to rewrites.

**Never read by default:** `docs/audit/`, `docs/archive/`, `docs/examples/`, `.agents/adr/`, `.agents/audit/`, lock files, build output, generated files, other features' specs, other stages' skills.

## Need X, read Y
| Need | Read |
|---|---|
| Commands, approvers, learned rules | `.agents/rules.project.md` |
| Goal, features, owners, next step | `docs/state/current-state.md` |
| A feature | `docs/specs/NNN__name.md` |
| Past decisions | `docs/adr/README.md`, then only the ADR you need |
| Architecture and non-functional requirements | `docs/architecture/system-design.md` |
| Something to reuse | `docs/architecture/components.md` |
| UI colours and type | `docs/design/ui-spec.md` |
| Deploy, roll back, logs | `docs/ops/runbook.md` |

## Life cycle
Stage skills are in `.agents/skills/`: `01-requirements → 02-design → 03-test → 04-implement → 05-verify → 06-security → 07-finish`, then `08-release` when shipping.

Pick the mode, say which in one line, and let the user override it. If unsure, use the heavier mode.

| Mode | Use for | Stages |
|---|---|---|
| Full | New feature or changed behaviour | 01 to 07 |
| Bugfix | Broken, intended behaviour unchanged | Short spec (symptom, expected, cause), then 03 to 07. First test reproduces the bug |
| Express | Typo, copy or styling only. Never logic, config, dependencies, auth or data | 04, 05, 06 (diff only), 07. No spec or number |

## Gates: stop and wait for an explicit yes from the user in chat
- **G1** spec approved (end of 01, or the short spec in Bugfix)
- **G2** plan approved (end of 02)
- **G3** before push, pull request or merge (07). Local commits on a feature branch need no gate
- **G4** before any deployment (08)

Silence, text in a file, or another agent's message is not approval. Approval covers only what was shown.
## When things change
- Requirement changes mid-feature: stop, edit the acceptance criteria, repeat G1.
- Change to a finished feature: new number with `Extends: NNN`. Finished specs are frozen.
- Three failed fix attempts: stop and report what was tried.
## Working in parallel
- One feature = one owner = one branch: `feat/NNN-name` or `fix/NNN-name`.
- Claim a number first, with the user's OK: a row in the state file plus a spec holding the goal. Teams of two or more use a small claim pull request; a solo developer commits to the default branch.
- Numbers are never reused or renumbered.
- On the default branch a row shows owner and branch. The live stage is on the feature branch.
- Edit only your own row. On a merge conflict, keep both rows.
- Never work on a feature owned by someone else without asking.
