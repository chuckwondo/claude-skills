# claude-skills

Personal [Claude Code](https://claude.com/claude-code) skills, versioned here so
they're durable and portable across machines.

## Skills

Each skill is a directory that contains a `SKILL.md`, and you can install any
of them on its own (see [Install](#install)).

- **[plumb](plumb/README.md):** reviews a design (a plan, a diff, or a
  description) for its shape, or guides one before you build it.
- **[github-workflows](github-workflows/SKILL.md):** generates GitHub Actions
  workflows for a uv-managed Python project, library or application: CI and
  security scanning by default, plus repo hygiene and releases to PyPI, if you
  ask for them. Each has security safeguards such as actions pinned to commit
  SHAs and least-privilege permissions.
- **[uv-minimum-versions](uv-minimum-versions/SKILL.md):** chooses and
  *verifies* a Python library's dependency lower bounds (floors), with a
  blocking CI job that tests the library at those floors. It does not apply to
  an application, which pins exact versions in its lockfile, because only a
  library's floors constrain the projects that install it.

The two Python skills are separate because you reach for them at different
times: github-workflows when a repo needs workflows, and uv-minimum-versions
when a library's dependency floors need choosing or auditing. The floor job
from uv-minimum-versions fits into the CI that github-workflows sets up, or
into your existing workflows.

## Install

Until the skills are published as Claude Code plugins, install them by cloning
the repo and linking each skill you want into your Claude Code skills folder.
Run these commands from the directory you want the clone in, and replace
`<skill>` with a skill's directory name, e.g., `plumb`:

```sh
git clone https://github.com/chuckwondo/claude-skills.git
cd claude-skills
skills="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills"
mkdir -p "$skills"
ln -s "$PWD/<skill>" "$skills/<skill>"
```

The skills folder is `~/.claude/skills`, or `$CLAUDE_CONFIG_DIR/skills` when
that variable is set. Restart Claude Code to load a newly linked skill.

Each link points into your clone, so `git pull` updates every linked skill in
place. Start a new Claude Code session afterward to pick up the changes.

Do not edit the files in your clone, because a local change can block the next
`git pull`. To propose a change, fork the repo, link the skills from a clone of
your fork, and open a pull request.

### With chezmoi

If you manage your dotfiles with [chezmoi](https://www.chezmoi.io/), add each
link so that `chezmoi apply` recreates it on your other machines:

```sh
chezmoi add "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills/<skill>"
```

chezmoi stores the link as a `symlink_<skill>` entry, not a copy of the skill,
so your clone stays the single source of truth. The link records the clone's
absolute path, so on a new machine, clone the repo to that same path before you
run `chezmoi apply`, or the link dangles until you do.
