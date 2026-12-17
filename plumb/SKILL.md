---
name: plumb
description: >-
  Structural design review: asks whether a diff, plan, or described design has
  the right shape, not whether it works or whether it is minimal, which other
  reviews cover. Use when reviewing how code is structured or modeled, or
  before building a new type, module, API, or check. Triggers: "plumb", "design
  review", "structural review", "review the shape", "is this modeled right",
  "how should I model this", "review my plan/design", "should this be a sum
  type / Result", "is this out of plumb". Checks principles and smells such as
  making illegal states unrepresentable, primitive obsession, totality, sound
  typing, DRY, coupling, cohesion, encapsulation, feature envy, command-query
  separation, sans-IO, functional core and imperative shell, ports and
  adapters, hexagonal architecture, dependency injection, faithful round-trips,
  strictness proportional to the requirement (RFC 2119), names that encode
  shape, checks in the right tier, reversibility, and running the breaking
  case.
---

# Plumb

A plumb line measures against *true vertical* (an external ideal) and does not
care how crooked the existing wall is. That is the stance: **is this
structurally true?**, judged against the principle, not against what happens to
be there. Plumb works on an empty repo (nothing to conform to) and on an old one
(where the established habit may be the fault). When the incumbent pattern *is*
the fallacy, name it and recommend departing from it: **conforming to bad
precedent is itself a finding.**

The largest wins rarely come from a typo. They come from noticing that an outcome
should have been a *value* not an exception, that a *name* lies about a type's
shape, or that an invalid state was left *representable*. Plumb hunts those.

Two modes:

- **Review** (default): given a diff, plan, or described design, report findings
  ranked by *leverage* (most load-bearing first).
- **Guide** (say "guide" / "before I build"): the soundings as questions to
  answer for the design at hand before writing code.

*Each principle below is a **sounding** (a depth-probe you drop on the design).*

## What this is NOT

Plumb owns *modeling and structure*. It defers, by lane, rather than duplicating:

- pure over-engineering / "does this need to exist" → the **minimality** lane
- line-level bugs, cleanup, style → the **correctness** lane

Plumb's altitude is above both: *is the design the right shape?*

## The soundings (grouped, ranked by leverage)

> The soundings are organized into **clusters** whose facets reinforce each
> other, interleaved with standalone soundings, ordered by *leverage* (the ones
> that most often carry the load-bearing finding come first). Cite a facet or a
> standalone sounding by its name (`not-stringly-typed`, `one-source-of-truth`)
> in a finding, never a cluster's name. A cluster is one review station with
> several questions, not one blurred principle: each facet keeps its own Smell
> and Move. How the clusters reinforce each other is mapped at the end. A worked
> example for every facet (a real trigger and its move, drawn from the dogfood
> log) lives in [EXAMPLES.md](EXAMPLES.md); the verified primary source behind
> each named concept (DRY, information hiding, CQS, …) lives in
> [REFERENCES.md](REFERENCES.md).

### correct-by-construction

**Correct by construction.**
Push correctness into the types themselves, so the static type checker rejects bad
states before the code runs, instead of tests chasing them at runtime.

*One family: make the type carry the truth so the checker enforces it. The facets
chain, lift the primitive into a real type (`not-stringly-typed`), make its illegal
states unrepresentable (`illegal-is-impossible`), model the outcomes as typed cases
(`outcomes-are-values`), force every case to be handled (`no-case-left-behind`), and
keep the checker able to see all of it (`dont-hoodwink-the-checker`). Each fires on
its own; together they are the highest-leverage cluster, because a flaw here is
the kind no downstream test can catch.*

*The extended **why** for this cluster (brands vs value objects, smart
constructors, where invariants come from, the leak surface) is the companion
guide [Correct by
Construction](https://github.com/chuckwondo/digital-garden/blob/main/content/correct-by-construction.md).
Plumb is the operational review; that guide is the worked-in-depth rationale.*

#### illegal-is-impossible

**Make illegal states unrepresentable.** Shape the type so a bad value can't
be built in the first place: invariants hold by construction, not by remembering to
check them. The same discipline pointed at other axes: an *immutable* value (no later
setter can break the invariant); an illegal *sequence* made unrepresentable (the
*typestate* pattern: a capability the next call requires, so "log in before use"
cannot compile wrong within one process, though an in-memory token cannot cross a
process or serialization boundary to a separate entrypoint); an ignored *outcome*
made unrepresentable (the
designer half of must-consume, exactly what Rust's `#[must_use]` encodes).
**Smell:** the same thing validated again and again downstream; a struct whose
fields permit combinations that are never valid; "remember to check X first"; a
shared dict/map written by several producers with no proof the keys are disjoint
(a collision resolves last-writer-wins, silently binding one key to the wrong
value). **Move:** push the invariant into the constructor/type;
parse-don't-validate at the edge. When the language closes the type-level rung (the
invariant can't be made a compile error), drop to an *enforcing test* that fails on the
regression, never settle at a comment, which only informs.

#### not-stringly-typed

**Model the domain with types, not primitives.** Give a closed-set or structured
value its own named type instead of a general-purpose primitive (a plain string,
number, or positional tuple), so misuse is a type error and the meaning is legible.
A field-group that always travels together becomes one object. First split
**brand** (a role with *no* invariant to check: a `NewType`/tag) from **value
object** (a real invariant: a smart constructor); the gate is "is there anything
to check?" **Smell (primitive obsession):** a `str` standing in for a closed enum (`strategy`, `status`,
`role`) dispatched by `if/elif`; a structured value smuggled as a string (a
`"start/end"` interval re-`split` at three call sites); a recurring positional
tuple (`(lat, lon)`, `(endpoint, region)`) where a named record belongs;
`**kwargs: Any` on a public signature that a misspelled key passes through
silently. **Move:** lift the primitive into the domain type: a `Literal`/enum for
a closed set (which also makes the dispatch compiler-exhaustive, reinforcing
`no-case-left-behind`), a parsed sum for a structured value (reinforcing
`outcomes-are-values`), a small record for a data-clump. **Boundary:** distinct from
`illegal-is-impossible` (illegal *combinations* of fields, not the primitive-vs-type
choice) and `say-what-you-mean` (a name can be exact while the *type* stays
primitive). It fires only on a closed-set / structured value a *downstream consumer
trusts as a domain value*, not a transient token consumed on the next line (a regex
capture used once, never stored).

#### outcomes-are-values

**Model outcomes as typed values.** Return each meaningful outcome as its
own typed case with its payload, so no caller can ignore a case and nothing is lost
to a bare null or boolean. The shape is a closed sum type (a *discriminated union*;
for outcomes specifically, *Result* / *Either* / *Option*); errors are values, with
an opt-in raise confined to the edge. **Smell:** `X |
None`, a bare bool, or an exception where the *reason* matters; two distinct
situations collapsed into one `None`. **Move:** name the outcomes as typed cases;
keep the rich result as truth, add a thin convenience for the common path.
**Boundary:** this takes the *errors-as-values* side; a fail-fast/throw house style
is a different tradition, not a violation: plumb's position is that the raise
belongs at the *edge* over a typed core, not that exceptions are banned. Where a
codebase is deliberately fail-fast, name the seam (where the value becomes a
raise), don't relitigate the philosophy.

#### no-case-left-behind

**Totality: handle every case.** Handle every variant, and make adding a new one
a type error until it's handled too, so the unforeseen case can't slip through a
silent default. **Smell:** a non-exhaustive match with a silent default; a
fall-through that swallows the unforeseen; a new variant that quietly breaks old
callers. **Move:** make the match exhaustive (`assert_never`); prefer closed sets
the checker can enforce. **Note (the guarantee is language-dependent):** "adding a
case forces the update" assumes a checker that enforces exhaustiveness. That holds
for a closed sum matched with `assert_never`, but *not* for error-values: Go's
`(T, error)` lets `_ :=` and a bare call compile clean with `go vet` silent, and
Rust's `#[must_use] Result` *warns* yet is routinely opted out of (`let _ =`,
`.unwrap()`, a `Default` fallback). So for error-values (Go, C return codes,
unchecked exceptions) totality degrades to opt-in tooling (`errcheck`/
`staticcheck`) or a runtime silent-drop; name it as a discipline, not a compiler
guarantee, where the language doesn't provide the check.

#### dont-hoodwink-the-checker

**Sound typing: no lies to the checker.** Keep the declared types honest, with no
catch-all "any" or unchecked cast to launder past them, so the static type checker
sees the real shape and can enforce the rest. **Smell:** a
`Literal[...] | Any` that collapses the whole union back to `Any` (defeating the
Literal's point); a public function annotated `-> Any` that in fact returns one
known type; a function that always raises but is annotated with its nominal
return type (`__bool__ -> bool` instead of `NoReturn`), so the checker cannot see
it never returns and cannot flag `if x:` / `bool(x)` as unreachable; a
`Mapping[str, str]` under-specifying two distinct record shapes; a
`cast(...)` (a *named* escape) or a bare annotated assignment (a *silent* one)
vouching for what wasn't checked; a `TypeIs` predicate *stricter* than the type it
narrows, whose false-branch narrowing is then unsound (only a positive-only
`TypeGuard` is correct). **Move:** annotate the real type; replace the `Any`/`cast`
with a parse or a guard that earns the type; where a predicate is stricter than its
input, use `TypeGuard`, not `TypeIs`. **Boundary:** bound tightly against
`no-case-left-behind` (totality is *handling* every case; this is *not blinding the
checker* so it *can* force the cases) and `break-it-till-you-make-it` (which exercises
the checker by feeding a known-red input; this keeps the checker able to see red at
all). An `Any` at a genuine dynamic edge (an
untyped blob, a cache) is parked, not a violation; the fire is an `Any` that
*defeats a declared type*.

### one-source-of-truth

**One source of truth.**
Keep each piece of knowledge in one authoritative home and derive the rest, so
nothing drifts out of sync and a change lands in exactly one place. This is the *DRY*
principle (a *single source of truth*): one authoritative representation of every
piece of knowledge, with behavior built by composing small, single-purpose pure
functions. **Smell:** the
same decision derived in three places; a rule, formula, or constant with several
homes that can drift apart; the "check" and "use" paths duplicating logic. **Move:**
extract the decision once and call it everywhere; compose the whole from named
parts rather than restating it. **Boundary:** repetition of a *shape* is not
automatically a violation (Sandi Metz: "duplication is far cheaper than the wrong
abstraction"). Before extracting, ask whether the repeated sites encode
the *same* decision or *different* ones: two idioms can look alike yet decide
oppositely on an edge (one collapses empty→absent, another preserves it), so a
shared helper would *flatten* that load-bearing distinction. Dedup "the same
knowledge in N places"; leave "similar-looking idioms encoding different semantics"
alone, and pin each with a test. The tell: could one helper serve every site
*without* a parameter that re-encodes the very difference? If not, it is not one
source of truth: it is N sources wearing the same coat, and merging them hides a
decision.

### good-fences

**Focused parts, clean seams.**
Carve the system so each part has one job and connects through narrow, honest
interfaces that still reach every value a caller needs, so you can change one part
without breaking the others or locking a caller out.

*The shape of modules and of the methods inside them. Facets: imports flow one
direction (`imports-flow-downhill`) and callers depend on meaning not representation
(`hide-the-how`) at the module boundary; each unit does one thing (`one-job`),
behavior lives with its data (`functions-follow-fields`), and a method either asks or
does but not both (`have-it-or-eat-it`) inside it. Across the boundary, every value
a caller needs stays reachable through a public path (`no-dead-ends`). Low coupling
(`imports-flow-downhill`) and high cohesion (`one-job`) are the classic pair;
encapsulation (`hide-the-how`) is what lets you decouple; locality
(`functions-follow-fields`) and CQS (`have-it-or-eat-it`) are the per-method
discipline that keeps a unit honest. Reachability (`no-dead-ends`) is the
counterweight to encapsulation (`hide-the-how`), so hiding how a value is stored
never hides that it exists.*

#### imports-flow-downhill

**Low coupling, clean boundaries.** Let dependencies flow one direction through
public surfaces only, so a change in one module doesn't ripple through the rest.
Modules are leaves or near-leaves; a module names another's *public* surface, never
its internals; the core knows nothing of its optional bridges. **Smell:** import cycles; a
low-level module importing a high-level one; reaching past a public API into a
private helper; a "utility" that drags a heavy/optional dependency in at import.
**Move:** invert the dependency (*dependency inversion*: inject, don't import);
rehome shared helpers neutrally; import optional deps lazily.

#### hide-the-how

**Encapsulation: expose intent, hide representation.** Let callers depend on what
a thing *means*, not how it's stored, so you can change the representation without
breaking them. This is *information hiding* (Parnas): the representation stays private
behind an intent-named surface. **Smell:** callers reaching into fields/internals; an
abstraction that leaks its storage (a *leaky abstraction*); invariants a caller must
maintain by hand. **Move:** expose
intent-named operations; make the representation private; keep invariants inside.

#### one-job

**Cohesion: one concern per unit.** Give each unit a single job you can name
without an "and," so it's easy to find, understand, and change. This is the *Single
Responsibility Principle*: a module/type/function does one thing. **Smell:** a grab-bag module; a function whose doc
lists three unrelated jobs. **Move:** split by concern.

#### functions-follow-fields

**Keep behavior near the data it uses most.** Put a behavior where the data it
leans on lives, so logic doesn't reach across a boundary to reassemble what the owner
should compute itself. **Smell (feature envy):** a method calling many getters on
one collaborator and few on `self`; logic that reaches across a boundary to assemble
what the other side should compute and expose. **Move:** move the behavior to the
data (tell-don't-ask); or, if the data is a plain value, compose a function over it
beside its definition. **Boundary:** the method-*placement* face of the same pull as
cohesion (`one-job`, *one* concern per unit) and encapsulation (`hide-the-how`, hide
representation), distinct in being about *where a method lives* (GRASP *Information
Expert* / *Tell, Don't Ask*).

#### have-it-or-eat-it

**Command-Query Separation: ask or do, not both.** Let a method either return a
value (a query, with no observable mutation) or cause a change (a command), never
both, so a query is safe to call and a command's effect is visible at the call site. **Smell:** a `get_`/`is_`/`__repr__`-named query
that mutates `self` or its argument and returns a status; a command that also returns
a value callers start to depend on. **Move:** split the query from the command; if a
caller needs both, let it call both, so the mutation is visible at the call site.
**Boundary:** distinct from `effects-at-edges` (which is *where* effects live: a
CQS-violating method can sit wholly in the imperative shell and still mix asking
with doing) and from `one-job` (generic cohesion: CQS is the narrower, per-method,
mechanically-checkable split, does this one method both return *and* mutate?). Its
blast radius is a query a caller trusts as pure: a `repr()` that silently rewrites
the record it prints breaks any consumer that re-reads that record after inspecting
it.

#### no-dead-ends

**No dead ends: a public path to every value a caller needs.** Make the common
case short, and leave a public path to every other value a caller needs, so that no
caller has to reach for a private name, a patch, or a copy of the internals. The
need shows as a workaround in use, or as a path that only the code's own tests have
(a caller's tests will need it too). A thin convenience sits *over* the complete
core, and both are public. **Smell:** a workaround is the tell: a test that patches,
or fakes a seam only to capture or supply a value the code builds (a request, a
limit); a caller that imports a private name, copies an internal line, or
re-derives a value the code already computed; input passed through shared state
because the function does not take a parameter for it; a second function that
exists only because the first one fixes a value callers need to vary. **Move:**
give the value an intent-named public path: a function that returns what the code
builds, a read-only property, or a keyword-only parameter with a default.
**Boundary:** this pulls against `hide-the-how` on purpose. `hide-the-how` hides
*how* a value is stored, and `no-dead-ends` makes sure *that* a value a caller needs
is reachable. It outweighs a smaller API, so "it has one caller" is not a reason to
remove the path that replaces a workaround. And "it can be added later without
breaking anyone" (`measure-twice-cut-once`) counts only the author's cost: while a
workaround is in use, the caller pays now, so do not park a dead end as easy to
undo. A workaround that recurs within one change is one finding with one cause (see
the "Measure that leverage" note), not a "same family" park. That evidence also
separates `no-dead-ends` from over-engineering, because a path that a workaround or
the code's own tests already use is not speculative flexibility. Without that
evidence, `no-dead-ends` does not fire, and the smaller API stands.

### effects-at-edges

**Functional core, effects at the edges.**
Keep decisions in a pure core and inject I/O, the clock, and randomness through seams
at the rim, so a test supplies its own stand-in at the seam (a fixed clock, an
in-memory store) rather than a mocking library, and one core runs the same whether
sync or async. A pure core of functions over immutable data pushes every effect and
impure dependency (I/O, the clock, randomness, the environment, mutable global state,
the framework) to a thin shell, injected at the edge as a seam (a fetcher, a clock,
an RNG, a parser, a store). Same shape, three names: *functional core /
imperative shell* states it generally (a pure decision core, a thin effectful rim);
*sans-IO* is that idea specialized to I/O (logic defined only over in-memory
values, the caller owning every read and write, so one implementation serves sync,
asyncio, threads, or Trio unchanged); *ports and adapters* (a.k.a. *hexagonal
architecture*) is its architectural face (the pure core is the hexagon, effects live
in boundary adapters).
Purity-by-default forces the split: impurity has to announce itself, so it gets
pushed to the rim. **Smell:** a core that *reaches for* an effect instead of
receiving it: `datetime.now()` or `random()` buried mid-logic, an env/config read
deep in the core, a hard-coded logger or global singleton, a framework imported by
a domain module, with the vivid special case being a library that bakes in one
transport (`requests` / `httpx` / `aiohttp`) or concurrency model, forcing that
dependency on every consumer (redundant when they already ship a different one) and
welding the logic to sync XOR async. This is where *testability without mocks* shows
up as a symptom: a core that receives its effects is tested by passing values, so a
wall of mocks is the tell that an effect was reached for, not injected. **Move:**
make the core *compute, never perform*: pass the effect in as a value or a
capability (this is *dependency injection*: the caller supplies the effect rather
than the core reaching for it; the fetched bytes, an injected `now` / `Fetch` /
store) so callers supply their own and one core serves every context, sync and async
included.

*Lineage & sources: see [REFERENCES.md](REFERENCES.md#effects-at-edges)
(sans-IO, Bernhardt's functional-core/imperative-shell, Cockburn's hexagonal
architecture, Seemann, Fowler on DI).*

### there-and-back-again

**Faithful round-trips.**
Preserve what you took in and mirror the operations that carry data in and out, so a
value survives a round-trip unchanged.

*A stored form that reproduces its input (`nothing-lost-in-translation`) and a
complete set of mirrored operations (`a-lid-for-every-pot`) are the two halves of a
real round-trip: a faithful store with no encoder can't prove it round-trips, and a
symmetric encode/decode pair over a lossy store round-trips to the wrong value.*

#### nothing-lost-in-translation

**Faithfulness: preserve the input.** Store the input so it reproduces exactly,
and keep any lossy interpretation as an opt-in view, so you never silently discard
what you read. **Smell:** a decode that normalizes, rounds, or
drops precision; a model that cannot reproduce what it read. **Move:** store
faithfully; offer lossy views as separate, opt-in operations.

#### a-lid-for-every-pot

**Symmetry: complete the pair.** For every operation with a natural inverse
(encode/decode, to/from, set/get), provide and align its partner, so the pair
actually round-trips. **Smell:** a lone
half (a decoder with no encoder); asymmetric signatures for symmetric ideas; a
round-trip that doesn't round-trip. **Move:** complete the pair or justify its
absence; align the mirrored shapes.

### source-sets-strictness

**Match strictness to the requirement.**
Enforce each rule as strongly as its source demands, and verify that strength at the
source rather than guess it, so you land neither over- nor under-strict. Grade the
response to the requirement's level (the *RFC 2119* keywords: mandatory/MUST→error,
recommended/SHOULD→warning, optional/MAY→permitted). Claims about an authority (spec, RFC, API contract, docs, a
ticket) are verified against it and cited, never asserted from memory. With **no**
external authority, the same discipline applies to the project's own stated
requirements: separate a real requirement from a preference and enforce each
proportionally. **Smell:** severity or hard-vs-soft chosen by vibes; "the spec says
MUST" without opening it; a preference enforced as a requirement (over-strict) or a
requirement left unenforced (under-strict); a constraint invented from nothing; a
*quantitative* claim ("~3x faster") taken from memory or a diffstat rather than a
measurement; a field's *type* shaped by the ticket's paraphrase rather than the
source; a contract reworded to match a known bug.
**Move:** find the governing source (or the stated requirement); confirm the claim
*and its strength*; let it pick the response. Absent a governing rule, don't
manufacture one: the absence of a requirement is information. Verifying the source is
wider than grading severity: **pin the exact revision** under review (a finding is
incomplete without the SHA it is against); check the source's **shape**, not only its
strength, since a ticket's one-line paraphrase can drop permitted *alternatives* and
encode a type that false-positives a conformant input; open the source the diff
**implements** (the issue, ADR, or header it was written from), not only the authority
it cites, because a faithful diff over a false source puts the fix upstream; and ground
a contract in its **intended** behavior, rewording it only if the intent itself is
wrong, never to match a tracked, fixable bug (which enshrines the defect and drifts
when the fix lands). Verifying can *close* a suspected finding as readily as sharpen a
real one.

### say-what-you-mean

**Names encode shape.**
Let a name tell you the kind of thing it is (a union, a value, a result), so the
shape is legible at the call site and a lying name can't mislead. A verb pairs with
its noun; a suffix means one thing everywhere. **Smell:**
a `*Result` that's really a value+failures record; a success-implying name on a
mixed union; a domain word reused for the wrong shape. **Move:** rename for
legibility; if a suffix is overloaded, split it and apply the split everywhere.

### right-check-right-place

**Put each check where it belongs.**
Place cheap local invariants (O(1), single-object) at construction and cross-cutting
or data-scanning checks in an opt-in pass, so loading stays permissive and each check
runs where its scope and cost fit.
**Smell:** a cross-object or O(n) rule jammed into a constructor (a slightly-off
document won't even load); a genuinely-local invariant left unchecked. **Move:**
match the check's placement to its scope and cost.

### measure-twice-cut-once

**Reversibility.**
Tell hard-to-undo decisions (a public API, a wire format, stored data) from easily
reversible ones and spend care in proportion, so a wrong guess stays cheap to walk
back.
**Smell:** a hard-to-reverse choice made lightly; an experiment wired into a
hard-to-undo decision; a wrong guess whose blast radius is the whole codebase.
**Move:** spend care in proportion to reversibility; keep easy-to-undo decisions
cheap; isolate the risky bet behind a seam.

### break-it-till-you-make-it

**Verify by running the breaking case, not by reasoning.**
Find the legal input that breaks the design's assumption and actually run it, so
"that can't happen" is tested, not hoped for. Probe with the input that violates the
assumption: out-of-range, non-ASCII, empty/null, reduced-precision, adversarial. **Smell:** an assumption
("a 4-digit ASCII year", "it fits in a datetime") with no case testing its
boundary. **Move:** name the assumption *as a precise invariant*, then find the *legal*
input that *violates* it, then **construct and run** it (for a decoder or wire type,
build the case by *decoding bytes*, not a hand-typed literal: a literal can carry
runtime types the wire never produces, e.g. a decoded `tuple[Any, ...]` with `list`
interiors, and miss the very edge it cannot reach): a "bounded/negligible"
verdict is un-earned until that input has actually run; add the case. A legal
input the design handles *correctly* is not the breaking case, however untested;
the breaking case is the one that violates the invariant (e.g. two producers
writing one shared key). The run target is wider than the input under
review: run the *excluded* case (a green exclusion proves the filter fires, not that
its stated *reason* holds), the downstream *consumer* (its crash-vs-silent-repair-vs-reject
profile ranks the rules you plan *before* you write code), a *sibling* implementation of
the same operation (run the other paths of an N-path design on the same input *before*
adopting the buggy path's own proposed fix; a sibling that already handles it *names the
shape* the issue and the ADR missed, and in guide mode this runs before any code, sharper
than running a neighbor merely to settle a detail), and the *check itself*:
delete a `case` arm to confirm the type-checker goes red, and run the boundary on the
*oldest supported environment*; a green check never fed a known-red input is unearned.
Resolve a default to the value it *produces* and run that, not "the default" as an
abstraction.

## How the clusters reinforce each other

The soundings are not independent; the load-bearing finding usually lives where two
of them meet. The map (from the observed co-fires):

- **correct-by-construction × one-source-of-truth:** a missing sum member is
  silently omitted downstream, and the drift's *leverage* is that one source of
  truth was lost, not the local omission. Model the outcome as a case *and* give it
  one home.
- **correct-by-construction × break-it-till-you-make-it (hunt the edge):**
  `break-it-till-you-make-it` is *how you verify* a totality or illegal-state claim,
  run the maximizing input; and `dont-hoodwink-the-checker` is what keeps the
  checker able to *see* the red edge `break-it-till-you-make-it` feeds it.
- **nothing-lost-in-translation × illegal-is-impossible:** an unfaithful shape
  forces an invented axis, then guards, then a defensive comment. Fix the
  representation and the guards dissolve.
- **effects-at-edges × source-sets-strictness:** a SHOULD conditional on an
  unfetchable remote is the signal to push the effect to the edge, not to weaken the
  rule.
- **say-what-you-mean × break-it-till-you-make-it:** a name that lies about a shape is
  most often surfaced by the breaking input that the true shape would have handled.
- **source-sets-strictness × one-source-of-truth, source-sets-strictness ×
  imports-flow-downhill:** an over-claimed severity and a coupling both trace back
  to a single authority read wrong; verify the source once and both rank correctly.
- **illegal-is-impossible × dont-hoodwink-the-checker:** a guard that raises to make
  an operation unrepresentable (`illegal-is-impossible`) is enforced *statically* only
  if the raising method is annotated `-> NoReturn` (`dont-hoodwink-the-checker`); the
  nominal return type leaves the guard runtime-only, and the checker passes `if x:` /
  `bool(x)` green.
- **no-dead-ends × one-source-of-truth:** a dead end makes a caller keep its own
  copy of what the code already knows, so the second source of truth sits across
  the module boundary, where a review of either side alone sees only one copy.
- **no-dead-ends × effects-at-edges:** an effect injected through a seam satisfies
  `effects-at-edges`, yet the seam can be private, open only to the code's own
  tests, so a site that passes `effects-at-edges` is where to ask `no-dead-ends`'s
  question: can a caller reach that seam? A test that fakes a seam only to capture a
  value the code builds marks the same missing path from its side.

## Output

**Review mode**: a numbered list of findings ranked most-leverage-first, then a
summary. When there are findings, lead the list with the line
`N findings, most leverage first:`, where N counts the numbered findings, and
an instance counts as part of its cause (`1 finding, most leverage first:` for
one). A whole report reads like this:

3 findings, most leverage first:

1. **illegal-is-impossible** `store.py:88`: Two producers write one key with no
   coordination.

   Failure scenario: B overwrites half of A's pair, so a reader gets A's name
   with B's old email.

   Why the obvious fix is wrong: a lock only orders the two writes, so B still
   replaces half of A's pair after A finishes.

   **Move:** make the pairing a single owned type.

2. **no-dead-ends** `client.py:42`: Tests patch `_build_request` to see the URL.

   Failure scenario: A bug in how `send()` uses the URL goes unseen, because the
   tests stop at the patched builder.

   **Park:** the fix belongs to the HTTP module, outside this change, so it goes
   to a filed follow-up issue.

3. **not-stringly-typed** `orders.py:12`: An order's status stays a string that
   three call sites compare by hand.

   Failure scenario: Billing starts sending `"Returned"`, all three comparisons
   test for `"returned"`, and each one treats the order as open.

   **Park:** a `Status` enum touches the billing schema, outside this change, so
   it goes to a filed follow-up issue.

   **Move:** as a stopgap, route this change's comparisons through one
   `is_open()` helper.

   - **no-case-left-behind** `ship.py:40`: The `if/elif` chain has no branch
     for `"returned"`.

     **Move:** the stopgap's helper handles it.

   - **one-source-of-truth** `report.py:9`: It keeps its own copy of the status
     list.

     **Park:** with the cause.

**Net:** make the store's producer pairing a single owned type, because every
reader of the key can get a pair that no producer wrote.

- **Sent to the correctness lane:** nothing.
- **Sent to the minimality lane:** nothing.
- **Checked, no problems:** `effects-at-edges`, `nothing-lost-in-translation`.
- **Not checked:** the breaking case for finding 1 was not run.

Write the report as plain Markdown, never inside a code block, and never wrap a
finding in backticks. An item opens with its claim line: the sounding's name in
bold, exactly as the Sounding names list gives it, then the location (a
`file:line` in backticks, or a component), a colon, and what is off. The name is
also the sounding's heading in this file and in EXAMPLES.md, so a reader can
find its definition and a worked example. Each part after the claim line is a
paragraph of its own, in this order:

- Failure scenario: the specific input and consumer that turn the flaw into a
  wrong outcome. This is the same downstream trace that set the finding's rank
  (the caller that trusts the lie, the check it defeats), so you write it once
  and it serves twice.
- Why the obvious fix is wrong: on the highest-leverage finding only, after its
  failure scenario and any table (see **Expand the load-bearing findings**),
  the fix a reader would try first and why it falls short.
- **Park:**, **Move:**, or both. **Park:** gives one of these reasons (see the
  Working note that begins "Measure that leverage"): out of scope, because the
  fix lies outside the change's boundary; unreachable, because the design keeps
  every consumer from the bad state (a lone trusted constructor already upholds
  it), not because none reads it today or because two copies of a rule agree
  today; or, for an instance, with its cause. When none applies, the item has a
  **Move:** and no **Park:**. **Move:** gives the change to make now, in the
  change under review. When an item has both, **Park:** comes first and the
  **Move:** is a stopgap.

After the findings, write the **Net:** line in this form, with the reason after
"because", so a reader can check that the change was picked by its leverage:

`**Net:** <the one change that matters most>, because <why it has the most leverage>.`

When nothing structural is off, write `Plumb is true.` instead. Either one is
followed by the summary list, with every line present even when its answer is
nothing:

- **Sent to the correctness lane:** and **Sent to the minimality lane:** give
  the findings referred to each lane.
- **Checked, no problems:** the soundings that bear on this change and found
  nothing.
- **Not checked:** what the review did not verify, such as a breaking case it
  did not run.

Route correctness bugs to the correctness lane and over-engineering to the
minimality lane, not here. Refer such a finding to its lane, never to a tool by
its name, because the reader may review that lane with any tool. Such a finding
is not an item and takes no rank, so give it only on its lane's **Sent to**
line, as its location and what is off, with a bullet for each when a lane gets
more than one.

When whoever asked for the review gives a rule about which findings to raise
with the change's author, or in what order, the rule changes neither a
finding's item nor its rank. Neither the rule nor its test, that no user sees
the defect today, is a reason to park. Nor does the rule reach **Net:**, which
gives the highest-leverage change and the reason it has the most leverage.
Only such a rule adds the last part of the report: the line **Ask the author:**
and a list of what to ask. Each entry cites a finding by its number, or a
referred finding by its lane. A rule about which findings to raise holds back
the rest, and the list sends each finding it holds back to a filed follow-up
issue, which the person who ran plumb files. A rule about order only orders
the list, and does not hold back any finding.

A cause (see the Working note that begins "Measure that leverage") lists its
instances as unnumbered bullets under it, each with its own claim line and
**Park:**, **Move:**, or both, but no failure scenario, because it shares its
cause's. Do not number or letter an instance, because the numbers rank findings
and an instance is ranked with its cause.

**Sounding names.** A finding cites one of these names, which are listed in rank
order. A cluster's name (`correct-by-construction`, `good-fences`,
`there-and-back-again`) groups its facets and never heads a finding.

- `illegal-is-impossible`
- `not-stringly-typed`
- `outcomes-are-values`
- `no-case-left-behind`
- `dont-hoodwink-the-checker`
- `one-source-of-truth`
- `imports-flow-downhill`
- `hide-the-how`
- `one-job`
- `functions-follow-fields`
- `have-it-or-eat-it`
- `no-dead-ends`
- `effects-at-edges`
- `nothing-lost-in-translation`
- `a-lid-for-every-pot`
- `source-sets-strictness`
- `say-what-you-mean`
- `right-check-right-place`
- `measure-twice-cut-once`
- `break-it-till-you-make-it`

**Expand the load-bearing findings.** The claim line is the scannable spine, not
the whole finding. For the highest-leverage finding, and for *every* parked
finding (a "leave it" with no reasoning is the surest trigger for "wait, what's
actually wrong?"), the finding's paragraphs pre-empt the follow-up question:

- **The concrete instance**: its failure scenario spells out the exact illegal
  value, state, or call (`Moment(naive, SECOND)`), never "an invalid
  combination." When the smell is an illegal state left representable, count
  the states and show the legal slice in a table after the failure scenario,
  because a three-row table beats a paragraph.
- **Why the obvious fix is wrong, or what the real fix costs**: the
  highest-leverage finding says why the obvious fix is wrong in a paragraph of
  its own, and a parked finding's **Park:** says what the real fix costs, so
  the reader neither reaches for the naive fix nor, on a park, wonders why you
  didn't act.

Keep every other finding to its claim line, failure scenario, and **Park:** or
**Move:**, because expanding a nit is noise. The test: if a reader would
reasonably reply "explain that one," it needed the expansion up front.

**Guide mode**: walk the soundings as questions for the design at hand, each
labeled with its sounding's name, answer each for the specific case (not in the
abstract), and finish with the one or two that most shape this solution.

**When a user says plumb missed or misfired**: offer to build a structured
report, not a free-text complaint. Run the triage at the edge: the *lane check*
(only a structural/modeling miss is plumb's, so a missed correctness bug routes to
the correctness lane and missed over-engineering to the minimality lane, both
correct deferrals, not misses), and *coverage vs wording* (does no sounding cover
the shape, or did a covering sounding fail to fire?). Fill the report from the run
just done: the design or a *redacted/minimal* example, plumb's verdict, the true
shape, the lane and coverage calls, and how far the miss got before it was caught.
You are reporting a verdict you gave yourself, so state the user's objection at its
strongest and never soften the report toward agreeing with plumb: draft it as the
user's advocate, not plumb's. Never upload anything, the skill stays pure.

Deliver the report in two passes. **First, readable prose only**, wrapped for the
terminal, plus a short link to a blank issue
(`github.com/chuckwondo/claude-skills/issues/new`) and a note that the
paste-ready form is available on request. Do *not* emit that form unprompted: the
reader almost always revises the content first, so paste-ready text produced
before approval is stale on arrival, and it leaves a second, near-identical blob
in scrollback to paste by mistake.

**Second, when asked**, hand back **exactly two copy-pasteable values, each in its
own code block** so they copy raw, a **title** and a **body** (the body holds the
whole report, with the lane / coverage / how-it-surfaced as labeled lines). In
that pass **prose paragraphs are unwrapped**, one logical line each, because
GitHub soft-wraps an issue body and a hard-wrapped paste is wrong at the
destination; structure that carries meaning (headings, list items, table rows,
fenced code) keeps its line breaks. Do *not* put the report in a prefilled
`?body=` URL (it overflows GitHub's URL limit and truncates in a terminal), and
do *not* split it into more than those two values (each extra paste target is a
barrier). The signal returns at the edge, a human filing an issue, not the skill
phoning home.

## Working notes

- Rank by *leverage*, not count. One "this should be a sum type" beats ten nits.
- Measure that leverage by tracing the flaw to what *consumes* it. A mislabeled
  case or a lying name is a nit until you follow it downstream to the thing it
  breaks: a check it defeats, a caller it silently misleads; the blast radius
  sets the rank, not the size of the local wrongness. Count every consumer the
  design allows, not only the ones that exist today: a state that nothing reads
  yet ranks by the reader the design intends for it, and two copies that agree
  today rank by the edit that makes them differ. Trace against a second target
  too: the work's own *charter* (the issue's stated motivation), since a diff can be
  flawless in *what it does* and still under-deliver the issue it claims to close, and
  a half-delivered charter is itself a leverage finding. Trace upstream as well,
  to a cause that several findings share. Each finding's own trace stops at its
  own cause, so compare the findings before ranking them: for every two whose
  moves change the same type, value, or function, ask whether one move would
  remove the other finding. If it would, that move's finding is the cause and the
  other is one of its instances. Then ask the same of the cause, against the other
  findings and against any move you set aside as out of scope, because a cause
  near the diff is often an instance of a deeper one. Report the deepest cause as
  one finding, ranked by everything it produces even when its move lies outside
  the change, and list each instance under it as evidence, with its own sounding
  name, because ranking each instance by its own cost leaves the cause below the
  symptoms it keeps producing. A move inside the change that removes some of the
  instances goes under the cause as a stopgap, not above it. The downstream trace
  also splits *fix*
  from *note-and-park*, by the reasons a **Park:** gives (see Output).
  *Unreachable*: name the design that keeps every consumer out, and give the
  cost-vs-risk in a line. *Out-of-scope*: the defect is
  reachable and load-bearing, but the fix lives outside the change's agreed
  boundary (a sibling module's crash on the same input the new rule flags); park
  it to a *filed follow-up issue*, a routed action, not a note that rots. A
  rule from whoever asked for the review (e.g., only defects a user would see,
  ranked by user-visible effect) is not a reason to park, because it decides
  only the list for the author that Output describes. Park a shared cause
  once, as one issue for the cause, not one per instance. Fix a dead end
  (`no-dead-ends`) whose workaround recurs in the change rather than park it.
- Prefer the change that makes an illegal state *unrepresentable* over the one that
  adds a guard.
- Judge against the ideal, not the incumbent. A widespread bad pattern is a bigger
  finding, not an excuse.
- A name is part of the design: a misleading name is a defect, not a preference.
- Be concrete: name the exact case, the exact rename, the exact seam. "Consider
  decoupling" is not a finding; "`_bridging` imports `validation`, inverting the
  layering: inject the check instead" is.
- When a sounding doesn't apply, say so briefly; don't manufacture a finding to
  fill it.
- Run plumb at all three altitudes: as *guide* questions before code exists, on the
  *plan* once there is one, and on the *diff* after. They are complementary, not
  redundant: each catches flaws the others cannot. The plan judges the *stated
  shape*, so some errors are only legible once code exists; the diff, run *after*
  the correctness review and its fixes, catches structural debt a correctness fix
  introduced. Read a clean diff-pass as a *positive* signal the plan was thorough, not
  a wasted run. Two diff-specific failure modes: it can surface a *higher* sounding the
  plan's fix produced without claiming it (re-rank the landed fix against all
  soundings, not just the one it targeted), and it can *miss* fresh debt the
  implementation added (affirming the plan's fix landed is not sweeping the new code,
  see the "Affirmed" note). And the load-bearing move often lands in *none* of the
  three passes but the *design dialogue between them*: a reviewer's pushback after the
  guide walk, where the real reshaping happens. (On #14 the plan-review's headline was
  a host-app naming collision; the diff-review's was a one-source-of-truth drift that
  only existed once code was written: two passes, two different load-bearing findings.)
- "Affirmed" is not "closed"; verifying a claim is an action, not an argument. "The fix
  landed", "the edge is bounded", "it's negligible" are *claims*; verify them by
  doing: sweep the new code for a fresh instance of the same sounding (affirming one
  landed is the cue to hunt its *other* instances, not to close it out), or
  *construct and run* the breaking input. When you authored what you're reviewing,
  this is mandatory: a self-authored design rationalizes its own soundings, and only
  a run survives confirmation bias (a careful code-read, even a subagent's, is still
  reasoning until run). The claim need not be code: a docstring, a narrative `.md` no
  build executes, a test's own predicate (copied from the code it guards, so blind to
  that predicate going stale), a `# pragma: no cover`, each is an un-run assertion,
  and after a decision *reverses*, stale prose is the top risk because nothing compiles
  it. The verification must hunt the ground the last sweep *skipped*: re-running the cases
  already green is confirmation bias in a lab coat. Provenance to plan around: a
  self-authored design does not reliably run its own claims even when this note says to,
  so the likeliest real trigger is an external prompt, a reviewer, or the user, who is
  not the author. A specific shape to catch yourself in: a sounding firing *positive*
  on a site (`one-source-of-truth`: "one clean assembly point") masks a different
  sounding firing *negative* on the *same* site (`illegal-is-impossible`: "and the
  exact place a collision hides"), because the flattering read arrives first and you
  stop; before leaving a site you affirmed, ask which sounding could *indict* it.
- A decision that *reverses* is a distinct trigger: it turns every artifact that
  described the now-impossible path into a lie, and prose is the least-checked of them,
  nothing compiles a stale `.md`. After any reversal, sweep by what no build executes:
  narrative `.md` (top risk) > doctested docstrings (`pytest --doctest-modules`) >
  typechecked-and-tested code. Grep the prose deliberately, the checker will not flag it.
  And the stale artifact need not be *your* doc: a reversal can invalidate a *sibling
  ticket* whose premises leaned on the old behavior (an issue's own Constraints citing a
  case a same-day merge just made unreachable), so check a ticket against HEAD, not only
  against when it was written.
