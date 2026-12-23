# Plumb user guide

Plumb is a Claude Code skill that reviews a design for its shape. It asks
questions such as whether outcomes are modeled as values, whether names tell
the truth about types, and whether each part has one job behind a clean seam.
[SOUNDINGS.md](SOUNDINGS.md) lists every question it asks.

Plumb reviews prose and code alike: a plan or a design described in words,
before any code exists, and a diff once it does. Its principles apply in any
programming language, although most of its worked examples are in Python.

## Where the names come from

Plumb takes its name from the plumb line, a weight on a string that hangs to
true vertical however crooked the existing wall is, so builders check new work
against the line, not against the wall. Plumb likewise judges the work against
its principles, not against the surrounding code, so a bad pattern that the
codebase already follows is itself a finding.

Each principle is a *sounding*. A sounding is a depth measurement taken by
dropping a weighted line, and the word also echoes *soundness*, so each
sounding probes how sound the design is. When none of them finds a fault,
plumb reports `Plumb is true.`, its yes to the question at its core: is this
structurally true? Builders call work *true* when it is straight and in line
with its reference.

## Where plumb fits

There are several types of review for a plan or an implementation, and each
type answers its own question. Plumb calls each type a *lane*. We recommend
running a review in each lane, in the following order, because each one tends
to change less than the one before it:

- **Structure:** is it the right shape?
- **Minimality:** does it need to exist, and is it the least code that works?
- **Correctness:** does it work, and is each line clean?

Plumb covers the structure lane only. For each of the other lanes, pick a
review that answers that lane's question: a Claude Code skill or plugin built
for it, another tool, or a colleague.

## Install

Plumb is not yet packaged as a plugin
([#1](https://github.com/chuckwondo/claude-skills/issues/1)), so install it by
the repo README's [Install](../README.md#install) steps, with `plumb` as the
`<skill>`.

## Use

### Run it

Type `/plumb` followed by what to review (or mention "plumb" in a request):

```text
/plumb the plan in docs/plan.md
/plumb the diff on this branch
/plumb guide: add up to 3 retries to fetch() in src/client.py, then return None
```

Plumb has two modes:

- **Review** (the default) reports findings ranked by leverage, so the flaw
  whose effects reach furthest downstream comes first. The opening line counts
  the findings to fix now and those parked. Each finding starts with the name of
  the sounding (the principle) it breaks, gives a failure scenario, and ends
  with **Move:** (the change to make now), **Park:** (why the fix waits, and
  where it goes), or both. After the findings, **Highest leverage:** gives the
  one change that matters most and why it has the most leverage, or plumb says
  `Plumb is true.` when nothing structural is off. A summary then lists what
  plumb sent to the other lanes, the soundings that found nothing, and what the
  review did not check.
  See [SKILL.md's Output section](SKILL.md#output) for the report's template.
- **Guide** (say "guide" or "before I build") is for a design you have in
  mind but have not written up. Describe it in a sentence or two, and point to
  the code it will touch, if any. Plumb asks each sounding as a question about
  that design, answers it for your case, and ends with the one or two
  soundings that should shape it most. It does not write the plan, and it
  leaves whether to build the thing at all to the minimality lane.

### A workflow

A *pass* is one plumb review, run in a *new* Claude Code session, because a
session that saw the previous pass's findings tends to recheck them instead of
reading the work fresh. A pass is clean when plumb says `Plumb is true.`, or
when you would decline every finding it reports.

1. Describe the design with `/plumb guide: ...`, and settle the questions it
   raises.
1. Write the plan to a file, e.g., `docs/plan.md` (or wherever your planning
   tool saves plans).
1. Run `/plumb the plan in docs/plan.md` (or on whichever file you wrote the
   plan to), revise the plan for each finding you accept, and repeat in a new
   session until a pass is clean.
1. Implement the plan (yourself or with the aid of an agent).
1. Run `/plumb the diff on this branch`, change the code for each finding you
   accept, and repeat in a new session until a pass is clean.
1. Run a minimality review with the reviewer you chose for this lane.
1. Run a correctness review with the reviewer you chose for this lane.
1. If those reviews changed the design (a signature, a type, an error, or what a
   module owns, beyond just wording), go back up to the step that runs
   `/plumb the diff on this branch`, and continue from there.

Plumb reviews both the plan and the diff, because some flaws appear only once
code exists.

## Reference

- [SOUNDINGS.md](SOUNDINGS.md): a one-page cheat sheet of the soundings, each
  with what it asks and a link to its sources.
- [REFERENCES.md](REFERENCES.md): the verified primary source behind each
  named concept.
- [EXAMPLES.md](EXAMPLES.md): worked examples, each a real trigger and the move
  it led to.
- [case-studies/](case-studies/): the design logs that plumb was distilled
  from.
- [SKILL.md](SKILL.md): the skill itself, which wins where the other files
  differ.

## Feedback

If plumb missed a structural problem, or flagged something that is not such a
problem, tell it so in the same session ("plumb missed ...", "that finding is
wrong because ...").  It first checks the lane, because a missed bug or missed
bloat belongs to another lane and is not a plumb miss.  Then it drafts a report
that argues your side, not its own.  Revise the draft, ask for the paste-ready
form, and plumb hands back a title and a body to paste into a
[blank issue](https://github.com/chuckwondo/claude-skills/issues/new).  Plumb
never uploads anything, so you file the issue yourself.

> [!WARNING]
> This repo and its issues are public. If your report contains code, names, or
> data that you do not want to appear publicly, redact them before you file,
> or replace them with a minimal example that still shows the problem.

Known gaps are tracked as
[open issues](https://github.com/chuckwondo/claude-skills/issues).
