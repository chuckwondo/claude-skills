# CI Workflow (Python + uv)

Target file: `.github/workflows/ci.yml`

Adapt the template below to the repository. The job split is deliberate: a
tiny `config` job derives the Python matrix once and exposes it as an output
(single source of truth -- see the Matrix rule below); a `checks` job runs the
whole pre-commit suite once via `prek` -- so the fast, version-independent
checks (ruff, formatting, actionlint, zizmor, gitleaks, lockfile sync, file
hygiene) are defined once in `.pre-commit-config.yaml` and *enforced* in CI
rather than restated as workflow steps (see `references/pre-commit.md`); and
`typecheck` (mypy) and `test` (pytest) each fan out across that shared matrix.

The principle: define each check once, where its nature fits. Fast,
deterministic, version-independent checks live in pre-commit (instant local
feedback + autofix) and are enforced in CI by running that same config -- the
local/CI overlap is defense-in-depth, not duplicated *definitions*.
Version-dependent checks (mypy, pytest) are matrixed in CI; they are
deliberately not pre-commit hooks (see the Matrix note and
`references/pre-commit.md`).

Type-checking is matrixed -- not run once -- because a project's *types* can
depend on the Python version. A dependency whose version is gated by
`python_full_version` in `uv.lock` (e.g., `numpy` ships 2.2.x for Python 3.10
but 2.4.x for >=3.11) installs different type stubs per interpreter, so mypy
can pass under one Python and fail under another. `[tool.mypy] python_version`
sets analysis *semantics*, not which stubs are installed, so it does not cover
this. Running mypy once under whichever Python CI happens to pick silently
skips the others. If the project pins a single dependency set across all
Pythons (no `python_full_version` markers in the lock), you may collapse
`typecheck` to a single job -- but matrixing is the safe default and mypy is
cheap.

## Adaptation rules

- **Matrix, defined once**: the `config` job derives the version list from the
  `Programming Language :: Python :: 3.x` classifiers in `pyproject.toml` and
  emits it as JSON; `typecheck` and `test` consume it with
  `${{ fromJSON(needs.config.outputs.python-versions) }}`. This keeps the
  matrix from drifting from the project's declared support -- update the
  classifiers and CI follows. GitHub Actions has no YAML anchors and forbids
  `env`/vars inside `matrix:`, so a job output is the canonical way to share
  one matrix across jobs. If the project declares no per-version classifiers,
  fall back to a literal list derived from `requires-python`, quoted (`"3.10"`,
  not `3.10` -- YAML floats truncate trailing zeros), in each job.
- **Fast checks via pre-commit, not standalone steps**: ruff, formatting,
  actionlint, zizmor, gitleaks, lockfile sync, and file hygiene live in
  `.pre-commit-config.yaml`; the `checks` job runs them with
  `prek run --all-files`. Do not also add them as separate CI steps -- that
  re-states the list in two places. The exceptions are two steps that each run
  one hook: zizmor again with `GH_TOKEN`, so its online audits run without
  handing the token to every hook, and `gitleaks-history`, which scans every
  commit for secrets because the commit hook scans only staged changes. A
  modify-on-fix hook (ruff `--fix`, the
  formatter) exits non-zero when it changes a file, so the `checks` job fails
  CI on unformatted/unlinted code with no extra `--check` step. mypy and
  pytest are NOT pre-commit hooks (version-dependent) -- they get the matrixed
  `typecheck`/`test` jobs.
- **Locked sync**: use `--locked` only when `uv.lock` is committed. The
  workflow's `UV_NO_SYNC` stops `uv run` from syncing, so give every job that
  calls `uv run` its own `uv sync` step. Keep `--locked` on that step, because
  `uv run` no longer checks that the lock is current (`--no-sync` implies
  `--frozen`).
- **Coverage**: if the project configures pytest-cov, keep its flags; do not
  add coverage reporting the project has not asked for.
- **One required check**: `required-checks` needs every other job, so it is
  the only check a ruleset requires. Add each new job to its `needs:`. A job
  there must not have its own `if:`, because a job skipped on purpose fails
  the aggregator.

## Template

```yaml
# Continuous integration: lint once, then type-check and run the test suite
# across the supported Python versions, on each code change.
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

# A newer push to a pull request cancels its older run, but each push to main
# gets its own group, so a merge never cancels the run of the merge before it.
concurrency:
  group: ${{ github.workflow }}-${{ github.event_name == 'pull_request' && github.ref || github.sha }}
  cancel-in-progress: true

# Each job's `uv sync` step alone decides what is installed. Without this, a
# bare `uv run` syncs first, which brings back the default groups after a
# partial sync and re-resolves a lowest-direct install. A job that skips its
# sync step fails on a missing module instead.
env:
  UV_NO_SYNC: "1"

jobs:
  # Single source of truth for the Python matrix: derive it from the
  # `Programming Language :: Python :: 3.x` classifiers in pyproject.toml so the
  # typecheck and test jobs cannot drift from the project's declared support.
  config:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      python-versions: ${{ steps.derive.outputs.python-versions }}
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Derive Python versions from pyproject classifiers
        id: derive
        shell: python
        run: |
          import json
          import os
          import pathlib
          import re
          import sys
          import tomllib

          pyproject = tomllib.loads(pathlib.Path("pyproject.toml").read_text())
          classifier_prefix = "Programming Language :: Python :: "
          python_versions = [
              classifier.removeprefix(classifier_prefix)
              for classifier in pyproject["project"]["classifiers"]
              if classifier.startswith(classifier_prefix)
              and re.fullmatch(r"3\.\d+", classifier.removeprefix(classifier_prefix))
          ]

          # Numeric order, so 3.9 sorts before 3.10.
          python_versions.sort(key=lambda version: int(version.removeprefix("3.")))

          # Jobs pinned to python-versions[0], such as coverage and a lowest-direct
          # floor job, need it to be the floor of requires-python.
          requires_python = pyproject["project"]["requires-python"]
          floor = re.match(r">=\s*(3\.\d+)", requires_python)

          if floor is None or floor[1] != python_versions[0]:
              sys.exit(
                  f"The oldest classifier, {python_versions[0]}, is not the floor of"
                  f" requires-python {requires_python!r}"
              )

          # The matrix runs exactly the classifiers, so a skipped minor goes untested.
          minors = [int(version.removeprefix("3.")) for version in python_versions]

          if minors != list(range(minors[0], minors[-1] + 1)):
              sys.exit(f"The classifiers skip a Python version: {python_versions}")

          with open(os.environ["GITHUB_OUTPUT"], "a") as github_output:
              github_output.write(f"python-versions={json.dumps(python_versions)}\n")

  # Runs the full pre-commit suite (ruff, formatting, actionlint, zizmor,
  # gitleaks, lockfile sync, file hygiene) so CI enforces the same checks
  # developers run locally -- defined once in .pre-commit-config.yaml, not
  # restated here. Backstops commits made with --no-verify or without hooks.
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
          # Every commit, for the gitleaks-history hook.
          fetch-depth: 0
      - name: Set up uv
        uses: astral-sh/setup-uv@{SHA} # {TAG}
        with:
          version: latest-known
          enable-cache: true
          cache-suffix: checks
      - name: Install dependencies
        run: uv sync --locked --quiet
      - name: Run pre-commit hooks (prek)
        run: uv run --quiet prek run --all-files --show-diff-on-failure
      # Without a token, zizmor runs offline and skips the audits that query
      # GitHub (e.g., known-vulnerable-actions, impostor-commit). Only this
      # step gets the token, because the step above runs every hook.
      - name: Audit the workflows with zizmor's online checks
        env:
          GH_TOKEN: ${{ github.token }}
        run: uv run --quiet prek run zizmor --all-files
      - name: Scan every commit for secrets
        run: uv run --quiet prek run --hook-stage manual gitleaks-history --all-files

  typecheck:
    needs: config
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      fail-fast: false
      matrix:
        python-version: ${{ fromJSON(needs.config.outputs.python-versions) }}
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Set up uv and Python ${{ matrix.python-version }}
        uses: astral-sh/setup-uv@{SHA} # {TAG}
        with:
          version: latest-known
          python-version: ${{ matrix.python-version }}
          enable-cache: true
          cache-suffix: typecheck
      - name: Install dependencies
        run: uv sync --locked --quiet
      - name: Type-check (mypy)
        run: uv run --quiet mypy

  test:
    needs: config
    runs-on: ubuntu-latest
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        python-version: ${{ fromJSON(needs.config.outputs.python-versions) }}
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Set up uv and Python ${{ matrix.python-version }}
        uses: astral-sh/setup-uv@{SHA} # {TAG}
        with:
          version: latest-known
          python-version: ${{ matrix.python-version }}
          enable-cache: true
          cache-suffix: test
      - name: Install dependencies
        run: uv sync --locked --quiet
      - name: Run tests (pytest)
        run: uv run --quiet pytest

  # The one check a ruleset requires. Matrix job names such as `test (3.12)`
  # change with the supported Pythons, so a ruleset cannot list them. GitHub
  # counts a skipped job as a success, so this job runs always() and fails
  # unless every job it needs succeeded.
  required-checks:
    name: Required checks
    if: always()
    needs: [config, checks, typecheck, test]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Fail unless every job succeeded
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled') || contains(needs.*.result, 'skipped')
        run: exit 1
```

## Notes

- `astral-sh/setup-uv` installs uv and (with `python-version`) the requested
  CPython, and `enable-cache: true` caches the uv cache directory keyed on
  the lockfile -- no separate `actions/setup-python` or `actions/cache`
  steps are needed. The key also includes the Python version but not the
  job, and a key can be saved only once, so jobs on one Python race to save
  it and each loser logs a "Failed to save: Unable to reserve cache" warning.
  Give every job that enables the cache its own `cache-suffix`, including any
  job you add.
- `version: latest-known` installs the newest uv whose checksums the pinned
  setup-uv release bundles, so uv changes only when Dependabot bumps
  setup-uv, after its cooldown, and rerunning an old job installs the same
  uv. Without it, setup-uv installs the newest uv on the day the job runs.
  It needs setup-uv v10.0.0 or later, because an older release fails with
  "No version found for latest-known".
- `fail-fast: false` keeps the other matrix legs running when one Python
  version fails, which is the information the user actually wants from a
  matrix.
- The matrixed `typecheck` job catches version-specific mypy failures that a
  single run hides -- e.g., `unused "type: ignore"` (`unused-ignore`) or
  `Need type annotation` (`var-annotated`) errors that appear only under the
  numpy version a newer Python resolves. Fix these in the code so it is clean
  under every supported version (mypy's `# type: ignore[code, unused-ignore]`
  idiom covers ignores needed in only some versions); do not pin CI to the one
  Python where it happens to pass.
- The `config` job uses `shell: python` so the derivation is a plain script
  (no heredoc), reading `pyproject.toml` with `tomllib` (stdlib on the
  runner's preinstalled Python 3.11+) and appending to `$GITHUB_OUTPUT`. It
  needs no uv, no setup-python, and no third-party deps. Its cost is one extra
  job and a `needs:` edge that delays `typecheck`/`test` by that job's
  start-up; worth it once a matrix is shared by 2+ jobs, skippable for a
  single matrixed job (inline the literal list there instead).
- If the project has OS-specific behavior (file paths, rasterio/GDAL wheels,
  etc.), offer an OS matrix (`ubuntu-latest`, `macos-latest`,
  `windows-latest`) but do not add it by default -- it triples CI cost.

## Coverage (optional, no API key)

`pytest-cov` (coverage.py) reports coverage with no external service or token.
Only add this if the project wants it. Run it in a dedicated single-version
job rather than the `test` matrix, so you get one canonical number with no
matrix-gating; pin it to the minimum supported version via
`fromJSON(needs.config.outputs.python-versions)[0]`. Configure the source once
in `pyproject.toml` (so `pytest --cov` works the same locally and in CI):

```toml
[tool.coverage.run]
source = ["src/<package>"]
branch = true
```

If the package ends exhaustive `match` statements with
`case _: assert_never(...)`, also exclude that arm, because it never runs and
coverage.py counts it as missed:

```toml
[tool.coverage.report]
exclude_also = ['assert_never\(']
```

Excluding the `assert_never(` line drops its `case _:` line too. Do not
exclude `case _:` itself, because that also hides wildcard arms that tests
never reach.

The baseline job -- text report in the log plus a markdown table on the run's
summary page, both keyless:

```yaml
  coverage:
    needs: config
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Set up uv and Python ${{ fromJSON(needs.config.outputs.python-versions)[0] }}
        uses: astral-sh/setup-uv@{SHA} # {TAG}
        with:
          version: latest-known
          python-version: ${{ fromJSON(needs.config.outputs.python-versions)[0] }}
          enable-cache: true
          cache-suffix: coverage
      - name: Install dependencies
        run: uv sync --locked --quiet
      - name: Run tests with coverage
        run: uv run --quiet pytest --cov --cov-report=term-missing
      - name: Write coverage summary to the job summary
        run: uv run --quiet coverage report --format=markdown --show-missing >> "$GITHUB_STEP_SUMMARY"
```

Add `coverage` to the `needs:` of `required-checks` too.

Other keyless publish targets, in increasing persistence -- add on request:

- **HTML artifact** -- add `--cov-report=html` and upload `htmlcov/` with
  `actions/upload-artifact`; browsable, downloadable per run.
- **PR comment + README badge** -- `py-cov-action/python-coverage-comment-action`
  posts a coverage comment on PRs and stores a shields.io badge + HTML in a
  data branch, using only the built-in `GITHUB_TOKEN` (no external key). Needs
  `contents: write` + `pull-requests: write`; this is the no-key way to get a
  persistent README badge.
- **GitHub Pages** -- deploy `htmlcov/` to Pages for a persistent public URL
  (GITHUB_TOKEN + Pages enabled; one deploy job).

Codecov and Coveralls are deliberately omitted -- they want a token, which
this skill avoids by default.
