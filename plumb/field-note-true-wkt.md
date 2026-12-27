# Field note: true-wkt, 2026-12-21 to 2026-12-27

Raw capture for one or more [DOGFOOD-LOG.md](DOGFOOD-LOG.md) entries, in the
form that [REFINEMENT.md](REFINEMENT.md) asks for under "Capturing a dogfood
entry from another repo". Delete this file once it is rendered.

## Fields

- **Corpus:** `self-plumbed · clean · python · library · greenfield`
- **Subject:** true-wkt, a strict parser for WKT (the text format for
  geometries, e.g., `POINT(1 2)`). Plumb reviewed its design document, then its
  implementation plan, then the whole repository eight times, each time in a
  fresh session.
- **Skill version:** probably 9eaf88a (2026-12-23) for the plan pass and the
  eight repository passes, and earlier text for the design passes. This is
  inferred from dates and from the reports' wording, not recorded by the runs.
- **Fired:** see the table of runs. `break-it-till-you-make-it` (10) fired in
  seven of the eight repository passes, more than any other sounding.
- **Breaking case and downstream trace:** given with each lesson.
- **Verdict vs true shape:** given with each lesson.
- **Provenance:** the model ran every review and wrote nearly all of the code,
  tests, and documents under review. Each lesson says who caught what.
- **Drove:** mostly the work. The lessons are candidates for the skill, each
  tagged as a coverage gap, a wording gap, or an application lapse. The tags
  are the model's guesses, and the triage protocol has not been run on them.
- **Authored by the model?** Yes, so everything here is **HELD**.
- **Unhomed:** none as a finding. Lessons 1, 2, and 5 are about how a review
  runs, not about a shape in the code, so no sounding owns them.

## Runs

Repository passes, on true-wkt's `main`. Ids in parentheses are the "Was"
column of [SOUNDINGS.md](SOUNDINGS.md). "Session" is the start of the
transcript's file name.

| Pass | Commit | Session | Fired, headline first |
| --- | --- | --- | --- |
| 1 | ad95c13 | 7d472b90 | 6 (park), 1c (park, with 1b and 3f under it), 1e, 10, 8, 9, 1a, 7 |
| 2 | 799f190 | fe62ff07 | 6 (park), 10, 2 |
| 3 | f622e8e | 011170a8 | 10, 1c (park), 5a |
| 4 | 17f0d0b | c157ab89 | 10, 6 |
| 5 | 19c59db | 2ff0437b | 2, 10, 10, 10 |
| 6 | 4fb5ea7 | 761d6f94 | 6, 10 |
| 7 | 632716d | 4c4a4986 | 6, 10, 6 |
| 8 | 83815c9 | 135f6c5a | nothing ("Plumb is true") |

The plan pass (b0eb0776) fired 1c, 2, 2, and 10. For the design passes, this
note uses only the three reports that a lesson cites (2d820701, 97b41650,
eee5fbe1). Nobody reread the others for it, so their fires are `unknown` here.

After pass 8, ponytail-review and code-review ran on the whole repository.
Neither changed the design.

## Lesson 1: weak tests were found a slice at a time

**Verdict vs true shape.** Passes 3 to 7 each reported tests that miss bugs, and
each move fixed only the slice that pass had looked at. The true finding, on
pass 3, was that nobody had compared the tests with everything the docs promise.

**Breaking cases.** Each pass broke the parser on purpose and counted the broken
copies that the tests did not catch:

| Pass | Broken copies that passed | Example that no test caught |
| --- | --- | --- |
| 3 | 19 of 24 | `POLYGON((0 0, 9 0, 9 9, 0 0), (1 1, 2 1, 2 2, 1 1))` loses its hole |
| 4 | 24 of 40 | `GEOMETRYCOLLECTION Z (POINT M (1 2 3))` is accepted |
| 5 | 16 (list rules only) | `LINESTRING(0 0, 1 1,)` is accepted |
| 6 | 8 of 10 | `POINT(-75.5 40)` becomes `(75.5, 40.0)` |
| 7 | 5 reported | a caller's own ordinate parser is ignored |
| 8 | 24 of 254 (generated) | `Dim.XYZM.value` is `"ZMX"` |

**Downstream trace.** A caller who trusts the `Z` of pass 4's collection reads a
measure as a height. The planned `EMPTY` and `TRIANGLE` work edits these same
rules, so a mistake there could have shipped.

**What ended it.** Pass 8 generated its broken copies instead of picking them by
hand. Of the 24 that passed, only the `Dim.XYZM` one broke a documented promise.
Pass 5 had already sent that gap to the correctness lane, and it stayed open
until the code-review walk.

**Provenance.** Plumb caught every slice. The model saw the pattern across
passes only afterward, when the maintainer asked for lessons.

**Candidate (coverage gap in `break-it-till-you-make-it`).** Its Move breaks
"the check itself" one case at a time. On the first review of a test suite, list
what the docs promise, and generate broken copies for all of it.

## Lesson 2: plumb did not test its own moves

**Case A, the release check.** Pass 1 feared this: "`v0.1.0` pushed from an
unmerged commit builds normally [...] Nothing warns you that CI never passed on
it, and PyPI never lets a published file be replaced."

1. Pass 1's move checked only that the commit was on `main`.
2. Pass 6 found that a commit can be on `main` before CI finishes on it. Its
   move asked for a successful `Required checks` on the commit.
3. Pass 7 found that this accepts a pull request's last commit, which CI tested
   only as merged with `main`. In a private repo, a merged pull request's last
   commit is on `main`, passes pass 6's check, and differs from the merge in 3
   files. The move asked for a `ci.yml` run with `event=push&branch=main`.
4. Ponytail-review then cut pass 1's check as no longer needed.

Pass 1 listed its move among those it had not tried. Pass 6 ran its query on
that repo but, in pass 7's words, "only its merge commit's timing was examined,
not whether its last commit would also pass".

**Case B, the tests for refused text.** Pass 3 found that tests checked a
geometry's type but not its contents. The tests written for pass 4's finding
then checked a fault's type but not its contents. The maintainer caught it:
"this is the same shape as the test we just fixed". Six older tests had the
same gap, and neither pass had reported them.

**Case C, the hashable parser.** Pass 1's move told the docstring to say that a
parser must be hashable, "e.g., a function or a frozen dataclass". A frozen
dataclass with a `dict` field gives `TypeError: unhashable type: 'dict'` from
`parse()`, and all four type checkers accept it. Code-review caught it at
b37e813.

**Candidate (wording gap in `break-it-till-you-make-it`).** Run the finding's
own failure scenario against the move, then look for a legal input that breaks
the move. Case B also suggests that a finding about one test should search for
the same gap in the others.

## Lesson 3: it improved a test instead of preventing the bug

**Breaking case.** The plan pass planted a bug: `_Build.coord` collects its
values in `self.vals`, which every thread shares. The plan's threads test missed
it in 50 of 60 runs on Python 3.11.

**Verdict.** Plumb's move was to shorten Python's thread switch interval for the
test, which then caught the bug in 60 of 60 runs.

**True shape.** Two changes, both of which came from the maintainer's questions:

- "is there any way we can simply prevent mutation via a frozen data structure
  of some sort?" `_Build` became a frozen dataclass, so assigning to `self`
  raises in every method, whether or not a test reaches it.
- The maintainer doubted that any switch interval is short enough. That led to
  a test that forces a second parse at each function call and return of the
  first. It replaced the threads test, and it does not depend on timing.

**Downstream trace.** Two threads that share a parser would mix their
coordinates, and each caller would get a plausible but wrong geometry.

**Candidate (application lapse).** `illegal-is-impossible` covers this but did
not fire. When `break-it-till-you-make-it` plants a bug to test a test, first
ask whether the type can rule out that bug.

## Lesson 4: it tuned a limit without questioning it

**Breaking case.** The design said that the first release "chooses a low limit"
on nested collections, because Python's `repr()`, `==`, and `hash()` recurse.
Design pass 11 ran `copy.deepcopy()` on a geometry nested 100 deep, from more
than 288 frames down the stack, and got a `RecursionError`.

**Verdict.** Plumb's move was a number: 50, the depth that survives from 500
frames down. The report said that the 500 "is my choice, not a measured need".
In the walk, a FastAPI handler ran at most 36 frames deep.

**True shape.** No limit. The maintainer asked why `deepcopy()` matters for
immutable values, then whether `repr()`, `==`, and `hash()` could avoid
recursion. All of them can, and a prototype worked on 100,000 levels.

**Downstream trace.** A limit of 50 would refuse valid WKT that GEOS accepts,
and the standard's grammar allows any depth.

**Candidate (wording gap).** Related to #81 (plumb parks findings on claims it
never ran), but here the untested claim was in the design under review, and
plumb built a move on it. Before tuning a limit, test the reason that it exists.

## Lesson 5: "nothing does X" after a partial search

Three such claims were too strong, and the walks corrected them:

| Session | Claim | What was searched | What was true |
| --- | --- | --- | --- |
| 2d820701 | Nothing else records the survey of existing parsers | titiler-covjson's branches | Its issues record the Shapely half |
| 97b41650 | Nothing files the `MULTIPOINT(EMPTY)` defect in titiler-covjson | `unknown` | Its issue #120 (Report per-point multipoint errors by position) did |
| 2ff0437b | Only `POINT` is tested without its opening parenthesis | `unknown` | Other cases also covered `MULTIPOINT` and `MULTIPOLYGON` |

**Downstream trace.** The second claim could have led to a duplicate issue in
another repository. The first and third findings held in a narrower form.

**Provenance.** The model corrected all three while walking the findings.

**Candidate (coverage gap).** A claim that something does not exist should say
where the review looked, and for a defect that includes the issue tracker.

## What worked

- **Pass 2, the missing grammar file (10).** With `*.lark` left out of the
  wheel, all 98 tests passed and `uv build` succeeded, but importing
  `true_wkt.parse` from the wheel raised `FileNotFoundError`. CI tested only an
  editable install. It now tests the wheel too.
- **Pass 2, a second grammar (6).** Plumb compared 20,000 generated texts with a
  transcription of the standard's grammar. That found an undocumented extension,
  `GEOMETRYCOLLECTION(POINT Z (1 2 3))`, in a list that claimed to be complete.
- **Pass 5, one rule for lists (2).** The grammar wrote out `x ("," x)*` six
  times, so a test of one list said nothing about the others. One lark template
  replaced all six, with the same result on 612,831 random texts. It fixed the
  cause of 16 of the 20 undetected grammar breaks, where adding tests would have
  left the six copies.
- **Pass 8 ended the loop.** It reported "Plumb is true" and sent two items to
  the correctness lane, and the code-review walk fixed both.

## Not a plumb miss

The model argued for removing the public `parse_ordinate` parameter, because it
"can be added later". The maintainer rejected that by citing `no-dead-ends`
(3f), so the sounding was right and the model had not applied it.
