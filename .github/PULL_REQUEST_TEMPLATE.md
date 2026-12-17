## Summary

<!-- What this PR does and why. -->

## Related issue

<!-- "Refs #N", or "Closes #N" if this PR fully delivers the issue. Write "None" if there isn't one. -->

## Decisions, assumptions and deviations

<!-- Meaningful ones only: decisions, assumptions, trade-offs, and deviations from the issue or plan. Write "None" if none. -->

## Verification

<!--
Commands actually run, with summarised results (no full logs, secrets or unnecessary record-level detail).
List any applicable check that wasn't completed, and why. See CONTRIBUTING.md, "Verification evidence".
-->

## Checklist

<!-- Tick what applies. For anything that doesn't apply, write "N/A" and the reason. -->

**Every change**

- [ ] Pre-commit hooks ran on every commit, without bypassing them, and the required CI checks (`test`, `lint-pr-title`) pass

**Release**

- [ ] Version bumped in `pyproject.toml` **and** `CHANGELOG.md` entry written — or N/A (no capability change)
- [ ] Branch, commits and PR title carry conventional prefixes; PR title type matches branch type

**Dependencies**

- [ ] `uv lock` — lockfile regenerated after any `pyproject.toml` change, including the version bump
- [ ] `uv export --no-dev --format requirements.txt --output-file requirements.txt` — regenerated (if runtime deps changed)

**Quality**

- [ ] `uv run pytest --cov=src --cov-report=term-missing` — all tests pass, no unexplained skips
- [ ] New or changed functionality has meaningful tests that establish the intended behaviour
- [ ] Reproducible bug fixed: regression test added, written first where practical
- [ ] Table contents could change: data verification done, with evidence under *Verification* (full local batch where applicable)
- [ ] No verification weakened to make something pass, unless the change follows an agreed change in requirements

**Docs**

- [ ] Docs updated if behavior, layout or conventions changed
- [ ] ADR added in `docs/adr/` if this PR changes the system's shape

## Known limitations

<!-- Anything deliberately incomplete, mirroring the CHANGELOG. Write "None" if none. -->

## After merge

Tag the release, if this PR bumped the version: `git tag -a vX.Y.Z -m "..."` && `git push origin vX.Y.Z`
