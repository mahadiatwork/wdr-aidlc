# Wide Reach Media AI-DLC Starter Kit

A lightweight framework that lets any developer or AI agent learn a project's state, rules and next step from a few small reads.

For Wide Reach Media developers, working alone or in a team.

## Stack
| Part | Choice |
|---|---|
| Application | Any. Chosen per project |
| Docs | Markdown in `docs/` |
| Scripts | Node 24 or later, no npm packages |
| Hosting and CI | GitHub template repository, GitHub Actions on Node 26 |

## Quickstart
1. On GitHub, choose **Use this template**, then clone your new repository.
2. Open it in your AI tool and say "Start the project". It runs `00-start-project`.
3. Check the kit at any time:

```sh
node scripts/check-kit.mjs
node scripts/run-command.mjs test
```

## Repo map
| Folder | Why it exists |
|---|---|
| `.agents/` | Rules, conventions, stage skills and kit records |
| `.github/` | Pull request template, code owners, CI |
| `docs/` | State, specs, decisions, architecture, runbook, audit |
| `scripts/` | Checks used by developers and CI |
| `src/` | Application code, grouped by feature |
| `tests/` | Tests |

## Life cycle
requirements → design → test → implement → verify → security → finish, then release, with four approval gates.

## Contributing
- One feature, one owner, one branch.
- Changes to kit-owned files (`.agents/kit-files.txt`) are made in the kit repository, not in projects.
- Owner: `@mahadiatwork`, who reviews the kit every quarter and removes unused rules before adding new ones.

## Upgrading a project
Replace the files listed in `.agents/kit-files.txt`, keep everything else, run `node scripts/check-kit.mjs`, and record the new version in `docs/audit/`.

## Licence
Proprietary. Internal use by Wide Reach Media. Each project chooses its own licence.

**AI agents: start at [AGENTS.md](AGENTS.md).**
