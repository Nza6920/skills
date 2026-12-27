# me-skills

English | [简体中文](README.zh-CN.md)

This repository distributes Agent Skills under `skills/`. The database and
Loki subprojects maintain their own CLIs and skill sources. This repository
publishes synchronized copies and directly maintains `redis-query` and
`design-decision-log`.

## Sources of truth

| Skill | Purpose | Skill directory | CLI project or documentation |
| --- | --- | --- | --- |
| `db-query` | Runs guarded, read-only MySQL queries through an explicitly selected profile. It requires database-qualified table names, bounds query cost, and requires approval of the exact profile and SQL before production access. | [`skills/db-query`](skills/db-query) | [Nza6920/db-cli](https://github.com/Nza6920/db-cli) |
| `loki-query` | Queries Grafana Loki through an explicitly selected profile. It bounds query windows and attempts, then separates log evidence, inferences, and unresolved checks. | [`skills/loki-query`](skills/loki-query) | [Nza6920/grafana-loki-query-cli](https://github.com/Nza6920/grafana-loki-query-cli) |
| `redis-query` | Runs bounded, read-only Redis queries with an explicitly selected local environment. It requires approval of the exact target and command for production access. | [`skills/redis-query`](skills/redis-query)  | [Official Redis CLI](https://redis.io/docs/latest/develop/tools/cli/) |
| `design-decision-log` | Tracks design choices the user left open during implementation. The final log lists each choice, alternatives actually considered, and a brief reason. | [`skills/design-decision-log`](skills/design-decision-log) | No CLI required |

Each skill has a canonical entry point.

```text
db-cli/.agents/skills/db-query/SKILL.md
loki-query/.agents/skills/loki-query/SKILL.md
skills/redis-query/SKILL.md
skills/design-decision-log/SKILL.md
```

The `db-cli/` and `loki-query/` directories are ignored, independent Git
worktrees. Make skill changes in the corresponding subproject first, then
synchronize the complete skill directory into `skills/`. Commit the source
change in the subproject and the published copy in this repository. Edit
`skills/redis-query/` and `skills/design-decision-log/` directly.

## Usage

Copy or link `skills/<name>` into a skills directory discoverable by your Agent.

### Design decision log

Ask for a running design decision log or invoke the skill explicitly.

Track consequential choices about product behavior, visual design and
interaction, APIs, data models, architecture, error handling, performance,
and edge cases. Skip routine steps and decisions already settled by
requirements or project conventions.

```text
$design-decision-log Build a settings page with a blue Save button. Summarize the design choices I left open at the end.

$design-decision-log Implement the order list API. Log any choices left open about pagination, empty results, and caching.
```

### Query skills

1. Install and configure the corresponding CLI using the project or official
   documentation linked above. For Redis, create one local
   `~/.redis-env.<environment>` file per environment, following the
   [configuration template](skills/redis-query/references/connection.md).
2. Ensure the CLI is on `PATH`, then invoke the skill explicitly.

```text
$db-query use the uat profile to query the latest 20 rows from logistics.t_waybill
$loki-query use the prod profile to query error logs for order 252143 from the last 30 minutes
$redis-query use the uat environment to inspect the type, TTL, and a bounded preview of cache:order:252143
```

All three query skills require explicit invocation so ordinary conversations cannot
access database or log environments. Connection details and credentials remain
in local configuration and environment variables rather than this repository.

Redis environment files use `REDISCLI_AUTH`, `REDIS_HOST`, and `REDIS_PORT`,
plus the required `REDIS_ENV_TYPE=production|non-production`. Authentication
uses only the complete password in `REDISCLI_AUTH`, preserving characters such
as `@` without splitting or URL-encoding them.
Optional settings cover DB (default 0), TLS, and Cluster. Missing configuration
prompts local setup before any connection; passwords stay out of the
conversation. Default reads use at most ten scan calls with `COUNT 100`, display
up to 100 items, and preview String values up to 4 KiB. Scan counts are work
hints, not hard response limits.

## Workspace layout

```text
skills/                         # published skills
├── db-query/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── design-decision-log/         # root-owned source of truth
│   ├── SKILL.md
│   └── agents/openai.yaml
├── loki-query/
│   ├── SKILL.md
│   └── agents/openai.yaml
└── redis-query/                 # root-owned source of truth
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── connection.md
        └── queries.md
db-cli/                         # independent Git worktree
└── .agents/skills/db-query/    # db-query source of truth
loki-query/                     # independent Git worktree
└── .agents/skills/loki-query/  # loki-query source of truth
```
