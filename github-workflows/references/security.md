# Security Scanning Workflows

Each piece is independently useful, so generate the subset the user wants:

| File | What it does | Constraint |
|---|---|---|
| `.github/workflows/codeql.yml` | Static analysis for vulnerabilities in project code (often better as Settings-based "default setup" -- see below) | Free on public repos; needs GitHub Advanced Security on private |
| `.github/workflows/dependency-review.yml` | Blocks PRs that introduce dependencies with known vulnerabilities | Same constraint as CodeQL |
| `.github/dependabot.yml` | Automated PRs for outdated/vulnerable dependencies and action pins | Works everywhere |
| `.github/workflows/scorecard.yml` | Grades the repository's security practices on a schedule and publishes the score (opt-in) | Public repos only |

Check repo visibility first (`gh repo view --json visibility`) and skip or
flag the Advanced-Security-gated workflows on private repos instead of
shipping workflows that will fail on first run.

## CodeQL

CodeQL has two setup modes; **prefer default setup for most projects** and skip
the workflow below entirely:

- **Default setup** -- enabled in *Settings -> Code security -> Code scanning ->
  CodeQL -> Set up -> Default*. GitHub auto-detects languages, picks the query
  suite, and runs on push/PR plus a schedule, with **no workflow file to
  maintain** (no `codeql-action` SHA to pin, no Dependabot bumps).
- **Advanced setup** -- the `codeql.yml` workflow below; full control of
  languages, query suites, triggers, and build steps.

The two are **mutually exclusive** -- if default setup is on, do not also ship
`codeql.yml` (they conflict). For an interpreted project (Python, JS/TS, Ruby,
Go) using the default query suite, default setup is *equivalent* scanning with
zero maintenance -- recommend it and do not generate the workflow. Reach for
the advanced workflow only when the project needs a custom query suite
(`queries: security-extended`), custom build steps for a compiled language
(C/C++, Java, Swift) that default setup cannot auto-build, non-standard
triggers, or wants its scanning config version-controlled in the repo.

Billing is identical between the modes (both run CodeQL as Actions jobs):
**free on public repos** (Actions minutes are unlimited there; code scanning
needs no GitHub Advanced Security); on private repos both consume metered
Actions minutes and require GHAS. The cost is not a reason to pick one mode
over the other.

If default setup's language picker auto-includes `actions`, deselect it when
the project already lints workflows with zizmor in CI (see `references/ci.md`),
keeping the same no-redundant-scanning stance the workflow comment below notes.

Advanced-setup workflow (only when you need the customization above):

```yaml
# CodeQL static analysis: scans the project's code for security
# vulnerabilities, on code changes and on a recurring schedule. (Workflow files
# are covered by zizmor in the CI `checks` job, so the CodeQL `actions`
# language is intentionally omitted to avoid redundant scanning.)
name: CodeQL

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "{MINUTE} 5 * * 1" # weekly, away from the top of the hour

permissions:
  contents: read

jobs:
  analyze:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read
      security-events: write
    strategy:
      fail-fast: false
      matrix:
        language: [python]
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Initialize CodeQL (${{ matrix.language }})
        uses: github/codeql-action/init@{SHA} # {TAG}
        with:
          languages: ${{ matrix.language }}
      - name: Analyze (${{ matrix.language }})
        uses: github/codeql-action/analyze@{SHA} # {TAG}
        with:
          category: "/language:${{ matrix.language }}"
```

The `schedule` trigger matters: it catches newly published CVE patterns in
code that has not changed, which push/PR triggers never re-scan.

Workflow files are deliberately not scanned here. CodeQL's `actions` language
detects workflow misconfigurations (expression injection into `run:` blocks,
excessive permissions, unpinned actions) -- but `zizmor` already covers exactly
those, and the recommended setup runs zizmor in CI via the pre-commit `checks`
job (see `references/ci.md` and `references/pre-commit.md`). Adding `actions`
here too would be redundant, so the matrix is `[python]` only. Add `actions`
back **only** for a project that does not lint its workflows with zizmor in CI
-- then CodeQL's actions queries become the workflow safety net instead. (The
per-language `category` keeps analyses separate in the code-scanning UI when
more than one language is present.)

## Dependency review

```yaml
# Reviews dependency manifest changes in a pull request and blocks it when the
# change would add a dependency whose known vulnerabilities meet the configured
# severity threshold, before merge. Complements Dependabot (which patches
# existing dependencies) by guarding the inbound diff.
name: Dependency review

on: [pull_request]

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Review dependency changes
        uses: actions/dependency-review-action@{SHA} # {TAG}
        with:
          fail-on-severity: high
```

`fail-on-severity: high` is a pragmatic default -- blocking on `low` teaches
teams to ignore the check. Mention that the user can tighten it.

## Dependabot

`.github/dependabot.yml` (configuration file, not a workflow):

```yaml
# Dependabot: opens grouped PRs to update GitHub Actions pins and dependencies
# on a schedule. A cooldown holds back brand-new releases (see note below).
#
# These groups apply to version updates only, the default without
# `applies-to`. Do not add a group with `applies-to: security-updates`, and
# keep the repository's "Grouped security updates" setting off, because while
# a grouped security PR is open, Dependabot defers every new security fix in
# that group.
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    # Wait this many days after a release before opening an update PR, so a
    # freshly published (possibly compromised or soon-yanked) version is not
    # adopted immediately. Only `default-days` applies to github-actions.
    cooldown:
      default-days: 7
    groups:
      actions:
        patterns: ["*"]

  - package-ecosystem: uv
    directory: /
    schedule:
      interval: weekly
    # If pyproject.toml sets [tool.uv] exclude-newer, keep this equal to it.
    # uv applies that window when Dependabot runs `uv lock`, so a release that
    # a shorter cooldown lets through fails the update job.
    cooldown:
      default-days: 7
    groups:
      dev-dependencies:
        dependency-type: development
```

- The `github-actions` ecosystem understands SHA pins with tag comments
  (`@abc123 # v4.2.2`) and keeps both current -- this is what makes SHA
  pinning maintainable rather than a one-time gesture.
- If the repo has composite actions under `.github/actions/`, replace the
  `github-actions` entry's `directory: /` with
  `directories: ["/", "/.github/actions/*"]`. For `/`, Dependabot scans only
  `.github/workflows/` and a root `action.yml`, so without the second entry it
  does not update the pins inside a composite action. Only `directories`
  accepts the `*` wildcard.
- The `uv` ecosystem updates `uv.lock` and `pyproject.toml`. If the project
  uses `requirements.txt` instead, use `pip` as the ecosystem.
- If the repo has a `Dockerfile` or `Containerfile`, add a `docker` entry
  shaped like the `github-actions` one, with `directory` set to the folder
  that contains it. Pin each `FROM` image by tag and digest
  (`image:<tag>@sha256:<digest>`), and Dependabot updates both together, as
  it keeps action SHAs current. Its cooldown applies only to Docker Hub
  images. For an image from another registry, such as `ghcr.io`, Dependabot
  logs "skipping cooldown" and proposes the newest image right away
  (dependabot/dependabot-core#16761). Dependabot also reads only `FROM` lines
  (dependabot/dependabot-core#5103), so bring uv in through a stage
  (`FROM ghcr.io/astral-sh/uv:<version>@sha256:<digest> AS uv`, then
  `COPY --from=uv /uv /uvx /bin/`) rather than copying from the image
  directly, which Dependabot never updates.
- If the repo has a `.pre-commit-config.yaml`, add a `pre-commit` entry
  shaped like the `github-actions` one. Dependabot updates a hook pinned by
  SHA with a `# tag` comment the same way, and it skips `repo: local` and
  `repo: builtin` hooks, which do not have a `rev`.
- If the repo checks PR titles or commit messages against Conventional
  Commits (the PR title check in `references/hygiene.md`, commitlint, or
  release-please), add a `commit-message` prefix to every entry:
  `prefix: "ci(deps):"` for `github-actions` and `prefix: "build(deps):"` for
  the others. Without one, Dependabot reuses the prefix of its own last
  commit, or else adds a conventional prefix only when at least 30% of the
  recent commits have one, so in a repo that has just adopted the convention
  its titles fail the check.
- Grouping reduces PR noise; one grouped PR per week is reviewable, fifteen
  individual ones get rubber-stamped.
- `cooldown` delays update PRs until a release is `default-days` old, blunting
  the "auto-adopt a brand-new malicious or soon-yanked release" supply-chain
  risk. Only `default-days` is honored for the `github-actions`, `uv`, and
  `pip` ecosystems -- the finer `semver-major-days` / `semver-minor-days` /
  `semver-patch-days` keys are supported only by a specific set of ecosystems
  (Bundler, Cargo, npm/Yarn, Maven, NuGet, etc.), so do not add them for the
  ecosystems in this template; they would be silently ignored. 7 days is a
  sane default; tell the user it is tunable.

## Scorecard

Offer this only for a public repository, and only as an opt-in. OpenSSF
Scorecard keeps grading the whole repository after this skill's checks have
run, including settings that no workflow file shows (branch protection, token
defaults, a security policy), and publishes a score that the library's users
can check. The action is free for public repositories. A private one needs
GitHub Advanced Security, and Scorecard does not publish its results.

```yaml
# OpenSSF Scorecard: grades the repository's security practices (token
# permissions, pinned dependencies, branch protection, and more) on each push
# to main and weekly, publishes the score to api.scorecard.dev, and uploads
# each finding to code scanning.
name: Scorecard

on:
  push:
    branches: [main]
  schedule:
    - cron: "{MINUTE} 6 * * 1" # weekly, away from the top of the hour

permissions:
  contents: read

jobs:
  analysis:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      security-events: write
      id-token: write # signs the results that publish_results sends
    steps:
      - name: Check out repository
        uses: actions/checkout@{SHA} # {TAG}
        with:
          persist-credentials: false
      - name: Run Scorecard
        uses: ossf/scorecard-action@{SHA} # {TAG}
        with:
          results_file: results.sarif
          results_format: sarif
          publish_results: true
      - name: Upload findings to code scanning
        uses: github/codeql-action/upload-sarif@{SHA} # {TAG}
        with:
          sarif_file: results.sarif
```

- The job uses the default `GITHUB_TOKEN`, not a `repo_token` PAT, because a
  PAT is a long-lived secret. The default token reads rulesets, so the
  Branch-Protection check scores the ruleset that Step 6 recommends. It cannot
  read classic branch protection, and there the check reports -1 with "some
  github tokens can't read classic branch protection rules". Recommend moving
  to a ruleset rather than adding a PAT.
- With `publish_results: true`, the Scorecard API rejects results from a
  workflow that sets `env` or `defaults`, grants a write permission at the top
  level, or runs a step in this job other than the approved actions
  (`actions/checkout`, `actions/upload-artifact`,
  `github/codeql-action/upload-sarif`, `ossf/scorecard-action`,
  `step-security/harden-runner`). The rejection is only a warning, so the
  published score silently goes stale. Do not add `env` or other steps to this
  job.
- Some checks score practices that a small library rarely adopts, such as
  Fuzzing, CII-Best-Practices, and Code-Review when one person maintains it,
  and code scanning shows each as an open alert. Tell the user to dismiss
  those rather than treat them as defects.
- The workflow does not use the `branch_protection_rule` trigger from
  Scorecard's example, because that event fires only for classic branch
  protection rules, not for rulesets. The weekly run picks up a ruleset
  change.
