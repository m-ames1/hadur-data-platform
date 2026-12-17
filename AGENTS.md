# AGENTS.md

Operating instructions for AI coding agents in this repository.

[`CONTRIBUTING.md`](CONTRIBUTING.md) is the authoritative home for shared
practice and applies to you in full: workflow, issues, planning, definition of
done, testing, data validation, data and environments, verification evidence,
review and merge. This file adds only what is specific to agents. If the two
seem to conflict, stop and ask the engineer.

## Orientation

Hadur Data Platform is a medallion (Bronze/Silver/Gold) lakehouse on Delta
Lake over synthetic Synthea healthcare data. Version 1 uses pandas, `delta-rs`,
Pandera and DuckDB; Airflow is provisioned but has no DAGs yet. Current status
is in the [README](README.md#current-status).

| Path | Contents |
|---|---|
| `src/bronze_ingestion.py` | Shared, provider-agnostic Bronze mechanics |
| `src/config.py` | Data paths (from `HADUR_DATA_ROOT`) and table names |
| `src/<provider>/bronze/pipelines/`, `schemas/` | One entry point and one Pandera schema per table |
| `tests/` | Mirrors `src/` |
| `setup/` | DuckDB catalog build and attach scripts |
| `sample_data/` | Committed 10-patient sample batch |
| `scripts/` | Maintenance scripts |
| `docs/adr/` | Architecture decisions and their rules |
| `docs/raw-data/`, `docs/suppliers/` | Source data reference and provider scope |
| `data/`, `catalog/` | Gitignored local datasets and built catalogs |

Sources of truth: the task's GitHub issue, [`CONTRIBUTING.md`](CONTRIBUTING.md),
[`docs/adr/`](docs/adr/README.md), the [README](README.md) and the
[CHANGELOG](CHANGELOG.md).

## Commands

Run Python tools through `uv run`. Use only commands that exist. Capabilities
marked *(planned)* in `CONTRIBUTING.md` have no commands or gates yet: don't
invent them or report them as passed.

**Inspect or verify.** These don't change tracked files or data, apart from
tool caches and the gitignored `hadur.duckdb` session file:

| Command | Purpose |
|---|---|
| `uv run ruff check .` | Lint |
| `uv run ruff format --check` | Format check |
| `duckdb hadur.duckdb -init setup/attach.sql` | Query session; attaches the layer catalogs read-only. Run from the project root |

**Tests: run only once isolation from `data/` is confirmed.** Tests are meant
to be non-mutating, but no one has yet verified that the existing suite leaves
`data/` alone. Before running them locally, inspect what they read and write,
and ask if in doubt. CI runs them on a clean checkout.

| Command | Purpose |
|---|---|
| `uv run pytest` | Tests |
| `uv run pytest --cov=src --cov-report=term-missing` | Tests with a coverage report |

**Modify files, generated outputs or data:**

| Command | What it changes |
|---|---|
| `uv sync` | `.venv`, and `uv.lock` if it's out of date |
| `uv run ruff check --fix .`, `uv run ruff format .` | Source files |
| `git commit` | Runs pre-commit, which can rewrite files and regenerate `requirements.txt` |
| `./setup.sh` | Installs dependencies and hooks, seeds `data/landing_zone/` if it's empty, builds `catalog/` |
| `duckdb hadur.duckdb -init setup/schema_landing.sql -no-stdin` (or `schema_bronze.sql`) | Rebuilds catalogs in `catalog/` |
| `uv run python -m src.meridian_health.bronze.pipelines.<table>` | Reads `data/landing_zone/`, writes Delta tables to `data/bronze/` |
| `uv run python scripts/build_sample_batch.py` | Reads the full batch, rewrites `sample_data/` |

**Caution about `data/`:**

- It may hold the full local batch, not just the sample. Pipelines and setup
  steps run against whatever is there. Run anything that writes to `data/` or
  `catalog/` only when your task authorises it.
- `src/config.py` builds its paths from `HADUR_DATA_ROOT` when it's first
  imported. Setting the variable afterwards doesn't redirect reads or writes.

## Working on a task

- Work from the task's issue and any agreed plan. Make ordinary implementation
  choices yourself, within the agreed scope and established conventions.
- Keep meaningful decisions and progress where the engineer or another agent
  can find them: the issue and its comments, the branch, the PR. Don't write a
  separate handoff document when that information already exists there.
- When continuing someone else's work, continue from the existing branch and
  artifacts rather than starting a conflicting branch.

**Stop and consult the engineer** when you're uncertain about something
consequential:

- requirements or scope, including any change to agreed requirements
- architecture or data contracts
- significant dependencies
- security or privacy
- other important engineering decisions
- a consequential deviation from the agreed plan
- a need to weaken verification to make something pass (see
  [verification integrity](CONTRIBUTING.md#definition-of-done))
- anything in the *Consult first* or *Human-only* columns below

## Authority

| Within the authorised task scope, you may | Consult first | Human-only (for now) |
|---|---|---|
| Branch, implement, test, commit, push, open PRs (draft where useful), mark PRs ready for review | Consequential changes outside the agreed scope, including dependencies, CI, configuration, tests and infrastructure | Merging PRs, enabling auto-merge or otherwise starting a merge |
| Respond to review findings; fix CI failures without weakening checks | Rewriting published git history | Creating release tags; publishing releases |
| Create agreed issues; update an issue's specification to reflect decisions already made | Any change to agreed requirements | Changing GitHub settings, rulesets or access permissions |
| Change dependencies, CI, configuration or tests when that's explicitly in scope | | |
| Clean up authorised generated outputs | | |

**Never:**

- bypass engineering safeguards (for example `git commit --no-verify`)
- edit accepted ADRs contrary to the [supersession rules](docs/adr/README.md)
- access or expose secrets beyond what's explicitly authorised
- modify source data or the full dataset outside the established boundaries

For now you work under supervised local use: on the engineer's machine,
with the engineer supervising, and under their own GitHub identity, so GitHub
can't tell your actions apart from theirs. Separate agent identities and stronger permissions
come when autonomy, access, risk or need justifies them. These rules are
expectations, not access controls.
Tool-level safeguards are being set up under
[#42](https://github.com/m-ames1/hadur-data-platform/issues/42); where a tool
can't enforce a rule, the rule still applies.

## Data access

The policy is in [Data and environments](CONTRIBUTING.md#data-and-environments).
What you read, including gitignored files under `data/`, may be sent to a
remotely hosted model provider, so read what the task needs.

## Opening a PR

- Fill in every section of the [PR template](.github/PULL_REQUEST_TEMPLATE.md).
  In *Verification*, report only what you actually ran (see [verification
  evidence](CONTRIBUTING.md#verification-evidence)).
- When you finish a session, tell the engineer what's done, what's incomplete,
  and where the work stands.

## Reviewing a PR

Review policy is in [Review](CONTRIBUTING.md#review). As the reviewer:

- Start from fresh context. Review the PR's current head (`gh pr view <n>`,
  `gh pr diff <n>`) and note the commit SHA you reviewed.
- Don't modify the implementation, push to the branch, or resolve threads.
- Check the PR against its issue, the applicable ADRs, `CONTRIBUTING.md` and
  its *Verification* section. Look in particular for tests that don't prove
  the intended behaviour, and for weakened verification.
- Post findings on the PR: inline comments where they point at code, plus one
  summary comment stating the reviewed SHA. Start each comment with your
  label, for example `[Codex review]` or `[Claude Code review]`. If there are
  no meaningful findings, say so in the summary.
