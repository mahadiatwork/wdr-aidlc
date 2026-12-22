# ADR-001: Use Postgres (example)

- **Date:** 2026-12-22
- **Status:** Accepted
- **Summary:** Store application data in Postgres.

## Context
The app has related data (users, sessions) and needs transactions and backups.

## Options Considered
| Option | For | Against |
|---|---|---|
| Postgres | Mature, portable, many hosts | A server or managed plan to run |
| SQLite | No server | Hard to share between servers |
| Document database | Flexible shape | Weaker fit for related data |

## Decision
Use Postgres.

## Consequences
Migrations are needed for every schema change. Moving between hosts stays easy.
