# Plumb: references

*The verified sources behind the named concepts each sounding invokes. A reader
who meets a term in [SKILL.md](SKILL.md) (say "information hiding,"
"command-query separation," or "railway oriented programming") can follow it here
to the primary source and read the original argument.*

*Every citation was **verified, not recalled** (2026-07-23): each URL was fetched
or confirmed against its source, and each book was checked for author, title, and
year. This is the skill's own `source-sets-strictness` (verify the source; a
citation is a claim) turned on its own documentation. Where a concept has no
source that maps **exactly**, this file says so and cites nothing rather than
reach for a loose match: a loose citation is worse than none, because a reader
who knows the term trusts the mapping and is misled. The soundings
`say-what-you-mean`, `right-check-right-place`, and `break-it-till-you-make-it`
are uncited on purpose for that reason.*

*Division of labor with [Correct by
Construction](https://github.com/chuckwondo/digital-garden/blob/main/content/correct-by-construction.md):
that companion guide is the extended **why** for the `correct-by-construction`
family, proportionality (`source-sets-strictness`), and provenance; plumb is the
operational review and guide. Each references the other. The guide curates its
own verified canon (Alexis King, Yaron Minsky, the smart-constructor idiom); the
`correct-by-construction` entries below are the operating anchors, and the guide
is where the reasoning is worked in depth.*

*Foundational (composition & modularity).* John Hughes, "Why Functional
Programming Matters" (in *Research Topics in Functional Programming*, ed. Turner,
Addison-Wesley, 1990; earlier in *The Computer Journal* 32(2), 1989) is the
manifesto for composition as the point of functional style: **modularity is the
key to good software**, and the two "glues" (higher-order functions and lazy
evaluation) are what let small, general parts be combined into whole programs. It
underlies the *compose-the-whole-from-named-parts* thread that runs through
`one-source-of-truth`, `one-job` (cohesion), and the pure-*core* half of
`effects-at-edges`. One caution, in the spirit of this file: it is **not** a
source for the *effect placement* in `effects-at-edges`. Hughes explicitly
dismisses "no assignment, no side-effects" as the uninteresting property and
argues FP's power is compositional glue, not the absence of effects, so it is
cited here for what it actually claims, not for the effects-at-the-edges idea it
is easy to misattribute to it.
<https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf>

---

## correct-by-construction

**Correct by construction.** The deep rationale for this whole cluster (brands
vs value objects, smart constructors, where invariants come from, the leak
surface) lives in the [Correct by
Construction](https://github.com/chuckwondo/digital-garden/blob/main/content/correct-by-construction.md)
guide. The operating anchors:

- **Make illegal states unrepresentable (`illegal-is-impossible`).** Yaron
  Minsky, "Effective ML Revisited," Jane Street Tech Blog: the canonical home of
  the slogan (it originates in his 2010 Effective ML talk, Harvard CS51).
  <https://blog.janestreet.com/effective-ml-revisited/>
- **Parse, don't validate (`illegal-is-impossible`, the edge discipline).**
  Alexis King, "Parse, don't validate," 2019: the primary source of the phrase;
  parsing *produces a value in a better type* rather than answering yes/no.
  <https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/>
- **The ignored-outcome-made-unrepresentable case (`illegal-is-impossible`).**
  Rust's `#[must_use]` attribute, The Rust Reference: the designer half of
  must-consume, encoded as a lint.
  <https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-must_use-attribute>
- **Model the domain with types, not primitives (`not-stringly-typed`).** The
  *Primitive Obsession* code smell. Fowler & Beck, *Refactoring* (2nd ed.,
  Addison-Wesley, 2018) is the origin; Refactoring has no per-smell page, so the
  stable web anchor is <https://refactoring.guru/smells/primitive-obsession>.
- **Model outcomes as typed values (`outcomes-are-values`).** Scott Wlaschin,
  "Railway Oriented Programming," F# for Fun and Profit: the canonical case for
  chaining Result/Either. <https://fsharpforfunandprofit.com/rop/>
- **Totality: handle every case (`no-case-left-behind`).** Python's
  `typing.assert_never` and the `Never`-based exhaustiveness pattern, official
  docs: the mechanism behind "adding a case forces the update" (where the
  language enforces it; see the sounding's language-dependence note).
  <https://docs.python.org/3/library/typing.html#typing.assert_never>
- **Sound typing: no lies to the checker (`dont-hoodwink-the-checker`).** PEP
  647 (*User-Defined Type Guards*) and PEP 742 (*Narrowing types with TypeIs*),
  both Final. The load-bearing difference the sounding rests on: `TypeGuard`
  narrows only the positive branch; `TypeIs` narrows **both** branches and so
  requires the narrowed type be consistent with the input, which is why a
  predicate *stricter* than the type it narrows must be a `TypeGuard`, never a
  `TypeIs`. <https://peps.python.org/pep-0647/> ·
  <https://peps.python.org/pep-0742/>

## one-source-of-truth

**One source of truth.**

- **DRY.** Andrew Hunt & David Thomas, *The Pragmatic Programmer* (Addison-Wesley;
  20th Anniversary ed., 2019). The origin, stated as: "Every piece of knowledge
  must have a single, unambiguous, authoritative representation within a system."
  <https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/>
- **The counter-weight (the Boundary).** Sandi Metz, "The Wrong Abstraction"
  (2016): "duplication is far cheaper than the wrong abstraction"; the line
  originates in her RailsConf 2014 talk "All the Little Things." This is the source
  for the sounding's warning against merging similar-looking idioms that encode
  different decisions. <https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction>

## good-fences

**Focused parts, clean seams.**

- **Low coupling / high cohesion, the origin (`imports-flow-downhill`,
  `one-job`).** Larry Constantine & Ed Yourdon, *Structured Design* (Yourdon
  Press, 1979): where coupling and cohesion were named as design measures.
- **Dependency inversion (`imports-flow-downhill`, the Move).** Robert C.
  Martin, "The Dependency Inversion Principle," *C++ Report*, May 1996
  (reprinted in *Agile Software Development, Principles, Patterns, and
  Practices*, Prentice Hall, 2002): inject, don't import. (The original
  objectmentor.com host is defunct; the book reprint is the durable anchor.)
- **Encapsulation / information hiding (`hide-the-how`).** David L. Parnas, "On
  the Criteria To Be Used in Decomposing Systems into Modules," *Communications
  of the ACM* 15(12), 1972: the foundational paper. Stable citation:
  <https://dl.acm.org/doi/10.1145/361598.361623>; readable mirror:
  <http://sunnyday.mit.edu/16.355/parnas-criteria.html>.
- **Cohesion / one concern per unit (`one-job`).** Robert C. Martin, "The Single
  Responsibility Principle": "one, and only one, reason to change."
  <https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html>
  (the misspelled slug is correct as-is).
- **Keep behavior near its data (`functions-follow-fields`).** The *Feature
  Envy* smell. Fowler & Beck, *Refactoring* (2nd ed., 2018) is the origin (no
  per-smell page exists on refactoring.com, so the book chapter is the anchor).
  The *Tell, Don't Ask* framing: Martin Fowler, "TellDontAsk" (bliki, 2013)
  <https://martinfowler.com/bliki/TellDontAsk.html>. The GRASP *Information
  Expert* pattern ("assign responsibility to the class with the information
  needed"): Craig Larman, *Applying UML and Patterns* (3rd ed., Prentice Hall,
  2004).
- **Command-Query Separation (`have-it-or-eat-it`).** Bertrand Meyer,
  *Object-Oriented Software Construction* (Prentice Hall, 1988/1997) coined it;
  Martin Fowler's bliki page is the accessible canonical explainer and credits
  Meyer. <https://martinfowler.com/bliki/CommandQuerySeparation.html>
- **No dead ends (`no-dead-ends`).** Butler W. Lampson, "Hints for Computer
  System Design," *ACM Operating Systems Review* 17(5), October 1983 (the SOSP
  '83 proceedings), pp. 33-48, reprinted in *IEEE Software* 1(1), January 1984.
  Its hint "Don't hide power" states the counterweight `no-dead-ends` sets
  against the information hiding of `hide-the-how`: "The purpose of abstractions
  is to conceal undesirable properties; desirable ones should not be hidden."
  Lampson's examples are about speed (a file system should not bury the disk's
  full-speed transfer), and `no-dead-ends` applies the same rule to values: what
  the code can do stays reachable to its callers. Verified 2026-12-07 against
  the author's revised web copy, whose citation gives the volume as 15, but the
  ACM record gives 17. <https://bwlampson.site/33-Hints/WebPage.html>;
  publication record: <https://doi.org/10.1145/773379.806614>

## effects-at-edges

**Functional core, effects at the edges.** *(These are the sources formerly
inlined in SKILL.md's "Lineage & sources" block, verified and rehomed here: one
home for references, the sounding's own DRY.)*

- **sans-IO**: pure protocol logic, no I/O in the core. "Writing I/O-Free
  (Sans-I/O) Protocol Implementations." <https://sans-io.readthedocs.io/how-to-sans-io.html>
- **sans-IO in Rust**: Thomas Eizinger, "sans-IO: The secret to effective Rust
  for network services," Firezone Blog, 2024. <https://www.firezone.dev/blog/sans-io>
- **Functional core, imperative shell**: Gary Bernhardt, "Boundaries" (talk, SCNA
  2012) <https://www.destroyallsoftware.com/talks/boundaries>, and the "Functional
  Core, Imperative Shell" screencast
  <https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell>.
  A recent mainstream restatement: Arham Jain, "Simplify Your Code: Functional
  Core, Imperative Shell," Google Testing Blog, 2025.
  <https://testing.googleblog.com/2025/10/simplify-your-code-functional-core.html>
- **Functional architecture = ports & adapters**: Mark Seemann, "Functional
  architecture is Ports and Adapters," 2016.
  <https://blog.ploeh.dk/2016/03/18/functional-architecture-is-ports-and-adapters/>
- **Hexagonal (ports & adapters), the primary source**: Alistair Cockburn,
  "Hexagonal (Ports & Adapters) Architecture," 2005.
  <https://alistair.cockburn.us/hexagonal-architecture/>
- **Dependency injection (the Move that achieves the split)**: Martin Fowler,
  "Inversion of Control Containers and the Dependency Injection pattern," 2004.
  <https://martinfowler.com/articles/injection.html>

## there-and-back-again

**Faithful round-trips.**

- **The round-trip property.** Scott Wlaschin, "Choosing properties for
  property-based testing": the "there and back again" property (an operation
  composed with its inverse returns the original, so encoding then decoding yields
  the input unchanged) is exactly what faithfulness
  (`nothing-lost-in-translation`) and symmetry (`a-lid-for-every-pot`) ask a
  design to satisfy.
  <https://fsharpforfunandprofit.com/posts/property-based-testing-2/>

## source-sets-strictness

**Match strictness to the requirement.**

- **The strictness keywords.** RFC 2119, "Key words for use in RFCs to Indicate
  Requirement Levels" (Bradner, 1997): MUST/SHOULD/MAY.
  <https://www.rfc-editor.org/rfc/rfc2119>
- **The capitalization is load-bearing.** RFC 8174 (Leiba, 2017) clarifies that
  only the ALL-CAPS keywords carry RFC-2119 meaning. Together they are **BCP 14**.
  <https://www.rfc-editor.org/rfc/rfc8174>

*The deeper treatment of proportionality, matching the guard to the stakes, is
Point 6 of the [Correct by
Construction](https://github.com/chuckwondo/digital-garden/blob/main/content/correct-by-construction.md)
guide.*

## say-what-you-mean

**Names encode shape.**

**Uncited on purpose.** The nearest canonical term, Kent Beck's
*intention-revealing names*, is about a name *reading clearly*; this sounding is
narrower and different: a name must be honest about the type's *shape* (a
`*Result` that is really a value-plus-failures record is a lying name, not merely
an unclear one). No source maps that claim exactly, so none is cited. Naming the
gap is the honest move.

## right-check-right-place

**Put each check where it belongs.**

**Uncited on purpose, because it is plumb's own synthesis.** The rule (cheap
local invariants at construction; cross-cutting or data-scanning checks in an
opt-in pass) is a composition of ideas that already have homes elsewhere in this
file (construction control in `correct-by-construction`, proportionality in
`source-sets-strictness`) rather than a single named principle with its own
literature. Nothing to cite here that the other sections don't already carry.

## measure-twice-cut-once

**Reversibility.**

- **Care goes where change is hard.** Martin Fowler, "Who Needs an Architect?"
  *IEEE Software* 20(5), September/October 2003, pp. 11-13. It explains why some
  decisions get early care: "Why do people feel the need to get some things
  right early in the project? The answer, of course, is because they perceive
  those things as hard to change." It also states part of the sounding's Move:
  "one of an architect's most important tasks is to remove architecture by
  finding ways to eliminate irreversibility in software designs." Verified
  2026-12-13 against the author's PDF, which prints the issue as July/August
  2003, but the IEEE record gives September/October.
  <https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf>; publication
  record: <https://doi.org/10.1109/MS.2003.1231144>

## break-it-till-you-make-it

**Verify by running the breaking case, not by reasoning.**

**Uncited on purpose, because the obvious cite doesn't fit.** Property-based
testing (Koen Claessen & John Hughes, "QuickCheck," ICFP 2000, DOI
10.1145/351240.351266) is the tempting anchor, but it founds *random property
testing* broadly; the minimal-failing-case *shrinking* that would make it about
running the breaking case is not this sounding's claim either. The round-trip
half of QuickCheck's lineage is already cited under `there-and-back-again`
(Wlaschin). Rather than force a loose match, this sounding stays uncited: it is
an operating discipline (name the assumption, construct the legal input that
violates it, run it), not a restatement of a named result.
