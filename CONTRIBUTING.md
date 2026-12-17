# Contributing

This project has one human engineer, who owns it and makes the final
decisions, working with AI coding agents (currently Claude Code and Codex,
run locally). This file is the authoritative home for practices that apply
to every contributor, human or agent. Agent-specific operating instructions
live in [`AGENTS.md`](AGENTS.md).

## Development setup

- Python 3.12, managed via [`uv`](https://docs.astral.sh/uv/) — `uv` installs and pins the
  interpreter itself, no separate pyenv/venv setup required
- Clone the repo, then run:
  ```bash
  ./setup.sh
  ```
  This installs dependencies (`uv sync`), wires up the pre-commit git hook, seeds
  `data/landing_zone/` from the committed sample batch if no landing data exists yet, and
  builds the landing catalog under `catalog/` from `setup/schema_landing.sql` — requires `uv`
  and `duckdb` to already be installed
- To run those steps individually instead (or if `setup.sh` fails partway through):
  ```bash
  uv sync
  uv run pre-commit install
  mkdir -p data && cp -R sample_data/landing_zone data/   # fresh clone only
  mkdir -p catalog
  duckdb hadur.duckdb -init setup/schema_landing.sql -no-stdin
  ```
- Bronze views are built separately, after at least one pipeline has written output:
  ```bash
  duckdb hadur.duckdb -init setup/schema_bronze.sql -no-stdin
  ```
- Run any project command through `uv run <command>` (e.g. `uv run pytest`) instead of
  activating the virtualenv manually — `uv run` uses `.venv` automatically

## How work happens

**Principles**

- **AI-first, flexible collaboration.** Work can be delegated to an agent,
  done collaboratively, or hand-coded, and can move between these within one
  task. These are ways of working, not categories: nothing is labelled or
  recorded.
- **Proportional process.** Planning, documentation, testing, data validation
  and review scale with a change's nature and significance. Quality standards
  are the same whoever implemented it.
- **Model independence.** Requirements, decisions, plans and progress live in
  the repository and on GitHub, never only in one provider's conversation
  history or memory.
- **Engineering ownership.** The engineer understands the important
  decisions, behaviour, assumptions and trade-offs of what they merge well
  enough to review, maintain and own it, without reconstructing every detail.
- **One home per rule.** Documents link to the authoritative source rather
  than restating it.
- **Policy is not access control.** Written rules state expectations. Tool
  permissions, the `main-protection` ruleset and CI enforce what can be
  enforced.

**Roles**

| Role | Responsible for |
|---|---|
| Engineer (human) | Direction and priorities; agreeing requirements and architecture; approving plans for substantial delegated work; settling consequential questions and disagreements; resolving substantive review threads; final review; merging; release tags; GitHub settings and access |
| Implementation agent | Exploring; drafting specifications and ADRs; planning; implementing; testing and verification; docs; drafting version and CHANGELOG changes; PRs with evidence; addressing review findings |
| Review agent | Independent, advisory review (see [Review](#review)) |
| Automation | Pre-commit, CI, the `main-protection` ruleset, PR title lint, Dependabot, and future required checks |

What agents may do on their own, and when they stop to consult the engineer,
is in [`AGENTS.md`](AGENTS.md).

Start with one active implementation task at a time. There's no fixed
maximum; concurrency grows with experience. Worktrees are optional, used only
when isolation or simultaneous work is clearly worth it.

**In place vs planned.** Some standards in this file are agreed targets that
aren't built yet. They're marked *(planned)*, they aren't gates until they
exist, and no one should claim to have run them. The work to build them is
tracked in [GitHub Issues](https://github.com/m-ames1/hadur-data-platform/issues).
A new automated check becomes required once it's established and ready to
enforce.

## Issues and specifications

- Brainstorm anywhere. Condense (don't transcribe) meaningful requirements,
  decisions and project knowledge into shared artifacts when they're needed.
  Not every discussion needs one.
- GitHub Issues is the home for actionable upcoming work. The README holds
  high-level direction, capabilities and status; the CHANGELOG holds release
  history and known limitations. Don't duplicate the backlog between them;
  link instead. No Projects boards, elaborate labels or milestones until a
  need shows up.
- An issue can start as a rough idea. Acceptance criteria and plans come as it
  matures.
- The issue body is the current agreed specification (what and why); comments
  keep the history. Write material changes to requirements or design into the
  body. Lasting behaviour and domain knowledge go into long-term docs.
- For substantial or ambiguous work, have an AI critique the requirements
  (ambiguities, edge cases, assumptions) while exploring and planning.

**Where decisions are recorded**

| Level | Home |
|---|---|
| Architectural (the system's shape) | An ADR in [`docs/adr/`](docs/adr/), under [its rules](docs/adr/README.md) |
| Feature design | The issue |
| Implementation choice | The code, plus the PR description when it matters |

Significant architectural decisions are agreed, in an issue or a working
session, before they're implemented. An ADR can be drafted whenever useful and
may change until it merges. It's accepted when it merges with the PR that
actually establishes the decision, which isn't necessarily the feature's first
PR. Later PRs reference it.

## Planning

- The specification says what and why; the plan says how.
- Substantial delegated work needs an agreed plan before coding. Collaborative
  work can plan as it goes. Straightforward changes need no planning artifact.
- A plan covers approach, tests, data validation, docs, architectural impact
  and open questions, as far as each applies. Save it, usually as an issue
  comment, when it's needed for continuity, review or handoff.
- Plans guide the work rather than bind it. Record meaningful deviations in
  the PR description.

## Definition of done

Each expectation applies when its trigger is present. The [PR
template](.github/PULL_REQUEST_TEMPLATE.md) checklist follows this table.

| Trigger | Expectation |
|---|---|
| Any change | Pre-commit and CI pass |
| Functionality is added or changed | Meaningful tests that establish the intended behaviour |
| Reproducible bug | A regression test, written first where practical |
| Table contents could change | Applicable [data verification](#data-validation), with evidence; against the full local batch where applicable |
| A pipeline stage or data check changes | Verification on the committed sample in CI *(planned)* |
| The system's shape changes | An ADR, under the [existing rules](docs/adr/README.md) |
| A capability is added or changed | Version bump and CHANGELOG entry (see [Versioning](#versioning)) |
| Behaviour, layout or conventions change | Docs updated |
| Something is deliberately left incomplete | A *Known limitations* entry, plus an issue if a fix is intended |

**Verification integrity**

- Required verification either passes or is explicitly reported as
  incomplete. Reporting it doesn't make the change mergeable: any exception is
  agreed explicitly with the engineer.
- Never silently skip a check, mark it N/A without a reason, or claim it
  passed without running it.
- Don't weaken verification to make something pass: removing assertions,
  adding skips, changing expected results, lowering thresholds or disabling
  checks. Changing verification to follow agreed changes in requirements or
  behaviour is fine.

## Testing

- Derive tests from intended behaviour, requirements and acceptance criteria,
  not from what the implementation happens to do. When the same author wrote
  the code and its tests, check that the tests actually prove correctness.
- New or changed functionality has meaningful tests for the behaviour that
  applies. A coverage figure doesn't replace them.
- Test-first is encouraged for features. Strict TDD isn't required, and
  exploratory work keeps its flexibility.
- Use unit, integration and end-to-end tests as fits. Prefer realistic
  integration tests (for example real Delta writes to a temporary directory);
  other techniques are fine where they suit.
- Skip a test only with a stated reason. Unfinished placeholder tests must not
  look like verification.
- **Coverage** *(planned)*: back-fill meaningful tests, measure, then enforce
  a minimum and raise it deliberately. Coverage is a floor, not a measure of
  test quality. Thin pipeline entry modules are covered through end-to-end
  tests, not excluded, and the coverage configuration must be confirmed to
  measure them.

## Data validation

Three purposes, kept distinct:

1. **Runtime data contract validation:** Pandera schemas and row-level
   quarantine in the pipeline (ADRs [0009](docs/adr/0009-bronze-validates-structure-not-types.md)
   and [0010](docs/adr/0010-row-level-quarantine-in-bronze.md)). In place.
2. **Runtime data quality gates:** product behaviour that protects the data
   product, such as blocking publication. Built as roadmap features.
3. **Development verification:** evidence that an engineering change produces
   correct data, in two tiers:
   - **Tier 1:** automated checks on the committed sample, in CI *(planned)*
   - **Tier 2:** checks against the full local batch, where applicable

   Until automated checks exist, development verification is done by hand
   and reported as evidence.

- Derive the assertions for each layer from its data contracts, requirements,
  architecture and expected behaviour. Null rates can legitimately differ
  after quarantine, and unchanged row counts alone don't prove idempotency.
- Derive privacy verification from the applicable requirements.
- Passing checks is evidence, not proof that every data problem has been
  found.
- The preferred mechanism is SQL assertions run through pytest against the
  DuckDB catalogs. Python, Pandera or something else is fine where it suits a
  check better.
- Sample runs and full-batch runs get clearly separate execution paths
  *(planned)*. Ordinary tests must never process or modify the full working
  dataset.

## Data and environments

- Development uses local coding agents in the existing environment. Cloud
  agents may be adopted later, when there's a clear benefit.
- The repository holds what ordinary development from a clean clone needs.
  Some tasks may still need additional authorised context, tools or data.
- The **full local batch** (the synthetic full dataset and its data-quality
  manifest, under gitignored `data/`) is treated as production data:
  - it stays on the local machine and out of cloud environments, so
    full-batch verification runs locally
  - prefer aggregate or summarised results when they're enough
  - individual synthetic records may be inspected without separate approval
    when there's a real engineering purpose: exploring, debugging,
    understanding source data, or investigating transformation and quarantine
    behaviour
  - this doesn't extend to real sensitive healthcare data, which needs
    purpose-driven, appropriately authorised access
- These are separate concerns: where a tool runs; what it can read (gitignored
  files are still readable); what it may send to a remotely hosted model;
  which credentials it holds; which operations it may perform.
- Isolation requirements:
  - ordinary tests and sample runs don't modify the full working dataset
  - source data is protected against unintended modification
  - independent runs don't interfere with each other's outputs when
    isolation is needed

## Verification evidence

The PR's *Verification* section reports:

- the commands actually run, with summarised results
- any applicable check not completed, with the reason

CI is authoritative for the checks it runs. Local verification must be
reproducible. Don't paste full logs when concise evidence is enough. Never
include secrets, sensitive data or unnecessary record-level detail in
evidence, PR descriptions or logs.

## Code quality

- Ruff enforces mechanical rules (lint and format, through pre-commit and CI).
  Rules that need judgment are checked in review.
- Documented engineering standards for style *(planned)*.
- Automated type checking *(planned)*: assess the baseline and tooling, then
  enforce at a sensible point, without an unrelated clean-up project.

## Dependency workflow

Dependencies are only ever changed via `uv add <package>` / `uv remove <package>`
(or `uv add --dev <package>` for dev-only tools) — never by hand-editing the
`dependencies` list in `pyproject.toml`. Those commands update `pyproject.toml`
and `uv.lock` together, atomically, so the two can't drift apart.

`requirements.txt` is a separate export artifact, used only to install
`src/meridian_health` into the Airflow image (see `Dockerfile`). It is never
updated by `uv add`/`uv remove` — it's regenerated automatically by a
pre-commit hook, described below.

Dependabot security updates are enabled. Dependabot PRs bump `uv.lock` but
don't regenerate `requirements.txt`, so the `dependabot-requirements-sync`
workflow does it on the PR branch (see below). Review and merge them like any
other PR.

## Automated checks

Pre-commit hooks run on every `git commit`, in order, and stop at the first
failure (`fail_fast: true`):

1. `ruff` — lints, auto-fixes what it can
2. `ruff-format` — auto-formats
3. `uv-lock` — verifies `uv.lock` matches `pyproject.toml` (check only)
4. `uv-export` — regenerates `requirements.txt` from `uv.lock`, only if step 3 passed

If `uv-lock` fails, the commit is blocked and `requirements.txt` is left
untouched — that's a signal something drifted outside the normal `uv add`
workflow and needs investigating, not something to fix by re-running export.

If `uv-export` regenerates `requirements.txt` with real changes, pre-commit
reports that step as failed even though nothing is wrong — `git add
requirements.txt` and commit again to pick up the regenerated file.

There's no pre-commit hook for tests; running the full suite on every commit
would be too slow. Run `uv run pytest --cov=src --cov-report=term-missing`
yourself before pushing — CI is the only enforced backstop if that's skipped.

CI runs as three GitHub Actions workflows on every pull request:

| Workflow | Job | Required to merge | What it does |
|---|---|---|---|
| `ci.yml` | `test` | Yes | Re-verifies the lockfile, `requirements.txt` sync, lint, and format, then runs the tests |
| `pr-title-lint.yml` | `lint-pr-title` | Yes | Checks the PR title against the convention below. Skipped on Dependabot PRs |
| `dependabot-requirements-sync.yml` | `sync-requirements` | No | On Dependabot PRs only, regenerates `requirements.txt` and pushes it to the PR branch |

Required checks are enforced by the `main-protection` ruleset. A skipped
required check counts as passing, which is why `lint-pr-title` can be required
while skipping Dependabot's PRs, whose titles don't follow the convention.

`ci.yml` runs these steps, as a backstop for hooks that were skipped or
bypassed locally, and is the only place tests actually run automatically:

1. Sync dependencies (`uv sync --locked`) — fails if the lockfile is out of sync
2. Verify `requirements.txt` is in sync with `uv.lock`
3. `ruff check .`
4. `ruff format --check`
5. `uv run pytest`

`ci.yml` also runs on every push to `main`, which re-tests the squash commit
that actually landed. A failure there doesn't undo the merge — fix forward
with a new PR.

`dependabot-requirements-sync.yml` pushes with a fine-grained personal access
token stored as the `DEPENDABOT_SYNC_TOKEN` secret, because GitHub makes the
default token read-only on Dependabot-triggered runs. The token expires; when
it does, this workflow fails and the token needs regenerating.

## Local querying

Tables are addressed as `<layer>.<provider>.<table>` — e.g. `bronze.meridian_health.encounters`.
Each medallion layer is a separate DuckDB catalog file under `catalog/`, and each provider is a
schema inside it. A single DuckDB file offers only `schema.table`, so the layer has to be a
catalog to get three levels.

`ATTACH` is per-connection session state and is never persisted, so every session runs the
attach script:

```bash
duckdb hadur.duckdb -init setup/attach.sql
```

Run it from the project root — the views store relative paths and resolve them against the
process working directory.

When onboarding a provider, add a schema to the relevant layer catalog — in
`setup/schema_landing.sql` for landing, `setup/schema_bronze.sql` for Bronze — rather than a
new view-name prefix. Layer catalogs are gitignored build artifacts, reproducible at any time
from those scripts.

## Branching model

Trunk-based — no long-lived `dev` branch. Short-lived feature branches off `main`,
merged back via pull request.

**Branch naming:** `<type>/<short-description>`

Examples:
- `chore/repo-setup`
- `feat/silver-deidentify`
- `fix/gold-schema-drift`

Types in use: `feat`, `fix`, `chore`, `docs`, `refactor`.

## Commit messages and PR titles

PRs are squash-merged, so the PR title becomes the single commit that lands
on `main`. PR titles are enforced by the `lint-pr-title` check:

- Format: `type: Description`, following [Conventional Commits](https://www.conventionalcommits.org/)
- `type` is one of the types above, and matches the branch type
- The description starts with a capital letter
- Example: `chore: Add DuckDB dependency`

Commits inside a PR follow the same title format by convention, with a body of
bullet points, one per change. They aren't checked, because squash merging
discards them.

## Versioning

- SemVer (`MAJOR.MINOR.PATCH`), tracked in `pyproject.toml`'s `version` field
- Stays in `0.x` through v1 — no stable public contract yet
- **MINOR** bumps once per completed feature (a self-contained capability — e.g. dirty-data cleaning, de-identification, privacy-cleaning, the reference-table join), not batched by medallion stage. Each feature-sized PR gets its own bump and CHANGELOG entry; a medallion stage (Bronze/Silver/Gold) being "done" is just wherever its last feature bump landed, not a bump trigger on its own.
- Releases get an annotated git tag: `git tag -a vX.Y.Z -m "..."`, pushed explicitly with `git push origin vX.Y.Z`
- Era tags mark full re-platforms, separately from SemVer: `airflow-platform-v1` is applied once v1 is feature-complete (one provider onboarded, data flowing end-to-end through Gold)

## Pull requests

- All changes land on `main` through a PR — direct pushes are blocked by the `main-protection` ruleset, enforced even for the repo owner
- PRs require conversation resolution and linear history (squash merge only)
- `test` and `lint-pr-title` must pass before merge — enforced as required status checks
- New or changed functionality includes its tests in the same PR (see [Definition of done](#definition-of-done))
- A PR references its issue when there is one, and follows the [PR template](.github/PULL_REQUEST_TEMPLATE.md). Its description covers meaningful decisions, assumptions, trade-offs and deviations, not every minor choice, plus the [verification evidence](#verification-evidence)
- Draft PRs only where useful. Marking a PR ready for review isn't approval to merge
- Required approvals: 0, since there's one human engineer. If contributors join, raise required approvals to 1 in the `main-protection` ruleset. Any future ruleset change or bypass must keep the existing protections

### Review

- Substantive changes get an independent AI review; it's optional for
  straightforward ones. The reviewer starts from fresh context, reviews a
  stable PR revision (never an unstable working tree), never modifies the
  implementation, and checks against the agreed requirements, architecture,
  standards, tests and evidence.
- Claude Code and Codex reviewing each other's work is the starting practice,
  not a requirement. A fresh session of the same model also counts.
- Findings are meaningful and actionable, recorded in the PR, and labelled
  with the reviewing agent. No style nitpicks, speculation or low-value noise.
- AI review is advisory, not a required check.
- The implementer addresses legitimate findings and verifies the fixes.
  Re-review is in proportion to what changed afterwards.
- The engineer resolves substantive review threads (this may be delegated more
  over time) and settles consequential disagreements. Agents don't argue back
  and forth.
- Human review assesses purpose, fit with the architecture, maintainability
  and whether the evidence is sufficient, and may use AI to explain or
  investigate.
- The conversation-resolution requirement doesn't prove that an independent
  review happened or that findings were addressed correctly.

### Merge

Merging is the engineer's approval decision, and only the engineer merges.
It requires enough understanding of the change, the applicable CI checks
passing, adequate verification evidence, appropriate review, and meaningful
concerns resolved. Approval applies to the exact revision merged.

## Architecture decisions

Decisions about the system's shape are recorded in [`docs/adr/`](docs/adr/). A PR that makes
one adds its ADR in the same PR. See [`docs/adr/README.md`](docs/adr/README.md) for the rules.

## Not configured, on purpose

- **Continuous deployment.** There's no deployed service, published package, or built
  artifact to ship yet. Revisit once there's a persistent deployment target, such as a
  long-running Airflow instance, to trigger a build against.
- **Signed commits.** Solo project, so there's no one else's identity to distinguish commits
  from. Revisit if this repo takes outside contributors.
