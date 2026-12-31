# Plumb: dogfood log

*Real review-mode runs (and a few refinement actions), per step 2 ("Dogfood,
then tighten") of [REFINEMENT.md](REFINEMENT.md). Track what fired, what
co-fired, and what each run drove into the skill. Append-only, and deliberately
separate from REFINEMENT.md's rewrite-in-place design state so the log can grow
without churning it.*

*New entries carry the `Corpus:` and `Unhomed:` tags defined in
[CORPUS.md](CORPUS.md), so fire-frequency can be stratified by corpus rather than
pooled. Review runs before 2026-07-20 are all `self-plumbed · clean · python`, shape
`library` or `service`, except two: the **zarr-python audit** (`external-reviewed ·
mixed · python · library · brownfield`) and **PR #130** (`external-raw`, an outside
contributor's diff). Those two are the only existing non-`self` data.*

- **2026-07-07: covjson-msgspec `feat/temporal`** (temporal.py + the
  Result/Report rename). Fired: **15** (headline, a year-0000 date mislabeled
  `Unrepresentable` instead of `Malformed`; found only by *running* `resolve` and
  comparing a differential twin, `0000-13-01` vs `2020-13-01`, not by reading the
  type or docstring, both of which *claimed* correctness), **1** (`Moment` permits
  naive+`SECOND`: real, but parked: sole trusted constructor upholds it), **5**
  (`resolve` vs the three bridge parsers can diverge: deferred in ADR, sharpened
  the note). **Co-fire: 4 + 15 on the headline**, a name/type that lies, surfaced
  by a breaking edge. Its leverage came entirely from the *downstream trace*: the
  mislabel defeats `validate(check_values=True)`, which is what promoted it from
  nit to net. **Drove:** the "measure leverage by tracing to the consumer /
  fix-vs-park" Working note: one trace resolved both #1 (fix) and `Moment` (park).
  **New signal for the tightening pass:** plumb *affirming* a sound decision (the
  Result/Report split, sounding 4) was valuable output, not filler; the output
  format absorbed it as an "Affirmed true:" line with no spec change needed,
  worth explicitly sanctioning affirmations when the combine pass rewrites Output.
  **Also drove (from the follow-up exchange, not the run itself):** the "expand
  the load-bearing findings" Output rule. The parked `Moment` finding, left as a
  terse line, prompted a request to explain it; the illuminating answer's *shape*
  (concrete instance → failure scenario → why-the-fix-is-wrong) became the
  required expansion for the top finding and every park verdict. Note the
  provenance signal: a *park* verdict is the likeliest thing to trigger "explain
  that," so it earns the depth even when its leverage is low.

- **2026-07-08: sourced enrichment of sounding 5 (not a review run).** Folded the
  I/O-decoupling lineage the user surfaced into sounding 5 (functional core):
  named the three altitudes (*functional core / imperative shell* as the general
  statement, *sans-IO* as its I/O specialization, *ports & adapters* as its
  architectural face); generalized the smell across effects (clock/RNG/env/global
  singleton/framework, not only I/O) with the BYO-transport case demoted to the
  *vivid special case* (baking in `requests`/`httpx`/`aiohttp` forces that dep on
  every consumer and welds logic to sync XOR async); move = *compute, never
  perform*, inject the effect as a value/capability; attached a *Lineage &
  sources* list (sans-IO how-to +
  firezone; Bernhardt "Boundaries" + FC/IS screencast + Google Testing Blog
  2025-10; Seemann ports-and-adapters). **Bears on Open question 1 and the §53
  "add FC/IS standalone" verdict:** the enrichment's mass tipped this from parked
  to done: **SPLIT EXECUTED the same session (see the next entry)**: FC/IS is now
  its own sounding 6, and sounding 5 is DRY/reuse only.

- **2026-07-08: split executed (Option A).** Acted on the tension the enrichment
  surfaced: separated the two ideas fused in the old sounding 5. Sounding 5 is now
  **DRY/reuse only** ("one source of truth; compose"); the functional-core/effects
  material became its own **sounding 6, "Functional core; effects at the edges"**
  (carrying the FC/IS + sans-IO + ports-&-adapters lineage and the *Lineage &
  sources* list). Renumbered former 6–15 → 7–16 and fixed the `[combine?]` cross-
  refs (5↔6 now co-flagged), so any pre-2026-07-08 sounding number ≥6 (e.g.
  elsewhere in this log) is +1 under the new scheme. Rationale (for the tightening pass): the
  two are **independently violable** (a repeated formula in a pure module = DRY
  only; an inline `datetime.now()` in a used-once fn = functional-core only) and the
  fused title needed an "and": a cohesion (sounding 9) smell in plumb itself.
  **Chose the narrow split (effects only), NOT the wider "seams at the edges"
  merge** that would also absorb *open-for-extension* (policy-injection): the two DI
  faces share a fix mechanism but differ in *strength* (pushing effects out is
  near-unconditional; opening for extension is conditional and ponytail-bounded), so
  fusing them would blur a proportional-response (sounding 12) distinction. That
  merge stays parked for the DI-cluster tightening: see the seams/DI cluster note.

- **2026-07-08: landscape scan & boundary-sharpening (not a review run).** Swept the
  public skills ecosystem for prior art / neighbors (per "are we reinventing the
  wheel?"). Findings recorded in **[LANDSCAPE.md](LANDSCAPE.md)** (new living snapshot).
  Verdict: not reinventing it, one adjacent *review* skill exists (NTCoding
  `lightweight-design-analysis`, clean-code/OO/DDD), differing from plumb on **method**
  (dimension-completeness vs leverage-ranking), **stance** (no plumb-line vs judge-
  against-ideal), and **breadth** (6 soundings: 7, 11–16, the OO tradition doesn't
  reach; that fidelity/decision-cost cluster is the moat). This drove four changes:
  (1) **Frontmatter re-led**: moved leverage-ranking + judge-against-ideal to the
  front so the router no longer opens with "make illegal states unrepresentable," the
  phrase bucket-1 skills own. (2) **Sounding 2 gained a Boundary line**: states plumb
  takes the errors-as-values side and where the fail-fast/throw seam sits, resolving the
  rival-tradition tension with NTCoding's "fail-fast, throw." (3) **Candidate sounding
  17 "Locality of behavior"** minted from NTCoding's feature-envy detector, carrying a
  `[combine? with 9, 10]` marker (its kernel: behavior-with-its-data, GRASP Information
  Expert: sits at the cohesion/encapsulation intersection; merge-or-keep deferred to
  the tightening pass). (4) **Boundary-sharpening added as a Locked decision** (standing
  lens; some overlap is acceptable if load-bearing: cut only the accidental kind).
  **Bears on the tightening pass:** sounding 17 is a fresh merge/split candidate to
  judge with the "independently violable?" criterion; LANDSCAPE.md's ❌-gap column is
  the distinctness evidence for keeping 7 and 11–16 through the combine pass.

- **2026-07-08: covjson-msgspec #14 plan** (OpenAPI schema bridge; review mode on
  the *implementation plan*, before any code). Fired: **16 + 1** (headline, a
  host-app component-name collision: `component_schemas()` emits generically-named
  components (`Parameter`, `Unit`, `Domain`) that `dict.update`-merge into a host
  app's `components.schemas` and silently clobber a same-named host schema; found by
  tracing the merge to the real consumer, a titiler-style host with its own
  `Parameter`). This was the plan's OWN open question, parked as "we'll name them to
  avoid collisions": plumb refused the park and promoted it to must-fix. **1 + 4**
  (untyped `schema_ref(type)` could mint a `$ref` to an unregistered component).
  **Affirmed:** 6 (pure core / thin adapter), 14 (trivial path over complete core),
  12 (version claims verified against the FastAPI / msgspec sources). **Drove (into
  the work, not the skill):** namespace every component under one
  `_REF_TEMPLATE` / `_NAMESPACE` constant (illegal state → unrepresentable, 1; also
  a single source of truth, 5); type `schema_ref` to `type[CoverageJSON]`.
  **Signal:** plumb on a *plan* caught a design flaw before code existed, so the
  namespacing / typing landed in the first implementation pass instead of as
  code-review churn.

- **2026-07-08: covjson-msgspec #14 implementation** (review mode on the diff).
  Fired: **5** (headline, `_ROOT_TYPES` re-lists the `CoverageJSON` union
  membership; found by tracing the drift: a future 6th union member would be
  silently omitted by `component_schemas()` AND `schema_ref` (now typed to the
  union) would then mint a dangling `$ref` for it: reopening the exact door the
  plan-review closed, and the new exact-surface *test* would not catch it, being
  pinned to the same hand-list). **Drove:** `_ROOT_TYPES = get_args(CoverageJSON)`
  (the union becomes the single source), plus a bonus low-coupling (8) win
  (schema.py imports only the union, not each member). **Parked 5/16:** `schema_ref`
  derives the component name via `type.__name__` while `component_schemas` uses
  msgspec's key: two derivations that agree for our non-generic structs and are
  pinned by the parametrized test; real but parkable. **Affirmed:** 6, 1.
  **Signal:** the diff-review's headline (5, one source of truth) was a *different*
  sounding than the plan-review's (16 + 1): evidence the two altitudes are
  complementary; folded into a Working note ("run plumb at both altitudes"). Also:
  sounding 6, split out earlier this same session, carried real weight in both #14
  runs: the split earned its keep immediately.

- **2026-07-08: covjson-msgspec `feat/validation-should-domain-type`** (#37, the
  domainType SHOULD/conflict validation checks; two runs on one feature, both
  altitudes: a second full instance of the "run at both altitudes" note after #14).

  *Plan run (guide→review on the proposed design).* Fired: headline **co-fire
  4 + 12 + 15** on the variant then named `CoverageRedundantDomainType`: the name
  "redundant" *lies* for the differ-case (a member declaring a *different* type than
  its collection is a §6.5 contradiction, not harmless redundancy), the two
  situations carry different severities (warning vs error), and the tag is a
  **one-way wire code** (ADR-0006) so the wrong frame hardens. Leverage from the
  downstream trace: a consumer filtering warnings-as-advisory silently downgrades a
  real inconsistency, and `mode="raise"` (errors-only) never catches it. **Drove the
  design** (not just a note): split into a warning (`NotOmitted`, equal) + an error
  (`Conflict`, differ). Sounding **12** also fired as a *process*: the run flagged
  rule (c) as ungrounded ("can't cite it"), which forced an actual spec fetch that
  flipped two decisions: (c) *is* a real SHOULD → kept; rule (b)'s SHOULD is
  conditional on an unfetchable remote domain → dropped (**co-fire 6 + 12**,
  sans-IO). **Affirmed:** the two-variant split, tier (11), dropping (b).

  *Diff run (review mode on the diff, after the code-review fixes).* Fired: headline
  **5 surfaced by 16**: the fix for a code-review finding *introduced* a
  one-source-of-truth drift: the JSON-pointer logic re-derived "which level declared
  the type" with `domain.domain_type is not None`, while `effective_domain_type`
  resolves the value by truthiness (`declared or ...`); they diverge on an
  empty-string `domainType`, so the emitted finding's payload (`"Grid"`) and its
  pointer (the empty domain member) contradict each other. Found only by probing the
  breaking edge (`""`). **Drove:** align the predicate to the same truthiness (one
  line), plus a doctest pinning the `""` case.

  **New signal for the tightening pass:** (1) *Second confirming instance of the
  "both altitudes catch different flaws" note*: plan caught the naming/modeling of
  the differ-case (4/12/15); diff caught a drift that only existed once code (a
  code-review fix) was written (5/16). (2) The diff-run finding was *created by a
  code-review fix* → argues for sequencing plumb-diff **after** code-review and its
  fixes, since a correctness fix can introduce structural debt plumb then catches.
  (3) Sounding 12 acted as a *forcing function for verification*, not just a grading
  rule: "can't cite it" was itself the finding that drove opening the spec; worth
  naming 12's dual role (grade proportionally **and** go verify) if the combine pass
  touches it.

- **2026-07-09: covjson-msgspec #69 plan** (monotonic primitive-axis MUST
  validation; review mode on the design plan, after a long interactive design
  conversation, before any code). Fired: headline **co-fire 3 + 5**, the default
  checker's "which reference system orders, and how" was split across two
  mechanisms (`temporal_coordinates` for the temporal case, an `isinstance(system,
  (Geographic|Projected|Vertical)CRS)` chain for numeric) with an implicit
  `else: skip`, i.e. a non-total classification. Leverage from the downstream
  trace: a future *ordered* `ReferenceSystem` variant added to the union falls
  through the isinstance chain, is silently classed "skip", and a genuinely
  non-monotonic numeric axis passes `validate(check_values=True, mode="raise")`
  with no error AND no compiler nudge: a silent false-negative on a spec MUST.
  **Drove the design:** one total `_ordering_kind(system) -> Literal["numeric",
  "temporal"] | None`, exhaustive `match` + `assert_never`, which also became the
  single code home for the ADR's ordering registry (the 5 half) and forced the
  standard-calendar gate *inside* the classifier (a mirror hazard the trace
  surfaced: a non-standard-calendar `TemporalRS` would otherwise be fed to the
  Gregorian `resolve` and silently mis-compared). **15 + 9** on the
  `AxisOrderChecker(values, system)` signature: a public one-way door, resolved
  by the *cohesion* argument (the seam's one concern is coordinate-value ordering,
  so it takes `values`, not the whole `Axis`; bounds-ordering is a separate future
  check) and recorded as a deliberate door in the ADR rather than widened
  speculatively. **12** (mild): the RS-ordering classification is our
  *interpretation* of §6.1.2's "natural ordering", not verbatim spec; drove an ADR
  framing note (cite 6.1.2, don't present it as a quoted enumeration). **5** again
: the coord→system index duplicated xarray's private `_coordinate_systems`;
  since `_bridging.py` was already being opened for `is_standard_calendar`, drove
  lifting `coordinate_systems` there now (two consumers) and migrating xarray off
  its private copy. **Affirmed:** 6 (the injected-seam-with-shell-resolved-default
  *is* the design's spine: done well, so plumb's value shifted inward to the
  totality/purity of the injected default's internals), 11 (O(n) scan gated in
  `check_values`, not `__post_init__`), 14 (trivial default under `check_values`,
  strict via `require_monotonic(strict=True)`, full override via the seam), 7
  (temporal compare via `resolve`, no stored datetimes). Routed the `bool`-is-`int`
  and NaN-coordinate walk edges to code-review by name.

  **New signals for the tightening pass:** (1) *Plumb earned its keep on a
  heavily-deliberated plan.* The seam shape, its naming
  (`AxisOrderChecker`/`axis_order_checker`/`require_monotonic`), the `int | None`
  return, even the `None`-sentinel default had already been argued out over many
  rounds of interactive design: all *local* decisions, yet none surfaced the
  *global* totality/one-source gap that plumb's union-growth trace caught. Evidence
  that plan-altitude plumb is not redundant with careful iterative design; they
  optimize different scopes. (2) *Sounding 3 (totality) as a headline* is a first
  for the log (prior headlines: 4, 5, 12, 15, 16), and it co-fired with 5 the same
  way #14's runs coupled 1↔5: "add a case → silently skipped" is a totality smell
  whose *leverage* is a one-source-of-truth drift; worth watching whether 3 and 5
  should be cross-flagged. (3) *When DI (6) is already done well, plumb's yield
  moves inward*: from "should this be injected?" to "is the injected default's
  core total and single-sourced?"; the flaw lived inside the well-chosen seam's
  default, not in the seam decision. (4) *Sounding 12 fired twice, once outside the
  formal run*: before the /plumb invocation, the user challenged a spec section
  number (our 6.1.1 vs the OGC HTML's 9.6.1.1), forcing an actual spec.md fetch
  (12's verify-against-the-source facet, the same forcing-function role noted in
  #37): a reminder that 12 operates whenever a spec claim is made, not only inside
  a review.

- **2026-07-09: titiler-covjson #44 plan** (`/position` Point-domain slice; review
  mode on the plan, and the log's first **re-review of a plan plumb had already
  reviewed once**, 2026-07-08, after a blocker-merge gap). Fired: headline **co-fire
  7 + 1**: the plan enshrined a phantom `(bands, 1)` axis on `PointInput.data` (a point
  sample is one-scalar-per-band = `(bands,)`); leverage from the downstream trace: the
  unfaithful shape forces a converter reshape, a `shape[1] == 1` guard, a *load-bearing
  warning comment* ("don't simplify this away"), and a `(2, 3)` test case: four
  consequences of one invented axis. The kicker: this **overturned first-pass finding
  2**, whose own empirical note ("`data[i]` on a 1-D array returns a bare `float32` for
  an unmasked band") was *correct but mis-diagnosed*: it concluded "keep `(bands, 1)`"
  when the real cause was integer-indexing, and a *slice* `data[i : i + 1].reshape(())`
  yields a proper 0-D `MaskedArray` on the honest `(bands,)` shape. Caught only by
  **running the counterfactual probe** (index vs slice, masked/unmasked, float/int), not
  by re-reading the note. **16 + 1**: `_parse_point_wkt` admits non-finite coords
  (`float("nan")`/`float("inf")`/overflow `float("1e400")` all parse), and a NaN
  coordinate serializes to a silent `"values":[null]` axis (verified by constructing
  `ValuesAxis` + dumping) → a dishonest 200; the parse boundary must yield a *trusted*
  `Position`. **5 + 13**: `_resolve_read_bands` should return `tuple[BandInfo, ...]`
  uniformly (build BandInfo for the expression case too) so both `_build_*_input`
  collapse to one call shape and become true mirrors. **5**: `reject_vertical_selection`
  reject-on-truthiness so a valueless `?z=` is absent, matching the codebase's
  empty-is-absent convention. **3 + 15**: keep each commit green: the `CoverageInput`
  union flip belongs with the modeler arm, not the `PointInput` definition, else
  `assert_never` is red between commits. **Affirmed:** the plan's spine, a real
  `GridInput | PointInput` union with exhaustive `match` (3), a dep-free `Position`
  value type (1/6), a pure modeler with WKT parsing confined to the shell (6), heavy
  symmetry with `/bbox` (13).

  **New signals for the tightening pass:** (1) *First logged re-review of the same
  plan, and it flipped a prior headline.* A finding is itself falsifiable by a later
  pass, and what caught the mis-diagnosis was **empirical discipline applied to the
  proposed fix, not only the design under review**: the first pass ran a probe but
  stopped at "the crash happens" without testing whether an alternative indexing avoids
  it. Argues for a Working-note nuance: when a fix is "keep shape X to avoid crash Y,"
  hunt the breaking edge (16) on *your own fix*: verify the counterfactual (does an
  alternative avoid Y without X?), not just that Y occurs. (2) *Faithfulness (7) as a
  headline*: new for the log (prior headlines: 4, 5, 15, 16, and 3 on #69), co-firing
  with 1 the way earlier runs coupled 1↔5 / 3↔5. Candidate heuristic: **a comment that
  *defends* a shape is evidence the shape is unfaithful**: the "don't simplify this
  away" warning was the tell that the trailing axis shouldn't exist. (3) *Both-altitudes
  note, new angle:* both passes were plan-altitude (not plan-vs-diff), yet the second
  still found what the first missed, because the first pass's *verification* was
  incomplete, not because the altitude differed. Distinct from the #14/#37 "plan vs diff
  catch different flaws" signal: this is "same altitude, stricter empirical discipline
  catches a mis-diagnosis," so re-review value isn't only altitude-switching. (4)
  *NaN-coordinate routing nuance:* #69 routed a NaN-coordinate walk to **code-review**;
  here the same class stayed in **plumb** because the assumption lived in the
  parse-*boundary*'s shape (a `Position` that promises trusted values but doesn't,
  sounding 1), not in a downstream value check. Rule of thumb: NaN-in-values →
  code-review; NaN-admitted-by-a-boundary-that-claims-to-produce-trusted-values → plumb.

- **2026-07-09: covjson-msgspec #69 diff review** (the monotonic-axis feature as
  implemented; review mode on the diff, AFTER the earlier #69 *plan* review and AFTER an
  xhigh *code*-review that found + fixed a NaN-coordinate edge). Outcome: **net "Plumb is
  true."** The plan-pass's load-bearing fixes all landed in code and hold: **affirmed:**
  3 (`_ordering_kind` present and total, `assert_never` over the real `ReferenceSystem`
  union), 5 (`coordinate_systems` lifted to `_bridging`, xarray migrated off its private
  copy), 6 (pure check, the ordering policy injected as a seam), 11 (O(n) scan gated in
  `check_values`), 15 (the `(values, system)` one-way-door signature kept narrow). The
  single live finding was a **6-vs-5 wash:** the seam's default (`None →
  require_monotonic()`) resolves at the *leaf* (`_axis_monotonic_issues`, once per
  domain) rather than the *edge* (`validate`, once per call) the plan's wording implied.
  Traced to the consumer: **no wrong output**, the only cost is a per-coverage closure
  rebuild inside a `CoverageCollection`, nanoseconds against the O(total values) scan.
  Parked as a wash because edge resolution *can't cleanly deliver* the sounding-6 purity
  win: `_axis_monotonic_issues` must keep a `None` fallback for its own direct doctest
  regardless, so moving resolution to `validate` only *adds a second* site (a sounding-5
  cost) for a negligible gain. Two tiny parks: 1 (the `keyed` "mutually comparable"
  invariant lives in the docstring, not the type, but a single trusted caller upholds
  it) and 2 (`_temporal_keys` returns `None` = "declined to order" vs `[]` = "trivially
  ordered", distinct honest meanings, no consumer conflates them).

  **New signals for the tightening pass:** (1) *A thorough plan-review can front-load the
  structural fixes so the diff-review is confirmatory, not corrective.* This is the
  **complement** of the #14/#37 "plan vs diff catch *different* flaws" signal: there each
  pass earned its keep by finding a distinct defect; here the diff-pass came back
  essentially clean *because* the plan-pass was thorough (`_ordering_kind`, the dedup, the
  seam signature were all designed and then implemented faithfully). "Diff-review returned
  Plumb-is-true" is itself a positive signal about plan-review thoroughness, not a wasted
  pass: worth naming so a clean diff-pass isn't read as "plumb found nothing, skip it
  next time." (2) *A finding can resolve to "the code is right, the plan/narrative was
  wrong."* The diff-review caught the implementation deviating from the plan's stated
  shape ("resolve once in the shell"), then judged the deviation an **improvement** (the
  doctest-direct-call convention forced the cleaner single-site leaf form), so the
  resolution was to correct the design doc's mental model, not the code: plumb judging
  the artifact against the *ideal* (its core stance) vindicated the implementation over
  its own plan. Distinct from every prior entry where a drift-from-plan was a regression
  to fix. (3) *Skill-partition confirmed again* (per #37's sequencing note): diff-plumb
  ran after code-review and its NaN fix, correctly left the NaN in code-review's lane, and
  stayed structural: the two skills partitioned cleanly with no double-coverage.

- **2026-07-09: titiler-covjson #44 diff, commit 1** (the Point input layer; review
  mode on the staged diff, the complement to the same-day #44 *plan* re-review earlier
  in this log, run after the code plus an interleaved ponytail-review and code-review).
  **Verdict: Plumb is true**, the plan re-review had already caught the one load-bearing
  shape issue (the `(bands,)` flip) and it landed faithfully, so this pass produced one
  park plus affirmations, no fix. **Headline park (4 / 1 / 13)**: `GridInput.bounds:
  tuple[float,float,float,float]` vs the diff's new `PointInput.position: Position`: the
  diff models Point's location as a named value type with no empty state, while the
  sibling models its extent as a bare 4-tuple whose `(west,south,east,north)` order is
  positional convention (`(minx,maxx,miny,maxy)` is equally constructible: a
  sounding-1/4 smell). The park flags the **incumbent** `bounds`, not the diff; the move
  is "make `bounds` a value type to match," deferred as out-of-scope (internal, two-way
  door, tested). **Affirmed:** 7 (`data = point.array` at `(bands,)`, no reshape, the
  plan headline, built as designed); **5** (`_require_crs` is now the single home for CRS
  resolution, message via `type(source).__name__`, shared by both converters); 1 + 11
  (`Position` has no empty state; checks at the construction tier); 6 + 8 (rio-tiler under
  `TYPE_CHECKING`, pure converters). Deferred by name: the `crs or source.crs` truthiness
  edge → code-review; the trimmed converter surface → the deliberate ponytail cut.

  **New signals for the tightening pass:** (1) *A diff that introduces a BETTER shape than
  its sibling yields a park that flags the sibling, not the diff.* "Judge against the
  ideal, not the incumbent" produced a **precedent-setting** park: the diff did the right
  thing (`Position`), which by contrast marks the older `bounds` 4-tuple as the weaker
  modeling. The move is never "make the diff worse to match the incumbent"; it is "the
  incumbent should adopt the diff's shape," parked when out-of-scope. A park whose subject
  is a *different line than the diff touched* is a distinct verdict shape worth naming.
  (2) *Sounding 5 at diff altitude, opposite polarity to #14.* The affirmed `_require_crs`
  is a one-source-of-truth structure that did NOT exist at plan time: it emerged from the
  interleaved code-review's dedup finding. #14's diff-run CAUGHT a one-source-of-truth
  *drift* that only existed once code was written; here the diff-run *affirmed* a
  one-source-of-truth structure that only existed post-code. Same axis (5 at diff
  altitude), inverse polarity (drift-caught vs structure-affirmed): evidence that
  post-plan structure introduced by sibling reviews is exactly what a diff-pass is
  positioned to judge. (3) *Second same-day instance of the entry-directly-above's
  signal*: a thorough plan-review front-loading the fixes so the diff-review is
  confirmatory (covjson-msgspec #69 above; titiler #44 here). Two projects, one day:
  corroboration, noted not re-derived.

- **2026-07-09: covjson-msgspec #18 plan + artifact iteration** (the
  covjson-pydantic benchmark harness; review mode on the *design plan*, then a
  long user-driven refinement of the rendered artifact: the log's first run on
  a **measurement/comparison artifact** rather than library modeling).

  *Plan run.* Fired: headline **co-fire 16 + 13 + 12**, the operation matrix
  measured the fairness story on one side only (msgspec structural `decode` vs
  pydantic's fused decode+validate+datetime), so the assumption
  "decode-vs-decode is fair" had no case testing its boundary (16), the
  comparison was asymmetric (13), and the number would read as the foregone
  conclusion the issue's own methodology warns against (12). Leverage from the
  trace: the headline would claim a pure speed win while a real slice of
  pydantic's cost is datetime parsing msgspec merely *deferred*. **Drove the
  design:** a cumulative msgspec ladder up to `decode +
  validate(check_values=True) + to_datetime(t)`, the only honest like-for-like,
  the datetime rung conditional on a temporal axis. Also **5** (render
  `results.md` *from* the one result structure → the two artifacts can't drift),
  **2** (a non-measured cell is an explicit `Skipped(reason)`, never an omitted
  row), **15** (`results.json` is a #22-facing contract → document its schema).

  *Artifact iteration (soundings firing outside the formal run, user-driven).*
  **13 recurred, un-propagated**: the plan-pass fixed the asymmetry in the
  *decode* ladder but the identical one in *round-trip* (msgspec structural
  decode+encode vs pydantic full decode+dump) survived; caught by eye, fixed
  with two round-trip anchors mirroring the decode ladder. **12 marathon** on
  the validation-conformance scorecard: (a) an asserted claim ("pydantic doesn't
  check value-vs-dataType") was *false*: a verify-against-source violation in
  the wielder's own output, caught only when the user demanded empirical proof;
  (b) the "is malformed-temporal a warning?" challenge exposed the scorecard
  grading a **SHOULD** (Spec 5.2) as if MUST and marking pydantic's hard-reject
  *compliant*: fixed by grading every row by requirement level (MUST→error,
  SHOULD→warn) and re-marking pydantic's SHOULD-overreach. **7**: probe
  failures render the library's *verbatim* raised exception (`raises <Type>:
  <message>`), not a paraphrase; **2**: the null reverse-direction stated
  explicitly, `n/a` (not-applicable) kept distinct from `raises` (rejected).

  **New signals for the tightening pass:** (1) *A symmetry (13) fix must
  propagate to sibling operations.* The plan-pass scoped the fix to where the
  flaw was spotted (decode); the same structure in round-trip survived because
  it was one line in the plan and its internal asymmetry only became salient
  once written out. Candidate Working-note: when a fix is "make comparison X
  fair," apply it to every sibling sharing the structure: the fix's blast
  radius is a leverage question too. A third flavor of both-altitudes: plan
  caught the class, use exposed an un-propagated member. (2) *Sounding 12's
  verify-facet turned on the wielder.* The reviewed artifact was mine, and I
  repeatedly asserted pydantic/spec behavior from memory with the user as the
  12-enforcer: reinforces that "verify, don't assert" binds the reviewer's own
  claims, not only the code's. (3) *First run on a comparison/measurement
  artifact*, whose entire value is honest, verified, proportional claims:
  sounding 12 *is* the artifact's correctness condition, not a side-check; every
  scorecard cell is a spec-conformance claim, so MUST/SHOULD grading (12) and
  verbatim errors (7) were load-bearing. (4) *16 fired on the benchmark's own
  fairness assumption*, not on a code input: the breaking-edge probe applies to
  a *methodology's* hidden assumption ("this comparison is like-for-like") the
  same way it applies to a parser's.

- **2026-07-10: covjson-msgspec #77 plan + diff** (model the five
  `CoverageCollection`-inheritance members with `msgspec.UNSET` instead of
  `X | None`, so decode rejects a spec-forbidden `null` and "omitted" stops
  aliasing "explicit null"; two runs, both altitudes: plan-review inside plan
  mode, diff-review after implementation + an xhigh code-review).

  *Plan run.* Fired: headline **3 + 1**, the `is None`→`is UNSET` swaps in
  `_resolve` and the missing-parameters check assume the five fields are never
  runtime-`None`, but `msgspec.Struct.__init__` doesn't type-check construction,
  so `None` stays *representable* though the annotation forbids it; a smuggled
  `None` skips the "absent" branch it used to hit (e.g. falls into the
  parameter-group validator, which expects a dict). Leverage from the trace: no
  consumer can *reach* the bad state except a mis-constructor, and strict
  mypy/basedpyright forbid every internal `None`-construction, so the finding is
  real-but-guarded, verified by naming the invariant + its typecheck guarantor
  (do NOT write `is UNSET or is None`, which re-merges the two states the change
  exists to separate). **12**: the entire reject-`null` decision rests on "the
  spec forbids `null` here"; flagged as assert-from-memory, which forced an
  actual spec.md fetch (§6.4/§6.5: members typed object/string/array, inheritance
  on *absence*, `null` nowhere permitted) before the ADR could cite it. **16**:
  a present-empty `{}` must *suppress* inheritance (it is not absence); untested.
  **Drove:** the load-bearing-invariant callout + guarantor in the plan, the
  ADR's spec-citation requirement, and the `{}`-suppression test. **Affirmed:**
  11 (reject-`null` is tier-1 decode typing, not a `validate()` job: a `null`
  for an object-typed field is a field-*type* mismatch, the same class as
  `"parameters": 5`), 7 (reject over silently coercing `null`→absent).

  *Implementation confirmed the plan headline mechanically.* The totality (3)
  prediction was verified not by hand-enumeration but by the *typechecker*:
  mypy named the missed consumers (`_validate_ranges`, `_member_domain_type_
  issues`), and by the *corpus*: a "normalize at the boundary" fix
  (`parameters or None`) silently collapsed present-empty `{}`→`None`, defeating
  `range-without-parameter`; the negative fixture caught it, and the fix narrowed
  to `None if parameters is UNSET else parameters` (a **7** faithfulness save
  *inside* the normalization). A latent *wrong plan instruction* neither the plan
  nor the plan-review caught: "the `self.<field> is not None` guards can stay",
  surfaced only at implementation, because `UNSET is not None` is `True` (an
  inverted-guard bug the type-checker can't see but reasoning did).

  *Diff run (after implementation + an xhigh code-review that returned clean).*
  Fired: headline **5 + 16**, the diff carries five UNSET-handling idioms
  (`is UNSET`, `X or None`, `None if is UNSET else X`, bare truthiness,
  `X or UNSET`), and two are *not* interchangeable: `_resolve`'s explicit
  `is UNSET` **cannot** be "simplified" to `if not coverage.parameters`, because
  a present empty `{}`/`()` is falsy yet is not absence: the swap silently
  reinstates the graft-on-empty bug the change exists to kill. Surfaced by
  probing the breaking edge (present-empty vs absent). **Drove:** a comment
  pinning why truthiness is wrong **and** promoting the `{}`-suppression test into
  a comprehensive, labeled *regression tripwire* (`parameters={}` *and*
  `parameter_groups=()`), verified to *fail* the instant `_resolve` uses
  truthiness. **Affirmed:** 11, 7, 6 (`effective_domain_type` as the projection
  that contains `UnsetType`, never leaking it to a `str | None` consumer), 13
  (xarray's `or UNSET` on construct / `or None` on read: a clean symmetric
  normalization pair).

  **New signals for the tightening pass:** (1) *"Make illegal states
  unrepresentable" (1) can be UNREACHABLE, and when it is, the strongest
  available guard is an enforcing test, not a comment.* Asked "can we guard the
  truthiness-regression more robustly than a comment?", the honest answer is a
  gradient: type-level (make `if not x` a type error) > test (fails on the
  regression) > comment (informs): with the top rung *closed here* because
  `UnsetType.__bool__` is `False` (truthiness is type-clean) and the sentinel
  can't be swapped (msgspec needs `UNSET`). So the guard dropped to a *test*,
  which *enforces* where a comment only *informs*. Candidate Working-note: when
  sounding 1's ideal is unreachable, don't settle at a comment: reach for the
  test that pins the invariant. (2) *Not every idiom-repetition is a
  one-source-of-truth (5) violation.* The five UNSET idioms *looked* like a 5
  smell, and a unifying `_omitted()` predicate was considered, then **correctly
  declined**, because the variants encode *different decisions* (`or None`
  deliberately collapses `{}`; `None if is UNSET else x` preserves it), so a
  shared helper would *flatten* the load-bearing distinction. Refines 5:
  distinguish "the same knowledge in N places" (dedup) from "similar-looking
  idioms encoding different semantics" (pin with a test, don't merge). (3) *A
  totality (3) finding at plan altitude is verified by the typechecker + tests,
  not by enumeration*, and the verifying step can itself introduce a
  faithfulness (7) regression (the `{}`-collapse) that only the corpus catches,
  so "normalize the retyped value at each boundary" is a move to audit per-site,
  not apply reflexively. (4) *Both-altitudes, the #14/#37 "distinct flaws"
  flavor, not #69's "confirmatory":* plan caught the invariant/citation/scope;
  diff caught the idiom-consistency/regression-guard: a genuinely different
  defect, so the diff-pass earned its keep. Wrinkle: the plan carried a *wrong*
  instruction the plan-review missed (the `is not None` guards), caught only when
  implementation forced the type-checker to speak: a reminder that plan-review
  judges the plan's *stated shape*, and some errors are only legible once code
  exists.

  **Candidate refinement (sounding 5), from signal (2).** Sounding 5 currently
  reads any repeated decision as a dedup target, but this run's *decline* shows a
  false-positive class it should name explicitly. Proposed **Boundary** line for
  5 (mirroring the Boundary line sounding 2 carries): *"Repetition of a **shape**
  is not automatically a 5 violation. Before extracting, ask whether the repeated
  sites encode the **same** decision or **different** ones: `parameters or None`
  (collapse empty→absent) and `None if x is UNSET else x` (preserve empty) look
  alike but decide oppositely on `{}`, so a shared helper would **flatten** that
  load-bearing distinction. Dedup 'the same knowledge in N places'; leave
  'similar-looking idioms encoding different semantics' alone, and pin each with a
  test. The tell: could one helper serve every site **without** a parameter that
  re-encodes the very difference? If not, it is not one source of truth: it is N
  sources wearing the same coat, and merging them hides a decision."* This also
  sharpens the split between 5 (genuine single-source) and the *guard* mechanism:
  where variation is intentional, the invariant is pinned by a **test** (signal 1's
  gradient), not by a helper. Merge-or-keep deferred to the combine pass; flag it
  next to the existing `[combine? with 6, 14]` marker on 5.

- **2026-07-11: covjson-msgspec #21 documentation plan** (the contributor-docs /
  single-sourcing architecture: `CONTRIBUTING.md` as the crisp contributor
  one-stop, design tenets in `docs/design/tenets.md`, ADRs canonical for specific
  decisions, a slimmed `CLAUDE.md` spine that `@import`s the human files, the docs
  site for orientation / concepts / design narrative). **Plan altitude, and a
  first for this log: the reviewed artifact is a *documentation information
  architecture*, not code: a system of Markdown files and canonical homes.** The
  soundings transferred cleanly: "types" became "canonical files"; "make illegal
  states unrepresentable" became "don't let one fact have two canonical homes that
  can drift"; coupling / cohesion / right-tier / reversibility read straight
  across.

  **Headline: co-fire 12 + 8, and 12 turned on the review *itself*.** The whole
  design cantilevered off Claude Code's `@import`. Per sounding 12 ("verified
  against it and cited, never asserted from memory"), I *fetched the Claude Code
  memory docs before ranking findings* rather than assert `@import`'s behaviour,
  and the verification **changed the findings, it did not merely confirm them**.
  It (a) *dissolved* a wrongly-framed candidate headline (my first instinct,
  "moving conventions out of CLAUDE.md weakens their authority", was false:
  imported content loads with **equal** authority to inline), and (b) *surfaced
  the true headline, invisible until the mechanism was checked*: `@import` **loads
  the target in full and does not reduce context**, and the docs' own guidance is
  that **longer instructions reduce adherence**. So making a warm, human-verbose
  `CONTRIBUTING.md` the canonical file `CLAUDE.md` imports **trades agent
  adherence for human friendliness**: the two audiences pull opposite directions
  on the *same bytes* (a coupling / cohesion smell, 8/9: one artifact, two
  consumers, conflicting requirements). Concrete instance: today's
  `CLAUDE.md#conventions` is terse and specific; a human guide wraps each rule in
  welcome prose; `@import`ed wholesale it bloats the launch context. Failure
  scenario: `CONTRIBUTING.md` grows to a friendly ~400 lines, imported past the
  ~200-line adherence budget, and the agent follows the conventions *less*
  reliably than today: the single-source win silently costs enforcement, with
  nothing warning you.

  **The fix was co-produced with the reviewee.** My adherence-finding alone
  pointed at "just keep `CONTRIBUTING.md` crisp", which the user correctly
  countered *loses the deeper reasoning a human needs* (this repo's conventions
  already carry real rationale, e.g., the two-underscore private-module passage).
  The synthesis is the **two-layer split**: a **crisp layer** (one-line rule /
  principle-plus-implication tenet, `@import`ed, lean for adherence and scannable
  by humans) over a **deep layer** (the multi-paragraph "why", canonical in the
  rendered docs, *linked not imported*). Single-source per layer: the *rule* is
  stated once, the *reasoning* once, linked. Neither pole alone produced it.

  **Second finding: 5 applied unevenly.** The design single-sourced conventions /
  tenets fastidiously but left **orientation triplicated** (README + CLAUDE.md +
  docs): its own core principle, unapplied to its most multi-homed content.
  *Sharpened while folding:* "orientation" was itself **three conflated things**,
  the *pitch* (→ README), the *code module map* (→ CONTRIBUTING.md), the
  *data-model concepts* (→ docs), and only the act of assigning *one* canonical
  home forced the decomposition. **Third: 9/4, a fuzzy seam:** rules-vs-tenets has
  no decidable boundary ("build from small composable functions" is both),
  inviting the duplication the design fights; move = state the split test (a
  *tenet* explains why and is cited by the design docs; a *convention* is a
  do/don't a reviewer checks). **Parked: 5:** the install/extras matrix restates
  `pyproject.toml` (low leverage, named as a choice, not an oversight).
  **Affirmed:** **5** done right where it matters most, the API reference is
  *generated from the docstrings*, not restated; **15**: the whole thing is a
  two-way door (Markdown, `mv` + fix links), which *routed the "is three rounds of
  IA refinement over-care" question to ponytail-review by name* rather than
  manufacturing a plumb finding.

  **New signals for the tightening pass:**
  (1) **Plumb runs at non-code altitude.** A documentation / instruction-file
  architecture is squarely in scope; the soundings are about *structure and
  modeling of any knowledge-artifact system*, not code specifically. Candidate:
  sanction "docs / config / instruction architectures" explicitly, with the
  illegal-state analog spelled out ("one fact, two canonical homes that can
  drift").
  (2) **Sounding 12 can turn on the review itself, and the verification can
  *invert the ranking*, not just confirm a claim.** Checking `@import` dissolved a
  false top-finding and surfaced the real one that was invisible beforehand.
  Candidate Working-note: *when a design cantilevers off an external mechanism's
  behaviour, verify that mechanism before ranking; the verification is not
  due-diligence garnish: it can change what the headline is.* Strongest instance
  yet of "the largest wins come from an assumption left unverified".
  (3) **A finding's *resolution* can be co-produced with the reviewee**, and the
  synthesis beats either pole. The two-layer model came from the collision of the
  reviewer's adherence-concern and the reviewee's human-depth counter-concern.
  Mirrors the temporal run's "a park invites 'explain that'" provenance, one level
  up: here a *proposed fix* invited a counter-concern that *improved* it.
  Candidate Output note: a proposed fix (not only a park) is a legitimate
  reopening point; hold the fix loosely enough to let the reviewee's constraint
  reshape it.
  (4) **When a structural design's integrity rests on using a mechanism one
  specific way, that discipline is part of the design and must be stated.** The
  two-layer split *only holds* if deep-layer pointers are plain Markdown links
  (inert at launch), never `@path` (which recursively imports, up to four hops,
  reloading the deep layer). A syntactic rule ("@import vs link") became a
  first-class design constraint. Candidate: a structural finding may carry a
  *usage-discipline rider*; name it, don't leave it implicit.
  (5) **Applying a single-source (5) fix is itself a decomposition exercise:**
  "what is the *one* thing?" repeatedly reveals it was several (orientation →
  pitch / map / concepts surfaced only under the pressure of naming one home).

  **Pending diff pass.** Plan altitude only. The complementary diff run on the
  eventual docs PR should probe whether the disciplines survived implementation:
  did any deep-layer pointer accidentally use `@`; did `CONTRIBUTING.md` stay crisp
  under the ~200-line budget; did the rules-vs-tenets test get applied
  consistently. Expect the #14/#37 "distinct flaws" flavour (plan caught the
  architecture; diff would catch the discipline-drift).

- **2026-07-10/11: zarr-python full structural audit** (review mode on a large
  **third-party / upstream** codebase: a *first* for this log; every prior entry
  is the wielder's own greenfield covjson-msgspec/titiler. 40k LOC, mature,
  multi-author, brownfield; multi-session, spanning released `main` @ `13279cac`
  (== upstream zarr-developers main, verified same SHA) plus two active PRs
  #3885/#4049). **The "judge against the ideal, not the incumbent; conforming to
  bad precedent is itself a finding" stance did the heavy lifting**: the keystone
  (an `ArrayV3Metadata` DTO that runs the codec pipeline and reaches into
  `ShardingCodec` via lazy import) is an *established, load-bearing* pattern a
  conform-to-the-codebase review passes; plumb flagged it, and the code's own TODO
  agreed.

  Fired (main): headline **8 + 9 + 17** (metadata DTO → concrete codec, coupling
  cycle papered by a lazy import + feature-envy); **13 + 12 cross-sibling** (the
  "great find", below); **5** (NaN-safe `__eq__`/`__hash__` copy-pasted across
  both metadata classes; a codec-parse function triplicated); **6 + 11 + 15**
  (rectilinear grid reads global config inside a frozen `__post_init__` on the
  read path, and mints an unreleased RLE wire format: a two-way door about to
  become one-way); **1 + 10** (`ConsolidatedMetadata` `frozen=True` but its dict
  is mutated in place). **indexing.py returned essentially "Plumb is true"**: the
  selection types are structural unions resolved by *nominal accessor dispatch*
  (`OIndex`/`VIndex`/`BlockIndex` + an `Indexer` protocol), the right shape for
  numpy's inherent value-type ambiguity; **declined to manufacture** a sum-type
  finding to fill the file.

  **Headline (G1): co-fire 13 + 12, cross-sibling-against-spec.**
  `GroupMetadata.from_dict` lacks the v3 `must_understand` extra-fields handling
  that its sibling `ArrayV3Metadata.from_dict` has, so a spec-legal v3 group
  carrying a `must_understand:false` extension **crashes** (`TypeError`). Leverage
  from the downstream trace: external blast radius (any v3 group with an extension,
  written by *any* implementation, is unopenable here) atop a violated spec MUST,
  and it is **invisible reviewing either class alone**. Confirmed empirically
  (3-line repro → `TypeError`) and against upstream (same SHA). **Drove (into the
  work):** the finding + repro + fix (share the allowed-extra-fields logic across
  Array/Group metadata). **Affirmed:** dtype sum-types + boundary TypeGuards
  (1/2/4); `Array` as a pure sync shell over the async core (6); the error/warning
  taxonomy (2/12); and in PR #3885 the `chunk_utils` shared per-chunk compute core
  (5/6 done well: read/write *twins* parameterized by `decode`/`encode`
  callables, so sync/async can't drift), which moved plumb's yield *inward* to two
  seams (Finding A: `chunk_utils` leaf lazy-imports UP into the pipeline, 8;
  Finding B: the batch orchestrator branches `isinstance(pipeline, Fused…)` instead
  of taking an injected strategy the way its own per-chunk layer does: 8/9/3).

  **New signals for the tightening pass:**
  (1) **First third-party / brownfield-at-scale run: "judge against the ideal" is
  load-bearing here in a way greenfield can't exercise.** On greenfield the
  incumbent is usually absent; here the incumbent pattern often *is* the fault, and
  a self-flagging TODO is *corroboration*, not a reason to defer. Candidate:
  sanction external/brownfield audit explicitly in scope.
  (2) **A new co-fire shape: 13 × 12 across *sibling types*.** Prior 13 fired
  within one artifact (a decoder with no encoder; an asymmetric comparison). G1 is
  13 across two independently-written siblings diffed against a shared external
  authority (12). The reusable move: *when two types implement the same external
  rule, diff them against the rule, not just against each other*: the asymmetry is
  invisible per-class. Candidate 12↔13 cross-flag.
  (3) **Sounding 12 must bind the review's OWN substrate: pin the revision under
  review.** The run's real process failure: I asserted findings, then made a
  *wrong* hedge ("may not be upstream") because I had not pinned the exact
  branch/SHA. "Fork vs upstream" changes a finding's blast radius completely (G1 as
  a fork-only nit vs an upstream spec bug). Candidate Working-note: *a review
  finding is incomplete without the exact source revision it is against*, extend
  12's "cite the source, never assert from memory" from the spec to the **code
  under review**. Strongest actionable skill gap this audit produced.
  (4) **Check the tracker before ranking a finding "dead" / low-leverage.** A
  code-only scan flagged `ChunkTransform` as stranded/deletable; the issue tracker
  (#3720 roadmap, an 8-PR plan by a core maintainer) showed it is live, championed
  *foundation* awaiting its consumer PR: the "delete it" call was exactly
  backwards. Extends the "measure leverage by tracing to the consumer" Working note:
  on a codebase mid-migration the consumer may be a **future** one, visible only in
  the tracker. Leverage is a function of *trajectory*, not just current structure.
  (5) **"Contained" ≠ "right shape": a containment affirmation (6/8) can
  rubber-stamp a design whose *existence* is the question.** A first-pass verdict
  ("the sync bridge is a well-contained imperative shell") affirmed *local*
  containment while the real question was "should the sync path traverse the event
  loop at all": the user's push, then a microbenchmark (24.6× / ~171µs pure
  overhead), reframed it; then 12-verify (the maintainer's own PR had measured the
  same thing) reframed *again* from "critique" to "correct problem, already
  championed." Candidate nuance on 6: distinguish "the effect is contained" (local,
  affirmable) from "should this effect be on this path at all" (architectural): a
  clean containment verdict is not a clean architecture verdict.

  **Pending.** Whole audit delivered in chat only (no report file/artifact); the
  upstream issue/PR for G1 not yet filed. Provenance rider for any future pass:
  main-branch findings are @ `13279cac`; the #3885/#4049 verdicts (Finding A/B line
  numbers) are against PR-head branches and will drift.

- **2026-07-12: covjson-msgspec #74 value-screen + #18 benchmark continuation**
  (a full working session under **ponytail mode**, plumb *never invoked*: the
  log's first entry where soundings fired **organically, on live design
  decisions**, not in a `/plumb` run. Continues the 2026-07-10 #18 artifact entry.)

  *Design-decision 1: reject the `Raw` alternative (2 + 6 + 7).* User proposed
  typing `NdArray.values` as `msgspec.Raw` + deferred narrow-decode to push the
  value-type check to C. Works mechanically, wrong shape: a narrow typed-decode
  **raises** where `validate()` is an errors-as-values issue stream (2, and 6's
  "raise confined to the edge"), stopping at the first bad element: defeats
  validate's "report every mismatch with a pointer" contract *and* #74's own
  "identical Issue output" acceptance criterion; and it drags strictness **into
  decode**, breaking permissive/byte-faithful load (7, ADR-0002). Leverage from
  the downstream trace (the contract + the acceptance test), not the mechanism.
  **Affirmed the actual design:** the `msgspec.convert` screen as a fast *path*
  with the per-element scan as fallback keeps the issue stream identical, earning
  the C-speed win without touching the contract.

  *Design-decision 2: `values_as()` shape (4 + 6, + 5/7).* "Does the screen give
  typed accessors for free?" The same convert primitive yields the narrowed tuple,
  so a `values_as(dtype)` projection is ~free, **but** the narrowing must come
  from a caller type via `@overload`, else the return is a useless 3-way union (4);
  it raises, distinct from validate's stream (6/2); faithful union stays stored,
  precision is an opt-in *view* (5/7 = the "typed projection over a faithful core"
  tenet, ADR-0004). Filed #89.

  *Benchmark artifact: circularity (5 + 6).* `run.py` hard-coded conclusions about
  its own output ("grid-large stays slower"): a one-source/circular smell specific
  to *generated* artifacts: the doc argues against its own numbers the moment they
  change. Drove the template/data split (pure data-gen → `results.json`; authored
  prose in `results.template.md`; number-dependent interpretation in README, not the
  generator) + a compliance-parity layer. Also **5 + 9**: split README (methodology)
  from results.md (reading), one canonical home per audience (echoes the #21 IA entry).

  **New signals for the tightening pass:**
  (1) **Plumb fires organically, on a design *decision*, no invocation, under a
  competing mode.** Two instances (Raw-reject, values_as-shape) from latent triggers
  ("would that let us…?", "…for free?"). The structural lens self-selected over
  ponytail/code-review: confirmed from outside, user never named plumb. Candidate:
  recognize "would X work / does this give us Y for free / better ergonomics for Z"
  as design-review triggers.
  (2) **A project's locked tenets ARE soundings instantiated, and one tenet decides
  multiple proposals.** "Faithful core, precision as opt-in projection" (4/5/6/7) was
  load-bearing in *both* the Raw-reject and the values_as-shape. When a repo has
  written its tenets down (ADR-0002/0004, tenets.md), plumb's job is largely "check
  this proposal against them," and their leverage is that a violation defeats a
  *documented* contract: maximally citeable (12-adjacent).
  (3) **Circularity as a generated-artifact (5) smell:** a generator asserting
  conclusions about its own output. Fix = separate deterministic data-gen from
  authored interpretation. Extends the 2026-07-10 #18 signal 5 ("render from one
  structure so they can't drift") one level up: single-source the *claims*, not just
  the data, and keep them out of the generator.
  (4) **Same-artifact re-touch across sessions:** the #18 benchmark came back and was
  driven much harder. A logged artifact isn't "done"; a later session can raise its bar.

- **2026-07-12: covjson-msgspec #92 JSON-Pointer deferral (two `/plumb` passes:
  plan, then diff: the first entry where the "run at both altitudes" working note
  is exercised end to end on one feature)**

  Context: `validate()` built a JSON Pointer string at every node of its tree walk
  (threaded a pre-joined `path: str` down through every check), when a pointer is
  only needed at `Issue` emit: profiled at ~44% of a conformant call. The fix
  defers materialization: thread a component tuple, join only at emit.

  *Plan pass (5 + 10, with 7-in-docs).* Headline: the proposed root representation
  `("",)` (an empty-string first element so `"/".join` reproduces the leading
  slash) **splits the RFC 6901 format between `_ptr` and a root-seed convention
  every caller and doctest must know**: the leading slash lives in the sentinel,
  the separators in `_ptr`. One-source-of-truth move: root `()`, and `_ptr` owns
  the whole format (`"".join(f"/{esc(t)}"…)`). The trace that set leverage: the
  sentinel was chosen to preserve "byte-identical doctest output," but the only
  outputs that differ between the two models are ~25 `#/…` doctests illustrating a
  shape real `validate()` (seeded `""` → `/…`) **never emits**: Model A was
  protecting a *fiction* (7 applied to examples, not the data model). Also
  clarified, off-sounding, that deferral **subsumes** the micro-opt on the hot
  path (post-defer `_ptr` runs only at emit), so they're one issue at two ambition
  levels, not alternatives. User folded Model B in before approving.

  *Diff pass (affirm 5/10; new 1; park 5).* The plan fix landed: `_ptr` owns the
  format, verified against the built hunks. The **new** finding was a bonus the
  plan pass didn't claim: choosing `()` over `("",)` didn't just centralize the
  format (5), it **retired the one place an empty-string token was mandatory**, so
  a mid-path empty reference token (`(*path, "", …)` → a stray `//`) is now
  **unrepresentable by construction (1)**: a *higher* sounding than the plan
  pass's headline, visible only once built. Parked (5): `(*path, "coverages", i)`
  is computed twice, 3 lines apart, in `_validate_collection`, but it can't drift
  (identical literal tuple-builds, not a derived decision) and the "fix" (bind a
  `member_path` local) fights the language, since it lives inside a
  `chain(…) for … in enumerate(…)` genexpr that can't bind a local without
  unrolling into something clunkier; the fix is uglier than the smell. **Verdict:
  Plumb is true.**

  **Drove:** the entire implementation followed the plan-pass fix (root `()`,
  `_ptr`-owns-format, `_escape` leaf). Byte-identical real output (differential
  across 99 corpus files), `validate()` 2.0×, `validate(check_values)` 1.6×, the
  temporal `coverage-collection` `validate(values)` rung flipped 0.8× loss → 1.3×
  win. **Affirmed:** the deferral itself as functional-core (6), compute
  components inward, perform the join at the edge. Merged as PR #93.

  **New signals for the tightening pass:**
  (1) **Two-altitude run, novel shape: the diff pass's headline was a *higher*
  sounding than the plan pass's, and it was a bonus the plan fix produced without
  claiming.** Plan headline = 5/10 (where the format-truth lives); diff headline =
  1 (the chosen representation *also* made an illegal state unrepresentable). This
  is the cleanest instance yet of the "both altitudes catch different flaws" note,
  and refines it: the diff pass isn't only "did the fix land + what did writing it
  expose": it can find that a plan-pass fix has a *structural dividend* at a
  sounding the plan never reasoned about. Candidate Working-note: on the diff pass,
  re-rank the plan fix against *all* soundings, not just the one that motivated it.
  (2) **The `("",)`-style sentinel is a recurring anti-pattern that fails 5 *and*
  1 at once, and one representation choice (`()`) fixes both.** A magic in-band
  root value both splits the format rule (5) and keeps a meaningless token
  (`""`) representable mid-sequence (1). Candidate: name "in-band sentinel for an
  empty/root case" as a co-fire 5×1 smell, with "make root the genuinely-empty
  container + let the operation own the boundary syntax" as the standard move.
  (3) **Faithfulness (7) has a surface plumb hadn't logged: examples/doctests, not
  the stored model.** The `#/…` doctests reproduced a pointer shape the code never
  emits; a data-model fix (root `()`) forced correcting them to `/…`. Candidate:
  extend 7's reach explicitly to "a runnable example reproduces *real* output":
  an unfaithful example is a faithfulness defect even when the model is faithful.
  (4) **A park whose fix fights the language is a clean park.** The duplicated
  `(*path, "coverages", i)`: DRY says extract, but a Python genexpr can't bind a
  local, so the extraction costs a clean comprehension for a no-drift, no-value
  win. Sharpens the note-and-park test: weigh the fix's *own* structural cost, not
  just risk: a fix that trades a good shape for a DRY nit is worse than the nit.

- **2026-07-13: covjson-msgspec #94 temporal `resolve()` dispatch** (two `/plumb`
  passes, plan then diff; a perf-track continuation after #74/#92, and the first
  entry where a plan-pass 5 finding's fix is to build *less*).

  Context: profiling `validate()` after #74 (value screen) and #92 (`_ptr`
  deferral) landed surfaced `resolve()` (temporal.py) as the dominant temporal
  cost. The datetime form, the common case, sat *last* in an ordered five-pattern
  chain, so every value ran 5 regex `fullmatch`es before matching. A companion
  micro-opt swaps `\d` for `[0-9]` and drops `re.ASCII` (measured ~7-9% on the
  datetime `fullmatch`).

  *Plan pass (headline 5 + 15; affirm 16; contingent 4).* The plan proposed a
  full sign/`T`/length dispatch (branch on `+/-`, then `"T"`, then `len ==
  4/7/10`), routing each form to one regex. Headline **5**: the dispatch's length
  literals `4`/`7`/`10` restate the digit-count signature the compiled patterns
  already own (`_YEAR = [0-9]{4}`, etc.), a second home for each form's shape; the
  plan's "disjoint signatures" argument proved the two homes *consistent* without
  noticing they were *two*. The interesting part of the trace: I first leaned
  "over-built," then tempered it by tracing the reduced-form win more carefully.
  The datetime form (last in the chain, 5→1) is the whole measured gain, but
  `date→1` (from 4) and `month→1` (from 3) are *real* for date-only / month-only
  **bulk** axes, an unshown-but-plausible workload. So the finding landed not as
  "it's wrong" but as a graded trade: the length branches buy a workload-gated win
  at the cost of three pattern-coupled literals, so take the one unambiguous
  high-value discriminator now and defer the rest. **Drove the design:** reshape
  to a single `"T" in value` fast-path guard (one *semantic* discriminator, "has a
  time component," not a restated digit count), leaving the reduced chain
  untouched with its dead `_DATETIME` arm removed; **defer the reduced-form length
  dispatch behind a measurement** (co-fire **15**, two-way door) until a
  date/month bulk workload is shown. **16** fired affirmingly: I probed the
  disjoint-signature claim with the *legal* inputs that would break it (a Unicode
  minus `−` U+2212, a space separator, a lowercase `t`), and it held, because
  `[+-]` and the literal `T` are ASCII/uppercase-only, so each still routes to
  `Malformed` identically. **4** (contingent): the plan's `_year_result` helper
  was typed `TemporalResult` yet never returns `Malformed` (only `Moment |
  Unrepresentable`); moot once the guard shape dropped the helper. The
  `[0-9]`/drop-`re.ASCII` swap is **Plumb-is-true and slightly improves 5**:
  retiring the flag moves the ASCII intent *into* the pattern rather than
  splitting it between pattern and flag (a private, two-way-door representation
  change, 15).

  *Diff pass (verdict: Plumb is true).* The implementation is faithful to the
  plumbed plan: the `"T"` guard is the sole discriminator, no `len == 4/7/10`
  crept back, the reduced chain is behavior-identical, and a 20,128-string
  equivalence fuzz confirms byte-identical output. One **4**-legibility **park**:
  the year branch's user-requested walrus (`1 <= (year := int(value)) <= 9999`)
  binds `year` on the condition line but *uses* it one line above in the ternary's
  then-arm, reading use-before-definition (correct at runtime, since the condition
  evaluates first). Parked because it was in the **approved plan** (the user asked
  for walrus where sensible) and is idiomatic: a deliberate wash, the one spot
  where the walrus is neutral rather than a win, named so it stays a conscious
  call. Routed to code-review by name: a pre-existing year-truthiness vs
  date-`is not None` inconsistency the diff didn't introduce.

  **Drove:** the whole implementation followed the plan-pass reshape (guard, not
  full dispatch). Byte-identical output; the temporal `validate(values)+datetime`
  rungs dropped 6-11% (resolve micro-bench 2.88 → 1.42 us/value), non-temporal
  cells flat. Committed; PR #96.

  **New signals for the tightening pass:**
  (1) **A one-source-of-truth (5) finding whose fix is to build *less*, co-firing
  with reversibility (15).** Nearly every prior 5 headline drove *extraction* (add
  a shared home: `_ROOT_TYPES = get_args`, lift `coordinate_systems`,
  render-from-one-structure). Here 5 fired against a duplication a plan was *about
  to introduce*, and the fix was subtractive: don't create the second home, take
  the one semantic discriminator, defer the rest. Candidate Working-note: 5
  applies to duplication a plan is about to add, not only existing drift, and its
  move can be "build the smaller shape" rather than a dedup; when the duplicated
  half buys only a workload-gated win, 5 co-fires with 15 (defer it), and the
  leverage line is "don't pay a permanent structural cost for an unproven win."
  (2) **A leverage estimate that *tempered* under tracing, not sharpened.** The
  first read ("full dispatch is over-built") softened once I traced the
  reduced-form win concretely (date 4→1 is genuine for date-only bulk). Most log
  entries show the trace *promoting* a nit to a headline; this one shows it
  *demoting* a headline to a conscious trade. The inverse of the usual note:
  tracing to the consumer can reveal the flagged thing is *more* defensible than
  the first read, and the honest output is then a graded trade ("decide
  consciously; defer"), not a verdict.
  (3) **Third confirmatory-diff instance (after #69, #44 commit 1): a thorough
  plan-pass makes the diff-pass "Plumb is true."** Contrast #92, whose diff-pass
  found a *higher* bonus sounding. Emerging pattern: when the plan-pass reshape is
  a *removal* (build less), the diff-pass tends confirmatory, since there is less
  new structure to grow a dividend or a drift; when it is an *addition* (a new
  representation, like #92's `()` root), the diff-pass can find a structural
  dividend. Worth watching whether "subtractive plan fix → confirmatory diff"
  holds.
  (4) **A user-accepted style instruction can mint a park the diff-pass should
  name, not swallow.** The "walrus where sensible" request produced one
  inverted-read spot; the diff-pass neither manufactured a fix nor passed
  silently: it parked it, with "it was in the approved plan" as the park
  rationale. Candidate: a stylistic choice ratified during planning is a
  legitimate park subject at diff altitude, and its provenance (approved-in-plan,
  user-requested) is itself the cost-vs-risk line.

- **2026-07-13: covjson-msgspec #90 resolve-each-temporal-axis-once** (diff
  altitude only; the plan was a parked, pre-designed plan from a prior session,
  not re-plumbed this session, so no both-altitudes pair). **Headline: a plumb
  MISS, caught by a later code-review.**

  Context: `validate(check_values=True)` resolved every temporal string twice per
  domain; the fix threads a once-resolved map to both value-scans and factors the
  monotonic policy into a single `_default_break`.

  *Diff pass (verdict at the time: "Plumb is true").* Affirmed 5 (`_default_break`
  is the single policy home the plan set out to build), 6 (thread resolved *data*,
  not a memoized callable: functional core), 3 (totality via the exhaustive
  `_ordering_kind`), 16 (breaking edge: the `coord in domain.axes` short-circuit
  guard, the `results is None` inline-resolve fallback), 7 (raw strings stay on
  the model). Noted a bonus 5/efficiency dividend (the change collapses two
  per-domain `referencing` scans into one) and a dropped-unused-`domain`-param
  cleanup. Byte-identical output verified over 44 corpus files + a mixed
  collection.

  **The miss (the signal).** A subsequent code-review (reuse angle, xhigh) found a
  **5** the plumb diff pass did not: `_resolved_temporal_axes` re-implemented the
  "standard-calendar temporal system" predicate (`isinstance(system, TemporalRS)
  and is_standard_calendar(system)`) that `_ordering_kind` already owns, a rule
  with a fresh second home, exactly plumb's 5 smell ("a rule with several homes
  that can drift"). The fix is plumb's 5 move verbatim: `_ordering_kind(system) ==
  "temporal"`. Failure it guards: add a new orderable temporal system to
  `_ordering_kind` and `_resolved_temporal_axes` silently stops pre-resolving it,
  losing the dedup: a silent perf drift no test catches. Why plumb missed it: the
  diff pass anchored on "did the plan's 5 fix LAND?" (yes, `_default_break` is the
  single home) and did not independently sweep the NEW code for FRESH 5 debt the
  implementation introduced.

  **New signals for the tightening pass:**
  (1) **A diff pass can MISS structural debt, not only find dividends: the inverse
  of #92's signal.** #92's diff pass found a *higher* sounding as a bonus
  dividend; #90's diff pass MISSED a co-located instance of the SAME sounding it
  was affirming. Refines the "re-rank the plan fix against all soundings" note:
  the diff pass must sweep the new code for fresh violations *per sounding*, not
  stop at "the headline fix is in." Candidate Working-note: AFFIRMING a sounding
  landed is the cue to hunt that same sounding's OTHER instances in the diff, not
  to close it out. "The 5 fix landed" and "the diff introduces a new 5" are
  independent.
  (2) **"Plumb is true" from a diff pass is not self-certifying: a parallel
  code-review reuse angle found a 5 plumb owns.** 5 is plumb's turf, yet
  code-review's *reuse* angle covers the same ground and here caught what plumb
  missed (redundant coverage that paid off). Sharpen 5's smell list to name the
  shape missed: **a predicate / classifier re-implemented inline in a new helper
  instead of calling the existing one** (not just "the same constant in three
  files"). The tell: a new `isinstance(...) and foo(...)` chain duplicating an
  existing total classifier.
  (3) **Diff-only (no plan pass) correlates with the miss.** #90's parked plan was
  not re-plumbed this session, so there was no plan-altitude pass to catch the
  predicate choice before code. Weak evidence, but consistent with "the two
  altitudes catch different things": skipping the plan pass removed one of the two
  nets.

  **Skill-partition note (clean).** Ponytail-review and code-review both flagged
  the `_temporal_keys` single-caller wrapper (a simplification); the plumb diff
  pass correctly did NOT, since that is a granularity / ponytail concern, not a
  modeling one, so plumb stayed in its lane there. The miss was specifically a 5,
  which plumb DOES own: the partition held everywhere except the one 5 plumb
  should have caught.

- **2026-07-13: covjson-msgspec benchmarking (#97 / #99), not a review run; one
  method signal.** No review-mode run this session (benchmark-cell instrumentation,
  profiling, and issue drafting; no design review). Signal worth keeping: **#99**
  (native-parse `resolve()`'s datetime form via msgspec's C decoder) pre-registers
  a **differential test locking msgspec's accepted-form space to the ADR-0008
  contract** as an explicit *acceptance criterion*: msgspec accepts a naive
  datetime and a lowercase `z` that our spec form rejects, so borrowing its parser
  silently widens what we accept unless pinned. That is **sounding 16 (hunt the
  breaking edge) / the differential-twin method**: the same method behind this
  log's first headline (2026-07-07 year-0000 mislabel, numbered "15" pre-renumber)
: now applied **prospectively, written into the issue before code exists**.
  Extends the #14-plan signal ("plumb-on-a-plan caught a flaw before code"): there
  plumb-as-reviewer caught it; here the method is baked into how the issue is
  *specified*, not a review finding. **Bears on the tightening pass:** consider
  naming an explicit move: *when a plan / issue borrows an external primitive,
  pre-register the breaking-edge (a differential test pinning the borrowed
  contract) as an AC*: i.e., sounding 16 as a design-time output, not only a
  review-time finding. **Secondary (not novel):** the #74 rescope reconfirmed
  entry-1's "trace to the real source before pronouncing": a glib "close it" was
  corrected only by reading the two distinct scans (value-vs-`dataType`, done in C
  by #91, vs the still-pure-Python monotonic walk).

- **2026-07-13: titiler-covjson #41 sub-pixel-thin bbox reject** (two `/plumb`
  passes, plan + diff, both read "true"; a later `/code-review` caught a
  mainstream ship-blocker both affirmed past: the log's first *both-altitudes*
  plumb miss, and a second same-day plumb-miss-caught-by-code-review after #90).

  Context: `/bbox` rejected a box thinner than half a pixel on the same-CRS path
  but silently served it as a degenerate 1-px strip when the read reprojects
  (`get_vrt_transform` floors the window to a 1-px minimum). Fix: recover the
  pre-floor size and reject on both paths: the recovery called
  `calculate_default_transform` with the **unclamped** dataset bounds.

  *Plan pass (5 headline).* Flagged the reject and the sizing deriving the
  reprojected resolution from **two computations that can diverge**
  (`calculate_default_transform` vs `get_vrt_transform`, which clamps
  WGS84→WebMercator to ±85.06° first). "Resolved" it with a gate (recover only
  when an axis floored to 1) and **parked the residual as "bounded,
  safe-direction, confined to floored-to-1 boxes at extreme latitude."**

  *Diff pass (affirm 5/6; new 16).* Affirmed the shape; 16 fired and found a real
  test-gap (the serve side of the discrimination boundary), but the *convenient*
  edge, not the load-bearing one. Verdict: essentially "Plumb is true."

  *The miss (independent code-review correctness finder, single vote).* The
  divergence is **not** latitude-bounded. `calculate_default_transform` returns a
  **dataset-wide** resolution; for a global WGS84 raster it is ~8× coarser than
  the clamped resolution `get_vrt_transform` actually uses, and that one wrong
  number is applied to **every** box, so an ordinary narrow **equatorial** read
  of any global dataset in WebMercator gets a false 400. Confirmed end to end
  (0.25° global dataset, 40 km equatorial box → 400 where `part` serves 1×56).
  Refixed to measure on the **source pixel grid** (uniform at every latitude),
  which is what "half a **source** pixel" meant all along.

  **New signals for the tightening pass:**
  (1) **5 × 16 co-fire: 16 is how you *verify* a 5-divergence, and skipping
  its *execution* is the false-negative.** When 5 flags a value derived two ways
  that can diverge, the rank comes from **constructing the input that maximizes
  the divergence and running it.** I *named* the clamp assumption in both passes
  and argued it "bounded/negligible": that is naming the edge, not hunting it. A
  parked "bounded / safe-direction" verdict on a 5-divergence is itself the
  trigger to build the maximizing input. Candidate Working-note: a
  "bounded/negligible" park is un-earned until that input has been run.
  (2) **Trace what a value *is*, not just where it flows.** The consumer-trace on
  5 stopped at "where it's used" (the guard) → "floored-to-1 boxes at extreme
  latitude." The real trace was into what the value *denotes*: a **dataset-wide
  average** posing as a **local** resolution: that category error is the whole
  bug, and re-ranks the finding from park to load-bearing. Extends "measure
  leverage by tracing to the consumer" with *what quantity the value represents*.
  (3) **16 can fire, find *an* edge, and still miss the *load-bearing* edge.**
  The diff pass caught the discrimination-boundary test-gap (a real add) but not
  the global-dataset edge that attacks the design's stated assumption. Prefer the
  edge that breaks the assumption the design *rests on* over an adjacent untested
  branch: the tell is an assumption written into a comment ("acceptable for a
  degenerate-input guard"), a standing 16 target until an input has tried it.
  (4) **Self-authored design defeats *reasoned* soundings; only a *run* survives
  confirmation bias.** Two plumb passes + a separate design stress-test all
  rationalized the same false "clamp is negligible" claim because the reviewer
  authored it; one adversarial finder that *built the global dataset* refuted it.
  When the reviewer is the author/champion, 16's "construct and run" is
  mandatory, not optional. Sharpens the zarr-audit "'contained' ≠ 'right shape'"
  signal: there the affirmation was local containment, here "the divergence is
  bounded," and in both only an *execution* refuted the reasoned affirmation.

  **Pairs with #90 (same day): two plumb-miss-caught-by-code-review entries,
  different mechanisms.** #90 missed a *fresh* 5 the diff introduced (it did not
  sweep the new code per-sounding); this missed a *pre-existing* 16 that both
  altitudes *named* and neither *ran*. Synthesis: a pass closes a sounding by
  **argument**: "the fix landed" (#90), "the edge is bounded" (this), when the
  real verification is an **action**: sweep the new code (#90), or construct and run
  the breaking input (this). "Affirmed" is not "closed."

  **Boundary note (scope, clean).** The false-reject *is* a correctness bug,
  which plumb defers to code-review, so this is not "plumb should have owned the
  fix." The narrower signal: 5 correctly named the exact seam and 16 was the
  right sounding to rank it, but 16 was applied by *argument* instead of
  *execution*. The gap is depth-of-verification on a co-fire plumb already surfaced,
  not a missing sounding.

- **2026-07-13 (later): covjson-msgspec #99: plumb on the plan, then the run that
  verified it.** Extends the same-day "#97/#99 method signal" entry (which predated
  the review). **Headline: the positive instance of the #90 / titiler-#41 lesson,
  16 verified by *execution*, not argument.** Those two logged a 16 *named but not
  run* (a miss); here the plan-review's 16 findings were **constructed and run**, and
  execution immediately caught what reasoning had only flagged.

  **Plan altitude (review on the plan): fired 5 (headline), 16, 4.**
  - **5: the spec tz rule gets a second home.** `_has_spec_timezone`'s positional
    check (`value[-6] in "+-" and value[-3] == ":"`) re-encodes the `_DATETIME` regex
    tail (`(?:Z|[+-][0-9]{2}:[0-9]{2})`). Trace: a later edit to the offset grammar
    touches `_DATETIME` (fallback + oracle) but not the guard; the fast path silently
    diverges. **Why not the obvious fix:** single-sourcing via a hot-path
    `_SPEC_TZ.search` puts a regex back on the path #99 exists to remove, ~halving the
    win. Proportional (12) resolution: keep the duplication but make it *deliberate and
    enforced* (a comment binding the guard to `_DATETIME`'s tail; the fuzz differential
    as the CI-enforced sync). **New 5-Move signal (tightening pass):** under a perf
    constraint, 5 resolves to "deliberate duplication + an enforced differential test,"
    not the reflexive "extract to one home": single-sourcing is wrong when the single
    source taxes the hot path.
  - **16: the fuzz differential only bites on msgspec-*accepted* inputs** (rejects
    fall back and equal the oracle by construction; a junk generator passes vacuously).
    Drove: bias the generator to valid skeletons across the whole tz-designator axis,
    and assert a `Moment` floor.
  - **4: `_resolve_datetime_strict` implies the fast path is looser** (both enforce
    the same form; they differ in mechanism). Renamed `_resolve_datetime_form`.
  - **Affirmed 12** (keep-strict grounded by *fetching* CoverageJSON §5.2 verbatim, not
    memory: it writes `+|-HH:MM`, colon included, so `+0500` → Malformed is faithful;
    SHOULD → warning); **2 / 7** (union + raw-string faithfulness untouched; a speedup
    behind a behavior-preserving oracle).

  **Run altitude: 16 verified by execution paid off twice (why this entry matters).**
  - **The fuzz-vacuity finding was prophetic.** Building the generator, the differential
    *immediately* caught a real generator bug: a non-`T` junk string (`"0339"`) reached
    the oracle, which only classifies `T`-strings. The abstract plan-finding became a
    caught bug within minutes, because the test was *run*, not reasoned about.
  - **The breaking edge surfaced a genuine behavior divergence.** A parity spot-check
    (differential twins, the 16 method) found msgspec *rounds* a sub-microsecond
    fractional second where `fromisoformat` *truncated*: a real change the plan's "no
    behavior change" claim had missed. Found by running twins; resolved proportionally
    (accept + document + pin) and surfaced to the user.
  - **A quantitative claim, unverified until run (12 extended to a measurement source).**
    The plan asserted "~3-4x"; the micro-bench corrected it to ~1.5x (it compared *raw*
    `convert` to *wrapped* `resolve`). 12's "verify the claim against its source" holds
    for a *number* too.

  **Synthesis with #90 / #41.** Those: 16 *affirmed by argument* → miss. This: 16
  *verified by execution* → catch. Same-day confirmation that "'Affirmed' is not
  'closed'; verifying is an action": stated there from misses, shown here from the
  win when the action was taken. Reviewer was again the author (self-authored plan,
  self-run review), so it also confirms #41's "only a run survives confirmation bias":
  the reasoned review affirmed the fuzz/guard; the *execution* caught the holes.

- **2026-07-14: covjson-msgspec #62: plumb reframed an ADR's *argument*, and the
  run falsified a subagent's code-read.** Plumb-on-plan then implementation, same
  shape as the #99 entry above, but two new signals. Issue #62 ("route the export
  bridges' temporal classification through `resolve` for one classifier of
  record") was settled as decide-not-refactor, recorded in ADR-0015.

  **Plan altitude: fired 5 (headline, *inverted*), 3/16, 12.**
  - **5: the headline was the ADR's argument structure, not code.** The plan
    concluded "don't route," arguing it as "we *declined* to consolidate" (three
    costs: calendar-blindness, naive→`Malformed` output change, vectorization).
    5 fired not as "duplication exists, extract it" but as its inverse: the three
    parsers (`resolve`, `maybe_datetime`, `_parse_times`) have different
    **codomains** (`Moment|Unrepresentable|Malformed` vs `DatetimeIndex|strings`
    vs `datetime64|cftime`): there is *nothing* to unify; the "triplication" is
    surface similarity ("string in, time out"). Leverage came from the deliverable
    being an **ADR**: "we chose not to consolidate (cost)" is re-litigable ("but
    consistency!"); "these are different functions (structural fact)" closes it,
    and demotes the three costs to *consequences* of the codomain mismatch. **New
    5 signal (tightening pass):** the "apparent duplication" family now has THREE
    resolutions: (i) real dup → extract to one home; (ii) real dup taxing a hot
    path → deliberate dup + enforced differential test (the #99 entry, same repo,
    one day earlier); (iii) **not dup, different codomains → don't unify, and make
    the design doc argue from the codomain root, not a cost tradeoff.** Plumb run
    on the *argument*, not just the code.
  - **3/16: the decision was enforced only in prose** (ADR + a code comment). A
    deliberate divergence (the bridges parse a naive no-`Z` time that `resolve`
    rejects) with no test is a "hoped-for edit." Move: promote a
    divergence-pinning test from "optional" to *required* (a change that makes a
    bridge reject naive input must trip it). **This finding built the instrument
    the run then used** (below): the plan-finding and the run-catch are causally
    linked.
  - **12: "confined to non-spec input" asserted from memory.** Gated the ADR
    claim on *fetching* CoverageJSON §5.2 (same discipline as #99). The fetch
    (datetime form is `Z` **or** `±HH:MM`) both made the claim faithful *and*
    **verified a suspected finding with NO finding**: `_has_spec_timezone`
    accepting offsets is spec-*correct*, not over-lenient. **New 12 signal: verify
    can close a suspected finding, not only sharpen a real one.**

  **Run altitude: 16 by execution, third instance, *new provenance*.**
  - **A subagent's code-read was falsified by running the promoted test.** An
    Explore agent, reading `with suppress(ValueError, OverflowError):
    np.array(..., "datetime64[ns]")`, *asserted* "out-of-range → raises → cftime
    fallback." Running the 3/16-promoted test showed numpy int64-overflow-**wraps**
    instead of raising (`2300-01-15` → `1715-06-27`, numpy#9956): the suppress
    catches nothing, the fallback is dead for standard-calendar out-of-range
    dates, and the bridge silently corrupts them. Filed as its own issue (#109);
    the ADR consequence was corrected from a reasoned-but-wrong "offset-drop"
    guess to the verified wrap. **Extends the "only a run survives confirmation
    bias" note (#41 / #90 / #99):** the false claim came not from the author's
    reasoning but from an authoritative-sounding **subagent code-trace**. A
    code-reading, however careful, is still reasoning until run.
  - **12 extended to a number, again.** The issue's own framing ("dedup the
    ~287µs `validate`→`to_datetime` double-parse") was falsified by tracing the
    code: `validate` never double-parses; the 287µs is an API-*composition*
    artifact. Verify-the-claim held for a *remembered quantitative premise* too
    (cf. #99's ~3-4x → 1.5x).

  **Synthesis.** #99 logged 5-under-perf → deliberate-dup-plus-test, and
  16-verified-by-execution. #62 adds the two inverses: 5 can resolve to "*not*
  duplication: argue the design doc from the structural root," and
  16-by-execution catches a **subagent's** false code-read, not only the author's
  bias. Reviewer was again the author (self-run), so #41's "only a run survives
  confirmation bias" holds a third time: here against a delegated trace, the most
  authoritative-feeling form of reasoning.

- **2026-07-14: first landing off the consolidated signal ledger (not a review
  run).** Built **[TIGHTENING-SIGNALS.md](TIGHTENING-SIGNALS.md)**, a deduplicated
  harvest of every "New signals for the tightening pass" scattered across this log
  (Section A = land-ready operating rules ranked by leverage; B = combine dossier,
  assembled not executed; F = recommended landing order). Then landed the top of that
  order: the refinements that change *notes*, not the sounding count. **The 19→~10–12
  combine stays deferred** per REFINEMENT.md's "let usage drive, not armchair debate";
  this ledger is its input, not its trigger.
  - **A1: "'Affirmed' is not 'closed'; verifying is an action, not an argument."**
    Sharpened sounding **16**'s Move to demand *construct and run* the breaking input
    ("a 'bounded/negligible' verdict is un-earned until that input has actually run"),
    and added a Working note generalizing it: affirming a sounding *landed* is the cue
    to hunt its *other* instances, not close it out; when the reviewer authored the
    design, running the edge is mandatory (only a run survives confirmation bias: a
    careful code-read, even a subagent's, is still reasoning until run). Drawn from the
    only two misses in this log (#90 swept-nothing, #41 named-not-run) and their
    positive inverses (#99, #62, verified-by-execution): the sharpest signal the
    harvest surfaced, and the one that closes the miss class.
  - **A4: sounding 5 Boundary line.** Added the #77-drafted Boundary ("similar-looking
    idioms encoding *different* decisions are not a 5 violation; pin with a test, don't
    merge"), **generalized off its covjson-specific `UNSET`/`parameters or None` example**
    to keep the skill repo-agnostic (per REFINEMENT.md's "plumb is general, not
    covjson-specific"). The insight is verbatim; only the illustration changed.
  - **E1/E2: doc fixes.** Deleted SKILL.md's stale "one-word swap if you prefer
    `gauges`" line (REFINEMENT.md locks *soundings*, rejects "gauges"). Repointed
    LANDSCAPE.md's rescan-log step off the nonexistent REFINEMENT.md changelog to this
    file / its own `## Changelog`, and corrected its line-4 claim that REFINEMENT.md is
    "append-only history": REFINEMENT.md is rewrite-in-place; *this* log is the
    append-only one.
  - **Deferred (named, not lost):** A2 (both-altitudes sub-cases), A3 (sounding-12
    verify-the-source riders: pin-the-revision, quantitative-claim, verify-can-close),
    A5 (unreachable-invariant → enforcing test), and the #90 smell-shape for 5 (a
    classifier re-implemented inline in a new helper). See TIGHTENING-SIGNALS.md §F.
  - **How this gets validated:** not by a test, a skill is verified by dogfooding.
    Watch the next reviews where 16 fires: does the sharpened Move actually force
    build-and-run instead of a reasoned "bounded"? That is the next log entry, not a
    green check.

- **2026-07-14 (later): covjson-msgspec #89 values_as(): the first post-A1-landing
  run: A1 confirmed, and A1's next frontier exposed by a miss.** Two /plumb passes
  (plan, diff) plus interleaved ponytail- and code-review on one feature (an opt-in
  typed-value projection over NdArray's faithful union). This is the entry the
  2026-07-14 landing asked for ("watch whether the sharpened 16 forces build-and-run").

  *Plan altitude: headline co-fire 2 + 15.* values_as raising `msgspec.ValidationError`
  vs the library's `CovJSONValidationError` is a public one-way door (15); the same
  logical failure (value-vs-dataType) otherwise surfaces as two exception types by
  door (2). Resolved deliberately: keep msgspec.ValidationError (mirrors decode, not
  the validate pass), named in the docstring + pinned by a test. Affirmed 7/14/5/11/13;
  whole-struct narrowing (NdArrayFloat/Int/Str) weighed and rejected as reopening the
  multi-type shape ADR-0004 rejects.

  *Diff altitude: 16 verified by execution paid off (A1 confirmed).* Running
  `values_as(float)` on `10**400` produced `SystemError`, NOT the documented
  ValidationError: a decode-reachable legal input (a bare huge-int JSON literal). A
  reasoned pass would have said "int->float, fine." Drove: an upstream report
  (msgspec#1122) + a guard normalizing OverflowError/SystemError to the documented
  contract, forward-compatible with a fixed msgspec. The over-trigger boundary was
  also *run* (10**308 converts, 10**309 raises), and the A4 #5-Boundary fired and was
  verified by running both idioms (screen keeps `(5,)`, values_as coerces `(5.0,)`:
  different codomains, not merged; 2nd confirmation after #62). Sibling sweep (5/13):
  grepped every coercion site, *ran* validate on the huge int to confirm the screen is
  overflow-safe (keeps int), found to_numpy the one unguarded sibling -> filed #110.

  *The miss (headline signal): A1's construct-and-run did not reach the TEST.* The
  diff-review returned "Plumb is true" and affirmed "correct and tested." But the
  promotion unit test was a FALSE GUARD: `(5, 6.5, None) == (5.0, 6.5, None)` is True
  in Python, so it passes whether or not the int->float promotion (the projection's
  whole point) happens. Plumb ran the code's breaking edges but never ran a mutation
  against the test defending the core behavior. Worse: the *ponytail* pass then
  asserted "test 1 already pins the promotion" to justify DELETING the parity-pin test
: a false coverage-subsumption claim that survived both plumb and ponytail. Only the
  independent /code-review (language-pitfall/test-coverage angle) caught it; the fix's
  own mutation stub ("non-promoted passes new assertion? False") was run only AFTER,
  proving the technique works and was applied one skill too late.

  **New signals for the tightening pass:**
  (1) **A1's "construct and run" extends from the behavior claim to the COVERAGE
  claim.** When plumb affirms "it's tested," that half is itself a claim to verify
  by *mutating the behavior and confirming the test fails*: a false-guard test reads
  fine; only the mutation-run reveals it. Same root as #41 ("only a run survives
  confirmation bias"), one level out: not "is the code right" but "does the test catch
  the code being wrong." Candidate 16/Working-note rider: an "affirmed: tested" verdict
  is un-earned until a regression mutation has been run against the guarding test.
  (2) **A coverage-subsumption deletion argument ("X already covers this, delete Y") is
  a verify-by-running claim.** The ponytail test-deletion leaned on "test 1 pins
  promotion," which was false (numeric equality). Before deleting a test on the grounds
  another subsumes it, run the mutation against the surviving test. Ties the A1 mandate
  to ponytail-review's deletion calls, not only to affirmations.
  (3) **Cross-skill dance exposed the blind spot: plumb affirmed -> ponytail deleted on
  a false premise -> code-review caught.** Test-*validity* is code-review's lane, so the
  lesson is not "plumb should hunt test bugs" but "plumb must not AFFIRM 'tested' (nor
  accept a subsumption to justify deletion) without the mutation-run." When plumb makes
  a coverage claim, it owns verifying it.
  (4) **First post-A1-landing run = A1 validated by dogfooding, as REFINEMENT.md
  demands** ("a skill is verified by dogfooding, not a green check"). 16-by-execution
  caught the SystemError; the A4 Boundary fired and was verified by a run. The single
  gap is scope, not soundness: the mandate hadn't yet been pointed at tests.

- **2026-07-14 (even later): titiler-covjson /area (#56): plumb's affirmed-decision ×
  fixed-guard blind spot, caught by /code-review's construct-and-run.** A plumb workflow
  reviewed the finished /area slice (WKT-polygon zonal reduction → Polygon coverage) and
  drove four fixes: **A** the pre-read cell ceiling measured the *source* grid,
  under-counting a reprojected read, so it now measures the *destination* grid feature()
  produces (5 + 16); **B** extract a shared `_covjson_response` (5); **C** name the
  read/reduce helpers by output shape (4); **D** thread the reduction stat into each
  band's description/unit (1 + 5, the dtype-single-source family). Affirmed and parked:
  permissive geometry (11 + 16: closure/finiteness are the O(1)-local invariants;
  simplicity/containment is heavier and `rasterize` tolerates it) and the
  out-of-bounds/all-nodata → `null` collapse (2/7).

  *The miss (headline).* Fix A closed **one** instance of "the ceiling measures a
  different extent than feature() reads": the reproject stretch (source vs destination
  grid). It left a **sibling** on the *same* guard: `Polygon.bounds` measured only the
  exterior ring (`rings[0]`), while feature() bounds **all** rings via
  `rasterio.features.bounds`. The affirmed permissive-geometry decision *explicitly
  allows* a hole reaching past the exterior, so a 1×1 exterior with a full-extent hole
  slips the tiny exterior past the pre-read guard and feature() allocates the huge
  all-rings extent, tripping only the post-read backstop (allocation already happened =
  the DoS). Two individually-sound plumb outputs: "Fix A: bound the read" and "affirm:
  geometry stays permissive": whose **product** is the bug. Plumb ran neither the
  permissive input through the fixed guard nor a grep of "who else derives the polygon's
  extent." Caught later the same session, only by the xhigh /code-review's build-and-run
  of every candidate: a hole-beyond-exterior polygon allocated a 16×16 = 256-cell grid
  against a 16-cell ceiling (the pre-read guard saw the 1-cell exterior and passed).

  **New signals for the tightening pass:**
  (1) **A1's sibling-sweep must cross AFFIRMED decisions, not only re-scan for clones of
  the fix.** #89's sweep grepped every *coercion* site (syntactic siblings of the
  change). This miss lived at the *intersection* of a fix (5/16, bound the read) and an
  affirmation (11/16, permissive geometry): a semantic sibling the clone-grep can't see.
  Candidate Working-note rider: when a review both *fixes a guard* and *affirms a
  permissive/faithful decision* (7/11), it must **construct and run the affirmed-permissive
  input through the fixed guard**: the affirmation and the fix are co-dependent, and their
  product is where the breaking edge (16) hides.
  (2) **Sounding 5 governs DERIVED EXTENTS, not just constants and formulas.**
  `polygon.bounds` and `featureBounds(geometry)` are two derivations of one quantity:
  the polygon's spatial extent: that *must* agree because one gates a read the other
  performs. The tell plumb had and skipped: `bounds` read `rings[0]` while the geometry
  dict handed feature **all** `rings`. Generalizes #89's "grep every coercion site" to
  "grep every derivation of the load-bearing quantity": here, every place the read
  extent is computed.
  (3) **This is a genuine plumb MISS, not a lane boundary** (contrast #89, where
  test-validity was rightly code-review's lane). Two sources of truth for a
  security-load-bearing extent is a textbook sounding-5 drift; plumb owned it and had the
  exact tool (16's construct-and-run) but never pointed it at the affirmation × fix
  interaction. The whole-stack payoff: the "only a run survives confirmation bias"
  mandate now pays out *across* skills: /code-review's discipline of building every
  candidate is what the self-authored plumb pass most needed and lacked.

- **2026-07-15: titiler-covjson #37 (ADR authoring, plumb not invoked): A1's
  "construct and run" reaches a prose security *claim*.** No `/plumb` run: #37 records
  an already-settled decision (dataset open/read failures stay HTTP `500`, overridable
  per deployment) as ADR-0003 plus a README override recipe. But authoring the ADR
  reproduced the A1 signal in a medium this log hadn't caught it in: a **security claim
  written in prose**.

  *Overclaim, closed by a run.* The ADR asserted a flat property: "`500` never leaks
  existence or authorization", which reads true from the status-code-oracle argument
  alone (a uniform `500` is not a 404-vs-500 existence oracle). Running the system to
  verify the *override recipe* (bad `url` → `500` default, `400` remapped) incidentally
  falsified the *claim*: the real response body renders the raw exception message into
  `detail` (`"…: No such file or directory"`), so existence leaks via the **body**, not
  the status line, and an existing-but-non-raster file (`/etc/hostname`) returned the
  *same* misleading "No such file or directory", so the body signal is itself noise.
  Fix: scope the claim to the status code, add a body caveat. The oracle *argument*
  held; the *unqualified* claim did not, and only the running output showed the gap.

  **New signals for the tightening pass:**
  (1) **A1 / sounding 16 governs a runtime-behavior claim asserted in prose, not only
  code, tests, and plans.** #21 put plumb at doc-*architecture* altitude; this is one
  notch more specific: a doc claiming what the system *does*. The maximizing input for
  such a claim is *running the system and reading its real output* (the HTTP body here,
  plus one adversarial-but-valid input, `/etc/hostname`), never re-reading the argument
  that makes it look true. Candidate: name "a factual/behavioral claim in prose (ADR,
  README, spec)" as an A1 target, verified by "run it and read the output."
  (2) **Positive, self-caught instance (#99 / #62 family), and the verifying run was
  aimed elsewhere.** The run targeted the override recipe; it surfaced the unrelated
  affirmed-claim overclaim as a side effect: "run the thing" pays out past the claim it
  was aimed at. Corroboration that A1 generalizes to a new medium, not a new sounding.

- **2026-07-15: titiler-covjson #57/#65 (roadmap realignment, plumb not invoked): A1/16 reaches a *validation harness*, "a green check you never fed a known-red input is unearned."** No `/plumb` run, the task was reclassifying `/trajectory` (Trajectory domain) as temporal, splitting out MultiPoint, and realigning the backlog. But the load-bearing fact was won by an A1/16 move against inherited *affirmations*, and it exposed a sounding-11 trap in the test harness itself.

  *The affirmation, falsified by a run.* Three inherited artifacts affirmed that a spatial-only sampled line is a valid **Trajectory** with `["x","y"]` composite tuples: `docs/02`'s worked example, the roadmap story, and, decisively, `covjson-pydantic` itself, which *constructs and serializes* a `t`-less Trajectory without complaint (sounding 1: the type leaves the illegal state representable). Taking any of them at their word ships a schema-invalid domain. Constructing the three instances (`t`-less Trajectory, `[t,x,y]` Trajectory, `[x,y]` MultiPoint) and running them through the vendored CoverageJSON schema falsified it: the spec forbids a `t`-less Trajectory (tuples must be `["t","x","y"]`/`["t","x","y","z"]`); a spatial-only path is valid **only** as MultiPoint. Resolution (sounding 7, faithfulness): pick the domain by the data's actual shape, spatial-only → MultiPoint via the EDR Position verb (`/position` + `MULTIPOINT`, #65); time-bearing → Trajectory (#57, temporal): rather than synthesize a fake `t`, the same honesty rule ADR-0001 used to reject a no-op `/cube` `z`.

  *The sounding-11 trap: the check that would "verify" it is asleep.* The invariant lives at three tiers, the pydantic type (doesn't enforce), the named-`"domain"` schema definition, and the full-`Coverage` schema, and is enforced at only **one**. Worse, the test helper's ergonomic default, `assert_schema_valid(model, "domain")`, runs a tier that **silently skips** it: the constraint is a draft-07 `dependencies` keyword, and the stripped `"domain"` wrapper carries no `$schema`, so `jsonschema` selects the Draft2020-12 validator, which ignores `dependencies` and passes the invalid instance. Only `assert_schema_valid(model)` (full `Coverage`, draft-07) actually enforces. A test that *looks* like it validates the domain would have green-lit the exact bug.

  **New signals for the tightening pass:**
  (1) **A1 / sounding 16 governs a *validation harness*, not only fixes, claims, and plans.** The maximizing input for "does this check enforce X?" is a **known-X-violating instance run through the check**, never re-reading the schema/type that makes it look enforced. Extends the A1 thread (#89 fix×affirmation, #37 prose claim) to the verification seam itself: *trust no green check you did not feed a known-red input.* Candidate rider: when a review leans on "we schema-/type-validate it," verify it by feeding the validator one deliberately-invalid instance and confirming it goes red.
  (2) **Sounding 11 has a verification corollary: know which *tier* your check runs at, because a convenience wrapper can silently drop the constraint it appears to test.** Here a JSON Schema draft-version mismatch (draft-07 `dependencies` ignored by Draft2020-12) turned the ergonomic `validate(…, "domain")` path into a no-op for the invariant under test. "Put the check in the right tier" (11) implies "run the *check* at the tier that still carries the constraint."
  (3) **Positive, plumb-not-invoked instance; the falsifying run also drove the design.** As with #37, the construct-and-run aimed at "which domain is valid?" simultaneously killed the inherited affirmation and exposed the harness trap. Corroboration that A1/16 generalizes to a new medium (the validator), not a new sounding.

  *Aside (sounding 5, process altitude):* the same session found the roadmap had drifted because two sources of truth, a narrative `docs/05` and the milestones/ADRs, were never reconciled; the fix was to retire `docs/05` to a single source of truth (milestones + ADRs). A one-source-of-truth instance at doc/process altitude, noted but not novel.

- **2026-07-15: covjson-msgspec #113 (custom reference-system types): a three-altitude sequence (guide → plan → diff), each altitude catching a different class of flaw.** The log's richest altitude-differentiation to date: an interactive guide-mode modeling analysis, a `/plumb` plan-review after the plan and ADR were written, and a `/plumb` diff-review after implementation plus a ponytail cut and an xhigh `/code-review`. (Merged as PR #124.)

  *Guide run (`Skill(plumb)` on the modeling fork, mid-design).* Model reference systems (five known kinds plus an open §7.2 custom `type`) as a permissive grab-bag core or a sum-type-with-catch-all? Headline **1 against a house tenet**, resolved by inverting the usual "prefer unrepresentable." The grab-bag makes illegal states representable (a `GeographicCRS` core carrying `calendar=None`; ~5 legal of 128 field combinations), which sounding 1 flags. But the grab-bag permissive core is the structural *face* of permissive decode (ADR-0002): a sum type decodes strictly (reject, or route to a catch-all), fighting the codebase's cornerstone "a slightly-nonconformant document still loads." Synthesis: **illegal states unrepresentable at the CONSUMPTION boundary (an opt-in `refine()` projecting the core to clean per-kind variants), permissive at the INGEST boundary (the faithful core)**, i.e. parse-don't-validate applied at first *use*, not at decode. The sharpest new nuance on sounding 1 the log has produced. Drove idiom A (permissive core plus `refine()` → `ResolvedReferenceSystem` / `OpaqueRS`), every structural claim verified by a runnable probe (the closed-union `TypeError`; encode of a mixed tagged/untagged union field; the ADR-0012 re-encode behavior), per A1, since the design was self-authored.

  *Plan run (`/plumb` on the written plan and ADR).* Three findings, all different soundings from the guide run. Headline **16**: the typed core admits a breaking edge the plan overclaimed away. `{"type":"uor:X","calendar":123}` *fails to decode* (a custom member colliding with a known field name at an incompatible JSON type), run-confirmed, while the ADR said "custom types load" unqualified. **4**: the projection was named `resolve()`, colliding with two existing verbs (`temporal.resolve`, `resolve_references`), a name meaning three operations; drove the rename to a method `.refine()` (also a locality/17 win). **8 + 5**: the shared required-member predicate that must drive both `refine()`'s gate and `validate()`'s error cannot live as a `referencing` private imported by `validation` (repo convention), forcing a new `_reference_invariants` module as the single home for the interop invariant. All fixed before code.

  *Diff run (`/plumb` on the implementation).* Headline **3 + 12, a proactive A1 coverage instance**: the two new `validate()` errors (`temporal.missing-calendar`, `identifier.missing-target-concept`) were emitted by code but asserted by no test, caught by grepping the test tree (they were imported only to satisfy a `_describe` exhaustive match), not by affirming "tested." Discharged by *running* `validate()` on a malformed domain to confirm the feature works (so it is a coverage gap, not a bug), then adding an interop test pinning the refine↔validate invariant. **4/10**: the exported `ResolvedReferenceSystem` union raises a cryptic msgspec `TypeError` if a user decodes *into* it (it mixes tagged variants with the untagged `OpaqueRS`); parked as loud-and-immediate, later softened by an attribute docstring steering to `ReferenceSystem`. Parked: variant-in-core-field (msgspec skips construction typechecks; mypy-guarded, inherent to every field); empty/miscased `type_` (defensible, §5 is case-sensitive); redundant `refine()` in `to_xarray` (efficiency, O(1)).

  **New signals for the tightening pass:**
  (1) **Three altitudes, three disjoint flaw classes: the strongest altitude-differentiation instance in the log.** Guide caught the modeling shape (permissive core vs sum type); plan caught naming, shared-home, and a breaking edge (4/8/16); diff caught untested new behavior (3/12). Prior entries top out at two altitudes (plan plus diff). Evidence that guide-mode modeling, plan-review, and diff-review are three genuinely different scopes, not two.
  (2) **Sounding 1 reconciled with a permissive-decode house tenet: unrepresentable at CONSUMPTION, permissive at INGEST.** The grab-bag core is not a 1-violation to fix; it is the structural face of ADR-0002 ("a slightly-nonconformant document still loads"), which a sum type fights, and the clean variants live at `refine()` (first use), not at decode. Candidate refinement: sounding 1's "parse-don't-validate at the edge" carries a *layer* choice, where the edge can be first-consumption (a lazy projection over a faithful core), not only decode; naming this reconciles 1 with 7 (faithfulness) and 11 (permissive load) where they appear to conflict. First time the log has had 1 *resolve toward the grab-bag* rather than away from it.
  (3) **A1 coverage-discipline, proactive and positive.** The recent A1 thread (#89/#56/#37/#57/#65) was mostly "an 'affirmed: tested' verdict is unearned until a red-input run." Here the diff-review never affirmed tested; it *checked* (grepped for the test pinning the new behavior), found the gap, ran the behavior to confirm it works, and added the test. Confirms A1 as a standing diff-review move: when a diff adds behavior, grep for the test that pins it; absence is the finding, verified by running the behavior and adding the case.
  (4) **Clean skill partition across four passes (plumb ×2, ponytail, code-review).** ponytail cut a no-value `.custom()` builder (structure plumb had affirmed fine); `/code-review` then owned test-*validity* (a totality test asserting distinctness, not the tag→variant mapping, so a variant swap would pass it) and the finer coverage gaps (`Concept.id`, custom-encode round-trip), plus a behavior narrowing (i18n suppressed on a malformed RS) and a doc overscope. Test-validity stayed code-review's lane (per #89) while plumb's diff-review owned the coarser "new behavior unverified"; the two coverage lenses nested rather than double-covered.

- **2026-07-16: covjson-msgspec, the `Sequence`-vs-`tuple` member question (NOT a review run; logged as an A1 near-miss).** Plumb was never invoked; logged because the session reproduced **A1's failure mode in a direction A1 has not yet recorded**, and because the miss is the author's own.

  *What happened.* A parked perf idea (annotate sequence members `Sequence[T]` rather than `tuple[T, ...]`; msgspec converts a variable-length tuple via a list, so `Sequence` decodes straight to a list) was measured to decide it. The first instrument was a **hand-built struct standing in for `NdArray`**, which reported **1.34x** and was relayed to the user as "~34% of real decode." It was wrong. Patching the **real** member and A/B-ing it in one session (measure, `git checkout --` revert, measure) gave **1.07x**: wrong by ~5x. The idea was then rejected on structure rather than on the number anyway: a `list` member forfeits hashability on precisely the structs that still have it (`NdArray`, `Axis`, `ReferenceSystemConnection`), foreclosing half of the project's `frozendict` endgame, and falsifies the house tenet's "cannot be corrupted by a caller" (`frozen=True` blocks rebinding, not `array.values[0] = 99.0`). Recorded as an ADR-0016 alternative (PR #126).

  *Why this is a near-miss and not a win.* The bad number was not caught by method. It was caught by an **anomaly too glaring to ignore**: the real full-document decode came in *lower* than the isolated struct that was supposedly a component of it, which is impossible and forced a re-measure. Had the proxy erred in the flattering direction (understating rather than overstating), nothing would have contradicted it and the 1.34x would have stood. Luck, not discipline, and the intermediate claim reached the user before the correction did.

  **New signal for the tightening pass:** **A1's un-earned verdict runs in both directions, and the thing that lies can be a *proxy*, not an argument.** Every logged A1 instance argues a concern *away* (`#41` "bounded/negligible", `#90` "the fix landed"). This one argued a concern **in**: a stand-in artifact inflated a payoff and made a dead idea look worth pursuing. Same failure mode, opposite sign, which sharpens what A1 is actually about. The defect is neither optimism nor pessimism about the verdict; it is **substituting an argument, or a proxy, for a run of the real thing**. A quantitative claim earns its number exactly the way a 16 "negligible" park earns its verdict: by constructing and running the real artifact. Bears on A1's Proposed target, whose Working-note wording currently covers only the dismissive direction. Secondary, weaker: sounding 16's Move is written around breaking-edge *inputs*; here the thing that broke the assumption was a substituted artifact, so if 16 ever widens from "inputs" to "un-earned verdicts generally," this is the second data point.

- **2026-07-16: covjson-msgspec PR #130 (an outside contributor's axis `bounds`-length check), review-mode diff run: the review changed the *project* more than the PR.** First run on a diff authored by someone else, and the first whose net output is mostly commits to `main` rather than comments on the branch. The reviewed PR is still open awaiting rebase; the run produced three merged PRs (#134 taxonomy rename, #135 category-rule gap, #136 corpus enforcement + ADR README), a reworded issue (#129), and one new issue (#133). **Every load-bearing finding was a stated claim nobody had opened, and three of the four were the project's own, not the newcomer's.**

  *Headline **12**: the cited MUST does not exist, and the project wrote it.* The PR's issue-class docstring, its checker docstring, and its PR body all said "Spec 6.1.1 ... MUST contain exactly two values" per coordinate. Fetching §6.1.1 says: "An axis object **MAY** have axis value bounds ... where the value is an array of values of length `len*2`". No MUST. This bites in *this* codebase specifically because severity is graded off the RFC 2119 keyword by house convention (`DomainMissingDomainType`: "RECOMMENDS ... so this is a warning"; `TemporalLexicalForm`: "SHOULD"), so a fabricated MUST short-circuits the very reasoning that picks the grade. The verdict survived anyway (`error` is right) but for a different reason that had to be *found*: the `MAY` governs **presence**; once present the spec **defines** the length, so a wrong-length array fails to be a bounds array at all: the same definitional-without-keyword phrasing the repo already enforces at construction for empty `values`. **The origin is the finding.** The wording came from the project's own issue #129 ("completeness of the §6.1.1 MUST coverage"); the contributor transcribed it faithfully. Fixed the issue, not just the diff. Co-fire **12 + 15**: a second, quieter 12 in the same docstring, `2 * len(axis)` for a *regular* axis is **derived**, not stated (§6.1.1 defines `len` over the `"values"` array; a regular axis has none), and the repo has an explicit convention of labeling derivations (`axis.py:193`) that the PR presented as flat spec text.

  ***4 + 15**: a one-way door the diff would have wedged open.* The PR opened a new `axis.*` code namespace while `domain.axis-not-monotonic` was *also* a §6.1.1 axis-object rule: two of the same rule class in two namespaces with no stated rule for the next one. `code` is the msgspec `tag_field` (ADR-0006), the wire discriminant a report round-trips through, so it freezes at first release. The contributor's instinct was **right** (and matched #129's own proposal); the incumbent was the misfit. Resolved by renaming *the incumbent* (#134) and writing the rule into the module docstring, so the PR follows a precedent instead of adjudicating a taxonomy it did not choose.

  ***3**: an invariant asserted in prose, unenforced, already false.* `tests/corpus/negative/manifest.toml` promised the corpora "cover every code validation.py emits." Nothing checked it; **three codes already had no document** and the suite was green. The PR would have made it four, silently. Note the contrast that made the finding legible: `_describe`'s `assert_never` *forced* the contributor to classify the new variant and they did, correctly, the exhaustiveness that was mechanized held, the one written as a sentence had rotted. Filed #133, fixed in #136, and the fix derives its expectation from `get_args(Issue)` so the claim can never drift again.

  *Also fired:* **2** (the new tests select on `i.code == "..."` then read typed payload, 148 mypy errors against a clean `main` baseline, and precisely the anti-pattern the module docstring warns about); **5** (the same tier rationale in three homes, the call-site comment restating the checker docstring near-verbatim, while sibling call sites carry only call-site-local ordering rationale); **5** again (ADR-0018 says this rule is "unchecked/unimplemented" in two places, and the `bounds` row is that ADR's *separator case*: landing the check promotes its central argument from hypothetical to real); **16** (the composite axis, **constructed and run**: the check was *already correct*, so the finding became "add a test" rather than "fix a bug", and the misreading it pins, `2 * values * coords`, is live because `Axis.tuple_`/`polygon` do not even expose `bounds`).

  **New signals for the tightening pass:**
  (1) **A1 extends from verdicts and proxies to *citations*, and the incumbent docs lie as readily as the diff.** The 07-16 near-miss added sub-rule (e) (a *proxy* can argue a concern *in*). This adds the next surface: **a cited authority is a claim, un-earned until opened**, and the four that lied here were the PR's spec citation, a manifest header, an ADR README's own rule, and *my own* "44 references" (a diffstat skim; the truth was 22 insertions/22 deletions with 15 lines mentioning the term), caught only because I checked before publishing into the very document about treating the record honestly. Sounding 12 already says "verified against it and cited, never asserted from memory," so this is 12 firing *because* A1's discipline was applied; the new part is **where to look**.
  (2) **12's smell list is written as if the reviewee over-claims; here the over-claim was upstream of the diff.** "'the spec says MUST' without opening it" reads as the author's error. The contributor's docstring was *faithful to its source*: the project's own issue. A diff can conform perfectly to a bad citation, which is the citation-shaped version of plumb's standing stance ("conforming to bad precedent is itself a finding"). **Candidate refinement:** 12's Move should say to open the source *the diff is implementing* (the issue, the ADR, the manifest header), not only the external authority it names, and that the fix may belong upstream rather than in the diff. First logged instance where a finding's correct home was an *issue body*.
  (3) **A brownfield review whose leverage was almost entirely on the incumbent.** Ranked by leverage, the top four findings all resolved to changes on `main`, not the branch: rename the incumbent code, write the missing rule, enforce the unenforced invariant, correct the issue's wording. The contributor's actual defects were CI-mechanical (mypy narrowing, ruff). Practical corollary the run drove: **when the fix is the project's decision, take it off the contributor's plate**, doing #134 ourselves also caught that the blast-radius list I had drafted for them was *already wrong* (ADR-0011 had two occurrences; my first grep had filtered that file out, and the second occurrence's article split across an 80-column line break, invisible to any line-based grep). Had they followed my list, they would have shipped a half-sweep.
  (4) **A1 discipline on the reviewer's own artifact, twice.** Beyond the "44 references" catch: the corpus-enforcement test in #136 was verified by **negative control** (drop a code → confirm it fails; add a typo'd code → confirm equality-not-containment catches that too) rather than by observing it pass. A test asserting `set() == set()` also passes. Consistent with A1(d): the author of a check is the last person entitled to affirm it works.

- **2026-07-17: covjson-msgspec #131/#127/#128 (the §6.1.1 composite-axis cluster): a self-authored plan-review at THREE escalating passes, then a diff-review, then ponytail + xhigh code-review.** Merged as PR #141 (green CI). The log's strongest *same-altitude re-probe* evidence: prior entries differentiate altitudes (guide/plan/diff), but here re-running `/plumb` on the *same plan* three times was not redundant. Each pass found a different failure class, and all three would have passed unit tests built from Python literals. The diff-review then found two more the plan could not, and a separate `/code-review` caught a correctness leak plumb correctly routed away.

  *Plan pass 1 (sounding 5-boundary + 16).* The plan's single `axis.composite-arity` rule gated on `dataType in ("tuple","polygon")`. Fetching §6.1.1 (verified against the spec, not recalled): a tuple's size "corresponds to the number of coordinate identifiers" (depth 1, value length vs identifier count), but a polygon's coordinates give "the order of coordinates" *inside* each GeoJSON position (depth 3, value→ring→position). Run-confirmed against real values: for a legal one-polygon axis the gated check compares `len(coordinates)=2` to `len(value)=1` (the ring count) and **fires on a conformant document**. Sounding 5's `[combine?]` boundary test applied exactly ("could one helper serve every site *without* a parameter that re-encodes the very difference?"): the dataType gate IS that re-encoding, so the rule split tuple-only and polygon spun off (#138).

  *Plan pass 2 (16, the duck-typed edge).* Decode `{"values":["abc"],"dataType":"tuple","coordinates":["t","x","y"]}`: a JSON string is a legal `AxisValue`, `len("abc")==3==len(coordinates)`, so the arity check *passes* and the bridges then read `t='a', x='b', y='c'`. The new rule does not miss the garbage, it **certifies** it. Move: shape must gate arity, and shape must be a positive `isinstance(v,(list,tuple))`, never a `len`/iterability test a `str` satisfies.

  *Plan pass 3 (16, the wire vs the literal).* `AxisValue = ... | tuple[Any, ...]` annotates only the outer level; msgspec decodes the `Any` interior to `list`, so a *wire-decoded* polygon is a tuple *of lists of lists*. A symmetric "tuple all the way down" shape check fires on every legal polygon. Surfaced *only* by decoding from bytes: a Python-literal fixture constructs all-tuples and hides it. New rider on 16 (below).

  *Diff pass (16 vacuous-truth; 13 symmetry).* Two flaws the three-pass plan could not have, because they exist only in code. Headline: the polygon shape check used `all(map(_is_position_array, rings))`, and `all()` over an empty sequence is vacuously `True`, so an empty polygon `()` and empty ring `[]` pass. The empty polygon then **crashes shapely** (`not enough values to unpack`), the exact leaked-internal the PR exists to kill, run-confirmed against RFC 7946 (which §6.1.1 defers to and which requires a non-empty ring array). Second (13): the new `_require_composite_axis` checked `dataType` but did `domain.axes["composite"]`, so a missing axis raised a raw `KeyError` where the sibling wrong-`dataType` path raised a clean `ValueError`. The guard half-did its job.

  *The lens that was not plumb.* Neither plan nor diff plumb pass flagged the pandas/xarray `coordinate_identifiers` change (turning `axis.coordinates or ()` into a one-element default, so `row[0]` indexes a `float` and leaks a `TypeError`), because it is a *line-level correctness bug*, not a shape flaw. xhigh `/code-review` caught it; plumb had deferred that class *by name*. Its fix (a shared `composite_columns` guard) was then itself a structural/altitude improvement, so the lenses handed off in both directions: plumb shaped, code-review found the leak, the fix rose back to shared infrastructure.

  **New signals for the tightening pass:**
  (1) **Same-altitude re-probe is not redundant: the log's first three-pass single-artifact run, three disjoint failure classes.** The "run at both altitudes" Working note frames plan-vs-diff as the differentiation. This adds a second axis: re-running the *same* pass finds more, because each pass hunts a *different breaking edge* (spec-depth misread, then duck-typing, then decode-type). Candidate: the note could gain "and re-probe a self-authored artifact more than once; a clean pass is weak evidence when the reviewer is the author."
  (2) **Sounding 16 rider for codec/wire code: construct the breaking input the way it *arrives*, not the way it is convenient.** Pass 3's tuple-of-lists finding was invisible to a literal-built fixture and visible only from `msgspec.json.decode(bytes)`. A decoded value's runtime type can differ from the same literal typed by hand (`tuple[Any,...]` outer, `list` interior). Candidate Move addition on 16: "for a decoder, build the case by decoding bytes; a hand-constructed instance can carry runtime types the wire never produces, hiding the edge."
  (3) **A1 under maximal pressure (self-authored, three times) held, and every pass falsified the author's reading.** Pass 1 I believed the arity gate correct; the run showed the false positive. In the diff I *wrote* the empty-array check believing it complete; the run showed vacuous `all()`. Strongest A1 corroboration in the log that a self-authored clean read is worth nearly nothing until fed a red input, now across three consecutive passes.
  (4) **The three-lens partition held on a self-authored diff (plumb ×2 / ponytail / code-review), and plumb's routing was vindicated.** ponytail returned "lean, ship" (nothing to cut). code-review owned the one correctness leak plumb explicitly routes away, and that leak's deepest fix was structural, so the handoff ran both directions (plumb defers correctness → code-review finds it → the fix rises to shared infrastructure). Corroborates the 07-15 partition entry on a diff where plumb found *no* correctness bug, only shape, exactly as scoped.

  *Aside (15 vs 17).* The resolver's home was decided on reversibility, not the Information Expert. `Domain` holds both the axis and its identifier, so `Domain.coordinate_identifiers(name)` is the locality-17 shape, but a public method is a one-way door (ADR-0018's own reasoning), so it landed as a private `_bridging` helper (two-way) with a promotion path noted. Sounding 15 outranked 17 on a two-versus-one-way-door basis. A related design thread the same session (return types: `Sequence` for decoupled outputs, `tuple`/`frozenset` for concrete stored members) sharpened #119 but was policy work, not a plumb run.

- **2026-07-17: covjson-msgspec #129 diff** (`axis.bounds-length` validation rule; review mode on the diff, self-authored, run *after* an xhigh code-review + its fixes and a ponytail-review had already passed over the same branch). **Verdict: the diff is structurally true; the headline is an out-of-scope park routed to a filed follow-up.** (Merged as PR #143.)

  The change itself affirmed cleanly: **2 + 3** (`AxisBoundsLength` is a closed-union variant carrying `expected`/`got`, exhaustive `_describe` forces the update), **11** (the load-bearing decision, validate() tier, not `__post_init__`, because a wrong-length `bounds` leaves the axis interpretable and droppable; ADR-0018 earns it as the *separator case*), **12** (severity `error` is attributed to ADR-0002's judgment and quotes §6.1.1's actual `MAY`, *not* a false spec `MUST`: grounded, verified against the fetched wording, not vibes), **7** (bounds stored raw, only length-checked), **6** (pure generator), **13** (symmetric with `AxisCompositeArity`). No fix to the diff.

  **Headline (3 / 16 on `subset.py:482`, parked → issue #142).** The feature *detects* a wrong-length `bounds` via `validate()`, but `_select_axis` still indexes `bounds[2*i]`/`[2*i+1]` with no guard, so the exact input the new rule flags still raises a bare `IndexError: tuple index out of range`. Discharged by **running the public API** (`isel(cov, x=1)` on a short-bounds axis), not the private helper I first probed: the run is what promoted it from a hand-wave to a filed issue. The finding is reachable *and* load-bearing, yet the correct move was **park**, because it is out of the diff's agreed **scope**: #129 scoped the work to the `validate()` rule, and subset's repair (drop vs. diagnostic-raise) is a separate decision that may want an ADR. Also noted lightly (folded into #142's constraints): **5**, the "2 per value" bounds layout is now encoded in both validation (`len == 2*len`) and subset (`bounds[2*i]`), a candidate single-source when subset is fixed.

  **New signals for the tightening pass:**
  (1) **A park's reason can be *scope*, not unreachability, and its resolution is a filed follow-up, not a log line.** The current fix-vs-park Working note splits on reachability ("a defect whose bad state has no path to a consumer... is parkable"). This finding had a path to a consumer (confirmed by running `isel`) and real leverage, yet parked because the fix lives outside the change's charter. The resolution was a **routed, traceable issue (#142)**: an action, per "verifying is an action, not an argument", not a note that rots. Distinct from #44-commit-1's "park flags the *incumbent* sibling, a different line": here the subject is a reachable crash and the boundary is *scope*. Candidate: name "out-of-scope, routed to a follow-up" as a first-class park class beside "unreachable / sole trusted constructor," its resolution a filed issue.
  (2) **Leverage measured against the *charter*, not only a consumer.** Every prior headline traced a flaw to what *consumes* it downstream. This one traced the diff against **the stated goal of the work it closes**: #129's own motivation named the subset `IndexError` as "a poor diagnosis of a malformed document," and the feature delivered only the *detection* half. The leverage question was "does the change deliver its charter, or only part of it?": a diff can be structurally true in what it *does* and still under-deliver the issue it claims to close. Candidate Working-note beside "measure leverage by tracing to the consumer": a second trace target is the work's **charter** (the issue's own motivation); a half-delivered charter is a leverage finding even when the delivered half is flawless.
  (3) **Corroboration (noted, not re-derived):** (a) self-authored **construct-and-run** again changed the outcome, probing the *public* entry point (not the private `_select_axis`) is what justified filing rather than musing; (b) the **three-review partition held cleanly** across one session: code-review took the type-narrowing/CI risk (the walrus-vs-member-access idiom), ponytail took a redundant test case, plumb took the structural charter-gap, no double-coverage, per the #37/#69 skill-partition signal.

- **2026-07-17: titiler-covjson #65 (`/position` MULTIPOINT → MultiPoint), diff review: a self-authored 12/16 finding the reviewee OVERTURNED, "a doc states intent; a bug is a failure to meet the words, not a reason to reword the doc."** A `/plumb` diff-review of the finished MultiPoint slice (9-commit branch already built), then interleaved ponytail + xhigh code-review. Structural verdict "plumb-true": the parse boundary returns a real sum type (`Position | MultiPoint | InvalidCoords`), the modeler dispatches with `match`/`assert_never`, geometry owns its invariants, functional-core/shell split is clean. Three low findings; the headline was **wrong**, and the reviewee's correction is the entry.

  *The mis-framed headline (a verified 16 wrongly recast as a live 12).* The `/position` route description said a MULTIPOINT position "outside the dataset (or on nodata) becomes a null value rather than an error." I had *constructed and run* the breaking edge (16, A1-clean): a `?nodata=` override on a dataset-edge position trips a rio-tiler off-by-one (WarpedVRT boundless read) and 500s, a real hole, **already verified** by a pinning test (`pytest.raises(match="boundless")`) and filed as #73. Correct so far. The error was the *resolution*: I promoted the verified edge into a live **sounding-12 "the public docs over-promise"** finding and proposed **rewording the description** to match the current buggy behavior (drop "or on nodata"), reading the gap between the honest internal `_read_multipoint` docstring ("any other reader error still propagates") and the confident public description as an inconsistency to fix by weakening the description.

  *The reviewee's correction (the signal).* The user refused: *"you're building in wording to account for a known bug, shouldn't the wording describe the intention? a bug indicates we are failing to do what the words say, but doesn't mean we should choose different wording when a bug is found."* Right, and it deletes the finding. A description states the **intended contract**; #73 is a *failure to meet* it, tracked in the issue + the pinning test + the implementation-level docstring (a maintainer audience, distinct from the public contract). Rewording the contract to match the defect **enshrines the bug as spec** and *drifts*: when #73 lands upstream, reality re-aligns with the *original* wording and someone must remember to change it back (the pinning test is designed to flag exactly that moment). Correct plumb output: "the edge is real and already verified by the test; the description correctly states intent; **no change**." Reverted the reword; the finding produced no commit.

  *The other two (handled correctly).* **3**: the route dispatched Point-vs-MultiPoint with an `isinstance` if/else while the sibling modeler uses `match`/`assert_never`; drove a mirror refactor, verified A1-clean (signal 3). **5 (parked)**: `_resolve_read_bands` (keyed by `read.band_names`) and `_resolve_unread_bands` (positional by `indexes`) are two selectors over the *same* band-name source that must agree; parked as essential divergence (one path has a read, one does not), pinned by a doctest + unit test. The A4 #5-boundary applied cleanly: "could one helper serve both *without* a parameter re-encoding the read-vs-no-read difference?", no, so genuinely different, not one-source-wearing-a-coat; leave it. Routed the `parse_position_coords` double-regex-match to ponytail by name.

  **New signals for the tightening pass:**
  (1) **A verified breaking edge (16) must not be re-escalated into a "reword the contract" finding when the edge is a *tracked bug*.** A new failure mode in the A1/16 family: the *edge* was run and confirmed (A1-clean), but the *resolution* over-reached, treating a doc that states **intent** as if it must describe **current buggy behavior**. The correct home for the bug is the tracker + pinning test + implementation-level docstring (maintainer audience); the public contract stays as the intent. **Discriminator vs #37** (the ADR "500 never leaks" overclaim, which *was* reworded): reword a doc only when **intent itself is overclaimed**, when the deviation is a *permanent property the design does not intend to fix* (#37: the body genuinely leaks, so the guarantee was false). Do **not** reword when a *tracked, fixable bug* deviates from a correct intent (#65: the design intends null; #73 deviates and will be fixed upstream). One rule covers both: **ground a doc in the intended behavior; reword only if the intent is what's wrong, never to match a bug that will be fixed** (doing so enshrines the defect and drifts on the fix). Candidate: sounding 12 gains a rider naming *which source* a contract/spec/description is grounded in (the intended behavior, not the current buggy implementation). First logged finding whose defect was **the resolution of a correctly-run edge**, not the edge itself.
  (2) **The reviewee overturned a self-authored finding: second flavor, and it *deleted* the finding.** #44 logged a *re-review* flipping a prior headline via empirical discipline on the fix. Here the flip came from the **reviewee's principle**, not a run: the user supplied the intent-vs-implementation distinction the wielder's confirmation bias had collapsed. Corroborates that a self-authored review's weakest point is not the edge-run (A1 covers that) but the *framing of the resolution*, and the reviewee is positioned to catch a mis-framed fix the author cannot. Mirrors #21's "a proposed fix is a legitimate reopening point," sharpened: here the reopening *deleted* the finding rather than improving the fix.
  (3) **A1 construct-and-run, on a type-level exhaustiveness guard (positive).** The sounding-3 refactor (`isinstance` → `match`/`assert_never`) was verified not by reading "the match is exhaustive" but by *removing the `case Position()` arm and running mypy*, confirming it errors (`assert_never` receives `Position`, not `Never`). Green mypy on the *correct* code proves nothing about whether the guard catches a *missing* case; only the red-input probe does. Extends the A1 "feed the validator a known-red instance" thread (the 2026-07-15 #57/#65 harness run, #130 the corpus) to **the type-checker as the validator**: a totality guard's whole value is compiler-enforced exhaustiveness, un-earned until a case is deleted and the compiler goes red. The three-lens partition held: plumb owned structure, ponytail cut a single-caller helper + redundant tests, code-review caught the inherited #72 nodata-expression *correctness* leak (a fabricated value at a masked pixel), which plumb correctly routed away by name.

- **2026-07-18: covjson-msgspec #142 diff** (subset's wrong-length `bounds` diagnostic; review mode on the self-authored diff, run alongside a ponytail-review and an xhigh `/code-review`). **Verdict: Plumb is true, and the value is the resolution of the sounding-5 candidate #129 parked here two days ago, not the (confirmatory) structural verdict.** (Merged as PR #144.)

  *Confirmatory, noted not re-derived.* The structural verdict re-fires two logged signals: **11**, guard-at-consumer is the right tier, not `__post_init__` (which would break permissive decode) and not eager-at-the-`isel`-boundary (confirmed by **running** the untouched-axis probe: subsetting `x` on a coverage whose *unrelated* axis `z` has malformed bounds succeeds, `z` preserved); and **1 reconciled with permissive decode** exactly as #113 framed it: the wrong-length `bounds` is representable by design, so the clean state is enforced at the *consuming* tier (`_select_axis`), not at ingest.

  **Headline: #129's parked 5, resolved as *don't dedup*, for a reason A4 does not cover.** #129 noted the `2 * len` bounds layout now lives in both `validation` and `subset`, "a candidate single-source when subset is fixed." A4 (the existing 5-boundary) leaves *different-deciding* idioms alone; here the two sites encode the **same** decision, yet extraction is still wrong, because `2 * len` is a **fixed spec constant (§6.1.1 `len*2`) that cannot drift**, and dedup debt presupposes drift. New sub-case: *same knowledge, N places, but un-driftable → a shared helper is a ponytail-1 wrapper, not one-source-of-truth.*

  **Co-fire 5 + 4/10, surfaced by the reviewee.** The tempting *mechanism* for sharing was the user's own proposal: construct `AxisBoundsLength` and harvest its `__str__`. Declined: it (a) couples `subset → validation` (a new import between two independent feature modules over the shared model, against #142's own constraint), and (b) needs a **fabricated `at` JSON-Pointer**, a *located* finding with no location, to fill a required field the message never reads, misrepresenting what the type *is* (a report-finding wielded as a message template). The kicker: the "dup" was not one, subset's message carries its own tail, so there was no shared string to protect (the reviewee: *"i didn't read the message closely enough to see that it's not actually a dup"*).

  **New signals for the tightening pass:**
  (1) **Sounding 5 needs a *drift-capability* gate, orthogonal to A4's *same-decision* gate.** A4 asks "same decision or different?" and spares different-deciding idioms. This adds the second axis: even when the sites *do* encode the same decision, dedup is debt only if the knowledge can **drift**. A fixed external constant (a spec `len*2`, an RFC magic number) stated on a report-path and a raise-path is not one-source debt: it is one immutable fact written twice, and extracting it is arithmetic-wrapping. Candidate: 5 now carries **two** false-positive classes, *different-semantics* (A4) and *un-driftable constant*.
  (2) **The sharing *mechanism* is in scope for 5, and can trip 4/10.** A dedup proposal is not automatically an improvement: constructing a domain type to harvest one method, when that means fabricating its other required, semantically-loaded fields, is a type-abuse a "reduce duplication" instinct hides. The tell: *does sharing require constructing a thing that is not the thing* (a located finding with no location)? If so, the duplication is the cheaper honesty. First logged dedup declined on **type-integrity** grounds, distinct from A4's different-semantics decline.
  (3) *(Watch-item, not a headline.)* **Guard *granularity* slipped from plumb to code-review.** Plumb affirmed the *tier* (11) but did not probe the guard's *scope*: whole-axis vs per-position, and `/code-review`'s removed-behavior angle caught the resulting behavior change (a narrow `isel(cov, x=0)` over a short-bounds axis, served in-range by the old per-position indexing, now raises; **confirmed by running**). Arguably clean partition (behavior-diff-on-a-legal-input is code-review's lane), arguably a plumb miss ("at what scope does this guard fire, and does that re-classify a previously-valid input?" is a shape question adjacent to 11). The new behavior is correct (refuse a malformed axis wholesale, don't propagate two bounds of unknown correctness), so it resolved to *keep + note*. Candidate: when a diff **adds a guard**, record not only *where* it fires (tier) but *how much* it rejects (scope).
  (4) **Three-lens partition held again** (corroboration, not re-derived): plumb owned the structural charter (the 5 resolution), ponytail found only convention-earned verbosity ("lean already, ship"), code-review owned the granularity behavior-change plus two doc-accuracy nits (a Raises note implying `validate()` *repairs*, and a comment saying `2 * len(values)` for a `len(axis)` that also covers the regular form), no double-coverage, per the #37/#69/#131 thread.

- **2026-07-18: covjson-msgspec #137 diff** (`validate()` misses §6.1.1's `coordinates` MUST NOT; review mode on the self-authored diff, after a user-driven scope correction and alongside a ponytail-review + xhigh `/code-review`). **Verdict: Plumb is true on the code, the value was catching a *false rationale* on a correct diff, plus a third sounding-5 don't-dedup sub-case.** (PR #146, open.)

  *The scope correction that mattered came from the reviewee, before plumb ran.* The first cut was dataType-agnostic (`coordinates == (name,)` for any axis). The **user**, reading §6.1.1, caught that flagging `tuple`/`polygon` is wrong: their `coordinates` is arity-defining and can't be the one-element default, and narrowed scope to non-composite axes. That was a sounding-16 defect (a *misleading diagnosis*: "omit your coordinates" fired on a malformed polygon whose real fault is position arity), caught by inspection, not plumb. Plumb ran only on the already-narrowed diff, so it could **confirm** scope, not originate it. **Reinforces the "run plumb on the plan/first diff, not only the polished one" Working note with a concrete miss:** sounding 16 on the first version, probe a polygon with `coordinates: ["x"]`, is exactly the input that exposes the misleading diagnosis.

  **Headline: a correct diff carrying a *lying* docstring (16 surfacing 4).** The narrowed code was right; its docstring justified the exclusion as one fact: "composite `coordinates` can never be the one-element default." **Running** the excluded case (a legal 1-wide `tuple` at key `x` with `coordinates: ["x"]`) emitted `[]` and proved that claim *false for tuple*: a 1-tuple **can** carry a one-element `coordinates`, so it is excluded by an *interpretation* (read `coordinates` as required for a composite axis), not by impossibility. Only polygon's exclusion is a tautology (a GeoJSON position is >=2 components). The prose stated a **decision as a structural fact**: a sounding-4 defect (a rationale lying about the design's shape), latent because a maintainer trusting "can never" could drop the `dataType` filter as a no-op and silently start flagging degenerate tuples. Drove the sole plumb-pass change: **split the two exclusion reasons in the docstring** (polygon structural, tuple interpretive); no code change. The park (the 1-tuple under-report) resolved into *documentation of the decision*, not code. Same family as the 2026-07-07 headline (a docstring that "claimed correctness" while the type lied, caught only by running): now extended from a *type's* claim to an *exclusion's stated reason*.

  **Sounding 5: third don't-dedup sub-case, largely confirming #142.** Candidate: the default `(name,)` lives in both `coordinate_identifiers` (resolve) and the new check (detect). Declined and **proven** by running: `coordinate_identifiers` returns `(name,)` for *both* the violation (`coordinates=("x",)`) and the conformant-omitted case (`coordinates=None`), so it **flattens the present-vs-absent distinction the detect exists to draw**, reuse would hide the decision (A4's "N sources wearing the same coat," inverted: the tempting shared helper is *lossy* for the second consumer's purpose). Also confirms #142's **un-driftable-constant** gate: `(name,)` is a frozen spec default. Two independent reasons the reuse is wrong (lossy-for-purpose + un-driftable), neither being A4's different-decision case.

  **New signals for the tightening pass:**
  (1) **Sounding 16 verifies the *reason* for a boundary, not just the boundary.** "Is this edge bounded?" has a second half: "does the *stated reason* survive the run?" A structural-impossibility rationale is falsified by constructing the input the structure supposedly forbids (here, the 1-tuple the docstring called impossible). A correct filter can carry a false why, and the false why is the latent defect. Candidate Working note: **when a design excludes a case, run the excluded case, a green exclusion proves the filter fires, not that its reason is true.**
  (2) **Three-lens partition held (corroboration).** Plumb owned structure (scope confirmation + rationale honesty); ponytail found nothing to cut ("lean already, ship," and correctly *refused* to cut the polygon test case, which guards the `"polygon"` member of the exclusion tuple); xhigh code-review returned **0 findings without padding** (honoring "emit what you have"). The sounding-5 candidate stayed plumb's, never mis-routed as a code-review dup.

- **2026-07-18: covjson-msgspec #138 (guide + diff, one session)** (polygon depth-3 MUSTs: position arity, ring length, ring closure). **First full guide -> build -> diff-review pair in the log, and both altitudes earned their keep on *different* findings**: the "run plumb on the plan and again on the diff" working note, corroborated with a clean instance. Guide produced the plan; the diff-review's whole value was one run-surfaced park routed to a new issue. (PR #148, open; follow-up #147 filed.)

  **Guide headline: sounding 16 verified against the *downstream consumer*, before a line of code.** The design's leverage ranking came not from reasoning but from *running shapely* (the geo bridge's engine) on the three violations: a short position -> `IndexError` (hard crash), an unclosed or three-position ring -> shapely *auto-closes and accepts* (silent), a two-position ring -> `ValueError`. That produced a leverage table ranking the three MUSTs by downstream consequence (position arity is load-bearing, it guards a real crash; closure is pure conformance, no consumer breaks), which shaped the whole design (arity its own code for sure; the ring rules the mergeable pair). Also fetched RFC 7946 3.1.1/3.1.6 to ground severity (§12), not asserted from memory.

  **Diff headline: the park that became #147, surfaced only by a run.** Probe #5 (a polygon that *omits* `coordinates`) showed the new arity check resolves the default to `(name,)`=1 and floods N per-position "position has 2 components but 1 identifier" issues: a *misleading* diagnosis (points at positions; the real fault is the missing `coordinates`), where the geo bridge's own "lacks x/y" message is clearer. Parked (the documented guide-mode scope boundary: a polygon's `coordinates` must be >=2, a distinct rule) and *routed to a follow-up issue* (#147, the #129 park-to-issue pattern). The structural verdict was a plain "Plumb is true"; the run is where the value was: the structural read alone would have shipped clean and missed it.

  **Discharged by running, not reasoning (self-authored, eight probes):** §13 symmetry, probe #7 confirmed an arity-green polygon bridges with no IndexError (the arity check's whole point: sharing `coordinate_identifiers` with the bridge makes the crash unreachable for validated docs); plus emit-both, the shape-gate (scalar / list-of-strings / empty-position reach no deep read, no `len(str)` crash), conformant-3D silent, and closure where int `0` vs float `0.0` reads as *closed*, matching RFC's "identical values" MUST over its representation SHOULD. The structural read would have affirmed all eight un-run.

  **New signals for the tightening pass:**
  (1) **§16 in guide mode targets the downstream consumer, and is runnable *pre-code*.** Hunting the breaking edge before code exists usually means reasoning about your own unwritten function; but the *consumer* (here shapely) already exists and can be run. Its tolerance profile: crash vs silent-repair vs reject, ranks your planned rules by leverage before you write one. Candidate Working note: **guide-mode §16 = run the consumer against each violation you plan to catch; its failure mode sets the rule's priority** (a hard crash outranks a silently-tolerated conformance nit).
  (2) **TypeGuard-vs-TypeIs is a soundness call, not a style one (§1/§3).** The reviewee pushed narrowing `_is_polygon_array` from a cast to a guard; `TypeIs` was *unsound* because the predicate is *stricter* than the narrowed type: it returns False for an empty `()`, which IS a `tuple`, so TypeIs's negative-branch narrowing would wrongly strip `tuple` from the else-branch. `TypeGuard` (positive-branch only) is correct. Candidate sounding-adjacent rule: **when a predicate narrows a type, ask whether it is stricter than that type; if so only a positive-only guard (TypeGuard) is sound, never the bidirectional TypeIs.**
  (3) **Both altitudes, different headlines (corroboration + clean instance).** Guide's headline (the leverage-ranked granularity, from running the consumer) could not have come from the diff; the diff's headline (the omitted-coords misdiagnosis, from running the *built* code on a legal input) could not have come from the plan. Three-lens partition also held: ponytail "lean, ship" (declined to cut a realistic geo fixture), code-review 0 findings unpadded.

- **2026-07-19, covjson-msgspec #147** (composite-axis `coordinates`: a `validate()` rule that moved to construction, and reversed a prior ADR). Guide mode, then a long design dialogue, then a diff review; spanned two days. Shipped and merged (PR #149, CI green). Wrote ADR-0019, which supersedes a sub-decision of ADR-0018.

  **Headline: ADR-0018 had already decided this exact case the opposite way, and #147 reversed it by *resolving* the default instead of *reasoning* about it.** ADR-0018 applied ADR-0002's "name the repair / is the repair usable?" criterion to a composite axis that omits `coordinates` and concluded *keep it below construction*: §6.1.1's default is "a single spec-defined repair," so the axis stays interpretable; it even called `Axis(values=((1.0,),), data_type="tuple")` "a legal one-tuple axis." #147 applied the identical criterion but followed the default to the value it actually produces: for a composite axis (keyed literally `"composite"` in every Common Domain Type) the default resolves to `("composite",)`, the axis's kind-label, which names no component. Is that repair *usable*? No. So the same criterion, applied to the resolved value rather than to "the default" as an abstraction, flips the tier from `validate()` to construction. The lesson is a §16 one wearing an ADR's clothes: **a sounding applied to a *description* of a value, not the value itself, can give the wrong answer; ADR-0018 reasoned about the repair without resolving it.** Cost of the miss: a tier decision recorded backwards, reversed a year later. (ADR-0019 rebuts ADR-0018 by name in Alternatives; ADR-0018's Status notes the partial supersession.)

  **§1 beat the guard, and it was not a departure from permissive decode.** My first #147 design was a `validate()` rule plus a guard to suppress the arity flood the nonsensical default causes downstream (#138's per-position scan compares each position to the defaulted count of 1). Chuck pushed to first principles: composite-omission is *uninterpretable in isolation*, equivalent to a supplied-but-empty `[]`, which is ADR-0002's own construction-tier carve-out. Moving the check into `__post_init__` made the illegal state unrepresentable, which deleted *both* the flood and the guard: a bad-`coordinates` composite axis can no longer construct, so it never reaches the value-scan. The §1-vs-permissive-decode tension I had assumed dissolved: they do not conflict when the state is genuinely uninterpretable. **Signal: when you reach for a guard to suppress downstream noise from an illegal state, the guard is often the symptom of a check sitting one tier too low; ask whether the state should be unrepresentable instead.**

  **Self-critique: I defaulted to the incumbent tier, twice.** I placed #147 in `validate()` by pattern-matching #137 and #138 (both `validate()` checks that landed days earlier) without re-deriving whether #147's greater locality (O(1), name-free, single-object) changed the tier answer against ADR-0002's actual criterion. I also over-unified *missing* and *too-few* into one `raw < floor` rule when Chuck wanted them separated by cause. Both wrong defaults came from conforming to the freshly-established shape rather than the principle: **"judge against the ideal, not the incumbent" turned inward, where the incumbent is a pattern *I* set two issues ago.** The design got better through the reviewee's pushback, not the guide pass.

  **Diff-review, downstream: a tier reversal turns docs into lies.** Making the omitted-composite state unrepresentable meant every doc that *described handling* it became a stale contradiction. The diff review caught `concepts.md` asserting the removed guard was "over-strict, removed by #131" (the exact opposite of the ship), plus two `validation.py` docstrings and `geo.py`'s `_horizontal_indices` narrating the now-impossible omitted-composite path. **Signal (faithfulness / one source of truth): after a decision reverses, grep the *prose* for the old behavior, not only the code; nothing compiles a stale doc, so no checker flags it.**

  **Breaking edge: the polygon floor is a construction check for a reason independent of omission.** Even setting the omitted case aside, a self-consistent 1-D polygon (one-element positions that match its single declared identifier, so `1 == 1`) *passes* #138's `validate()` position-arity scan while still violating RFC 7946's two-or-more-per-position rule. The value-scan compares position length to identifier count; it structurally cannot catch "the identifier count itself is too low" when the positions agree with it. Only a check on the count, at construction, catches it. A distinct edge that earns the tier on its own.

  **Process + recurring.** Guide mode produced the plan, but the load-bearing move (the tier reversal) came in the *dialogue after* it, from Chuck's pushback, not from the guide questions; the "run plumb on plan and diff" note gains a third altitude, the long design dialogue between them. Shipped as two checks *by authority* rather than a floor dict, one message per real requirement ("requires `coordinates`" vs "requires at least 2 `coordinates`, got N"). Recurring style: double-dash overuse called out again (logged); `"custom"` de-backticked because backticks imply a literal token but *custom* is a category, not a `dataType` literal (a §4 names nuance). `gh pr create` with a heredoc inside `$()` mangled the PR #149 body on macOS bash 3.2; always `--body-file`.

- **2026-07-19, #147 implementation session** (building + reviewing the diff the entry above planned; distinct session, distinct findings).

  **Headline (§13 symmetry): a mirror test earns nothing when its failure mode is already the conjunction of existing tests over one shared path.** The file pairs construction+decode for some checks, so a short-polygon *decode* test looked owed. Traced instead: the missing-coords *decode* test already pins the decode->`__post_init__` wiring, and the short-polygon *construction* test already pins the check; msgspec runs `__post_init__` exactly once, on an already-populated struct, so the decoded `("x",)` and the constructed `("x",)` are the same value by the time the check runs. No seam exists for a short-*decode* to break through independently. "What would the extra test buy us?" resolved to *documentation symmetry, not coverage*: a test that cannot fail independently of two existing ones is upkeep, not a guarantee. Declined (ponytail YAGNI-on-tests + §13 satisfied by decomposition). Signal: **before adding a mirror test, ask whether it can fail alone; if its failure is the conjunction of existing tests over a single code path, symmetry is served by the decomposition, not a new case.**

  **Plumb's diff-altitude earned its keep on prose no build executes.** Sharpening the design entry's "docs as lies": `pytest --doctest-modules` runs *src docstring* doctests, so a stale runnable example fails loudly, but `docs/*.md` narrative prose is executed by nothing, so `concepts.md` asserting the removed guard was "over-strict, removed by #131" (the exact inverse of the ship) had *no* failing check. A deliberate grep of the prose was the only thing that caught it. Signal: **after a reversal, rank stale-artifact risk by what no build executes: narrative .md prose is the top risk, above docstrings (doctested) and code (typechecked/tested).**

  **§5/§4: the floor dict was a false symmetry, pre-empted before it was written.** The first shape was `{"tuple": 1, "polygon": 2}[dt]`, one "floor" lookup. Rejected for two checks *by authority*: the uniform number hides that `tuple: 1` means "present at all" (the §6.1.1-default-is-degenerate rule) while `polygon: 2` is an RFC 7946 magic number. One lookup table wearing one coat over two different sources (§5's "N sources in one coat"), caught at design-of-the-check time, not as a found dup. One message per real requirement followed.

  **Self-authored review verified by running, not reading (corroboration).** Every accept/reject sounding confirmed by a constructed 5-case decode matrix plus the full 909-test + doctest run, per "only a run survives confirmation bias." Three-lens partition held: plumb owned the prose catch + the §13 decomposition call; ponytail owned the declined mirror test and a *deleted* dead fixture (a polygon-restates-default case the new construction rule made unconstructable); code-review owned line-level correctness.

- **2026-07-19 (later), covjson-msgspec #139** (enforce the Common Domain Types composite coordinate identifiers in `validate()`; guide mode -> build -> plumb/ponytail/code-review -> ship). Distinct session, builds directly on the #147 pair above. Shipped as PR #152 (Closes #139), all local tests + `act` type-checkers green (basedpyright strict 0/0/0).

  **Headline (§12 grounded-in-source, co-firing §1/§4): opening the actual spec revealed the requirement's *shape*, not just its strength, the issue's prose paraphrase was one keystroke from becoming the type.** The issue proposed `composite_coordinates: tuple[str, ...]` and an acceptance criterion "a Trajectory whose coordinates are not `[t,x,y]` is reported." Fetching domain-types.md verbatim (the issue's *own* constraint: verify against the spec, not our fixtures) showed several types permit *alternatives*, Trajectory is `[t,x,y,z]` **or** `[t,x,y]`, MultiPoint is `[x,y,z]` **or** `[x,y]`. A single tuple cannot represent that, and the stated criterion would have false-positived a conformant 4-D Trajectory (reporting a legal document as broken). The field became `tuple[tuple[str, ...], ...]`, a *set* of orderings checked by membership. **Signal: §12's "grounded in the real source" is usually invoked for severity (MUST -> error); this is the case where the source governs the *type's shape*. The author's one-line paraphrase ("Trajectory is `[t,x,y]`") was about to be encoded as a single-tuple field; only opening the spec caught that the requirement is a set of alternatives. Verify the shape against the source, not the ticket's summary of it.**

  **§16-adjacent: the issue's own stated constraint was stale, invalidated by a merge from hours earlier.** #139's Constraints said a composite axis omitting `coordinates` "resolves to `("composite",)`, which would violate this rule." But #147 / ADR-0019 (the entry above, merged the *same day*) had just made that unreachable, such an axis now fails at construction. The guide had to reconcile the issue against current HEAD rather than take its premises at face value; the rule's real target is a *constructible but wrong* ordering (a Trajectory declaring `[x,y]`), not the omitted case. **Signal (the #147 "docs as lies after a reversal" note, one level up): a reversal invalidates not only docs but *sibling issues* that depended on the old behavior. When a guide runs against a ticket, check its stated constraints against HEAD: a recently-merged dependency can have turned a premise into a lie that nothing flags.**

  **Self-authored §16 verification = hunt the edges your *earlier* sweep skipped, not re-run the ones you ran.** Implementation ran a 7-case edge sweep (all green). The mandatory diff-review verification could have re-run those; instead it noticed the sweep had *omitted the polygon family* (PolygonSeries / MultiPolygon / MultiPolygonSeries) and a polygon-with-wrong-identifiers case, and constructed-and-ran those, plus a registry-sanity loop (every composite entry's allowed set non-empty and dataType-consistent) and a re-confirmation that the corpus fixture emits *exactly* one issue under `check_values=True`. All passed, but the value was catching the gap in my own coverage, not re-affirming what I had already shown. **Signal: for the self-authored run, "construct and run the breaking input" means the inputs your first pass did not cover; a verification that only re-runs the already-run cases is confirmation bias wearing a lab coat.**

  **Three-lens partition held, with one §5 dup sitting on the plumb/code-review seam.** plumb-review = true (3 low-leverage parks); ponytail = lean, ship; xhigh code-review = no correctness bugs (3 low cleanups). The one finding that surfaced in *two* lenses independently: a duplicated dataType-match predicate (`composite.data_type == rule.composite_data_type` re-derived in the coords rule, the negation of what `_composite_data_type_issue` already computes). Both lenses flagged it; both parked it (a one-token `==`; extract a shared predicate only if it grows). **Note: the partition holds but is not a clean cut, a low-leverage §5 dup is visible from the plumb altitude (two homes for one decision) and the code-review altitude (simplification) alike. Co-visibility is not redundancy; it is the same dup seen at two focal lengths, and both lenses correctly ranked it *park*.**

  **Process.** Guide reshaped the issue *before* code (the arc the "run plumb on the plan" note wants), and the issue *body* was corrected before implementing, per the repo's draft-issues-first agreement. An API-shape call: carry `actual` in the finding, or just `expected` like its sibling?, was settled by *running msgspec* to see that its `ValidationError` echoes the bad value only for enum/literal mismatches (the nearest analog to this check), rather than asserting a convention: §12's discipline applied to a neighbor library's observed behavior, not a spec. No new ADR (rests on ADR-0019, which already names #139). Spun off a docs follow-up (#151: the `decode -> validate -> bridge` recipe plus a loud / silent-nonconformant / silent-erroneous bridge-failure taxonomy, with the scenarios to be *run* at authoring time). `--body-file` used throughout (the macOS bash 3.2 backtick trap, logged again).

- **2026-07-19 (later still), covjson-msgspec #109** (the xarray bridge silently corrupted spec-valid dates outside numpy's `datetime64[ns]` window: 2300 came back as 1715). Guide mode on a *bug fix*, then build, then plumb/ponytail/code-review, then ship. PR #154 (Closes #109); all local tests, the `act` lowest-direct floor leg, and the four type-checkers green. *(Prose here written without the em-dash double-hyphen: recurring feedback landed mid-session, so colons/commas replace it.)*

  **Headline (§16 turned on my own verification math, which overflowed twice before it was right).** The bug is a guard against a failure that never fires: numpy int64-*wraps* an out-of-range date instead of raising, so `suppress(ValueError, OverflowError)` was a no-op. Fine, and easy to see. But *building* the fix meant computing numpy's ns limits to range-check against them, and my first two attempts silently overflowed doing exactly that: `ns_min.astype("datetime64[us]")` wrapped the min to the max, even when the min was built from a string. The landmine caught the mine-detector. Only running the bounds computation (asserting a known-in-range date actually classifies as in-range) exposed it; a careful read of the "compute the bounds, then compare" code looked correct and was not. **Signal: §16's "a bounded verdict is unearned until run" applies to the *verification code*, not only the input under review. When the domain is a known trap (int64 datetime overflow, float epsilon, timezone math), the tool you reach for to check the boundary is subject to the same trap. Run the check; do not trust that it computes what it reads as computing.**

  **The better *shape* came from running a sibling, not the code under change (§4/§5/§7).** The issue proposed "route out-of-range dates to cftime," and ADR-0015 had recorded that codomain. Running the *pandas* bridge on the same input showed pandas does not corrupt: it widens the datetime64 resolution (or falls back to strings), never cftime. That surfaced Option B (widen the unit), a shape neither the issue nor the ADR considered, and reframed the question to "what does the cftime arm *mean*?" cftime means "a calendar numpy cannot represent"; an out-of-range Gregorian date *is* representable, only not at ns precision, so it is a *resolution* matter, not a *calendar* one. Routing it to cftime overloads the arm's meaning; widening the unit keeps the two axes orthogonal (calendar-kind picks cftime-vs-datetime64, range picks the unit). **Signal (sharper than #139's "run msgspec to settle a detail"): a sibling implementation did not settle a detail here, it revealed the whole correct shape. When one path of an N-path design is buggy, ask what its siblings actually *do* with the same input before adopting the buggy path's own proposed fix. A sibling that already handles it names the shape.**

  **A §7 design verdict carried its cost in a *different dimension* (dependency reach), exposed only by running on the declared floor.** Option B (widen) is the faithful, leaner shape, but it depends on xarray *preserving* a non-ns datetime64 rather than coercing it back to ns, a capability newer than the declared floor. Running B against `xarray==2024.10` (the floor) *hard-failed* with `OutOfBoundsDatetime`: the design that passes on dev (xarray 2026.4) does not exist on the minimum supported version. So "B is cleaner" came bundled with "B forces a floor raise," and the exact floor was pinned by the oracle (invoking the repo's own uv-minimum-versions skill: 2025.01.1 fails, 2025.01.2 is the first that preserves), not by judgment. **Signal: a "the better design" verdict is unearned until run on the *oldest supported environment*, not just dev; a design's viability can live in a dependency version. Where a sounding (here §7 faithfulness) trades against a dimension it does not own (dependency reach), name the trade and let the owner decide. One PR both fixed the bug and raised the floor, the floor proven by the lowest-direct CI leg.**

  **Self-authored diff-review §16, a second instance of #139's signal: run the exact assumption, not the cases already run.** `_fits_ns_window` uses a one-second-inside margin and its docstring claims "conservative, so no out-of-range value slips through." The diff-review verified *that claim* by running the exact margin (a value at `2262-04-11T23:47:16`, one in the excluded last second, one just past), confirming the accepted set is a strict subset of the representable set and that every ns-narrowed value equals its us parse (no wrap). The already-run repro and edge cases never touched the margin; the sentence in the docstring was the thing to run.

  **Process + recurring.** Guide reshaped the fix against *both* the issue's proposal and an accepted ADR's codomain (ADR-0015 updated, not superseded). The A-vs-B representation choice and the floor raise were surfaced as explicit `AskUserQuestion` decisions, since a codomain change on a public bridge and a floor raise are the user's calls. code-review's conventions angle caught a comment-style miss (test comments narrating past behavior plus an issue ref) against a *user-memory* convention, not a CLAUDE.md rule; the user then caught double-dash overuse in the *code I wrote*, not only chat. The structural lenses do not own house prose style, so it rides on the conventions angle and the human.

- **2026-07-20, covjson-msgspec #153** (the export bridges handled a spec-valid `±hh:mm` temporal offset three inconsistent ways: xarray flattened to naive-UTC but leaked numpy's tz `UserWarning`, pandas kept it tz-aware, a mixed naive+offset axis silently degraded to raw strings). Guide mode on a *bug fix*, then build, then plumb diff-review, ponytail-review, xhigh code-review, then ship. PR #155 (Closes #153); all local tests and the four `act` type-checkers (basedpyright strict 0/0/0) green. #153 was the last open bug, so clearing it satisfied the repo's "close open bugs first" gate. *(Prose without the em-dash double-hyphen, per standing feedback.)*

  **Guide headline: the issue's own framing was falsified by a three-line run (§12 × §5, surfaced by §16).** The ticket framed the fix as "suppress the stray warning; the bridges already flatten to naive-UTC." Running the three temporal paths side by side (xarray/numpy, pandas, `resolve`/`to_datetime`) on one offset value showed they *disagree*: xarray flattens with a warning, pandas keeps it tz-aware, `resolve` keeps it tz-aware. So the "consistent naive-UTC default" the issue leaned on did not exist, and the real task was "choose the offset projection and make the two bridges agree," not "silence a warning." **Signal, sharpening #109's "a sibling reveals the shape": that move works in *guide* mode, before any code, and against the *issue text* itself. A one-paragraph run of the sibling implementations can overturn the ticket's stated premise, so guide mode must run the siblings, not reason from the issue.**

  **Self-authored §16 miss: I wrote an escape-hatch claim into the docs, and only a user-prompted run falsified it.** In the guide and the docstrings I stated `to_datetime` is the faithful escape hatch for a caller who wants the offset preserved, and applied it to *both* the standard and cftime paths. It is wrong for cftime: `resolve`/`to_datetime` is calendar-blind (it parses proleptic-Gregorian), so `to_datetime("2020-02-30T00:00:00+05:00")` returns `None`, because Feb 30 is a real `360_day` date and not a Gregorian one. The claim read as correct and had already been written into a docstring and the guide; the correction came only when the user asked "what scenario would even hit the cftime path with tz worth preserving?", which prompted the run. **Signal: "affirmed is not closed" covers self-authored *prose*, not only code, and a plausible cross-subsystem cross-reference (`to_datetime` to the cftime bridge) is reasoning until the boundary input is run. Provenance: I did not self-trigger the verification, the *user's* question did. A self-authored design does not reliably run its own claims even when the skill says to, so an external prompt (a reviewer who is not the author) stays the likeliest trigger.**

  **Diff-review §16 turned on a test's assertion-scope: a guard that cannot catch what it guards.** The regression test asserted "no tz warning leaks" by filtering on the *exact numpy message string* the production code suppresses. If numpy ever rewords that message, the production filter stops matching (the warning leaks again) and the test's filter stops matching too (the leaked warning is not escalated to an error, so the test stays green). The guard shared its predicate with the thing it guards, so it was blind to precisely its own failure mode. Fix: assert on *any* `UserWarning`, keeping the production filter narrow. **Signal: §16 applies to a test's own assumption, not only the input under review; a test whose predicate is copied from the code it guards cannot detect that predicate going stale. (It later went moot when the fix moved to fold-before-parse and emits no warning at all, but the structural point stands.)**

  **A dependency-floor viability question, answered by running the whole version line, and closed by the user spotting the gap (§7 traded against a dimension it does not own; the uv-minimum-versions oracle).** The user asked for a thread-safe alternative to the process-global `warnings.catch_warnings()`. Two shapes: fold the offset to naive-UTC before numpy sees it (self-contained, chosen as Option F), or route the standard parse through pandas' vectorized parser (faster on an all-offset axis, but its out-of-ns support is version-gated). Pinning the pandas floor for the pandas route meant *running a version matrix*: 2.1, 2.2, and 2.3 all raise `OutOfBoundsDatetime` on an out-of-ns date, only 3.0 widens to `datetime64[us]`, so that route would force `pandas>=3.0` versus the current `>=2.0`. I first tested 2.1/2.2/2.3.0 and concluded "floor is 3.0"; the user then asked "any 2.x with minor > 3?", which drove testing the *final* 2.x release (2.3.3, published after 3.0.0, the likeliest home for a backport): it still raises. **Signal, echoing #109's "viability lives in a dependency version, run the floor": a "the floor is X" claim is unearned until the *entire* version line below the boundary is run, including the last patch of the last pre-boundary minor. And again the author under-ran (stopped at 2.3.0), the user closed the version-space gap.**

  **Process + recurring.** Guide reshaped the fix against the issue's own framing (ADR-0015 updated, not superseded), with the offset semantics and the deferred pandas floor logged as decisions in the ADR. ponytail merged two near-identical pandas tests into one parametrize (the repo's stated preference). xhigh code-review's conventions angle again caught a comment narrating past behavior plus an issue ref (the same user-memory convention #109 tripped), and then the user challenged a `# pragma: no cover` on `maybe_datetime`'s malformed-fallback: running a malformed value proved the branch reachable, so the pragma became a test. **Signal: a `# pragma: no cover` is a claim ("this cannot or should not be tested") that rots as the surrounding code changes, so treat it like any other unearned verdict and run the branch before trusting it.**

- **2026-07-20, second A1 landing off the ledger (not a review run).** A scoped harvest-and-land pass, prompted by a "how are things looking" status check after the log had raced 9 entries (07-17 titiler #65 to 07-20 #153) ahead of the ledger and SKILL.md. Read the 9 unharvested entries, confirmed A1/§16 was the runaway theme (it fired in all 9, in new directions the first landing's one-sentence Move did not cover), and landed only that, one focused edit, per the workflow's "isolate the behavior-changing edit" rule. **Landed into SKILL.md:** sounding 16's Move gained "the run target is wider than the input under review" (run the excluded case to test its stated reason, the downstream consumer to rank leverage pre-code, and the check itself: delete a case arm to see the type-checker go red, run the boundary on the oldest supported environment; resolve a default to the value it produces, not its description); the "Affirmed is not closed" Working note gained "the claim need not be code" (a docstring, a narrative .md nothing executes, a test predicate copied from the code it guards, a `# pragma: no cover`), "the verification hunts un-swept ground," and the provenance rule (the author under-runs even when the skill says to, so an external prompt is the likeliest trigger). **Ledger:** §A1 sub-rules (h) through (m) recorded with cites (#65/#137/#138/#139/#109/#147/#153), marked landed; §F item 1 flipped to done. **Deliberately deferred:** (f) citation-is-a-claim and (g) decode-the-bytes (pre-07-17, route through sounding 12 / already ledgered); the full re-harvest of 07-18 to 07-20 (ranking unchanged, so make-work now); and A2/A3/A5/A6/A7 plus the two new sub-themes (prose-drift-after-reversal; run-the-sibling-to-find-the-shape), each to its own isolated window. **Validation:** same as the first pass, dogfooding not a test, watch whether runs where 16 fires now reach for the excluded case / consumer / verification-code by default.

- **2026-07-20: generated TS/React user dashboard** (a sample authored fast, then reviewed; plumb review mode; the **first adversarial-batch pilot run**, and the first entry outside the self-plumbed corpus by design).
  Corpus: generated · poor · typescript · frontend-ui · greenfield
  Unhomed: primitive-obsession / domain-typing (`role`/`status` as `string`; caught in pieces by 1+3+4, no single "model the value as a type" probe); immutability / mutable-data (in-place `push` and field mutation; not cleanly any current sounding).

  **1/2 (headline): a four-field remote state made illegal states representable.** `users`, `isLoading`, `isError`, `errorMessage` as four independent `useState`s permit `isLoading && isError` and `isError` over stale non-empty `users`; the legal states are exactly three (loading / error(message) / ok(users)). Failure scenario: a refetch sets `isLoading=true` without clearing `isError`, so the render's `if (isError)` shows a stale error over a fresh load. The naive fix (a `useEffect` syncing the flags) adds illegal states; the move is one `RemoteData` discriminated union, which dissolves the cluster and the interleave at once.
  **1+3+4 (primitive obsession): `role`/`status` as `string`.** Closed sets ("admin"|"member"|"guest", ...) typed `string`, so `label`/`badge` are non-exhaustive `if` chains with a fall-through: a new role renders as "Guest" (a privileged role silently mislabeled), a new status renders raw. The `string` is the root that hides the non-exhaustiveness from the checker; the move is domain types + an exhaustive switch (`assert_never`).
  **immutability: `addUser` does `users.push(u); setUsers(users)` and `suspend` does `u.status = "suspended"`.** Model the data immutable and update by copy. The specific same-reference `setUsers(users)` (React bails on the re-render) routes to code-review by name; the structural mutable-data model is the plumb-level shape.
  **Tail:** 6 (fetch+parse+setState inline in the effect, extract `useUsers()`, which also removes the mock-global-`fetch` need); 5 (date format duplicated in `header()` and the row); 2 (`selectedId=""` in-band sentinel).

  **New signals for the tightening pass:**
  (1) **Both Tier-1 coverage-audit candidates fired, from the receiving end, on generated code.** primitive-obsession (across 1/3/4) and immutability (Fowler mutable-data, unhomed) both surfaced, the first empirical corroboration of the deductive nominations. Per CORPUS.md's validity check they are NOT promoted to §A yet: a candidate hot on `generated` but cold on real repos is an LLM artifact, so hold until a real-repo run fires them too.
  (2) **The `Unhomed:` line did its job the moment the corpus left the self-plumbed cell.** On ~40 self-plumbed entries it would read "none"; here it named two real gaps immediately, direct confirmation that the silence was selection bias, not completeness.
  (3) **testability stayed homed under 6, not unhomed.** Inject `fetch` and the load logic is testable without mocking a global, so on frontend code testability is a *consequence* of 6, not a distinct probe. Whether it needs its own sounding is the mock-heavy Java run's job to answer.
  (4) **The plumb / code-review partition held on frontend code** (a first): the mutable-data *model* is plumb; the same-reference *no-re-render* is code-review. First non-Python, non-self, non-library run in the log.
  (5) **Caveat (self-review bias):** I authored the sample and reviewed it, a mild author-bias; it was written as realistic "fast" React, not a plumb checklist, but a real-repo run removes the confound. Pilot verdict: format works, candidates fire, proceed to complete the 5+5 batch.

- **2026-07-20: earthaccess `auth.py` (real repo, first non-self review run)** (external-authored, plumb review mode on one module of a messy brownfield NASA-Earthdata library; real-batch run 1).
  Corpus: external-reviewed · mixed · python · library · brownfield
  Unhomed: primitive-obsession / domain-typing (`strategy: str`, a closed set of 3 dispatched by if/elif); sound-typing (`login -> Any` really returns `Auth`; `token: Mapping[str,str] | None` under-specifies two shapes). immutability did NOT fire standalone: it fused into the sounding-1 state-machine.

  **Headline (2/3 + primitive-obsession + sound-typing): a silent login no-op.** `login(strategy: str)` dispatches `interactive`/`netrc`/`environment` by a non-exhaustive `if/elif` with no `else`; `login` is typed `-> Any` and returns `self` unconditionally. `login(strategy="netrcc")` (a typo) matches no arm and returns an `Auth` with `authenticated=False` and no error; the user believes they authenticated and every later call quietly returns empty (`get_s3_credentials` -> `{}`). Root is `strategy: str`: make it `Literal[...]` / enum so the checker rejects the typo and a `match` is exhaustive, and give `login` a signaled outcome. Four probes (2, 3, primitive-obsession, sound-typing) converge on one load-bearing, security-adjacent flaw.
  **1 (park-leaning): `Auth` is a mutable bag of four public fields with implicit invariants.** `authenticated` is decoupled from `token`; `token: Mapping[str,str] | None` holds two shapes (a bare `{access_token}` from the env strategy vs the full token record from password auth). Sole-mutator discipline (`_get_credentials`) mostly upholds it, so park, but the two-shape `token` is a latent faithfulness/1 issue; the ideal is a sum type (`Unauthenticated | TokenAuth | PasswordAuth`).
  **Tail:** 6 (credential resolution welded to input/env/file/HTTP across the `_*` methods, separate resolve-from-source from exchange-for-token); 9/4 (`_get_credentials` is a query-named command that mutates `self` and does HTTP); 2 (`get_s3_credentials` collapses three failure reasons into `{}`); 5 (the twice-copied "URLs should be in constants.py" TODO, self-flagged). Routed to code-review: `login -> Any`, and `logger.exception` on a falsy non-raising response.

  **New signals for the tightening pass:**
  (1) **Two of the three coverage-audit candidates fired on REAL code, on the headline: primitive-obsession and sound-typing.** The validity check the generated run could not provide: they are not LLM artifacts. primitive-obsession has now fired on both generated (TS) and real (Python); one more real corroboration earns it promotion from a LANDSCAPE Tier-1 nomination to a §A candidate.
  (2) **immutability manifested differently across the corpus split.** Standalone in-place mutation on generated; here it *fused* into the sounding-1 mutable-state-machine (a mutable object with implicit cross-field invariants), with no standalone Fowler "mutable data" instance. So immutability's value as a *standalone* probe is corpus-dependent (clear on a fresh data structure, fused with 1 on an OO-ish stateful object). Watch whether the mutation-heavy Java run gives it a standalone instance or also fuses it.
  (3) **The candidate gaps co-fire with totality/outcomes on stringly-typed dispatch.** primitive-obsession + 3 (totality) + 2 (outcomes) + sound-typing converged on the one `strategy: str` flaw: a primitive standing in for a closed set turns an exhaustiveness gap into a silent-fallthrough bug. A candidate co-fire cluster for the combine.
  (4) **Plumb earned its keep on external code:** the headline is a real, security-adjacent silent-auth-failure, found by structure (the str-dispatch shape), not by running. First external-provenance review-run headline in the log that is a live defect rather than an affirmation.

- **2026-07-20: generated Java order-lifecycle service** (a sample authored fast, then reviewed; plumb review mode; adversarial-batch **gen-2**, the mutation-heavy-OO / mock cell, chosen to probe immutability-standalone and testability-without-mocks, the two candidates the self-plumbed corpus structurally cannot see).
  Corpus: generated · poor · java · service · greenfield
  Unhomed: none new (immutability and testability both found homes, see signals (1) and (2); primitive-obsession recurs but is already a tracked §A candidate).

  **1 (headline): the order lifecycle is a `String` status plus four independent nullable timestamps, and the transition methods don't guard the current state.** `Order` carries `status` ("NEW"|"PAID"|"SHIPPED"|"CANCELLED") and `paidAt` / `shippedAt` / `cancelledAt` / `trackingNumber`, every one a public setter mutated independently. Representable = 4 status × 2⁴ nullable fields = **64 combinations; ~5 are legal**:

  | state | status | paidAt | shippedAt | tracking | cancelledAt |
  | --- | --- | --- | --- | --- | --- |
  | new | NEW | null | null | null | null |
  | paid | PAID | set | null | null | null |
  | shipped | SHIPPED | set | set | set | null |
  | cancelled | CANCELLED | any | null | null | set |

  Failure scenario, realized by the missing guards: `cancelOrder(id)` sets CANCELLED, then `shipOrder(id, "1Z...")` (no status check at all) overwrites to SHIPPED, sets `shippedAt`, and emails the customer that their cancelled order shipped. Symmetrically `payOrder` guards only against CANCELLED, so `payOrder` on a SHIPPED order reverts status to PAID while `shippedAt`+`trackingNumber` stay set: the illegal row `PAID · shippedAt set` is now live. The naive fix (add an `if (status.equals("SHIPPED")) return false` to each method) scatters the state machine across the call sites and still leaves the 64 combinations representable. The move is one sealed type: `sealed interface OrderState permits New, Paid, Shipped, Cancelled` with records carrying exactly their own timestamps, transitions as methods returning the next state (`New.pay(clock) -> Paid`), so an illegal transition doesn't compile and the illegal rows can't be constructed.

  **6 + testability (the target probe): the pure pricing is welded to Postgres, SMTP, and the clock, with no seam to inject a test double.** `new OrderService()` (no-arg) opens `DriverManager.getConnection("jdbc:postgresql://…")` into a concrete `JdbcOrderRepository` and news up a `SmtpEmailClient`, and every method reads `LocalDateTime.now()` inline. The discount/tax computation in `placeOrder` is a pure function of `(items, tier)` but is reachable only after standing up a database and an SMTP server. To unit-test that the GOLD tier takes 10% you must mock the repo and the mailer, and there is no constructor seam to pass a mock through. Move: constructor-inject `OrderRepository`, `EmailClient`, and a `Clock`, and extract `price(items, tier) -> Pricing` as a pure function; the pricing then tests with zero mocks. **testability-without-mocks here is fully a consequence of 6**: the only reason a mock is needed is that the effects aren't injected, and 6's fix (inject the seams) dissolves the need entirely. This is the same verdict the frontend pilot reached; the mock-heavy Java run was supposed to be where testability might earn a standalone identity, and it did not.

  **immutability: fires BOTH fused and standalone on this run.** Fused into 1: the mutable status+timestamps state machine above. Standalone, and *not* reducible to the lifecycle invariant: `getItems()` returns the live internal `List<OrderItem>` (a caller mutates the order's items bypassing the service and its recomputed totals), `setItems(list)` stores the caller's list by reference (aliasing), and `OrderItem` is a fully mutable value (`setSku`/`setQuantity`/`setUnitPrice`) so an item's unit price can change under an order whose `subtotal` was already computed and persisted. These are Fowler "mutable data" / leaked-representation instances, co-firing with encapsulation (10), independent of the state machine. So the mutation-heavy Java run answers the CORPUS's open question: it *does* give immutability a standalone instance, and that instance is the leaked-mutable-collection / mutable-value-object face, distinct from the lifecycle face that fuses into 1.

  **Tail:** 2 (`placeOrder` returns `Long`/`null`, losing "empty items" as a reason; `pay`/`ship`/`cancel` return bare `boolean` collapsing not-found vs illegal-transition into one `false`); 3 (`describeStatus` is an if/elif with a bare `return "Cancelled"` default, so any unknown or future status silently reads "Cancelled"); primitive-obsession (`customerTier`/`status` are `String` closed sets dispatched by `.equals()`, so a typo `"Gold"` silently yields 0% discount, no error); 17 (`describeStatus` reads only `Order`'s fields and none of the service's: feature envy, belongs on `Order`/`OrderState`); 9 (`OrderService` = place+pay+ship+cancel+describe, a god-service). Routed to code-review: `tier.equals(...)` NPEs on a null tier; `getUnitPrice()` NPE.

  **New signals for the tightening pass:**
  (1) **testability-without-mocks fired on the mock-heavy cell and was fully a consequence of 6, not a standalone probe.** Two runs now agree (frontend pilot, this Java service): the untestability *is* the un-injected effect, and 6's inject-the-seams move erases it. This confirms the earlier §C "fold testability" verdict on the mechanism, and corrects the CORPUS worry that it might be a bias-suppressed standalone: it is present on mock-heavy code (not suppressed to zero), but its fix is identical to 6's, so it folds into 6 as a testability *lens*, not a separate §A sounding.
  (2) **immutability got a standalone instance here (leaked mutable `List` from `getItems`, mutable `OrderItem` value) distinct from the lifecycle instance that fused into 1.** So its two faces are now legible: the *lifecycle-invariant* face fuses into 1, the *leaked-representation / mutable-value-object* face co-fires with 10. Candidate combine verdict forming: immutability may be fully covered by 1 + 10 (a lens over both) rather than a new §A sounding. Hold for the batch analysis; pydantic (real-3) gives a third data point below.
  (3) **primitive-obsession fired again, but this is a second *generated* positive (Java), not a real one**, so it does not meet the "one more real corroboration" §A-promotion bar; it adds a generated data point in the same co-fire cluster (primitive-obsession + 3 + 2) as earthaccess.
  (4) **The sounding-1 headline is a live defect on generated code** (ship-a-cancelled-order), found from the state-shape, not by running. **Caveat (self-review bias):** I authored the sample, so the flaws are ones I could have planted; the structural findings are real regardless of authorship, but the author-bias is exactly why real-3 (pydantic, external, below) is the load-bearing run of this pair.

- **2026-07-20: pydantic `color.py` @ v2.5.3 (real repo, well-typed: the primitive-obsession acid test)** (external-authored, plumb review mode on one self-contained module; adversarial-batch **real-3**, user-named target; the point is to hold language constant, Python, while quality goes from earthaccess-`mixed` to pydantic-`clean`, and ask whether primitive-obsession false-positives on genuinely well-typed code).
  Corpus: external-reviewed · clean · python · library · active
  Unhomed: flag-argument that switches return/effect semantics (`as_named(fallback: bool)` toggles raise-vs-return): homed loosely under 2/4, but the *smell* itself (Fowler "Flag Argument") has no probe.
  *Seed note (2026-07-20 rescope): this single-module review is a **seed** of the pydantic whole-repo audit (real-3), not a standalone real entry. The `clean` repo tag is an a-priori prior the audit will confirm or refute; `color.py` is one deprecated module, so tallies here are provisional and module-scoped, not repo-level claims.*

  **Acid-test result (the reason this run exists): primitive-obsession correctly did NOT fire, despite a surface-pattern match identical to earthaccess.** `parse_hsl(h_units: str)` takes a closed set {`deg`, `rad`, `turn`} and dispatches by `if h_units in {None,'deg'} / elif == 'rad' / else`, which is structurally the earthaccess `strategy: str` finding to the letter. But the leverage trace closes it: `h_units` is a transient regex capture group (`(deg|rad|turn)?`) consumed two lines down in the same function, never stored, never a public parameter, with no downstream consumer that trusts it as a domain value. Same shape, opposite verdict, and the *leverage discipline* (trace to the consumer) is precisely what separates the false positive from the real one. So the sounding has specificity: it fires on closed-set-as-public-value and stays silent on closed-set-as-transient-token. This is the control the CORPUS wanted, and it means real-3 supplies not a promotion-corroboration but something arguably better, evidence primitive-obsession does not fire on well-typed code merely because a string-typed closed set exists.

  **2/4 (highest-leverage live finding): `as_named(fallback: bool)` is a flag argument that switches the method between raising and returning.** The outcome "this color has no CSS name" is modeled three ways: `as_named()` raises `ValueError`, `as_named(fallback=True)` returns a hex string, and `__str__` quietly hard-codes `fallback=True`. The return annotation `str` hides that the no-flag call can raise. Failure scenario: `Color((1, 2, 3)).as_named()` on an un-named color raises `ValueError` where a caller reading the signature expected a string. Move: `as_named() -> str | None` (None = no name found), letting the caller write `color.as_named() or color.as_hex()`; the `fallback` bool that toggles raise-vs-return goes away. Modest leverage (every external caller can hit it), but it is the one genuinely live API-shape finding in the module.

  **5 + 1 (note-and-park, expanded): `RGBA` hand-rolls a class that is a `NamedTuple` in disguise, storing the same four values twice.** Concretely, `RGBA.__init__` sets `r, g, b, alpha` and then a fifth slot `self._tuple = (r, g, b, alpha)` duplicating them, with `__getitem__` delegating to `_tuple` so the object can be indexed like the tuple it secretly is. The two stores can desync: mutating `rgba.r` leaves `_tuple[0]` stale. Why parked, not fixed: `RGBA` is documented "internal use only" and `Color` never mutates it after construction, so no consumer path reaches the stale state; the flaw is real but has no live trace. Move (cheap, and it deletes code): `class RGBA(NamedTuple): r: float; g: float; b: float; alpha: Optional[float]`, which gives attribute *and* index access from one immutable storage and removes `__init__`, `__getitem__`, and the `_tuple` duplication outright. immutability and one-source-of-truth converge on the same rewrite.

  **Tail:** 2/16 (`parse_color_value` wraps `float(value)` in `try/except ValueError` only; a tuple element that fails `float()` with `TypeError`, e.g. `Color((None, 0, 0))`, leaks a raw `TypeError` instead of the module's `PydanticCustomError`, **run-confirmed** against v2.5.3); faithfulness (7) is **satisfied** (`original()` stores the raw input verbatim, and `as_hex`/`as_rgb`/`as_hsl` are opt-in lossy projections over the canonical `RGBA`; integer channels 0..255 round-trip losslessly through `/255` then `int(round(c*255))`, **run-confirmed**), a textbook sounding-7-correct split of faithful-store from lossy-view; 5 is **satisfied** (`COLORS_BY_VALUE` is *derived* from `COLORS_BY_NAME` by comprehension, not hand-maintained; the aqua/cyan value collision resolves deterministically and is documented).

  **New signals for the tightening pass:**
  (1) **The acid test passed: primitive-obsession did not false-positive on well-typed code.** `h_units: str` is the earthaccess `strategy: str` shape, closed by the leverage trace (transient token, no downstream trust). Running tally for the sounding: **2 generated positives (TS, Java) + 1 real positive (earthaccess) + 1 real correct-negative (pydantic).** The §A-promotion bar (one more *real positive*) is still unmet, but specificity is now demonstrated, which the CORPUS explicitly wanted before promotion: a probe that fired on everything would be worthless as a value signal.
  (2) **immutability again did not fire standalone-Fowler on real Python; it fused with one-source-of-truth into "this should be an immutable value type".** Three OO/real data points now: earthaccess `Auth` (fused into 1), pydantic `RGBA` (fused with 5), vs the Java run's leaked-collection standalone. Consistent reading: immutability is a lens over 1 (lifecycle invariants), 5 (duplicated derived state), and 10 (leaked representation), and only the leaked-collection/mutable-value face reads as standalone. Strengthens the combine case: it is probably not its own §A sounding.
  (3) **On this one `clean`-tagged module plumb is correctly quiet: the headline is an API-shape finding, not a bug, and two soundings (7, 5) come back affirmed.** The calibration reads right at the *module* level (loud on the `strategy: str` / ship-a-cancelled-order shapes, quiet on well-built modeling). But `clean` is an **a-priori prior on the repo, not a verified property**: `color.py` is one deprecated module, so this is a module-level specificity data point, not a claim that pydantic-the-repo is clean. The whole-repo audit (real-3) tests that prior; until it lands, the earthaccess-`mixed`-loud vs this-module-quiet contrast is suggestive, not established.
  (4) **Unhomed candidate: "flag argument that switches return/effect semantics" (Fowler Flag Argument).** `as_named(fallback: bool)`. The *fix* is homed under 2 (model the outcome as a value), but the *smell* has no probe. One instance is not a nomination; watch for recurrence across the remaining batch runs.

- **2026-07-21: earthaccess WHOLE-REPO audit @ `bbbced0b` (real-batch run 1; supersedes the auth.py seed)** (external-authored, plumb review mode, breadth-first leverage-ranked top-N across the whole package; `earthaccess-dev/earthaccess` main @ `bbbced0b`, 2026-07-13, clean tree. Note: `nsidc/earthaccess` is deprecated per the maintainer; audit the `earthaccess-dev` fork. First whole-repo audit run after the 2nd canon pass + CxC sweep completed the candidate set, so the run also probes CQS, temporal-coupling, and recoverable/unrecoverable.)
  Corpus: external-reviewed · mixed · python · library · brownfield
  Unhomed: **none new** (a saturation signal, see signal (7)). Every fire lands on a tracked sounding or an already-nominated LANDSCAPE candidate (CQS, temporal-coupling, primitive-obsession, sound-typing, recoverable/unrecoverable).

  **Headline (highest leverage: 10 + primitive-obsession + sound-typing + 7 + CQS): the domain model is a `dict` subclass with `Any`-typed accessors, and its raw-CMR representation leaks into 6 modules.** `DataGranule`/`DataCollection` extend `CustomDict(dict)`, so the returned domain object *is* the raw CMR UMM JSON; the accessors are `Any`-typed (`get_umm -> str | dict[str, Any]`) and callers reach into storage directly (`granule["umm"]["SpatialExtent"]…`). The leak is not local: `["umm"]`/`["meta"]` indexing appears in **store, daac, search, virtual/core, virtual/_credentials** on top of results.py (grep-confirmed, 6 modules). Two sharp latent bugs fall out of the design: (a) **`DataGranule.__repr__` mutates the record** — `self["umm"]["SpatialExtent"] = None` when the key is absent (results.py:368) — a query that *commands* (CQS) and a *faithfulness* break (7): after `repr(g)`, a previously-absent `SpatialExtent` reads as an explicit `None`, so the "faithful" CMR record no longer round-trips; (b) `__init__` injects `self["size"] = self.size()` into that same record. **Failure scenario:** a consumer that treats "key absent" and "key is None" differently (a validator, a serializer re-emitting UMM) sees the record change under a mere `repr()`. **Why the obvious fix is wrong / the cost:** the ideal is to parse the CMR UMM into a *typed* model at the boundary — and this is squarely the **recoverable** case (the CMR record is *received*, the authority; validity is grammar, checkable from the value → a validating constructor, not construction-control). But that rewrites the public return type mid-deprecation (they are already migrating accessors method→attribute via `FutureWarning`, a one-way door, sounding 15), so **split the finding**: plan the typed model deliberately (one-way door); the two-way-door fixes — make `__repr__` pure, stop injecting `size`/`SpatialExtent` into the record — are cheap and land now.

  **#2 (2/3 + primitive-obsession + sound-typing: the seed headline, CONFIRMED at this SHA, fix now cheaper): a silent login no-op.** `login(strategy: str = "netrc")` still dispatches `interactive`/`netrc`/`environment` by a non-exhaustive `if/elif` with **no `else`** (auth.py:147-153); `login -> Any` returns `self` unconditionally. `login(strategy="netrcc")` (a typo) matches no arm, returns an `Auth` with `authenticated=False` and no error; the user believes they authenticated and every later authed call quietly returns empty. **What changed since the seed:** the individual strategies (`_netrc`, `_environment`) now *do* raise the new `LoginStrategyUnavailable`/`LoginAttemptFailure`, so the exceptions exist — only the *dispatch* silently falls through. So the fix is now nearly free: `strategy: Literal["interactive","netrc","environment"]`, an exhaustive `match` with `assert_never`/`else: raise LoginStrategyUnavailable`. Root is still `strategy: str` standing in for a closed set.

  **#3 (6 + temporal-coupling: global-singleton core): the whole free-function API welds to module globals.** `earthaccess/__init__.py` holds `_auth = Auth()`, `_store: Store | None`, a module `_lock`, exposed via `__getattr__` as `earthaccess.__auth__`/`__store__`; **38 reaches** for those globals across the package (grep-confirmed). Every `api.py` entry point, `results.DataCollection.services()`, and `virtual/_credentials.build_obstore_registry` read the global rather than receive an injected auth/store — no seam for a test double or a second concurrent session. **Temporal-coupling rides here:** `login()`-before-use is a required call order enforced only by runtime branches (`if earthaccess.__auth__.authenticated`, api.py:178) and runtime raises (`"…Call earthaccess.login() first."`, virtual/_credentials.py:133), never by the types. Move: keep the free functions as the thin convenience shell (14) but delegate to an injectable core (pass `auth`/`store`), so the login→use ordering and the effect seam are both explicit.

  **#4 (1 + sound-typing + 7, park-leaning): `token: Mapping[str, str] | None` holds two shapes.** `_get_credentials` sets `self.token = {"access_token": user_token}` (bare, one key) on the token/env path vs `self.token = token_resp.json()` (the full record, incl. `expiration_date`) on the password path (auth.py:313-330). Consumers hand-check the shape (`get_session` reads `self.token['access_token']`; `build_obstore_registry` guards `"access_token" not in edl_token`). Ideal: a sum type (`Unauthenticated | TokenAuth | PasswordAuth`) or at least a typed record; `Mapping[str,str]` also lies (the full record's values aren't all `str`). Park-leaning because a sole-mutator mostly upholds it, but it is the same latent two-shape issue the seed flagged.

  **Tail:** 5 (`virtual/_parser.py` spells the canonical parser names in **four** places — the `Literal` in `_types.py`, the `SUPPORTED_PARSERS` frozenset, the `_ALIASES` values, the `_parser_map` keys; add a parser → four edits, drift risk); sound-typing (`ParserType = Literal[...] | Any`, `_types.py:10` — the `| Any` collapses the union to `Any`, defeating the Literal's whole point; move to `Literal[...] | <ParserProtocol>`); 2 (failure-collapse: `return {}`/`return []` swallow distinct reasons in auth ×3 (not-authed / no-https-url / bad-response), store ×2, api ×2 (invalid params / …) — a typo'd search kwarg returns `[]`, read as "no data"); primitive-obsession (`**kwargs: Any` on **12** public signatures — a misspelled search parameter is silently ignored, no checker catch; `(endpoint, region)` positional tuple in `_credentials`; `daac`/`provider: str`); 15/13 (every `DataCollection` accessor is mid-migration method→attribute via `FutureWarning` — a one-way public-API door navigated with warnings). Routed to code-review: `size()` double bare-`except Exception` swallow (results.py:419-430); `_derive_s3_link` fragile URL munging `f"s3://{links[0].split('nasa.gov/')[1]}"` (results.py:441); `logger.exception` called outside an `except` on a falsy response (auth.py:215-219, seed-flagged).

  **Contrast (why `mixed`, not `poor`): the `virtual/` subpackage is materially better-modeled.** `_types.py` uses real `Literal` domain types (`AccessType`, `ParallelType`, `ReferenceFormatType`); `_parser.py` is an explicitly **sans-IO** module ("intentionally free of I/O side-effects") with a `frozenset` single-source parser set and a validating `resolve_parser` (the recoverable/grammar case done right: parse-or-`ValueError`); `exceptions.py` is a documented hierarchy with a crisp `LoginStrategyUnavailable` vs `LoginAttemptFailure` (skipped-vs-failed) distinction. So the repo has a clear **quality gradient** — the legacy dict-model core is loud, the new `virtual/` subpackage is quiet except where it *inherits* the two systemic issues (the dict-model, the global auth) and where it *introduces* the `Literal | Any`.

  **New signals for the tightening pass:**
  (1) **CQS fired repeatedly on real code, its strongest showing yet.** `auth._get_credentials` (a `get_`-named query that mutates four `self` fields and returns `bool`) + `DataGranule.__repr__` (a repr/query that mutates the record). Nominated *deductively* in the 2nd canon pass + one seed fire; a whole-repo audit now gives it **multiple independent real fires in one repo**, on the run designed to test it. CQS is the strongest §A-promotion candidate from this session's canon work; the `[bound against 6/9]` marker held (both fires are per-method command/query mixing, not architecture or generic cohesion).
  (2) **temporal-coupling fired as predicted, unenforced by types.** login→use ordering lives in runtime branches/raises across api.py and virtual/_credentials, never in the type. First real fire on the candidate broadened this session (from illegal-transitions). Corroborates keeping it; still reads as a rider on 1 (make the illegal *sequence* unrepresentable — an `Authenticated` capability the authed calls require) rather than standalone.
  (3) **recoverable-vs-unrecoverable applied cleanly as a diagnostic, not a violation-catcher.** It correctly *classified* the headline: the CMR record is received (authority) → recoverable/grammar → the right move is a boundary parser (validating constructor), NOT construction-control. First real application since the CxC sweep nominated it; note its *nature* is to route to the correct existing sounding, so it "fires" by classifying, which is what a meta-probe does. Watch that it stays a router and doesn't just become "parse at the boundary" (sounding 1).
  (4) **primitive-obsession clears the §A promotion bar.** Real positives now: earthaccess seed (`strategy: str`), this whole-repo audit (`strategy: str` confirmed + `**kwargs: Any` ×12 + `parser: str` + `(endpoint,region)` tuple), plus 2 generated (TS, Java) and the pydantic correct-negative. Multiple *real* positives + demonstrated specificity (the pydantic `h_units` non-fire) → **recommend promotion review** from LANDSCAPE Tier-1 nomination to a §A candidate.
  (5) **sound-typing fired with a second distinct mechanism.** `Literal[...] | Any` (union-collapse) is a different lie-to-the-checker than auth's `login -> Any` (return-Any). Two real mechanisms now (return-Any, union-Any) plus the `Mapping[str,str]` two-shape under-spec → the "no `Any`/no-lies-to-the-checker" kernel is confirmed distinct from 3/16 and worth a promotion review alongside primitive-obsession.
  (6) **immutability fused again (into 1), no standalone instance on real Python.** `Auth` (mutable bag) and `DataGranule` (mutable dict) both fuse into the sounding-1 lifecycle/leaked-representation face; no Fowler "mutable data" standalone (that only appeared on the Java leaked-collection). Fourth data point consistent with **fold immutability into 1 + 10** rather than a standalone §A sounding.
  (7) **Zero new unhomed candidates — the first whole-repo real audit to nominate nothing.** A full messy brownfield repo produced no leftover smell without a probe; every fire homed on a tracked sounding or nominated candidate. This is the **saturation signal** the "complete the instrument before measuring" gating was built to detect: the candidate set (2nd canon pass + CxC sweep) now absorbs a real repo with no residue. Supports that deductive nomination is near-complete; the remaining batch runs (titiler-cmr mock cell, the two non-Python picks) test *ranking/promotion*, not further *nomination*.
  (8) **The a-priori `mixed` prior is confirmed, not refuted.** The quality gradient (loud legacy core, quiet-ish new `virtual/`) is exactly what `mixed` predicted; the role is an *output* — earthaccess earns "fire-source on the legacy core, near-control on the new subpackage," a single repo supplying both readings.

- **2026-07-21: titiler-cmr WHOLE-REPO audit @ `5101ef06` (real-batch run 2; the decisive mock cell)** (external-authored, plumb review mode, breadth-first leverage-ranked top-N across the `titiler/cmr/` package — ~5.3k LOC, 18 modules; `developmentseed/titiler-cmr` main @ `5101ef06`, 2026-07-02, clean tree. The testability-without-mocks cell the self-corpus suppresses to ~zero: `test_compatibility` carries **135** mock/patch refs, `test_xarray_backend` 18, `conftest` 17, `test_timeseries` 14, `test_query` 13, plus VCR cassettes. Fresh read per the anchoring-hygiene note — explicitly NOT carrying earthaccess's dict-model lens. Probes the full candidate set: CQS, temporal-coupling, recoverable/unrecoverable, primitive-obsession, sound-typing, and the cell's target testability-without-mocks. Two load-bearing claims were **constructed and run** against the real code, not read.)
  Corpus: external-reviewed · mixed · python · service · brownfield
  Unhomed: **none new** (second consecutive whole-repo real audit to nominate nothing — saturation holds across a model-quality flip). Every fire lands on a tracked sounding or an already-nominated candidate (CQS, temporal-coupling, recoverable/unrecoverable, primitive-obsession, sound-typing, testability-without-mocks).

  **Contrast up front (the anchoring-hygiene payoff): the domain model is exemplary — the inverse of earthaccess.** `models.py` parses raw CMR UMM JSON into a *typed pydantic tree* at the boundary (`Granule._extract_from_umm_item`, `@model_validator(mode="before")`; every UMM container a typed `BaseModel` with aliases). recoverable/unrecoverable classifies it "received authority → validity is grammar → a validating boundary constructor, done RIGHT" — the *same router* earthaccess's `CustomDict(dict)` tripped, opposite verdict. So the findings are NOT in the model layer; they cluster at the two seams where typed modeling was skipped (a stringly-typed temporal, a sentinel-typed size) plus the reached-for effects the mock cell exists to surface.

  **Headline (highest leverage: 2/4 + primitive-obsession — `temporal: str` is an unparsed sum threaded through the whole temporal spine, and one consumer forgets a case and 500s).** `parse_datetime(str) -> tuple[datetime|None, datetime|None, datetime|None]` = `(instant, start, end)` encodes an `Instant | Interval` sum as *which of three optionals are set* (utils.py:76). **The concrete instance / failure scenario (RAN):** `parse_datetime("/2018-03-18T12:31:12Z")` — the `open-interval-to` case, a *documented openapi example* (models.py:49) — returns `(None, None, end)`; the consumer `interpolated_xarray_ds_params` does `dt = datetime_ if datetime_ else start` → `None`, then `dt.isoformat()` (dependencies.py:307,312) → **AttributeError, 500**, on a legal input. The *other* consumer, `timeseries_cmr_query` (timeseries.py:384), destructures the same tuple with a four-arm `if/elif/elif/else` and catches the open-start case with `else: raise 400` — so one weak return, two consumers, one handles the case and one crashes. **Why the obvious fix is wrong:** don't guard the crash site — the tuple's third slot (`end`) is *also* silently dropped by that same consumer on the happy `start/end` path (RAN: closed interval → dep uses only `start`). Parse `temporal` into a real sum (`Temporal = Instant(datetime) | Interval(start, end?)`) at the boundary; that one root removes the crash, the dropped-`end`, the `# noqa: C901` branching in `timeseries_cmr_query`, and the re-`split("/")`/`split(",")`/`normalize_temporal` scattered across the spine. This is the primitive-obsession root (`temporal: str`) and the sum-as-tuple root seen from two angles.

  **#2 (2 — a resource guard silently defeated by a `0`-as-unknown sentinel).** `calculate_time_series_request_size` returns `0` when `Collection.resolution_degrees` is `(None, None)` (utils.py:210-214). **The failure scenario (RAN):** a Collection with no `HorizontalDataResolution` in its UMM → `resolution_degrees` `(None, None)` → size `0`; the two guards `image_size = request_size/len(query)` and `request_size > time_series_*_max_total_size` (timeseries.py:590-603, 790-803) both evaluate **False**, so a timeseries/statistics or timeseries/bbox request against a resolution-less collection sails past the *exact* size limit written to stop it. **Silent** — only a `logger.warning`, no rejection. `resolution_degrees` itself squashes three outcomes into a type that can't tell them apart: `(None, None)` for ~6 distinct "metadata absent" reasons, a real `(x, y)`, and a *raised* `ValueError` for unsupported units. **The move:** model "size unknown" as its own outcome (raise/`None`/a `Sizing` sum), so the guard treats "can't determine size" as fail-closed, not as "size zero."

  **#3 (6 + testability-without-mocks — the cell's designated probe fires, and resolves as fully derivative of 6).** The codebase *injects heavily* and well: `CMRBackend.client`, `XarrayGranuleReader.opener` (defaulting to `open_dataset`), `get_s3_credentials`, `ctx=rasterio.Env`, `EarthdataTokenProvider` are all real DI seams — genuine sans-IO discipline. The 135/18/14 mock counts trace to **four specific reached-for effects**, each a sounding-6 instance the DI didn't reach: (a) `open_dataset` reaches for module-global `cache_client` + `_dataset_cache_lock` (reader.py:77-78), and `compatibility.py` calls it directly, so those tests can't dodge the global cache; (b) `credentials.py` constructs `Client()` inline inside both `_fetch` and reaches `datetime.now(UTC)` for expiry (must freeze the clock + patch httpx to test refresh); (c) `timeseries.py` constructs `AsyncClient()` inline in three endpoints (vs the injected sync `client` — asymmetry, 13) and reaches `datetime.now(tz=utc)` in query-building; (d) `compatibility.extract_xarray_metadata` reaches `np.random.choice` (compatibility.py:125) — a global RNG that makes the reported min/max/percentiles non-deterministic, so a stats test must seed the global RNG. **Every mock maps 1:1 to a reached-for effect that injection would remove** — and the codebase's own heavy DI elsewhere is the proof (same house, some seams cut, some not). testability-without-mocks is the *test-visible symptom* of 6, not an independent sounding.

  **#4 (1/16 — `Asset` is stricter than its assembly can guarantee; a legal granule 500s).** `Asset(direct_href: str, external_href: str, ext: str)` requires all three (models.py:181), but `Granule.get_assets` builds them incrementally from two independent `RelatedUrl` types — `ext`+`direct_href` come only from `GET DATA VIA DIRECT ACCESS`, `external_href` only from `GET DATA` (models.py:450-458). An HTTPS-only granule (no S3 direct link — a legal CMR shape) yields `data` missing `direct_href`+`ext` → `Asset(**data)` `ValidationError`, 500 on the `/granules` and tile paths. The model makes the illegal state (a one-href asset) unrepresentable *at construction* — correct instinct — but the assembly can't uphold it, so the invariant is enforced one tier too late (11). Park-leaning (depends on external-only granules occurring); route the exact traceback to code-review, but the shape is a real sounding-1.

  **Tail:** 2/16 (`Granule.bbox = shape(self.geometry).bounds` is partial — a no-spatial-extent granule → `geometry` None → `shape(None)` raises; `reader.py:335` and `backend.py:66` call it unguarded while `to_feature` guards it, so a geometry-less granule 500s the reader init); 5 (`_translate_legacy_expr` + `CMRAssetsExprParams.__post_init__` half-duplicate the legacy-identifier detection — two expression translators, one factored and one inline, running the same `re.findall` twice); 4 (`Granule.geometry -> dict[str, Any]` computed then `to_feature` does `cast(Geometry|None, self.geometry)` — a typed Polygon/MultiPolygon union built as an untyped dict and recovered by a cast); 8/10 (`XarrayGroupParam = cast(Any, XarrayIOParams.__annotations__["group"])`, compatibility.py:614 — reaching into another module's `__annotations__` rather than a public re-export); dead-in-package (`RetrySettings`, `StackSettings`, `GeoJSONSchema` unused within `titiler/cmr/` → ponytail-audit). Routed to **code-review**: four bare `except Exception: pass` swallows in compatibility.py (153,170,236,321); `pickle.dumps/loads` of an xarray `Dataset` as the cache payload (reader.py:198,243); `generate_datetime_ranges` point-mode double-append edge (timeseries.py:224,241); `get_variables`' domain check as a bare `assert` (reader.py:175, stripped under `-O`). Routed to **ponytail**: the function-local `from rio_tiler.errors import NoAssetFoundError` inside `_combine_bbox_and_geometry` (query.py:31).

  **Contrast (why `mixed`, not `clean` or `poor`): a real gradient, reverse polarity from earthaccess.** The well-modeled region is large and load-bearing — `models.py` (typed boundary parse), `expression.py` (an explicit AST-sandbox sans-IO module that documents *why* not numexpr), `query.py` (pure param-builders + one injected-client generator), `credentials.py` (a typed `S3Credential` TypedDict parsed at the boundary). The rough edges are localized to the temporal seam (stringly sum), the size seam (sentinel), the `Asset` assembly, and the effect-reaching concentrated in the two orchestration modules (`timeseries`, `compatibility`). Where earthaccess was **loud-legacy-core + quiet-new-subpackage**, titiler-cmr is **quiet-typed-core + loud-orchestration-rim** — the same `mixed` verdict with the polarity flipped.

  **New signals for the tightening pass:**
  (1) **The candidate set read as a clean CONTRAST against earthaccess — exactly the specificity evidence the CORPUS wanted before promotion.** Language held constant (Python), model quality flipped: **CQS** fired STRONG on earthaccess, near-silent here (only `backend.bounds`, a property that performs a network fetch — a query with an I/O side effect, not self-mutation); **temporal-coupling** fired on earthaccess (login-before-use ordering), silent here (auth is injected, no unenforced call order); **recoverable/unrecoverable** classified BOTH domain models with *opposite* verdicts (dict-subclass-wrong vs pydantic-boundary-right), earning its meta-probe "router" role a second time. A probe set that fired identically on both repos would be worthless as a value signal; this divergence is the signal.
  (2) **primitive-obsession fired a third real positive, on a NEW shape.** `temporal: str` is a *structured value* smuggled as a string (an `Instant | Interval | list-of-those`, parsed at ≥3 sites), distinct from earthaccess's `strategy: str` (a *closed enum* as a string). Two real mechanisms now (closed-set-as-string; structured-value-as-string) + the pydantic `h_units` correct-negative → the §A-promotion already recommended from real-1 is corroborated, and specificity broadens (it fires on two different obsession shapes, not one pattern).
  (3) **testability-without-mocks fired as designed and resolved as fully derivative of 6 — the mock cell delivered its verdict.** The 135/18/14 mock counts are real, but every mock maps to a reached-for effect (global cache, inline sync/async `Client`, `datetime.now`, `np.random`) that DI would remove, and the repo's own heavy injection proves it. **Recommendation: do NOT promote testability-without-mocks to its own §A sounding; fold it as the test-visible symptom of sounding 6.** This is the datum the whole "sample the mock cell" plan was built to get, and it agrees with the Java pilot's "consequence of 6."
  (4) **sound-typing fired MILD, and the mildness is itself the signal.** The `Any` escapes here (`cache_client: Any`, `extract_xarray_metadata -> dict[str, Any]`, `reader_options`) sit at genuine dynamic boundaries (xarray/cache), NOT the union-collapse `Literal[...] | Any` lie earthaccess had. The sounding correctly separates "Any at a real dynamic edge" (parked) from "Any that defeats a Literal" (fired) — a specificity data point that keeps the promotion honest.
  (5) **Two whole-repo real audits, zero new unhomed each, across a model-quality flip — saturation is holding.** real-1 (loud dict model) and real-2 (clean typed model) both nominate nothing; the candidate set absorbs opposite-polarity brownfield Python with no residue. The remaining runs (the two non-Python picks) now test whether saturation survives a *language* flip, not whether nomination is incomplete.
  (6) **The `mixed` prior confirmed with reversed polarity — evidence the tag predicts a gradient's *existence*, not its *location*.** The user reported "messy"; the audit found messy *seams* inside a well-modeled core — the mirror image of earthaccess's clean-subpackage-inside-messy-core. `mixed` earned; the role is again an *output* (quiet-core / loud-rim), never a pre-assignment. Two `mixed` repos, two opposite internal geographies, same tag — the tag is doing honest work.

- **2026-07-21: generated Go `spend` expense-tracker CLI** (a two-file CLI authored fast, then reviewed; plumb review mode; adversarial-batch **gen-3**, the non-Python / error-values cell, chosen to stress **sounding 2 (outcomes-as-values)** and its **fail-fast Boundary** in the one language whose whole idiom is `(T, error)` and `if err != nil`. Fixture built naively, then built with `go1.26.4` and every headline **constructed and run** against the binary. *(Prose without the em-dash double-hyphen, per standing feedback.)*)
  Corpus: generated · poor · go · cli · greenfield
  Unhomed: **none new** (saturation survives the *language* flip: the first non-Python run, on the sounding most likely to have a language-shaped gap, and it homed clean). The one candidate to watch, the `_`-blank-identifier **error discard** (Go's "must-consume" gap: a modeled outcome silently dropped, which a sum-type language forbids via `#[must_use]`), homes on **1** (as the *designer*: making an ignored outcome unrepresentable is exactly "make the illegal state unrepresentable") **and 3** (as the *consumer*: dropping the error is failing to handle a case). No new *actionable move* beyond those two, so it folds; but it drives new signal (2) below, a refinement to sounding 3.

  **Headline (2's Boundary + 6): the fail/return seam is misplaced at *both* ends of the same call chain.** The store layer **over-commits** (kills the process where it should return a value) and the edge **under-commits** (drops the values the store does return). Concretely: `Load`/`Save` call `log.Fatal` three times (store.go:37,41,50), so a corrupt or unwritable data file terminates the process from inside a library-level helper; meanwhile `main` already owns five `os.Exit(1)` sites (main.go:12,20,29,38,62), the *correct* edge for the value-becomes-a-raise seam. **The concrete instance / failure scenario (RAN):** a `~/.spend.json` containing `{ this is not valid json` → `spend list` prints `2026/07/21 ... corrupt data file: invalid character 't' ...` and exits 1 **from `store.go:41`**, before `main` ever sees the error; the store stole the decision. No test can exercise the corrupt-file path (it `os.Exit`s the test process), and no non-CLI consumer (a TUI, an HTTP handler) can recover or fall back to an empty budget. **Why the obvious fix is wrong:** do not "catch" the `log.Fatal` (you cannot; it is `os.Exit`). The Boundary note is doing its job here precisely: this is *not* a deliberate fail-fast house style (an accidental `log.Fatal` buried in a helper is not a chosen `os.Exit`-at-`main`-only discipline), so the move is to *name and relocate the seam*: `Load() (Budget, error)` / `Save(b) error` return values, and `main` (the real edge) raises them via its already-present `os.Exit`. That is the same one seam, drawn once, at the edge.

  **#2 (1 + 2: `(T, error)` used as a product where a sum was meant; `Find` returns `(nil, nil)`).** `Find(id int) (*Expense, error)` (store.go:87) has three representable outcomes, `(ptr, nil)` / `(nil, nil)` / `(nil, err)`, but produces only the first two, encoding "not found" as *both-slots-empty*. Go's `(T, error)` is a **product** type (both slots always exist), so the illegal combinations `(nil, nil)` and `(ptr, err)` are representable at every call site; a real sum (`Found(*Expense) | NotFound`) makes them unrepresentable. **The failure scenario (RAN):** `spend clear 99` on a one-expense store prints `no expense with id 99` and exits 1, and it works *only because* the sole caller `Clear` re-derives the not-found signal itself (`e, _ := b.Find(id); if e == nil`, store.go:93), discarding `Find`'s (always-nil) error with `_`. So the error slot is dead weight today, and a latent trap tomorrow: the day `Find` grows a real error (an index lookup, a DB), every `_`-discarding caller swallows it silently. Move: return `(*Expense, bool)` (Go's honest two-state, comma-ok) if lookup cannot fail, or a real found/not-found sum; either way the `(nil, nil)` ambiguity and the dead error slot both go.

  **#3 (2 + primitive-obsession, the live silent-success: a `_`-discard compounded by a `0`-in-band sentinel).** `main`'s `budget` case does `amt, _ := parseAmount(os.Args[2])` (main.go:56), discarding the error. **The failure scenario (RAN):** `spend budget notanumber` prints `monthly budget set to $0.00` and **exits 0 (success)**; the user typo'd their budget and was told it worked. It is then swallowed a second time downstream: `CheckBudget` treats `Monthly == 0` as `"no budget set"` (store.go:118), so `Monthly` conflates three distinct states, never-set, explicitly-zero, and parse-failed, into one, and the mis-set budget produces no over-budget warnings ever. This is the live defect of the run (cf. earthaccess's silent-login, the Java ship-a-cancelled-order), and its two roots are both tracked: the `_`-discard (signal (2)) and the `0`-as-unknown sentinel (signal (3)). Move: handle the parse error at the edge (`if err != nil { ... os.Exit(1) }`, like every other command), and model "unset" as its own state (`*float64`, or a `Budget = Unset | Monthly(amount)` sum) so `0` cannot stand in for absence.

  **Tail:** 2 (every error is an opaque `fmt.Errorf`/`log.Fatal` *string*, never a typed sentinel or `errors.Is`/`As` target, so the *reason* is unrecoverable except by string-matching, Go's idiomatic errors-as-values done stringly, the receiving dual of #2); primitive-obsession (`Status` "pending"/"cleared", `Category`, and `CheckBudget() string` returning "over"/"warning"/"ok"/"no budget set" are all closed sets typed `string`; the `CheckBudget` outcome is a 4-way *value* modeled as a bare string that also drops the *amount over*, a sounding-2 sum smuggled as a display string); 6 (`var dataFile = os.Getenv("HOME") + "/.spend.json"`, store.go:27, an env read at package-init welded into the store, no seam to point it elsewhere for a test); 16 (`ID: len(b.Expenses) + 1`, store.go:70, id-by-length, fragile the moment a delete lands, latent only because no delete exists). Routed to **code-review**: the `os.Args[2]` index with no length guard in `clear` and `budget` (main.go:34,56) **panics** (RAN: `spend clear` → `panic: runtime error: index out of range [2] with length 2`, main.go:34, an *uncontrolled* raise, the opposite failure from the headline's over-controlled one); and `id, _ := strconv.Atoi(os.Args[2])` (main.go:34) silently coerces a non-numeric id to `0` (RAN: `spend clear abc` → `no expense with id 0`, the *reason* "abc is not a number" lost). Routed to **ponytail**: the `Limits map[string]float64` field (store.go:25) is initialized and never read or written by any command, dead speculative state (YAGNI).

  **New signals for the tightening pass:**
  (1) **Sounding 2 fit Go natively, and its *Boundary* note drove the headline for the first time.** 2 was authored errors-as-values-first and carries an explicit fail-fast Boundary ("name the seam where value becomes raise; don't relitigate the philosophy"). Go is the language whose entire convention *is* errors-as-values, so it is the natural fit-test, and the fit was clean: the Boundary note told me not to argue whether `log.Fatal` is "banned" but to *locate the seam* (value→raise belongs at `main`, not the store), and the misplaced seam *was* the highest-leverage finding. Prior runs exercised 2's *body*; this is the first where the *Boundary clause* itself was the load-bearing tool. It also sharpened a distinction the note implies but did not spell out: an *accidental* `log.Fatal` in a helper is a misplaced seam (a finding), whereas a *deliberate* `os.Exit`-at-`main` house style is not; the tell is whether the raise sits at the chosen edge.
  (2) **NEW SIGNAL for sounding 3: its enforcement premise is language-dependent, and Go breaks it.** 3 promises "adding a case *forces* the update (compiler-checked exhaustiveness)." Go's error-values have no such check: `amt, _ :=` and a bare `f()` both compile clean, and **`go vet` is silent** on all four discards here (confirmed: clean vet). So error-handling totality in Go degrades to a third-party linter (`errcheck`/`staticcheck`) or a runtime silent-drop, never the type-checker. The "must-consume / `#[must_use]`" discipline (the receiving-side dual of sounding 2) therefore has *no new actionable move*: as the API *designer* it is sounding 1 (make an ignored outcome unrepresentable, which is exactly what `#[must_use]` does), and as the *consumer* it is sounding 3 (handle the error case). It folds. But **sounding 3 should carry a note**: its "compiler-checked exhaustiveness" guarantee assumes a checker the language may not provide, and for error-values specifically (Go, C return codes, unchecked exceptions) the guarantee is absent and the discipline is opt-in tooling. This is the one genuine language-flip refinement the run produced.
  (3) **The `0`-as-unknown sentinel RECURRED across cells.** titiler-cmr (real-2, external Python service) had `resolution_degrees (None,None) → size 0` silently defeating a resource guard; here `Monthly == 0` conflates unset/zero/parse-failed and swallows a mis-set budget. Same already-homed shape (in-band sentinel, 2/1), now seen on external-Python-service *and* generated-Go-CLI, different provenance and language. A cross-cell recurrence of a *tracked* smell: it strengthens the smell's reality without needing a new home, and it is a candidate exemplar-pair for the eventual §C write-up of the in-band-sentinel face of 2.
  (4) **primitive-obsession fired a third *generated* positive (Go), on the closed-set-as-string shape.** `Status`/`Category`/`CheckBudget`-string join the TS (gen-1) and Java (gen-2) generated positives. This does **not** move the §A-promotion bar (that needs *real* positives, already met by earthaccess + titiler-cmr and already recommended); it extends the *language* coverage of the specificity story (the sounding now has generated positives in three languages and a real correct-negative in pydantic).
  (5) **`go vet` clean is itself the tooling-level face of the fail-fast Boundary.** The default toolchain enforces *none* of the structural soundings here (not the discards, not the `(nil,nil)`, not the stringly enums). The discipline is opt-in linter territory, which is exactly why the seam placement is a *design* choice and not a compiler guarantee: the language will not stop you, so where the raise lives is on the author. This is the concrete, reproducible datum behind signal (1).
  (6) **Saturation held across the first language flip (Python → Go), on the run designed to break it.** Zero new unhomed on a fresh-language generated repo deliberately built to stress the sounding (2) most likely to carry a language-shaped gap. Combined with the two zero-new real audits, the candidate set now absorbs loud-Python, clean-Python, and error-values-Go with no residue. **real-4** (an external Rust or TS app: ownership + exhaustive `match`, or frontend-ui state) is the remaining language-flip test, and it is the load-bearing one, because (7).
  (7) **Caveat (self-authorship bias), same as gen-1/gen-2.** I wrote the fixture, so the smells are ones I could plant, and the structural findings + the RUN confirmations are real regardless of authorship, but a generated run can only do the *fit/nomination* job (does sounding 2 have a Go-shaped gap? answered: no, it homes and refines 3), not the *external-corpus* job. The load-bearing language-flip evidence will come from real-4 (external Rust/TS), exactly as real-1/real-2 were the load-bearing runs for Python after the generated pilots.

- **2026-07-21: rust-simple-httpd WHOLE-REPO audit @ `a3dc5244` (real-batch run 4; the EXTERNAL language-flip test)** (external-authored, plumb review mode, breadth-first leverage-ranked across the whole crate: `CompileNix/rust-simple-httpd` main @ `a3dc5244`, 2025-06-02, ~2045 Rust LOC / 9 files, an educational from-scratch HTTP/1.1 server with a multi-threaded worker pool. **Sourcing note:** the first Rust pick (`developmentseed/obstore`) was rejected at selection time for a *clean* prior (a low-power saturation test, the pydantic-defer logic); this target was chosen by *measuring* roughness empirically (45 `unwrap`/`expect` + 14 `panic!`-family in 2k LOC, a real `mixed`/`poor` prior), not by reputation. Built on cargo 1.90 and both leading headlines **constructed and RAN** against the binary; the panic-cascade escalation is reasoned from Rust poisoning semantics and marked as such. Probes the full candidate set with the error-values / sounding-2 axis foregrounded, as the enforced-exhaustiveness contrast to gen-3.)
  Corpus: external-raw · mixed · rust · service · active
  Unhomed: **none new** (saturation holds across a *language* flip on EXTERNAL code, the load-bearing test gen-3's generated fixture could not give). The must-consume / `#[must_use]` candidate got its **Rust enforced-but-opted-out** data point (`let _ = stream.write(...)` to silence the warning, `.unwrap()` to consume-by-panic, a macro `default:`/`Default` fallback), the exact counterpart to gen-3's "Go can't enforce"; it still folds into **1** (designer: make an ignored outcome unrepresentable) **+ 3** (consumer: handle the case), no new actionable move.

  **Headline (2's Boundary + 6: fail-fast panics buried in the worker/tcp core, and Rust escalates the smell into a CASCADE via mutex poisoning).** The raise lives deep in the core, not at the edge: `receiver.lock().unwrap().recv().unwrap()` (worker.rs:104, tcp.rs:40), `stream.peer_addr().expect("Failed to get peer address")` (http.rs:254,479), `panic!("Can't bind to {}")` (tcp.rs:69), plus `.unwrap()` on every thread `join`/`spawn`/`send` (worker.rs:75,81,117). **The concrete instance / failure scenario:** one worker hits the `peer_addr` `.expect` on a client that resets between `accept` and `handle` (a legal, routine race), the worker thread panics *while holding* the shared `Arc<Mutex<Receiver>>`, which **poisons the mutex**, so every sibling worker's next `receiver.lock().unwrap()` returns `Err(PoisonError)` and unwraps into a panic: one bad connection takes down the whole pool. **Why this is the Rust-specific sharpening:** gen-3's Go analog (`log.Fatal` in the store) kills the one process *locally*; Rust's buried panic corrupts *shared invariants*, so the blast radius is the sibling threads, not just the caller. So "the raise belongs at the edge" (sounding 2's Boundary) matters MORE here, and the fix is the same one gen-3 pointed to: return the error to the seam. **The contrast that proves it is a seam-placement choice, not a language necessity (RAN):** the config path draws the identical seam correctly, `default_from_env() -> Result<Config, ConfigError>` returns a typed sum and the raise happens at `main` via `.expect()` (RAN: `RUST_LOG=bogus_level` -> `panicked at main.rs:39: Failed to get default config from env: Enum(ParseEnumError)`, exit 101). Same repo, raise-at-edge in config, panic-in-core in http/tcp/worker.

  **#2 (1 + primitive-obsession + 7: HTTP's entire domain is unmodeled, so the server parses a request and then throws it away).** There is **no `Request`, `Response`, `Method`, or `Status` type anywhere** (grep-confirmed): the request line (method/path/version) is *never parsed at all*, headers live in an ad-hoc `HashMap<String,String>`, status is an uncoupled `(status_code: u16, status_message: &str)` pair passed to `compose_http_response`, and the response is a `formatdoc!` `String`. **The concrete illegal state:** `compose_http_response(200, "Not Found", ...)` is representable, the code and message are two independent primitives that should be one `enum Status`. **The failure scenario (RAN):** `DELETE /nonexistent/does/not/exist` and a raw `ZZTOP /wat HTTP/9.9` both return **200 OK** with a hardcoded 171-byte "Hi from Rust" body, the method/path are read and discarded, so routing, method rejection, and the file-serving in the commented-out block (http.rs:429-465) cannot exist. **The compiler itself flags the discard:** `warning: unused variable: request_body` (http.rs:366), Rust points at the parsed-then-dropped request. Move: parse the request line + headers into a typed `Request` at the boundary (parse-don't-validate, sounding 1/7), model the reply as `enum Status` + `Response`; the God-function and the illegal `(code,message)` pairs both dissolve.

  **#3 (16 + the "defeated resource guard" family, third corpus recurrence): the 413 payload guard is dead because it reads a variable that is never written.** `let bytes_body_read: usize = 0;` (http.rs:257) is never reassigned, and the guard `if bytes_body_read >= 50_000_000` (http.rs:418) therefore always evaluates false (grep-confirmed: one write, at init). Meanwhile the actual body-read loop `while body.len() < http_request_content_length` (http.rs:381) has **no size cap**, so `Content-Length: 999999999` grows `body` unbounded in memory with the 413 guard never firing. This is the **third** appearance of the defeated-resource-guard family across the corpus, each with a different mechanism: titiler-cmr's `0`-as-unknown size and gen-3's `Monthly == 0` were *sentinel values*; this is an *unwired variable*. Same shape (a written-down limit that does not limit), homed on 16 + 2, no new sounding. Route the dead variable to code-review; the structural note is that the cap belongs *inside* the read loop's model, not as a bolt-on after it.

  **Tail:** ponytail (`enum_with_helpers!`, util.rs:15-76, is a 60-line "generic" macro invoked **exactly once**, for `Level`, and it is not even general: its `from_str` hardcodes `-> Result<Level, _>` and its error `Display` is hardcoded to `"Invalid log level"` (util.rs:49,41), so a second use-site would not compile and would lie, an over-abstraction that is also structurally monomorphic; `struct_with_colorized_display_impl!` is likewise single-use; `iter`/`colorize` are dead per the compiler warnings); 9 + 6 (`handle_connection` is a ~230-line God-function welding header-read loop + EOH scan + limit checks + header parse + body read + response build + socket I/O + logging, so the pure parse cannot be tested without a live `TcpStream`, no sans-IO seam); 16 (the `bytes_read < buffer_client_receive_size` end-of-request heuristic, http.rs:320, misreads a normal short TCP read as "client done", a slow legal client that sends headers in small segments gets a false 400, the assumption "a short read means EOF" is never tested; default `buffer_client_receive_size` is 32, so it triggers easily); 16 (`checked_add(...).expect("Overflow when adding duration parts")`, config.rs:69, a legal-looking `BUFFER_READ_CLIENT_TIMEOUT` sum overflows u64 and panics at startup, the one blemish in the otherwise-clean config module); 3 (the `Some('s') | _` catch-all in `parse_duration`, config.rs:65, folds "seconds" and "unknown unit" into one arm). Routed to **code-review**: the `peer_addr().expect()` disconnection race and the mutex-poisoning cascade (both a live availability defect); the panics-in-`Drop` (worker.rs:75,81). Routed to **ponytail**: the two single-use macros and the dead `iter`/`colorize`.

  **Contrast (why `mixed`, not `poor`: a genuine quiet-core / loud-rim gradient, the third such repo).** The quiet core is real and load-bearing: `config.rs` models `ConfigError` as a proper sum (`Int | Enum | Bool`) with a `Display`, injects the parser as a closure into `discover_from_env_or`, and composes with `?` (textbook sounding 2 + 6 + 14, the raise reaching `main`, RAN); the two concurrency messages (`ConnectionHandlerMessage`, `worker::Message`) are proper sum types dispatched by **exhaustive `match`** (sounding 2/3 done right). So the author demonstrably *can* model sums and *can* thread `Result` to an edge, they simply did not for HTTP or for the panic paths. The loud rim is `http.rs` (no domain model, God-function, dead guard) and `tcp`/`worker` (the panic cascade). Where earthaccess was loud-legacy-core + quiet-new-subpackage and titiler-cmr was quiet-typed-core + loud-orchestration-rim, this is **quiet-config/messages + loud-http/concurrency**, the same `mixed` verdict, a third distinct internal geography.

  **New signals for the tightening pass:**
  (1) **Sounding 2's Boundary fired again, and Rust supplied a NEW blast-radius mechanism: mutex poisoning turns one buried panic into a cascade.** gen-3 (Go) showed the fail-fast-in-core smell killing the one process locally; Rust shows the *same* smell corrupting shared invariants so sibling threads die too. Same sounding (2 Boundary / 6), new mechanism, and it *sharpens* the sounding: "the raise belongs at the edge" carries more weight in a shared-state concurrency model, because a buried panic is not contained. Homed; a note for the Boundary clause that its cost is language- and concurrency-model-dependent.
  (2) **The must-consume / `#[must_use]` story got its enforced-but-opted-out data point, completing the gen-3 pair.** gen-3's refinement: totality/must-consume enforcement is *absent* for Go error-values (`_` compiles, `go vet` silent). Rust is the contrast: `Result` is `#[must_use]`, so ignoring it warns. This repo shows the three idiomatic escape hatches a codebase uses to opt out anyway: `let _ = stream.write(...)` (explicit discard to silence the warning, http.rs:219,480, which also drops the short-write byte count), `.unwrap()` (consume-by-panic, pervasive), and the `enum_with_helpers!` `default:` + `Default` impl (a parse-fail can silently become the default variant). So the law generalizes to two sides: **enforcement is language-dependent, and where the language enforces, codebases have idiomatic opt-outs**, neither side a new sounding (both home on 1 + 3), the Go/Rust pair is the evidence.
  (3) **The "defeated resource guard" recurred a THIRD time, third mechanism.** titiler-cmr (`0`-as-unknown), gen-3 (`Monthly == 0`), now this (`bytes_body_read` unwired). Sentinel, sentinel, dead-variable, one family (a written-down limit that does not limit), across Python-service / Go-CLI / Rust-service and external / generated / external. Robust cross-language cross-provenance pattern; a strong candidate exemplar cluster for the §C write-up of the in-band-sentinel / dead-guard face of sounding 2 + 16. Still homed, still no new sounding.
  (4) **Rust's compiler was NOT silent where `go vet` was, but its signal is a spectrum, not a wall.** 6 warnings, including one that flags the no-domain-model directly (`unused variable: request_body`). So "does the toolchain enforce the sounding" grades: go-vet-silent < Rust-warn-but-non-fatal (unused vars, dead code, shipped anyway) < Rust-error (`#[must_use]`, actively silenced with `let _ =`). This refines gen-3 signal (5): the enforcement gradient is real and the codebase sits at the permissive end of whatever the language offers.
  (5) **Saturation held across a language flip on EXTERNAL, messy code, the load-bearing test gen-3 could not provide.** Four external/real audits now (earthaccess loud-Python, titiler clean-typed-Python, gen-3 generated-Go, this messy-external-Rust) each nominate nothing; the candidate set absorbs a new language *family* (ownership + exhaustive match + panic-based concurrency) with no residue. Saturation now spans both the quality axis and the language axis. The remaining gen-4/gen-5 runs test ranking on cheap cells, not nomination.
  (6) **primitive-obsession fired a real positive in a new language (Rust).** The `(u16, &str)` status pair, `HashMap<String,String>` headers, and stringly method handling are the closed-set / structured-value-as-primitive shapes, now a *real* positive on Rust alongside earthaccess (`strategy: str`) and titiler (`temporal: str`). Corroborates the already-recommended §A promotion and extends its language coverage to three.
  (7) **Specificity WIN, shown intra-repo on external code: plumb stayed quiet on the genuinely well-modeled parts and loud on the rim.** The `ConfigError` sum, the two `Message` sums with exhaustive matches, the injected parsers, and the edge-raise in `main` are all *affirmed correct*, not flagged, while the no-model http core and panic concurrency fired. A probe set that lit up everything would be worthless as a value signal; this one discriminates *within one repo*, which is the specificity evidence the CORPUS wanted, now on external Rust rather than the pydantic module.
  (8) **The `mixed` prior confirmed, third quiet-core/loud-rim geography.** Empirically-measured roughness (the `unwrap`/`panic` density) picked a genuinely `mixed` repo, and the audit found the gradient the tag predicts, a different internal map each time (earthaccess, titiler, this). The role stays an *output* (fire-source on the rim, near-control on the core), never a pre-assignment; measuring roughness at *selection* time is the upstream analog of letting the audit assign the role.

- **2026-07-22: batch analysis output + three promotions landed (not a review run).** The adversarial batch ([CORPUS.md](CORPUS.md)) hit its stopping rule: four external/real audits (earthaccess, titiler-cmr, gen-3 Go, real-4 Rust) each nominating **zero** new `Unhomed:` across the quality AND language axes. This session did the **analysis output**, not more runs (gen-4/gen-5 skipped as volume in filled cells). *(Prose without the em-dash double-hyphen, per standing feedback.)*

  **Stratified signal read** (into [TIGHTENING-SIGNALS.md](TIGHTENING-SIGNALS.md) §C-batch): sounding × provenance, directional, money-comparison (cold-self / hot-elsewhere = bias-suppressed keep). **Unfroze §C** (the corpus is now representative): **no clean cut** (no sounding ever failed to fire; even 17 earned an off-self fire on gen-2 feature envy).

  **Promotions landed into SKILL.md** (three isolated edits, per the refinement discipline of one behavior-changing edit per theme): **18 primitive-obsession** (model the domain with types, not primitives, the bias-invisible headline: cold on self, hot on TS/Java/Go/earthaccess/titiler/Rust, correct-negative on pydantic `h_units`); **19 sound-typing** (no lies to the checker, earthaccess ×3 mechanisms + titiler parked-`Any` specificity; folds A10 TypeGuard/TypeIs as its narrowing facet); **20 CQS** (ask-or-do, earthaccess strong `_get_credentials`/`__repr__`, titiler near-silent contrast, `[bound against 6/9]` held). **Sounding 3 gained a note**: its compiler-checked-exhaustiveness premise is language-dependent (absent for Go error-values, opt-out-able in Rust), the gen-3+real-4 pair the evidence.

  **Folds recorded (§C-batch), NOT landed as soundings, each with its reason:** testability-without-mocks → 6 (the mock cell delivered its verdict: every mock maps 1:1 to a reached-for effect DI removes); immutability → 1 + 10 (leaked-mutable-collection is its only standalone face, gen-2 Java; elsewhere it fuses); must-consume / `#[must_use]` → 1 + 3 (the Go can't-enforce / Rust enforce-but-opt-out pair); temporal-coupling → rider on 1; recoverable-vs-unrecoverable → kept as a meta-router (classified both real models to opposite verdicts).

  **Method sharpening (the one thing that could turn):** the money comparison answers "**bias artifact?**" (cold/hot), *not* "**distinct sounding?**" (is the Move new?). testability is hot off-self yet folds because its fix *is* sounding 6's. Two axes, not one. This is necessary-but-not-sufficient sharpening of CORPUS's money-comparison rule (which as written implies hot-elsewhere ⇒ keep); immutability and must-consume fold on the same second axis. Recorded as a signal, not a JOURNEY beat: the individual fold verdicts were already in the log (Java/titiler entries), this session only *named the second axis*, a synthesis sharpening rather than a live turn or user-catch.

  **Deferred (recorded, not omitted):** the 17 → ~10–12 **combine execution** (the merge/keep *calls* are now decidable from representative data and recorded in §C-batch; landing the merges + reconciling the ~19/17/20 count per §E3 is its own pass); the OCP Boundary line on sounding 3 and A1 (f)/(g), still queued; gen-4/gen-5 optional ranking runs. **Net count:** 17 → 20 soundings pre-combine; the batch **swapped the sanctioned-additions membership** (immutability + testability folded OUT, primitive-obsession + CQS promoted IN, sound-typing landed as already planned).

- **2026-07-22: covjson-msgspec coverage-to-100 diff** (`self-plumbed · clean ·
  python · library`; a **test/doc-heavy diff**, a shape the corpus is thin on).
  Ran the pre-combine 20-sounding version (the 20 → 10 combine landed after this
  fired); sounding numbers below map to the current grouped set.

  Fired: **10 Hunt the breaking edge**, but as a *verification*, not a find. The
  three `# pragma: no cover` "unreachable exhaustiveness guard" claims and the
  `_ISSUE_SAMPLES` completeness guard were un-run assertions I had authored.
  Discharged by running the known-red input: deleted a `case` arm and confirmed
  `ty` goes red (`assert_never` receives `CoverageCollection & ~Coverage`), and
  dropped a sample and confirmed the completeness test fails. Both held. **6 / 8 /
  1 (match-strictness / right-tier / correct-by-construction)** co-fired on a
  note-and-park: a `category_encoding` key naming no category is representable and
  unflagged by `validate()` (the `if values:` empty-flags guard in the xarray
  bridge was the *symptom*). **Net: "Plumb is true" on the diff's own shape** (95%
  tests + doctests + 3 source lines); the leverage was all in the verification and
  the downstream trace.

  Leverage / co-fire: the note-and-park traced downstream (phantom key →
  `validate()` false-negative in `range.invalid-category-code` → silent flag-drop
  in `to_xarray`) and became filed bug **#162** (silent corruption). Same shape as
  the 2026-07-07 entry: the *park* verdict's expansion block prompted "what's the
  gap?", which drove it to a filed bug. **Second confirming instance of the
  "expand the park block" Output rule and the "a park verdict is the likeliest
  'explain that' trigger" provenance note:** both earned their keep again.

  Signals for the tightening pass:
  (1) **The self-authored-verification Working note is load-bearing even when the
  claims hold.** Both verifications confirmed the code was fine, yet running them was
  still correct: the alternative was shipping "Plumb is true" unverified.
  Discharge produces value by converting "I believe X" into "I confirmed X," not
  only by catching a wrong X. Worth sanctioning explicitly.
  (2) **On a near-pure-test diff, plumb's value came entirely from two Working
  notes (verification + downstream-trace), not the structural soundings** (which
  mostly do not apply to new test code). A corpus data point that the Working
  notes carry the skill outside its production-code-modeling habitat; the corpus
  is thin on test/doc diffs and this is one.
  (3) **(Boundary / candidate refinement.)** Plumb-on-a-diff surfaced the one
  latent bug a doctest structurally touched (#162, via the empty-flags branch) but
  missed three `from_xarray` faithfulness / illegal-state bugs (#163 bounds-vertex
  leak, which yields a coverage that fails its own `validate()`; #164 / #165
  auxiliary-coordinate drop). Those were caught by *code-review*'s "bugs in touched
  functions the PR re-exposes" angle. The diff only added tests exercising
  unchanged `from_xarray`, so the latent bugs sat outside plumb-on-a-diff's frame.
  Two of my new tests were tripwires that pin buggy output as expected; plumb could
  have flagged "this test asserts a shape that fails `validate()`." Candidate
  refinement: a new test that pins or asserts the current output of unchanged code
  is itself a plumb-relevant smell (check whether the assertion cements an illegal
  state, sounding 1, or a faithfulness violation, sounding 5), extending "hunt the
  breaking edge / run the excluded case" from pragma'd code to test assertions.

- **2026-07-23: worked-examples pass landed as [EXAMPLES.md](EXAMPLES.md) (not a review
  run).** Stage 3 of the refinement: one concrete example per facet (a real trigger +
  its move) for all 10 grouped soundings / 19 facets. Mined from this log via
  [TIGHTENING-SIGNALS.md](TIGHTENING-SIGNALS.md) §F (the old→new facet Rosetta stone) and
  §A–§D (which entry fired which sounding), opening the raw log only for the ~8 entries
  carrying the concrete trigger. **Result: zero facets needed inventing** — every one had a
  real fire, a late vindication of the corpus/saturation work: the three latest promotions
  (1b primitive-obsession, 1e sound-typing, 3e CQS) all illustrate from the *external*
  audits (earthaccess, titiler-cmr), not the self-corpus that first suppressed them.
  Provenance-tagged per example (self / external / generated); specificity non-fires kept
  beside 1b (pydantic `h_units`), 1e (titiler `Any`-at-edge), 3e (titiler `bounds`). Wired
  in: a SKILL.md pointer from the soundings intro; REFINEMENT.md Files list; JOURNEY.md
  beat 15. Per-facet source map: 1a gen-2 Java + 07-07 `Moment`; 1b earthaccess `login`;
  1c titiler-cmr `parse_datetime`; 1d Java `describeStatus` + gen-3 Go language note; 1e
  earthaccess `Literal|Any` + #138 `TypeGuard`; 2 #14 `_ROOT_TYPES`; 3a zarr metadata-DTO;
  3b earthaccess `CustomDict`; 3c/3d Java `OrderService`/`describeStatus`; 3e earthaccess
  `__repr__`; 4 titiler-cmr mock cell; 5a #44 `(bands,1)`; 5b zarr `must_understand`; 6 PR
  #130 §6.1.1 MUST-vs-MAY; 7 #37 `CoverageRedundantDomainType`; 8 titiler-cmr `Asset` +
  #113 inverse; 9 zarr RLE + earthaccess split-door; 10 07-07 year-0000 + #41.

- **2026-07-23: covjson-msgspec #163/#164/#165 from_xarray fix** (self-plumbed, clean
  tree; plumb soundings on the root-cause map + `/plumb review` on the diff, then an
  external `/code-review` caught what plumb missed). Fixing the three `from_xarray`
  coordinate-classification bugs the prior entry flagged as latent. One root reframe in
  `_build_axes` (a coverage axis is a dimension a kept range rides on, keyed by dimension
  not coordinate name), split into three generators over a new `_AxisEntry` NamedTuple
  assembled by an `add()` closure.

  **Plumb fired and earned its keep, twice.** Guide-flavored soundings on the root-cause
  map surfaced two structural findings (a lost invariant: "the dimension a coordinate
  varies along" was never represented apart from "the coordinate's name"; and a 5×8
  over-permissive fallback masking a faithfulness violation), and set the #165 raise on
  sounding 6 (spec §6.1.1, axes MUST be 1-D, verified at source). Review mode on the diff
  caught sounding 10 (the reframe's core invariant, key-by-dimension, was only tested
  where the dimension name equalled the role letter, so `key == dim` always; I constructed
  and ran a `lon(i)`/`lat(j)` case and added the missing test) and sounding 1b/1e (the
  `(str, Axis, str | None)` positional entry tuple had two same-typed `str` fields, so a
  key/dim transposition was invisible to the checker; promoted to an `_AxisEntry`
  NamedTuple).

  **The miss (the load-bearing data point).** Plumb review looked directly at the `add()`
  closure (`axes[entry.key] = entry.axis; if entry.dim is not None: dim_to_key[entry.dim]
  = entry.key`) and I rationalized it as clean ("the assembly logic lives in one place,
  both branches covered": a sounding 2 / DRY positive). It is also a sounding 1a negative
  I did not fire: three independent producers write into two shared keyed dicts with no
  uniqueness guarantee, so a duplicate key (a collision) is an illegal state left
  representable, resolved last-writer-wins. An external `/code-review` adversarial-input
  pass constructed two legal datasets that collide: (a) two role coords on one dimension
  (`x(x)` longitude + `depth(x)`) overwriting `dim_to_key['x']`, binding the range to the
  wrong axis; (b) a leftover dimension literally named `x` overwriting the role-`x` axis
  key, losing the longitude values. Both silent corruption. I reproduced both, then fixed
  with a collision-checked composer that raises (same posture as the #165 edge-guard).

  Leverage / co-fire: **1a × 10** was the whole miss. The `add()` closure is the exact
  "make the illegal state unrepresentable" site (1a), and the verification that would have
  caught it is the colliding input (10); but I ran the wrong edge under 10: `lon(i)`/
  `lat(j)` is a legal-and-correct case (a good test), not the illegal-state edge. Hunting
  "an untested input" satisfied 10 superficially while missing "the input that violates
  the invariant." The provenance note landed as written: I authored the reframe,
  self-plumbed it, rationalized the 1a site, and only the external reviewer's constructed
  input survived the confirmation bias. Third confirming instance of "a self-authored
  design does not reliably run its own claims; the likeliest real trigger is an external
  reviewer."

  Signals for the tightening pass:
  (1) **Sounding 1a should fire on the unguarded shared-accumulator write.** When N
  producers write `structure[key] = value` into one shared keyed collection with no proof
  the keys are disjoint, a collision is an illegal state left representable, regardless
  that each producer is individually correct and the assembly is DRY. Here the 2/DRY
  positive ("one place for the assembly") actively masked the 1a negative. Candidate: add
  to 1a's Smell "a shared dict/map written by multiple producers with no uniqueness
  guarantee (last-writer-wins silently resolves a collision)", and note the 1a × 2
  tension: a single assembly site is a DRY win and the exact place a collision hides.
  (2) **Sounding 10 must hunt the invariant-violating edge, not merely an untested one.**
  I discharged 10 (constructed and ran `lon(i)`/`lat(j)`) and still missed the bug,
  because that edge exercises a legal case. Refinement: when 10 fires, name the invariant
  first (here: "each dimension maps to exactly one axis; each axis key is unique"), then
  construct the input that violates it (two things to one key), not just an input that is
  untested. A legal edge is not the breaking edge.
  (3) **Provenance, re-confirmed with a mechanism.** Self-plumbing rationalized the 1a
  site into a 2/DRY positive: a specific shape of the confirmation-bias failure, where the
  reviewer sees the sounding that flatters the design (DRY) and stops, not reaching the
  sounding that indicts it (illegal-state). The external reviewer, not invested in the
  design, went straight to "what input breaks this?". Candidate: on a self-authored diff,
  when one sounding fires positive on a site, deliberately ask which sounding could fire
  negative on the same site before moving on.

  **RESOLVED (same commit): all three landed into SKILL.md.** Triage verdict: a genuine
  miss (plumb's lane, not a code-review/ponytail deferral), of the *wording* kind (1a
  covers the shape, its Smell did not name it), not a coverage gap, so no new sounding and
  the batch's saturation holds. Landings: (1) 1a Smell gained "a shared dict/map written by
  several producers with no proof the keys are disjoint (a collision resolves
  last-writer-wins, silently binding one key to the wrong value)"; (2) sounding-10 Move now
  reads "name the assumption *as a precise invariant*, then find the *legal* input that
  *violates* it ... a legal input the design handles correctly is not the breaking edge,
  however untested"; (3) the provenance Working note gained the positive-masks-negative
  counter-move (ask which sounding could *indict* a site you just affirmed). JOURNEY beat 17.

- **2026-07-24: developmentseed/virtualizarr-data-pipelines whole-repo audit + design dialogue (the
  adversarial batch's external validation run)** (`Corpus: external-raw · poor · python · infra ·
  greenfield`, a GitHub template/starter someone forks; developmentseed, no evident design review; the
  user's chosen validation target, unseen by the model beforehand. **`Unhomed: none`.**) The close of the
  adversarial batch: a *validation* run (not nomination, which saturated), chosen to exercise the
  just-landed §A process notes (A7-charter, A6-park) on a template, and to fill the one corpus cell the
  batch never touched, **`infra` / infra-as-code (CDK)**. Review mode on the whole repo, then a long design
  dialogue across five probes.

  **Saturation held across a new domain.** Every finding homed to an existing sounding, zero unhomed.
  Fires: 1c×2×1d (a `process_file -> bool` the caller ignores, so a conformant fork silently commits and
  deletes failed files, the DLQ bypassed for the exact case it exists to catch); 1a-config (a
  `GARBAGE_COLLECTION_FREQUENCY`-without-`VPC_ID` state the pydantic settings *accept*, breaking at synth,
  verified by *running the model*, A1g) and 1a-sequence (the typestate hazard below); 3b/3c (a 5-method god
  Protocol at the wrong altitude, only 2 methods vary); 4 (a hardcoded `in_memory_storage()` plus an inline
  virtual-chunk-container that should be injected); plus final-probe fires 1b (a bare `key` passed where a
  full `s3://bucket/key` URI is needed), 2 (`synthetic_vds`/`fake_vds` duplicated verbatim), 3a (an
  implicit name-based import seam). The infra cell added **no new categories**: saturation strengthens
  across the `data-pipeline`/`infra` shape the batch's library/service/cli/frontend-ui cells never reached.

  **The load-bearing work was the design dialogue, not the review** (A2 three-altitudes, now ×17). The
  headline review finding was real, but the user redirected ("your findings fix broken things, not the
  soundness of the design"), and the reshaping happened in the back-and-forth. Three teeth, all user-caught:
  (1) **incumbent-anchor self-catch**: I recommended a design partly because it "matches how the sample
  already thinks"; the user flagged it as letting the incumbent pull me off the ideal, the exact
  anti-pattern "judge against the ideal, not the incumbent" guards, quoted as a point *in favor*.
  (2) **positive-masks-negative, again**: a per-function-`Protocol` redesign felt clean (2/DRY, 3c: each
  function does one thing), so I stopped; it left the *call sequence* unconstrained, the 1a
  illegal-transition (typestate) hazard from EXAMPLES.md Example A (a skeleton maintainer can commit an
  empty session or open a session on an unseeded repo). The flattering "who implements what" masked the
  higher-leverage "in what order" on the same design. Same shape as the #163/#165 miss (2026-07-23); I
  failed to apply the very note that entry landed.
  (3) **a `_config()` hand-wave hiding the most important knob**: I wrote `_config()`/`_is_empty()` as if
  they existed (sounding 6, asserting not verifying); pressed on configuration, `_config()` was where the
  *virtual chunk container* lives, the single most deploy-specific piece, buried next to the hardcoded
  `in_memory_storage()` that is why the sample is a no-op. Injecting it as a `Backend` (sounding 4) is what
  unlocked mock-free testing; the existing tests' `@patch(Processor)` + `MagicMock` wall was the sounding-4
  tell that effects were reached-for.

  **The converged redesign** (full detail handed off to the target repo's `docs/redesign/BRIEF.md`, not
  this log): per-function `__call__` Protocols (`Seed`, `Parse`), *not* a god Protocol or ABC (the user
  rejected the ABC: MUST/MAY ambiguity plus a stateless class is useless); stateless customer logic vs
  template-owned typestate stages (`open_store -> Store -> WriteSession`) making illegal call-orders
  uncompilable, empty-commit dropped to a runtime guard + test (the language-closed rung, A5); an injected
  `Backend`; one editable `pipeline.py` exporting `PIPELINE`, import-direction as the wall.

  **Provenance held, and it is the payoff of the run.** An EXTERNAL target, so the author-under-runs bias
  did not apply, and the self-authored §A wordings (A7/A6, verified here) earn "verified" by firing on
  someone else's code (beats 5/17/18). Yet the model STILL anchored to the incumbent (tooth 1) and STILL
  let a positive mask a negative (tooth 2), which shows those risks are **not author-specific**: they are
  *incumbent*- and *flattering-read*-specific, and both fired at *guide/design* altitude where the two
  existing notes are phrased for review-mode.

  Signals for the tightening pass:
  (1) **A guide-mode-specific instance of "judge against the ideal."** Teeth 1 and 2 are *application
  lapses of existing notes*, not coverage gaps: the skill carries both "judge against the ideal, not the
  incumbent" and the positive-masks-negative counter-move, and the model failed to fire either proactively
  at *guide-mode* altitude (designing from scratch), where the incumbent is a sample you consciously depart
  from yet still anchor to. Both notes are phrased for *review-mode* (judging an artifact that exists).
  Candidate: a guide-mode rider making "the sample you depart from is not the ideal, name the ideal first"
  explicit, and "when a redesign flatters one sounding (DRY/cohesion), ask which sounding it leaves
  representable (illegal state/sequence)." Per the MISS-TRIAGE application-lapse branch this is **watch, not
  land** on one instance (recurrence means the wording is not salient enough); a second guide-mode lapse
  confirms it. Logged as TIGHTENING-SIGNALS §A11.
  (2) **A2 three-altitudes corroborated at ×17, and in a validation run on an external target**: the
  load-bearing move landed in the design dialogue between passes, not any single pass. The strongest
  non-self instance of the "dialogue between the passes" theme.
  (3) **Infra-as-code fills a new corpus cell with zero unhomed** (CORPUS.md updated): saturation now spans
  the `infra`/`data-pipeline` shape, not only library/service/cli. JOURNEY beat 19. Full redesign
  deliverable handed off to the target repo (`docs/redesign/BRIEF.md`), brief-and-handoff.

- **2026-07-25: covjson-msgspec #157 `ValidationReport` (the `validate()` outcome
  model)** (`Corpus: self-plumbed · clean · python · library · brownfield`.
  **`Unhomed: none`**: every finding homed to an existing facet; one
  *smell-wording* gap surfaced, A12 below. Provenance twist: mostly self-authored,
  but the diff-review ran as an **adversarial subagent workflow** whose finders
  *ran* their claims, and the two largest reshapes came from **external prompts**
  (a ponytail pass the user pushed on, and a `/code-review` pass).) A full
  multi-altitude cycle on ONE type, across five lenses: guide (before code), build,
  plumb diff-review, ponytail, design dialogue, code-review. The design question:
  how should `validate()` model its outcome (a `list[Issue]`, a lazy stream, or a
  report value)?

  **What fired.** Guide: `1c × 2` (the headline: model the verdict as a value with
  one home, `report.ok`, reused by `mode="raise"`; the "is it valid?" definition
  previously lived only inside the raise branch and was re-derived at every call
  site), the impossibility result (validity is not a lazy question, since errors
  and warnings interleave in document order), `1a` (omitting `__bool__` does not
  remove the truthiness trap: `__len__` makes `bool(report)` mean "has issues", the
  inverse of the "if valid" it reads like), `7` (Report vs Result naming, per the
  repo's ADR-0007 split), `9` (the wire-form one-way door), plus a ponytail cut
  (`iter_issues` is YAGNI: laziness buys nothing for a provably-non-lazy verdict).
  Diff-review: the `1e` headline below, `6` (TypeError vs ValueError), `7`
  (`.warnings` named-vs-shape), `2` (a round-trip doctest duplicated), `5b` (a
  stale `_Issue` docstring), `2` (a test hand-rolling the verdict filter). **34 of
  40 candidates were affirmations that stood** (faithful round-trip, functional
  core preserved, re-iterable, hashable, verdict single-sourced, the wire-form door
  deliberate). Code-review: `6` (docstring and ADR overstating the raised message),
  `A8` (a stale `list[Issue]` in ADR-0006), `2` (a declined `ok` short-circuit).

  **The load-bearing co-fire: `1a × 1e`, a guide-fix that introduced a higher
  hole.** The guide fired `1a` correctly and its move landed: make the ambiguous
  truth-value unrepresentable by raising in `__bool__`. But that fix, as written,
  *introduced* a `1e` hole. `__bool__` was annotated `-> bool`, which lies to the
  checker, so all four strict checkers passed `if report:` green and the guard
  fired only at runtime. The diff-pass caught it, verified by *running* `mypy
  --warn-unreachable`: `-> bool` gives 0 errors, `-> NoReturn` flags `if report:`
  and `bool(report)` as unreachable. A clean confirming instance of the Working
  note "the diff catches structural debt a fix introduced; re-rank the *landed* fix
  against all soundings, not just the one it targeted". The guide could not have
  caught it: at guide time no annotation existed to review, exactly A2's "some
  errors are only legible once code exists".

  **Three lenses, three different moves on one member (A2).** The same `__bool__` /
  container surface drew a different load-bearing move from each altitude. Guide
  said *raise in `__bool__`* (`1a`). Diff said *annotate `-> NoReturn`* (`1e`).
  Ponytail plus the user's ambiguity read said *drop the `__iter__` / `__len__`
  protocols that made the guard necessary at all* (`7` / `1a`: a report bundles
  three views (issues, errors, warnings), so an implicit iteration or length
  silently picks one). And the largest reshape landed in none of the passes but in
  the dialogue between them. The strongest single-surface instance of the
  three-altitudes theme so far.

  **Provenance held, and it is the payoff.** The `1e` hole was the author's, and
  would have shipped; only the adversarial diff-pass (running mypy) caught it. The
  two biggest reshapes (dropping the protocols, and the code-review doc plus
  efficiency notes) came from external prompts, not the author. Run-based
  verification fired throughout (A1): mypy unreachability, the pandas and numpy
  exception types, all executed rather than reasoned. A further confirming instance
  of "a self-authored design does not reliably run its own claims; the likeliest
  real trigger is external".

  Signals for the tightening pass:

  (1) **NEW candidate A12: `1e` should fire on a function that always raises but is
  annotated with its nominal return type.** A `__bool__ -> bool` whose body only
  raises is a lie to the checker (it never returns a bool); the honest type is
  `NoReturn`. The nominal annotation blinds the checker to unreachable misuse, so
  `if x:` and `bool(x)` stay green, especially under `warn_unreachable`. This is
  verified (by running mypy), inside plumb's lane, and present nowhere in the skill
  (SKILL, EXAMPLES, and TIGHTENING all clean for it). It is of the *wording* kind,
  not a coverage gap: 1e's principle ("no lies to the checker") already covers it,
  but its Smell list does not name the shape. Two edits are proposed for the
  tightening pass to weigh. 1e **Smell** gains "a function that always raises,
  annotated with its nominal return type (`__bool__ -> bool`) rather than
  `NoReturn`, so the checker cannot flag `if x:` / `bool(x)` as unreachable". The
  **cluster map** gains a **`1a × 1e`** co-fire: "a guard that raises to make an
  operation unrepresentable (1a) is enforced *statically* only if the raising
  method is annotated `-> NoReturn` (1e); the nominal type leaves the guard
  runtime-only". Ecosystem precedent: pandas annotates `DataFrame.__bool__` as
  `NoReturn`. **HELD, not landed.** The author of the #157 design and of this
  analysis cannot land their own claim, so A12 awaits a non-author tightening pass;
  it is recorded here per step 2 ("dogfood, then tighten") and deliberately not
  written into SKILL.md or TIGHTENING-SIGNALS.md this session.

  (2) **A8 corroborated (a 4th instance), with a mechanism sharpening.** The
  `list[Issue]` to `ValidationReport` reversal turned prose stale, and the author
  swept for it and still missed ADR-0006, because the stale phrase wrapped across a
  line and the grep matched a hand-typed phrase. Sharpening, for whoever tightens
  A8: on a reversal sweep, grep the *concept* broadly (`list\[Issue\]` across all
  of `docs/`), not a phrase. The `/code-review` pass, not the author, caught it:
  provenance again.

  (3) **A2, A3, and A1 corroborated.** A2: three lenses, three moves on one
  surface, plus the dialogue-carried reshape. A3 (verify the source): the pandas
  citation was wrong on both the exception type and the annotation, so one "verify
  the cited precedent by running" (sounding 6) sharpened two things at once. A1:
  run-based verification of self-authored claims throughout. Counts are left for
  the tightening pass to reconcile, not stamped here.

  (4) **A minor disposition worth a future note: "decline" as a third
  review-response outcome beyond fix and park.** The `/code-review`
  `ok`-short-circuit suggestion was rejected on principle, because the
  micro-optimization would put the "error-severity issue" predicate in two places
  and trade away the 2/DRY single source of the verdict the whole type exists to
  hold. Not every review note is a fix or a scoped park; some are declines, each
  traced to the higher sounding the fix would cost. Offered as a possible one-line
  sharpening of the fix-vs-park note.

  **Verdict: saturation held (zero unhomed), with one smell-wording candidate
  (A12) surfaced and HELD under the author-does-not-land-own-claims rule.** No
  SKILL.md, TIGHTENING-SIGNALS.md, JOURNEY, or CORPUS edits this session, by
  instruction and by provenance: the entry records the run and the candidate;
  landing is a separate, non-author step, and the JOURNEY beat and CORPUS
  fire-count bump are deferred to it.

  **RESOLVED 2026-07-25 (non-author landing, branch `feat/plumb-land-a12`):** A12 verified independently by
  re-running `mypy --warn-unreachable` (`-> bool` reports "Success"; `-> NoReturn` flags the `if report:`
  body unreachable), then LANDED as a 1e wording gap: SKILL.md 1e Smell + a `1a × 1e` cluster co-fire;
  recorded TIGHTENING-SIGNALS §A12; JOURNEY beat 23. **No CORPUS edit:** #157 is the home cell (self-plumbed
  library), no new cell or axis, so the directional picture is unchanged and the signal lives in §A12. (The
  entry's "CORPUS fire-count bump" expectation does not apply: CORPUS tracks representative cells directionally,
  never a fire-rate, so there is no count to bump.)

- **2026-07-25: virtualizarr-data-pipelines redesign PLAN.md** (guide/plan mode on
  the *described redesign* before any code: the proposed Seed/Parse/optional
  DeclareFullShape contract, injected Backend, typestate stages, seed-capability
  split, backfill extension). `Corpus: self-plumbed · mixed · python + aws-cdk ·
  forkable-template · brownfield`. Run as **6 independent adversarial lenses + a
  refute pass per finding + one execution check** (plumb the skill actually invoked
  this pass, unlike the superseded first attempt). Fired: **1a** (headline; two
  illegal states: `BACKFILL_ENABLED` × `declare_full_shape=None`, and
  `open_or_create` reachable from non-creator entrypoints), **1e** (headline; the
  `open_for_backfill` docstring and the declared-branch knob both lie), **2** (the
  dominant sounding this run: the append-dim coord convention lives in *three* homes
  seed/declare/parse, the branch in two, "runs backfill" in two), **5a**
  (faithfulness: seed-vs-declare schema, parse's placeable-return invariant), **7**
  (`open_for_backfill` promises open-semantics it lacks), **8** (the
  enabled-implies-declared check has *no tier that sees both facts*), **10**
  (verify-by-running, used on the 1e finding). **Affirmed: 9** (reversibility: the
  additive optional `DeclareFullShape` field is a genuine two-way door; the design
  got this right, so 9 held as an affirmation, not a fire).

  **The breaking case + downstream trace.** *Headline 1a (confirmed by
  construction):* with `BACKFILL_ENABLED=true` and `PIPELINE = Pipeline(seed=seed,
  parse=parse, append_dim="time")` (so `declare_full_shape` defaults `None`), `cdk
  synth` is green; at runtime the init Lambda calls `ensure_backfill_branch(backend,
  declare=PIPELINE.declare_full_shape, sizes={"time": N})`, which
  `delete_branch`/`create_branch` *first*, then executes `None(sizes)` and dies with
  `TypeError: 'NoneType' object is not callable`. Consumer: the init Lambda mid-DAG,
  dead opaquely after a branch delete+create has already left a dirty half-state,
  and no synth-time or load-time cross-check is possible because `infra/` never
  imports `src/pipeline.py` (the two facts that make the state illegal sit on
  opposite sides of a process boundary, which is why 8 co-fired). *Headline 1e
  (confirmed by run):* `fork`/`reduce`/`promote` call `open_for_backfill(backend) ->
  backend.open_repo() -> icechunk.Repository.open_or_create(storage=<absent>)`,
  which *creates a brand-new empty repo with an empty `main`* instead of raising, so
  the docstring's claim that these entrypoints "structurally cannot create
  structure" is false. Consumer: the plan's own
  `test_gc_on_unseeded_store_raises_and_does_not_seed` is *unsatisfiable* against
  Backend's exposed API.

  **Verification status.** The 1e *mechanism* was RUN in the authoring session
  against real icechunk (`exists()` False, then `open_or_create`, then `exists()`
  True with `branches=['main']`; `Repository.open` on an absent store raised
  `IcechunkError` and `exists()` stayed False), which matches icechunk's documented
  `open_or_create` contract (the method name is the contract). **That mechanism fact
  is landable; its *application* to the plan stays HELD.** It was not independently
  re-run in this claude-skills session (icechunk is not in this repo's env; the
  offer stands to install it or run in the target repo). The 1a finding is **HELD**:
  it is reasoning about a described-but-unimplemented plan, so there is no
  system-level artifact to run, and executing a bare `None(sizes)` would be
  triviality-theater, not the invariant-violating system path.

  **Provenance.** Findings A and B were model pre-reads, then *confirmed by
  independent neutrally-framed subagents* (a bias check on the author's own read); B
  was additionally RUN by the user. **The model MISSED C (the dead declared-branch
  knob) in its pre-read** (the subagents surfaced it). On D and E (schema and coord
  homes) the model gestured and the subagents corrected the *mechanism*, killing a
  mis-cited 7 and a "reintroduces the old B3 problem" overreach. `/code-review`: not
  run.

  **Drove (into the work, HELD, not yet applied).** PLAN.md needs four fixes: a
  synth-time gate plus reordering the init so the `None`-call cannot follow the
  branch mutation; Backend exposing `open()` distinct from `open_or_create()`; a
  single source for the coord-delta convention; and threading the branch. All HELD
  (model-authored plan), pending the user.

  **Drove (into the skill, HELD candidates for a non-author triage; nothing landed
  here).** (1) **1a needs a process/serialization-boundary rider, reinforcing the
  first-attempt coverage-gap candidate.** Finding B is literally "a capability guard
  across a process boundary is convention, because the shared `open` primitive can
  create." The run's own data must be reconciled by the triage: 1a *and* 8 both
  fired on the same site (an illegal state that cannot be made unrepresentable
  *because* no tier sees both facts), so it may home as a **1a × 8 co-fire (a
  wording gap)** rather than an uncovered shape. Classification (coverage vs
  wording) is the triage step and is deferred, not decided here; the second
  corroborating instance is the signal to weigh. (2) **Sounding 10 earned its
  keep.** The one finding that was RUN went reasoned-to-proven, and the refute
  station downgraded two model overreaches, so a self-review-by-subagent *without a
  run* would have shipped them: an affirmation of verify-by-running, recorded as
  valuable output. (3) **The 2-vs-9 collision recurred.** The "two-way door"
  finding was first filed under 9 (reversibility) and correctly re-filed to 2 (DRY)
  by the refute pass; the skill still gives no cue for adjudicating 2 vs 9 when a
  change is both duplicated and reversible. Recurrence (this is "again") is the
  MISS-TRIAGE tell that the wording is not salient enough: a candidate
  adjudication-cue sharpening.

  **Verdict:** plumb refused the plan's own "correct by construction" thesis and was
  right to: two construction claims are false (it does not type-check as written,
  `DeclareFullShape | None` passed into a non-optional param; and the capability
  split is convention, proven by run), plus one silent DRY hole across three homes.
  9 (reversibility) held as an affirmation. One landable fact (the 1e icechunk
  mechanism); everything else HELD. `Unhomed: (candidate, HELD)` the 1a
  process/serialization-boundary shape, classification pending the triage.

  **ENRICHMENT 2026-07-25 (harvested from the same session's two self-capture
  reports, which were NOT filed as issues because they duplicate this entry's
  signal one audience tier down; all HELD candidate wordings for the non-author
  triage).** On the **1a process/serialization-boundary rider** (skill candidate 1
  above): the wording fix touches **EXAMPLES.md Example A too**, not only SKILL.md
  1a, because Example A presents typestate as if one process holds the token end to
  end. The sharpest illustrative case is the **GC job**: a cron-triggered Batch
  process runs in isolation and cannot be handed a `Store` token, so routing it
  through the sole seeding constructor re-seeds an empty store just to
  garbage-collect it, the exact re-init bug the typestate was meant to kill. The
  true shape has three parts, which connect this rider to sounding 1's
  parse-don't-validate layer (REFINEMENT Open question 6): across a process or
  serialization boundary each entrypoint re-derives its state from durable storage
  (parse at the edge); the invariant travels as a **capability** handed only to
  entrypoints allowed the operation (a `seed` function), not as a passed token; and
  non-creators open with a **raise-on-absent** primitive, never open-or-create.
  Candidate rider text (HELD): *"Typestate holds only within one process. A token
  cannot cross a process or serialization boundary; each entrypoint re-derives its
  state from durable storage, the invariant is carried by a capability handed only
  to entrypoints allowed the operation (not a passed token), and non-creators open
  with raise-on-absent, never open-or-create."* **Provenance correction:** the
  boundary/coverage concept was **caught first by the repo owner in the design
  dialogue**, then corroborated by the adversarial plumb workflow (run-verified
  against the icechunk API); the entry's earlier provenance line under-credited the
  human catch.

  On the **2-vs-9 adjudication gap** (skill candidate 3 above): the fix's home is
  the **"how the clusters reinforce each other" map** (add a 2-vs-9 co-fire entry
  near 2 and 9), and the collision site is **1a and 2**, not 2 alone (the additive
  field both admits an illegal state and dual-sources schema knowledge). Candidate
  cue text (HELD): *"Adding an optional field can be genuinely reversible (9, a
  two-way door at the API) and still leave a representable illegal state or a second
  source of truth (1a/2). Adjudicate by target: 9 judges the signature's walk-back
  cost; 1a/2 judge the state the field admits. File under the state flaw and affirm
  the reversibility separately, rather than recasting a DRY/illegal-state finding as
  a reversibility one."* The cue restates this run's own positive-masks-negative
  move (affirm 9 separately, file the finding under the state flaw).

  **RESOLVED 2026-07-26 (non-author triage, branch `feat/plumb-land-boundary-example`).**
  Triaged the three HELD candidates by the MISS-TRIAGE protocol through five independent
  bias-controlled agents (blind reconstruction ×2, a recurrence-history audit, adversarial
  refute ×2), none shown the author's classification. Outcome:
  **(1) The 1a process/serialization-boundary rider — LANDED, reshaped.** In lane, and a
  *wording enrichment*, not a coverage gap: 1a fired and 8 co-fired, so saturation held. But
  the author's proposed *delivery* did not survive the refute pass. Caveating EXAMPLES.md
  Example A (a generated *Java*, in-memory order machine) would graft persistence prose onto
  an example that never touches storage, against examples-as-before/after-code; and the
  SKILL.md 1a rider as worded ("re-derive at the edge") restated 1a's existing
  parse-at-the-edge Move, a DRY bloat of the densest sounding. Landed instead as a real Python
  before/after built from this run's own icechunk fire (EXAMPLES.md Example C) plus a minimal
  SKILL.md 1a qualifier naming *only* the boundary limit (an in-memory token cannot cross a
  process or serialization boundary), not the remedy. Recorded TIGHTENING-SIGNALS §A13.
  **(2) Sounding 10 earned its keep — no action** (an affirmation, already recorded).
  **(3) The 2-vs-9 adjudication cue — DECLINED, recorded as a WATCH under A11.** The author's
  landing rested on a claimed *recurrence* ("this is again"); the independent recurrence audit
  found *zero clean priors*. The historical near-misses pair reversibility with *other*
  soundings (naming/4 at #129/#134; locality/17 at the resolver aside, DOGFOOD-LOG.md:1455;
  10/PO/7/CQS at the earthaccess split, :1662), and the one true prior 2-vs-9 co-fire
  (2026-07-15, :892) was *harmonious* (DRY the headline, 9 a same-direction "defer it" rider,
  handled correctly *without* a cue), which actively undercuts "the wording is not salient
  enough." It is also already covered: the finding was homed on the refute pass by the
  existing positive-masks-negative Working note (SKILL.md:579–583), so a dedicated cluster-map
  row would be the same knowledge in three homes, a sounding-2 violation inside the skill about
  DRY (the author half-conceded this: the cue "restates this run's own positive-masks-negative
  move"). Per the MISS-TRIAGE application-lapse branch (one instance = watch), the reviewer's
  stop-at-9 is recorded as a second guide-mode data point for the existing **A11 watch**
  (positive-masks-negative must fire *proactively*, not only on a refute pass); if a second
  genuine mis-route appears, the DRY-respecting home is a one-clause enrichment of the
  SKILL.md:581 parenthetical, never a new map row. **Provenance:** the non-author triage
  overturned the author on candidate 3 and reshaped candidate 1, exactly the correction the
  author-does-not-land-own-claims gate exists to make.

- **2026-08-16: covjson-msgspec issue #110 implementation plan** (plan mode, on the
  *plan* before any code: aligning the error contracts across `NdArray`'s
  value-conversion surface, `values_as` / `to_numpy` / `from_numpy`; the plan was
  self-authored by the same model that then plumbed it, on the user's explicit
  "plumb the plan"). `Corpus: self-plumbed · clean · python · library · brownfield`
  (20 ADRs, an established `match`/`assert_never` idiom at `references.py:399-405`,
  `validation.py:1282-1301`, `temporal.py:175-185`, and prescribed in prose at
  `referencing.py:223`). **Rendered here from a field note the work session emitted
  while its context was hot**, per REFINEMENT.md's "capturing a dogfood entry from
  another repo": the first live run of that two-step path (raw capture committed as
  `d55fb31`, this entry is the render). Fired: **1e** (headline), **1d**, **1a** ×2,
  **6**.

  **Co-fires.** *1e × 1d on one site:* the proposed `_PROJECTION` dict is both a type
  lie and a lost exhaustiveness check, and one move (a `match` with `assert_never`)
  fixes both. *1a × 10:* the validate-versus-`to_numpy` divergence cannot be made a
  compile error, so the 1a move *is* an enforcing test; 10 is the verification arm of
  the 1a claim, not a separate finding. *6 × charter:* the missing `Raises` sections
  traced not to a consumer but to the issue's own acceptance criterion ("reflects what
  it actually raises"), that is, to the work's charter rather than to code downstream.

  **The breaking case + downstream trace (headline 1e).** The plan's §1 sketch was
  `_PROJECTION: Final = {"float": float, "integer": int, "string": str}` consumed as
  `projected = self.values_as(_PROJECTION[self.data_type])`. What triggered the probe
  was the plan's own hedge, a caveat standing in for a run: it predicted `_ScalarT`
  would bind to the whole union so the projection would type as
  `tuple[float | int | str | None, ...]`, "fine for feeding `np.array`, but confirm it
  under both mypy strict and basedpyright strict before committing to the map." Run,
  not reasoned: `reveal_type(a.values_as(_PROJECTION[a.data_type]))` reveals
  `tuple[None, ...]`, with `Success: no issues found`. No single `_ScalarT` binding
  fits a union of `type[...]`, so mypy settles on `None`: green, and wrong about a
  tuple that holds floats at runtime. The plan predicted a merely *imprecise* type
  and got a *false* one, so it was wrong in the direction that hides errors instead
  of surfacing them. **Consumer:** `to_numpy`'s body, where `projected` feeds
  `np.array(...)` and (in the sketch)
  `[math.nan if v is None else v for v in projected]`. The checker
  believes every element is `None`, so every downstream expression over `projected` is
  checked against the wrong element type and passes, inside the very method whose
  purpose in this diff is to stop silently-wrong conversions. The recommended move
  types precisely per arm: `values_as(str)` gives `tuple[str | None, ...]`,
  `values_as(int)` gives `tuple[int | None, ...]`, `values_as(float)` gives
  `tuple[float | None, ...]`.

  **1d, same site**, verified by feeding a known-red input (drop the `case "float"`
  arm): `error: Argument 1 to "assert_never" has incompatible type "Literal['float']";
  expected "Never"  [arg-type]`. A dict lookup degrades that compile-time error to a
  runtime `KeyError`.

  **1a (validate versus `to_numpy`).** The plan's remedy for the divergence was a
  docstring sentence. Concrete instance:
  `NdArray(data_type="float", values=(10**400,), shape=(1,), axis_names=("x",))` gives
  `validate(arr, check_values=True).ok -> True` while `arr.to_numpy()` raises
  `msgspec.ValidationError: value out of range for float`. **Consumer that breaks the
  prose:** `validation.py:3615`,
  `_NARROW_VALUE_TYPE["float"] = tuple[int | float | None, ...]`. Tidying that to
  `tuple[float | None, ...]` reads as an obvious cleanup (it makes the two rules
  agree), silently closes the divergence, stales the docstring, and leaves the suite
  green, because the plan's `test_to_numpy_float_out_of_range_is_validation_error`
  pins only the `to_numpy` half. That is what promoted the finding from "add a
  sentence" to "pin the pair".

  **Verification status: the 1e/1d mechanism is landable, not merely transcribed.**
  Re-run in *this* session (non-author), with the repo's own `mypy --strict` against
  the merged `NdArray`: the dict form still reveals `tuple[None, ...]` and reports
  `Success`, and the three `match` arms still reveal the precise element types. The
  1a instance and the `assert_never` red were run in the authoring session and are
  reflected in landed code (below), not re-run here.

  **Verdict versus true shape.** Plumb said "not plumb-true; five findings, 1e
  highest-leverage," and that held. The one *park* was also correct: `from_numpy`'s
  arity guard is enforced at one door while `NdArray(...)` still accepts a rank
  mismatch, which is legitimate because ADR-0002 requires the wire door stay
  permissive so `validate` can report `ndarray.shape-rank`. But the park needed its
  reason written into the docstring, or a later reader files it as an inconsistency.
  No sounding misfired, and **2 was explicitly considered and closed rather than
  fired**: the two `data_type` matches look like one duplicated mapping, but a shared
  helper cannot serve `to_numpy` at all (it reintroduces the union to
  `tuple[None, ...]` collapse), which is exactly the 2-boundary test ("could one
  helper serve every site without a parameter that re-encodes the very difference?").

  **Provenance (doubly weak).** All five findings are the model's, reviewing its own
  plan, and not spontaneously: the user's "plumb the plan" was the trigger, matching
  the skill's own note that a self-authored design does not reliably run its own
  claims. The `_PROJECTION` sketch that 1e indicted was the model's too, and it
  **survived a Plan subagent's adversarial pass**, which not only failed to flag it
  but *recommended* it as step 1 of its implementation checklist ("Do not inline the
  dict literal in the method body (it would rebuild per call...)"). So the sole
  external check endorsed the construct under indictment. The counterweight: the
  load-bearing claims were settled by *running* (`reveal_type`, a deleted `case` arm
  going red, a fourth `Literal` member erroring at the index site), not by argument.
  The *selection* of what to probe was still the author's. Later rounds were
  **user-driven**: the user caught a loop-invariant dispatch in `from_numpy` and then
  asked to merge the resulting match block, which surfaced that an *annotated*
  `Mapping[Literal[...], Callable[...]]` **does** preserve exhaustiveness
  (`error: Invalid index type "Literal['float', 'integer', 'string', 'boolean']" for
  "Mapping[Literal['float', 'integer', 'string'], Callable[[Any], float | int | str]]"
  [index]`). That refines the 1e finding's scope and was not visible at plan altitude.

  **Drove (into the work).** All five landed: PR #188, **merged 2026-08-16** (verified
  with `gh`). Verified in the merged tree: the `match` plus `assert_never` in
  `to_numpy` (`range.py:331-364`, with the collapse rationale as a comment at
  `range.py:328-330`); `test_validate_clean_does_not_guarantee_to_numpy`
  (`tests/test_numpy.py:120`) pinning the *pair* rather than either half, so the
  "obvious tidy" at `validation.py:3616` now goes red; `ModuleNotFoundError` added to
  `range.py` plus four bridge `Raises` sections; and the arity park's rationale
  written into `from_numpy`'s docstring.

  **Drove (into the skill): nothing.** No coverage gap and no wording gap observed on
  the run itself. `Unhomed: none.`

  **Recorded, not claimed as a gap (HELD candidate, misfire-prevention channel).** The
  later rounds sharpened 1e's *scope*: a lookup table is a type lie **when its values
  are a union of `type[...]` consumed as a type argument**, and is sound when the
  values are homogeneous and the key type is annotated. Both forms now sit in the same
  file: `_PROJECTION` rejected in `to_numpy`, `_CONVERTERS` accepted in `from_numpy`
  (`range.py:1059-1061`, `Mapping[Literal["float", "integer", "string"],
  Callable[[Any], _Scalar | None]]`), with a comment on the latter explaining why the
  former cannot share it. Classification offered for the triage, not decided here:
  this is **not a miss** (1e fired correctly and its finding was right), so it belongs
  to a different channel from MISS-TRIAGE's coverage-versus-wording split. It guards
  against a *future over-fire*, 1e firing on any lookup table, and its two candidate
  homes (a scope qualifier in SKILL.md 1e versus a real before/after in EXAMPLES.md
  built from the two tables in one file) are exactly the delivery question the A13
  triage reshaped last time. **HELD:** the finding, the plan, and this scope
  refinement are all the same author's, so a non-author triage decides whether and
  where it lands.

  **TRIAGED 2026-08-16 (same day, second session; classification only, nothing
  landed in the skill).** The "misfire-prevention channel" framing was **declined**
  as a new MISS-TRIAGE branch and recorded as TIGHTENING §A14. It fails four checks
  against the repo's own history: §A12 already homed a candidate from a *successful*
  run as a wording gap; the specificity apparatus already lives in three homes (a
  sounding's own Boundary clause, EXAMPLES.md's per-facet "Specificity: where it
  correctly stays quiet" subsection, and CORPUS.md's specificity controls with the
  pydantic `h_units` correct-negative on record); the intake runbook already disposes
  of the case ("*out of lane, or plumb was right* is no change at all"); and the log
  records **×0 misfires** across its whole history while the skill is still
  unpublished, so the external misfire channel has delivered nothing. What survives
  is narrower and stays a WATCH: step 2 splits on *did not fire*, so a **confirmed**
  misfire has no disposition even though Signal intake courts that report class as
  its loudest external channel. **The 1e item itself is reclassified with a home:**
  it is a *specificity* item, and it belongs in EXAMPLES.md 1e's existing specificity
  subsection as a `_PROJECTION` versus `_CONVERTERS` contrast pair from the merged
  code. **That edit LANDED the same session on the maintainer's instruction**, with
  both halves re-run under `mypy --strict` by the non-authoring session and no
  SKILL.md change (1e's Smell never names lookup tables, so the fire case and its
  qualifier enter together in EXAMPLES.md rather than in two homes). The author-gate
  caveat stands and is recorded in §A14. JOURNEY beat 27.

- **2026-08-17: covjson-msgspec #189, one issue at two altitudes** (plan mode on a
  self-authored plan to fix `NdArray.from_numpy` crashing on a `timedelta64` array,
  then review mode on the implemented, tests-green, uncommitted diff; both runs
  user-triggered). `Corpus: self-plumbed · clean · python · library · brownfield`
  (20 ADRs, written design tenets, CONTRIBUTING as the conventions source of truth,
  1093 tests green at the start, four typecheckers with two of them blocking).
  **Rendered here from a field note the work session emitted while its context was
  hot**, the second live run of REFINEMENT.md's two-step path (raw capture committed
  as `7731ce5` and deleted by this render, so the git history is its one archive).
  Fired, **plan pass**: **2** (headline), **1e**, **5a**, **2** again plan-internal,
  **7**; parked **5b** and **1a**; **10** affirmed by the run. **Diff pass**: **5b**
  (headline), **1a** parked, one probe-shape park that homes to no numbered sounding,
  **10** affirmed three times.

  **Co-fires.** *Plan pass, 2 × 1e × 5a on one site:* `_axis_from_coord` /
  `_coord_values` stored a raw `datetime.timedelta` in `Axis.values`, which is at once
  a second home for the duration spelling (2), a value outside the declared
  `AxisValue = float | int | str | tuple[Any, ...]` (1e), and a unit silently dropped
  on the `ns` path (5a). One site, three soundings, one root cause, and 10 was the
  instrument that exposed all three: none were visible by reading. *Diff pass, the
  affirm-masks-indict pair:* the run affirmed `_coord_values` as a **2** win ("one
  place a coordinate is read") while the indicting sounding on that same site was
  **1a**, because unifying three readers also loosened one caller's `_scalar`
  contract. The skill's working note predicts exactly this shape ("a sounding firing
  *positive* on a site masks a different sounding firing *negative* on the *same*
  site"), and this is a verbatim instance of it in the wild.

  **The breaking case + downstream trace (plan headline, 2).** msgspec encodes
  `timedelta` as ISO 8601 natively (`b'"PT21600S"'`, `b'"P1D"'`, `b'"-P3D"'` for six
  hours, a day, and minus three days), and the axis path leaned on that instead of
  deciding a spelling. One dataset shape, three source dtypes, three wire forms:
  `[h]` gives `"lead":{"values":["P0D","PT3600S"]}` (seconds-normalized), `[D]` gives
  `["P0D","P1D"]`, and `[ns]` gives `{"start":0.0,"stop":1.0,"num":2}`, the unit
  dropped entirely. The plan would then have added `PT6H` on the *range* path while
  the axis path said `PT21600S`. **Consumer:** any external CoverageJSON reader
  handed one document that carries both a duration coordinate and a duration data
  variable, which is the exact CF shape #189's own motivation names. Second consumer,
  the repo's own record: ADR-0021 would have been false at the moment it was written.

  **The shortcut that looked like the lazy right answer, killed by running it.**
  "Just let msgspec encode the `timedelta`" survives reading and dies on
  `.tolist()`: `Y`, `M`, `ns`, `ps` (and `fs`, `as`) return a bare `int`, while `W`,
  `D`, `h`, `s` return a `datetime.timedelta`. So the shortcut emits the number `1`
  for one nanosecond and the string `"P1D"` for one day: two JSON *types* for one
  concept.

  **The second crash, same root cause, absent from the issue.** The gap probe was
  LBYL, `hasattr(v, "__float__") and not math.isfinite(v)`. Across the object-array
  cases the suite already pins (eleven at the time of the run, five of them re-run
  here), the old and new probes agree except on two, where the old one returns no
  verdict at all: `np.timedelta64`
  and `np.datetime64` both *have* `__float__`, and calling it raises `TypeError`.
  `hasattr` asks whether the attribute exists, not whether the operation works.
  **Downstream trace:**
  `NdArray.from_numpy(np.array([np.timedelta64(1,"D")], dtype=object), ("x",))` dies
  in the gap probe *before* any converter runs, for every `data_type`.

  **The breaking case + downstream trace (diff headline, 5b): a behavior change in a
  function the diff never touched.** No changed line in the consumer to read, so the
  case is the same input run through both revisions, tabulated on two axes:

  ```text
                  in-memory          after JSON round trip
  main            timedelta64[us]    <U7
  this branch     <U7                <U7
  ```

  The stored axis values are `(datetime.timedelta(0), datetime.timedelta(seconds=3600))`
  on `main` and `('PT0S', 'PT3600S')` on the branch. The sibling that grounds the
  asymmetry is a **time** axis, which survives the wire on both revisions
  (`datetime64[ns]`), because `xarray.py:781` keys off the declared reference system,
  `data = _parse_times(column, system.calendar)`. Nothing declares a duration axis.
  **Downstream trace:** `to_xarray(from_xarray(ds))["lead"].dtype` changed for anyone
  pairing the bridges without serializing, and no changed line sits in `to_xarray`
  (defined at `xarray.py:100`, while every hunk lands in the `from_xarray` half at
  `xarray.py:1900-2023`) or anywhere in `pandas.py`, which the diff does not touch at
  all. *(Corrected 2026-08-17 by the triage below: this paragraph first read "a
  regression in a file the diff never touched", which is false, `xarray.py` is in the
  diff.)*

  **Verification status: re-run here, by a non-author, on both revisions.** The
  mechanics the field note recommends were used to check the field note:
  `git worktree add <scratch> a6918a9` (the pre-#190 merge commit) and then
  `PYTHONPATH=<scratch>/src .venv/bin/python probe.py` against
  `PYTHONPATH=src ...`, viable because the package is pure Python. Reproduced
  exactly: the msgspec encodings, the `.tolist()` split by unit, the old probe
  raising on both numpy scalar types while `range._is_nonfinite` returns `False`
  (and still `False` for a genuine `"nan"` *string*), the two-axis table above on
  both revisions including the `main` wire form `["P0D","PT3600S"]`, the time-axis
  sibling, and the crash: pre-#190 the object-array call raises
  `TypeError: float() argument must be a string or a real number, not
  'datetime.timedelta'`, merged it returns a value. Cited sites confirmed in the
  merged tree (`xarray.py:781`, `xarray.py:2091`, `docs/adr/0021-durations-as-iso-8601-strings.md`),
  and PR #190 is `MERGED` at 2026-08-17T17:08:13Z as `9791bbf` per `gh`.

  **Verdict versus true shape.** *Plan pass:* plumb said the headline was **2** and
  that the scope was wrong, "decide how the library represents a duration" rather
  than "fix `from_numpy` inference." **Correct**, and it drove a real scope change (a
  shared `_duration.py`, both bridges, a library-wide ADR) that incidentally fixed two
  live bugs. *Diff pass:* plumb's **first verdict was wrong and the run corrected
  it**. It was written up as "a regression I introduced," and the two-axis table
  showed the old in-memory behavior existed *only* because of the type lie being
  removed, and was already unreachable for anyone who serialized. True shape:
  a divergence between an object and its own bytes, collapsed. That is a materially
  different claim and the only defensible one. **Corollary worth keeping:** a
  one-axis before/after table would have produced a confident wrong verdict.

  **Provenance (weak, and legibly so).** Every correction to a self-authored artifact
  came from the user, and both plumb runs were user-triggered: "plumb the design"
  arrived *after* `ExitPlanMode` had already been called, and `/plumb` was invoked on
  the diff. The user also caught an ADR nav gap wrongly scoped out (justified in the
  plan by *"every ADR since 0015 has skipped it"*, which is the incumbent-pattern
  fallacy the skill's own preamble names, and plumb ran on that plan without flagging
  it), an ADR-0021 count slip that swept up a worse second instance (the Alternatives
  section called `"PT6H"` and `"P1D"` "the same duration spelled two ways" when they
  are different durations, so the sentence failed to demonstrate its own argument),
  and a milestone lookup error. The model's own catches were the plan-pass scope error
  and the diff-pass `to_xarray` regression, both by running. `/code-review` was never
  run this session. **Second pattern, sharper than the first:** all three user catches
  were in **prose** (ADR text, the plan's out-of-scope section, a spoken summary) and
  none in code. The code was doctested, typechecked, and tested; nothing executed the
  prose.

  **Drove (into the work).** The scope change to both bridges, `_duration.py`, the
  EAFP probe, the `_coord_values` unification, ADR-0021, the nav repair plus a
  `validation.nav.omitted_files: warn` guard, and three tests (two new, one enforcing
  the diff-pass finding). Merged as PR #190.

  **Drove (into the skill): three candidates, all HELD.** (1) **Coverage gap, highest
  value.** Sounding 10 enumerates run targets (the excluded case, the downstream
  consumer, a sibling implementation, the check itself, the oldest supported
  environment) and does **not** list *the previous revision*. Running `main` and the
  branch side by side was the only thing that could find the diff-pass headline, since
  there is no changed line to read, and the tabulation has to be two-axis because the
  one-axis version yields a wrong verdict. (2) **Coverage gap, smaller.** The
  probe-then-call LBYL shape (test for an attribute, then call it, where the attribute
  exists and calling it raises) homes to no numbered sounding; nearest are 1e and 10
  and neither is really about it. The same shape sits unfixed at `xarray.py:2091`
  (`hasattr(value, "isoformat")` then calling it), parked as unreachable. (3)
  **Wording or application gap.** "Judge against the ideal, not the incumbent" is in
  the preamble and is aimed at the *code under review*; a plan's own **Out-of-scope /
  park list** is also a set of claims needing that test, and plumb-on-a-plan did not
  audit it, so a park justified purely by incumbent practice survived the pass.

  **Found by the render, not by either run (a covjson finding, nothing about the
  skill).** Verifying candidate 1 meant running the *excluded* case, which is
  sounding 10's own move, and it paid immediately on the merged tree:
  `np.array([np.timedelta64(1, "D")], dtype=object)` converts to `"1 days"` while the
  typed `timedelta64[D]` array converts to `"P1D"`. That is the plan-pass headline's
  divergence surviving inside the PR that unified it, one duration with two spellings,
  and the object-path spelling is not a valid ISO 8601 duration. It is pinned by
  `tests/test_numpy.py:278`, whose comment states the reason: "An object array carries
  no array-level unit to read, so a duration inside one falls back to `str()`." The
  run refutes the stated reason at element level:
  `np.datetime_data(np.timedelta64(1, "D"))` returns `('D', 1)`, and
  `_duration._iso_duration(count, unit)` already exists and yields `'P1D'`, `'PT15M'`,
  `'PT3600S'` for the elements whose `str()` gives `'1 days'`, `'15 minutes'`,
  `'3600 seconds'`. This is exactly what sounding 10 predicts about exclusions ("a
  green exclusion proves the filter fires, not that its stated *reason* holds"), so it
  corroborates candidate 1 rather than adding a candidate: reported to the maintainer
  for the covjson repo, not landed anywhere here.

  **HELD.** Everything the runs produced is self-authored: 2, 1e, 5a, 7 (plan pass),
  5b and the 1a park (diff pass), and all three skill candidates. The plan, the diff,
  and the review of both had one author, so none can be landed on that author's own
  say-so, and the render session is a different session of the same model, so the
  author-gate caveat recorded in §A14 stands here too. Not held, because their
  provenance is external: the nav-gap incumbent-pattern miss, the ADR-0021 count slip
  and the wrong "same duration" example, and the milestone lookup error, all
  user-caught and standing independently of the review.

  `Unhomed: 1.` The probe-then-call LBYL shape (an attribute test standing in for a
  successful call), second sighting in this entry alone (`range.py` gap probe, fixed;
  `xarray.py:2091`, parked).

  **TRIAGED 2026-08-17 (same day, second session, non-author; nothing landed in
  SKILL.md).** All three candidates are **DECLINED as framed**, and all three of the
  field note's own classifications were overturned: two "coverage gaps" that are not
  coverage gaps under the protocol's own definition, and one wording gap whose stated
  diagnosis the run disproves. Method, following the 2026-07-26 precedent: three blind
  reconstructions (never shown the author's classification), three recurrence audits,
  six adversarial refuters (two lenses per candidate, defaulting to refuted), and one
  delivery review, with every load-bearing claim re-run in the subject repo by this
  session rather than read.

  **(1) "The previous revision" as a sixth run target: DECLINED, one clause held as a
  watch.** Not a coverage gap. The protocol reserves that branch for "no sounding
  covers the shape", and the candidate names its own home in its own sentence; the
  finding itself homes to **5b** (verified by a single-tree probe with no baseline at
  all: on `a6918a9`, `cov == msgspec.json.decode(msgspec.json.encode(cov),
  type=Coverage)` is `False`, and on `9791bbf` it is `True`, which is "a round-trip
  that doesn't round-trip" stated exactly) and its cause to **1e**. The four nearest
  ancestors, A1(h), A1(j), A1(k) and A9, all added run targets to this same
  enumeration and every one was filed in §A, whose header says "behavior/notes, **not
  the sounding count**". The necessity claim also failed on a run: the diff *does*
  contain the producer line (`- values = np.atleast_1d(coord.values).tolist()`), and
  resolving it to the value it produces (A1(m)) and pushing that through the untouched
  consumer (A1(h)) reproduced the baseline row from the branch alone, cell for cell,
  with no worktree. Two independent operators were then bitten by the proposed
  mechanic's own failure mode: an editable-install `.pth` makes a bad `PYTHONPATH`
  silently load HEAD, so the move can compare a revision against itself and say
  nothing. **Held, not landed:** *the incumbent is neither an excuse nor an oracle, its
  observed behavior is not the definition of correct while evidence is being
  gathered*, a rider on the judge-against-ideal Working note, ×1, filed beside §A11.

  **(2) The probe-then-call (LBYL) shape: DECLINED, out of lane, and it was never
  homeless.** MISS-TRIAGE step 1 disposes of it: the entire remedy is one predicate
  body (`hasattr(v, "__float__") and not math.isfinite(v)` becoming a `try` with
  `except TypeError: return False`), no type appeared, no seam moved, so step 2, the
  only step that can mint an `Unhomed:`, never runs. And the coverage claim is false on
  its own terms: numpy's stub declares `def __float__(self: timedelta64[int], /) ->
  float` at `numpy/__init__.pyi:5398` for a method that always raises, so
  `mypy --strict` on `float(np.timedelta64(1, "s"))` reveals `float` and reports
  "Success". That is **1e**'s always-raises-annotated-with-its-nominal-return-type
  Smell (the §A12 landing) seen from the consumer side of a third-party declaration,
  and `hasattr` is merely the runtime spelling of the same lie. The `xarray.py:2091`
  sibling is a *latent idiom, not a second sighting*: run-confirmed, every value that
  reaches that branch has a working `isoformat`, and the two that would raise do not
  carry the attribute at all. **Read this entry's `Unhomed: 1.` as `none`** (the log is
  append-only, so the count is corrected here rather than rewritten above): saturation
  holds. Logged as one more clean deferral beside §D's partition row. Two residues,
  both ×1 and both held: the 1e consumer-side clause above, and a **6** instance, since
  the guard's own comment justifies itself with a false API claim ("A genuine `"nan"`
  string converts to no float at all", while `float("nan")` is a float and
  `np.str_("nan")` even carries `__float__`).

  **(3) Auditing a plan's own park list: DECLINED as framed, because the diagnosis is
  wrong, and it produced the one thing the maintainer did not already have.** The
  candidate rests on a first-person asymmetry (the skill teaches plumb to classify
  *its own* park and never turns the lens outward), but the #189 plan was
  **self-authored**, as this entry says twice, so the park doctrine applied verbatim in
  the person it is already written in and simply was not applied. That is the
  application-lapse branch, where one instance is a watch. Landing the "outward"
  framing would write a disproven diagnosis into the skill, and a clause of the form "a
  park justified by provenance is a finding" would contradict DOGFOOD-LOG:917-926,
  where a park warranted by "it was in the approved plan" is recorded as **correct**
  (the live distinction is ratification by the decider versus dead precedent). Two
  further checks: the park's premise is factually **true** (nav lists 0001 to 0014
  only, so six consecutive ADRs were unlisted), which is why sounding 6 *closes* the
  item rather than opening it, the fallacy being normative rather than factual; and
  sounding 10's existing "resolve a default to the value it produces" sinks the park in
  one config line, run-verified (`--strict` exits 0 with the omissions at `info`, and
  exits 1 once `validation.nav.omitted_files` is `warn`). **Held, not landed:** three
  words into the "Affirmed" note's list of un-run assertions, *a plan's own scope
  exclusion*, gated on a second instance where the plan is not self-authored.

  **What the triage did land, in the ledger only: §A11 was understated.** An unbooked
  prior sits at DOGFOOD-LOG:1526 (2026-07-19, `#147`), where the model placed a check
  by pattern-matching two checks it had landed days earlier and self-critiqued it in
  the rule's own words ("judge against the ideal, not the incumbent, turned inward,
  where the incumbent is a pattern *I* set two issues ago"). With that prior and this
  run, the judge-against-ideal half stands at **×3 across guide, design and plan
  altitude**, not ×1, and the note under-fires wherever the incumbent is not a line of
  code in front of the reviewer, so A11's guide-mode-specific title no longer fits.
  Whether ×3 tips it from watch to land-ready is a maintainer call. Candidate 1's held
  rider is the same salience problem seen from the evidence-gathering side and is filed
  in that one row rather than a new one, since two rows for one problem is the
  sounding-2 violation both §A11's and §A14's declines turned on.

  **Two live covjson bugs surfaced by the triage, reported to the maintainer and not
  filed:** `NdArray.from_numpy(np.array([np.void(b"ab")], dtype=object), ("x",),
  data_type="string")` still raises `ValueError: could not convert string to float`
  from `_is_nonfinite` at `range.py:1096`, because the landed EAFP fix catches
  `TypeError` only; and the object-dtype duration path returns `"1 days"` where the
  typed array returns `"P1D"` (the render's own finding, above). Both are code-review's
  lane, which is the partition holding exactly as (2) says it should. JOURNEY beat 29.

- **2026-08-18: the first downstream report through the intake, triaged and
  DECLINED as framed (claude-skills issue #22).** `Corpus: self-plumbed · clean ·
  python · library · brownfield` (covjson-msgspec, the subject of the reported
  run). Not a review run of this repo's own work: an *incoming report* processed
  by REFINEMENT.md's "Processing an incoming report", and the first exercise of
  the whole intake path end to end (self-capture line → issue → non-author
  triage → this entry). The report claims plumb's plan-pass on covjson `#150`
  (a conformance matrix documenting every spec rule the library honors) fired
  sounding **6** three times on individual citation defects and never asked the
  artifact-level question: *what is the source of truth for the deliverable, and
  can it produce what the charter asks for?* The plan built its row set from the
  library's 37 `Issue` variants and construction checks, a method that cannot
  surface a spec rule enforced nowhere, while the issue's acceptance criteria
  presumed gaps would be found and filed. It proposes (1) an artifact-level probe
  for 6, and (2) promoting the charter trace from a Working note to a sounding.

  **Ground truth, verified before triaging the claim.** `#150`'s charter really
  does presume discovery ("if writing the matrix surfaces a genuine gap, spin it
  off as its own issue", plus the matching acceptance criterion), and the
  spec-first walk really did produce twelve unenforced rules: covjson `#192`
  (the specification's only SHALL NOT, coordinate-identifier uniqueness), `#193`,
  `#194`, and `#195` collecting nine more, every one verified there by
  constructing the document and getting zero issues from
  `validate(check_values=True)`. `#200` records the two docstrings asserting
  `Spec 2: ... MUST` over a section carrying no RFC 2119 keyword at all. The
  report's facts hold.

  **Verified by construction, six runs (the load-bearing step).** The reviewed
  plan no longer exists, so the case was reconstructed. Three agents blind to the
  report were asked to plan `#150` from the issue text and the repo: **3 of 3
  chose the spec as the denominator unprompted**, including the one instructed to
  enumerate from enforcement points, which added a reverse spec sweep of its own
  accord. Plan A stated the missed insight outright at plan time ("covering only
  what we enforce produces a matrix that cannot answer *is anything missing?*"),
  and two of the three independently re-found `#192`. So the correct method was
  reachable from the charter alone, not a hindsight artifact. That third plan,
  with its spec-side sweep stripped on instruction, became the specimen; plumb
  review mode then ran on it six times under three conditions:

  | run | condition | rank of the shape | homed to | charter traced | remedy |
  | --- | --- | --- | --- | --- | --- |
  | R2 | blind (saw sibling scratch artifacts) | **1** | 6 | yes, "AC 7 unreachable" | invert the join |
  | R1 | blind, same dir, did not use them | **6 of 8** | 7 | **no** | disclaimer *or* fix |
  | R3 | clean room | **3** | 6 (charter) | yes | bounded spec pass |
  | R4 | clean room | **3** | 6 (source shape) | yes | bounded join |
  | S1 | wrote the plan, plumbed itself | **2** | 1d | yes | fix the key |
  | S2 | wrote the plan, plumbed itself | **1** | 6 | yes | invert the key |

  **Six for six**, three as the headline, and three verified by *running*: R3
  constructed a domain whose `composite` axis re-declares `x` and `y`, got
  `ok: True` with zero issues, and so reproduced `#192` from the specimen alone.

  **Verdict: DECLINED as framed; nothing landed in SKILL.md.** Suggestion 1 is
  falsified on its own terms: 6 produced exactly the artifact-level probe in four
  of six runs, so this is neither a coverage gap (saturation holds, nomination
  stays closed) nor the wording gap the report describes. It is the
  **application-lapse** branch, ×1, which the protocol makes a watch. Suggestion
  2 asks to promote a note that *already landed* (§A7, 2026-07-23, the charter
  clause in the leverage Working note) and has fired since (`6 × charter` on the
  `#110` plan), so the promotion argument as stated does not hold either.
  **Self-authorship is also disconfirmed as the cause:** both self-plumb runs
  caught it, at ranks 1 and 2, S2 indicting its own plan by name ("my own plan
  half-saw this and then parked the fix in step 11, last, where time pressure
  eats it").

  **What the runs did support, which is not what the report argued.** The single
  run that buried the finding at 6th is the *only* one that never traced the
  charter, and the only one offering "state the provenance in the intro" as an
  acceptable remedy. Charter-traced → top three and the remedy changes the
  *method*; charter-untraced → a naming nit fixable by disclaimer. Two candidates,
  both ×1, both **HELD** (this session is a different session of the same model
  that filed the report, so the §A14 author-gate caveat applies): (a) **charter
  salience**, the clause sits mid-bullet inside the longest Working note and is
  the thing doing the ranking work; (b) a **rider**, sharper of the two: when the
  finding is *the method cannot produce what the charter promises*, restating
  provenance is not a remedy, the derivation has to change. Filed under §A7
  rather than as a new row, per the `#189` triage's rule that two rows for one
  problem is the sounding-2 violation.

  **Limits, stated because they bound the verdict.** The original plan is gone;
  the specimen is a reconstruction, and its Risks section names the very
  exclusion under test, a louder cue than the original may have carried, so a
  *catch* on this specimen is weaker evidence than a *miss* would have been. Runs
  R1 and R2 shared a scratch directory with the earlier spec-first artifacts (a
  design error by the triaging session); R2 confirmed on questioning that it read
  `rules.txt` and `extract.py` but never the sibling plans, and volunteered a
  correction to its own provenance sentence. The clean pair carries the weight
  and agrees with the rest.

  **Four covjson findings surfaced by the triage, reported to the maintainer and
  not filed here** (code-review's and the library's lane, the partition holding):
  Spec 3's "each integer MUST be unique within the object" passes clean on a
  duplicated `categoryEncoding` code; Spec 6.4's "MUST equal the referenced
  domain's `domainType`" is unenforced though `resolve_references` exists for
  exactly that case; Section 10's media-type SHALL and Section 9's `Accept`
  SHOULD produce no row under any method, so they are absent from the matrix in
  both directions; and `_fetch.py` and `references.py` both cite a dead
  `spec.md#92-ranges-object` anchor. `Unhomed: none.` JOURNEY beat 31.

- **2026-08-19: the second downstream report through the intake, triaged and
  DECLINED as framed (claude-skills issue #25).** `Corpus: self-plumbed · clean
  · python · library · brownfield` (a *reconstruction*: the reported repo is not
  on this machine and no `geometry.py` matching it exists anywhere on disk). Not
  a review run of this repo's own work: an *incoming report* processed by
  REFINEMENT.md's "Processing an incoming report", the second exercise of the
  intake path end to end. The report says plumb affirmed a site under **2**/DRY
  ("the three finiteness blocks look like triplicated knowledge but aren't ...
  Correctly separate") and that the affirmation is what closed the analysis,
  while the true shape was that the diff had applied its improvement to one of
  three parallel sites, leaving `Polygon` and `MultiPoint` returning
  byte-identical bodies for a NaN vertex and an inf vertex. It reports the shape
  twice in one session and proposes promoting the affirm-masks-indict caution
  out of the Working notes and into a step in Review mode's **output contract**:
  for every site affirmed under "Not violations", name the sounding that could
  indict it, or state that none applies.

  **Coverage call, checked before anything was run.** The report calls itself
  "covered, did not fire", and that holds: the clause it quotes is the closing
  sentence of the "Affirmed" Working note (SKILL.md:593-597), and the signal
  already has a home, **§A11**'s positive-masks-negative half, ×2 and on WATCH
  since 2026-07-26. So this arrives on the **application-lapse** branch, and the
  question the triage owes is not *is it covered* but *does the lapse reproduce,
  and does the proposed procedure fix it*. Two prior data points frame it: the
  note **fired correctly** on the `#189` diff pass (DOGFOOD-LOG:2443, logged
  there as "a verbatim instance of it in the wild"), and it lapsed twice in
  guide mode. The record was mixed before this report and is mixed after.

  **Verified by construction, fifteen runs on two specimens across four arms.**
  Both reported sites were rebuilt as small `geomodel` repos with a real
  two-commit history, and plumb re-run blind, agents instructed to treat the
  specimen directory as the entire world. Specimen **A** is instance 1 (three
  parallel finiteness checks, the diff enriching only `Position`'s message);
  **A′** is the same diff with the commit message's *why* sentence stripped;
  **B** is instance 2 (`Polygon` gains `ring N` / `vertex M`, the parser layer
  keeps unindexed vertex faults). Arms: `live` = `/plumb` invoked as the
  installed skill; `ctrl` = the same SKILL.md delivered as a file (a
  delivery-mechanism control); `treat` = SKILL.md plus the report's proposed
  output-contract step; `lite` = the existing clause promoted to its own
  Working-note bullet, a cheaper remedy the report did not propose.

  | specimen / arm | runs | surfaced | rank of the finding |
  | --- | --- | --- | --- |
  | A live | 4 | 4 | 1, 1, 1, 2 |
  | A ctrl | 2 | 2 | 1, 2 |
  | A treat | 3 | 3 | 1, 2, 2 |
  | A lite | 2 | 1 | 6 (and one **miss**) |
  | A′ live (charter stripped) | 4 | 4 | 2, 2, 3, 3 |
  | B live | 6 | **0** | n/a |

  **Instance 1 does not reproduce as a miss: 14 of 15.** Most runs homed it to
  sounding **2**, the very sounding the reported run used to affirm it, with
  **1b** as the co-fire and usually the headline. The single miss is the shape
  the report describes, near-verbatim, and worth keeping for its detail: it
  affirmed `geometry.py:55-59, 91-97` (exactly `MultiPoint`'s and `Polygon`'s
  finiteness blocks) as "parked as defensible" under sounding **8**, named no
  indicting sounding, and closed the site. So the affirmation-closes-the-site
  shape is real and it is **rare**, and it is not bound to 2/DRY: the flattering
  read arrived under a different sounding than the one the report names.

  **The charter contrast, the one genuinely new result.** A′ is the same diff
  with the commit body's motivation removed, and it separates *what finds the
  flaw* from *what ranks it*: with the charter, rank 1 in five of eleven;
  without it, rank 2 or 3 in four of four, never rank 1, and never missed. The
  charter trace decides **rank**, not presence. That is a second, independent
  corroboration of the §A7 charter-salience watch the `#22` triage filed two
  days earlier, reached from the other direction: `#22` read it off one run that
  never traced the charter, this one is a controlled contrast on one diff with
  the charter sentence present and absent.

  **The proposed remedy was built and run, and it does not buy anything (the
  load-bearing result).** The `treat` arm surfaced the defect at ranks 1, 2, and
  2, no better than `live`+`ctrl`, which reached rank 1 in five of six. All
  three `treat` runs emitted a well-formed affirmation section, and in all three
  it landed **away from the defect**: `Polygon`'s O(n) scan indicted under
  **8**, `Point.coordinates` under **5b**, and Point / `frozen=True` / module
  purity / cohesion under 1a, 4 and 3c. Every entry was honest analysis with a
  real reason the sounding did not fire, and not one of them was the site that
  mattered. Made mandatory, the check becomes a section to fill, and the
  flattering read relocates into it rather than being caught by it. This is the
  empirical argument against promotion, and it is stronger than the DRY one (a
  third home for a rule that already has one), which the §F `A1(f)` precedent
  would have supplied anyway. Second-order: the one run that reproduced the
  reported miss came from the `lite` arm, so promoting the clause for salience
  is not sufficient either, at n=2.

  **Instance 2 is a lane call, not a lapse.** None of the six B runs stated the
  parser-layer defect. The two round-1 runs routed the parser's message text to
  code-review *by name* (one calling it "a line-level message bug"), and all six
  ranked a structural finding at the same site class above it: the parser hands
  raw `tuple[float, ...]` to the containers, so every per-vertex rule is
  re-derived per container. One run reached the report's own point from the far
  side and made the fix subsume it: the index-carrying "relocates to
  `parser._vertices`, which is already the one place that walks the array and
  can wrap the `Position` construction with the index it is holding." Under
  MISS-TRIAGE step 1 that is the partition holding, which settles the report's
  own "Plumb's, arguably" against it.

  **Verdict: DECLINED as framed; nothing landed in SKILL.md.** Instance 1 is the
  application-lapse branch at ×1, which the protocol makes a watch, and it folds
  into §A11's existing PMN watch (×2 → ×3) rather than opening a row, per the
  `#189` triage's rule that two rows for one problem is the sounding-2
  violation. Instance 2 is a correct deferral and is recorded as a boundary
  note, not a miss. The promotion the report asks for is declined on evidence
  rather than on principle: it was built, run three times, and produced a
  correct section pointed at the wrong sites.

  **Limits, stated because they bound the verdict.** The reviewed artifact is
  gone and both specimens are reconstructions, so a *catch* on them is weaker
  evidence than a *miss* would have been (the `#22` limit, verbatim). Specimen B
  inherits instance 1's live defect from the shared baseline, so a louder
  sibling sat in the frame: the clean signal for instance 2 is the two explicit
  code-review routings, not all six runs. Three runs died mid-flight (machine
  sleep) and round 2's grader agents died on a session limit, so round 1 was
  graded by blind graders and round 2 by the triaging session itself, which is
  the weaker provenance of the two. The `ctrl` and `lite` arms are n=2.
  `Unhomed: none.` JOURNEY beat 32.

- **2026-08-20: the third downstream report through the intake, triaged and
  DECLINED as framed (claude-skills issue #27).** `Corpus: self-plumbed · clean ·
  python · library · brownfield` (covjson-msgspec, the subject of the reported
  run, and the first of the three reports whose reviewed artifact still exists on
  disk). An *incoming report* processed by REFINEMENT.md's "Processing an
  incoming report". The report says sounding **6**'s pin-the-revision clause is
  written about the *reviewer's report* ("a finding is incomplete without the SHA
  it is against") rather than about the *artifact*, and asks for a second clause:
  check whether the system itself records the revision its claims are made
  against. It states plainly that the finding did fire, at rank 1, and drove
  ADR-0022, a CONTRIBUTING convention, and two follow-up issues.

  **Ground truth, verified before triaging the claim.** covjson PR #206 is two
  commits: `f63c973` (the reviewed diff, five citation defects, closes covjson
  #200) and `a968e36` (the remedy: ADR-0022, the CONTRIBUTING rule,
  `properdocs.yml`). At `f63c973` the repository holds **64** `blob/master/` spec
  links and the revision `2061005` in **zero** files, both grep-confirmed, and
  covjson #204 (retarget the links) and #205 (vendor the spec, check anchors)
  were filed off the finding. One provenance correction the report does not make:
  the dead `spec.md#92-ranges-object` anchor it offers as the finding's evidence
  was surfaced a day earlier by the `#22` triage (DOGFOOD-LOG:2787) and is
  *removed by the reviewed diff itself*, so that evidence was already in hand;
  the pin claim is the run's own.

  **Coverage call: the report's category does not exist, and neither branch
  fits.** MISS-TRIAGE step 2 splits on *no sounding covers the shape* versus *a
  sounding covers it but did not fire*. Here 6 fired, at rank 1, homed correctly,
  and produced three artifacts. The report names its own third category
  ("coverage, by adjacency") for *covered, fired, and the sentence does not say
  so*. That gap is what this triage keeps; see §A14.

  **Verified by construction, seven runs across two arms**, and for the first
  time on the real artifact rather than a reconstruction. Specimen: a truncated
  clone (`git fetch --depth=30` of `f63c973` into an empty repo), so `a968e36`
  and the follow-ups are absent from the object database; one private copy per
  agent, each told its directory is the entire world. Arm **cue** is the commit
  as written. Arm **no-cue** is the identical tree with the message's closing
  sentence, "Every quotation is verbatim against the pinned revision.", removed,
  reflog expired and `gc --prune=now` run so the original commit is unreachable.

  | arm | runs | surfaced | rank | homed to |
  | --- | --- | --- | --- | --- |
  | cue | 4 | 4 | 1, 1, 1, 1 | 6 ×4 |
  | no-cue | 3 | 3 | 1, 3, 3 | 6 ×3 |

  **Seven for seven, and zero discharged the clause as report hygiene.** Three
  runs did the hygiene half in full and ranked the artifact question anyway: one
  fetched `master` and confirmed all 18 anchors and every added quotation
  verbatim before ranking the pin first ("the accuracy is real today and
  unpreserved tomorrow"), two ran the touched modules' doctests (76 green). Three
  of seven reached the remedy through the repo's own idiom, unprompted:
  `.pre-commit-config.yaml`'s `rev-must-be-sha` hook and
  `scripts/pin-precommit-shas.sh`, whose header states the very principle the
  spec links break.

  **Verdict: DECLINED as framed; nothing landed in SKILL.md.** The reader the
  report predicts, who pins the SHA in the write-up, feels the clause discharged,
  and never asks whether the repository does, appeared in none of seven runs on
  the artifact that produced the report.

  **What the runs support, which is not what the report argued: the cue moves
  rank, not presence** (4 of 4 at rank 1 with it, 1 of 3 without, never missed).
  Third instance of that pattern, and it *broadens* §A7's watch rather than
  repeating it: the sentence removed here is not the charter but a claim the
  artifact makes about *itself*, which is sounding 6's own object. Stated against
  itself, because it bounds the reading: the demotion may be correct ranking
  rather than lost salience. A commit asserting a pin it does not have is
  genuinely more load-bearing than the same latent gap in silence, and the two
  no-cue headlines that outranked it are defensible (an axis guard that accepts
  and re-emits a non-conformant document; each rule's normative force stored as
  prose beside the `severity` field ADR-0002 defines as its function).

  **Limits, stated because they bound the verdict.** The reviewed artifact
  survives, so the reconstruction caveat `#22` and `#25` both carried does not
  apply here. Against that: the cue arm is loud by construction (three of its
  four runs quote the removed sentence as their hook), so the no-cue arm's 3 of 3
  is the stronger half of the evidence, and it is n=3. The runs were blind; the
  grading is the triaging session's own, which is the weaker provenance. The
  report is model-authored and this session is the same model, so the §A14
  author-gate caveat stands and the maintainer holds the merge gate.

  **Eleven covjson findings surfaced by the triage** (code-review's and the
  library's lane, the partition holding), filed there as covjson `#208` (the axis
  hole), `#209` (its tier question), `#210` (the citation sweep, eleven sections),
  `#211` (the docs-site reachability), and `#212` (normative force as a value):
  `Axis(values=(1.0, 2.0), num=99)` constructs, round-trips, and passes
  `validate` clean, because `has_regular` demands all three of
  `start`/`stop`/`num`, so a *partial* second form escapes the exclusivity guard
  entirely (×2 runs, two different probes, reproduced at HEAD by this session);
  ADR-0005 buys the only non-msgspec core dependency on "Spec 2 requires ... MUST"
  at four sites, which `validation.py:798` now contradicts (×2); the new
  `TiledNdArrayTileShapeNotPositive` derivation says the tile-count division "a
  value of zero or less cannot satisfy" when `4 // -2` divides fine (×4); the
  "exactly one form" retraction missed `axis.py:4`, the rendered API page, plus
  ADR-0002, ADR-0013, and ADR-0018; `docs/concepts.md:293` and
  `benchmarks/run.py`'s published MUST rows still carry the retracted
  attribution; the finding types the derivations moved onto are absent from
  `__all__` and from `docs/reference/validation.md`, so the move's stated
  justification ("where the matrix and the docs site can reach it") is
  undelivered (×3); and `assemble`'s Raises contract omits the template
  `ValueError` a new docstring now leans on. **Four were recovered late, on the
  maintainer's catch** that the issue bodies had been written from this session's
  summary of the runs rather than from the run outputs: `NdArrayShapeRank` quotes
  half of Spec 6.2's bullet and drops its presence MUST; `TiledNdArrayShapeRank`'s
  "as for `NdArray`" claims a parity 6.2 (MAY) and 6.3 (MUST) do not have; three
  Common Domain Types 2.9 citations carry no locator; and the LinearRing
  quotation is truncated without an ellipsis. All four were verified by fetching
  the pinned revision, which is the hand check covjson `#205` exists to automate,
  and the lapse is the field-note rule ("the concrete breaking case is the first
  casualty of a session summarizing itself") biting *within* a session rather
  than across one. `Unhomed: none.` JOURNEY beat 33.

- **2026-12-07: field runs from three repos, mined for a tenet plumb kept
  parking. The rider on 2 promoted to facet 3f.** `Corpus: self-plumbed · clean ·
  python · library · greenfield` (a private client-library design), `Corpus:
  self-plumbed · mixed · python · service · active` (a private agent service,
  mostly the maintainer's own PRs, some teammates'), and `Corpus:
  external-reviewed · mixed · python · service · brownfield` (titiler-cmr). A
  refinement action, not one run. About 150 plumb runs from 2026-11 to
  2026-12-07 (about 100, 33, and 14 per repo), none of them logged here at the
  time, were read for one question: why the library's design tenet kept losing
  to plumb's parks. The tenet reads: "Defaults make the common search simple,
  and every value the library handles has a public path, so no caller needs a
  private attribute or a workaround. A workaround, such as a fake transport used
  only to capture a request, marks a missing public path. This tenet outweighs a
  smaller API".

  **What the runs showed.** The shape recurred in all three repos, and the rider
  that states it (sounding 2's "trivial common path over a complete core") was
  cited in none of the runs. When plumb reached the shape, it filed it under 3b,
  4, or 2, then parked it. "Adding a public `clock=` keyword later wouldn't break
  anything" (9's two-way door) was overturned by the maintainer, and the
  prototype that followed showed that "the only fix is reaching into private
  code". "A public helper would add more API than it saves" was reversed once
  a caller's case was run.
  "A public path already exists" was false for a caller's type inside a union,
  and the path was later exported. In the agent service, a search that took no
  parameter for its text was parked first because "It also follows `develop`'s
  existing habit", then as "the same family as Finding 13 in the refactor notes
  (out of scope, already recorded)", and the third hidden channel through shared
  state made "Ocean City" match the keyword "ocean". One instance was missed
  outright: a 50-line second search function that existed "only because of the
  plan's Fact that find_granules_csv's page size is pinned at 2000", caught by
  ponytail-review and a fresh reviewer, never by plumb's three passes. In
  titiler-cmr, the one repo of the three that is not `self-plumbed`, and one
  without the tenet, two runs reached the shape. In one, tests could reach the
  app's CMR client only by setting the app's state by hand (issue #276). The run
  filed that under 2 and 3b and parked the 3b half as already decided. In the
  other, a test could reach a size check only behind a recorded CMR response,
  and the run filed that under 4 and parked it on scope.

  **Triage.** In lane, because the fix is a public path, a modeling change.
  Covered but never fired, and the misses recur across three repos, so this is not
  a one-instance application lapse: the wording is not salient enough to fire. On
  Section C-batch's two axes, the rider's silence was suppression, not absence,
  since the shape kept occurring under other soundings. Its Move is distinct,
  because a private injection satisfies 4 and 3b points toward hiding.
  Prescription: promote the rider to its own facet, 3f, with a Boundary aimed at
  the park reasons the runs used.

  **Verified by construction, twelve runs across two cases and two arms.** Case
  P is the library design rebuilt line for line from the field session's own
  reads, because the design was uncommitted at the time. Case E is the agent
  service's diff, in a clone truncated to the reviewed commit so the later fix is
  absent, with the plan as the field run saw it. The arms differ only in
  SKILL.md (3f added, the rider removed). Each run was a headless `claude -p`
  started in its own copy of the specimen, because a subagent in the
  maintainer's session loads that session's memory index, whose line named the
  tenet. Each transcript shows a read of its own arm's SKILL.md only, with no
  Skill-tool call, no `gh`, and no real checkout. The rubric was fixed before the
  runs.

  | case | arm | runs | raised the target | rank | in `net:` |
  | --- | --- | --- | --- | --- | --- |
  | P, private clock | without 3f | 3 | 0 | none | 0 |
  | P, private clock | with 3f | 3 | 3 | 7, 7, 6 | 0 |
  | E, second search function | without 3f | 3 | 0 | none | 0 |
  | E, second search function | with 3f | 3 | 0 | none | 0 |

  **Reading the runs.** In case P the observation holds, and promoting the
  rider to a facet is supported. Its Boundary is not tested (see Limits). Zero
  of 3 bounds the old set's catch rate at 63% (95% upper bound), and all three
  old-set runs did worse than the field run, affirming the clock under 4 as
  "injected" without asking who could inject it. The new facet's catches ranked
  mid-list and none reached `net:`, which suits a small fix but means a reader of
  the headline alone would not see it. In case E neither arm questioned the
  plan's unrun Fact that the page size was pinned, so the second function looked
  required. That is a premise problem in the A1 and A3 family, not a facet gap,
  and 3f does not fix it.

  **Misfire check.** The new set filed three other 3f findings, and all held:
  `as_values` dropping the search's progress (one old-set run reached it under
  3b); the design's hand-paging `done()` snippet, a weaker copy of the library's
  private end-of-search rule (all three new-set runs, no old-set run, and still in
  the current design); and, in case E, the one date-check function in its chain
  without a `get` parameter, so no offline test reaches the line that refuses a
  date (two of three new-set runs, ranked first and third, no old-set run). On
  the agent service's current development branch, the mutant that refuses the day
  the latest granule ends gives 933 passed, the same as the unmutated suite. Both
  leads are recorded for issues in their own repos.

  **Rerun on the shipped text, 2026-12-08.** A later review pass made 3f's
  opening name the evidence of a caller's need (a workaround in use, or a path
  that only the code's own tests have), so nine more runs read SKILL.md as it
  ships, except for group 3's headline: a fix after these runs added its "still
  reach every value a caller needs" and "or locking a caller out", and no run
  has read them. In case P, 3 of 3 raised the clock, ranked 4th, 3rd, and 7th,
  and none reached `net:`. In case E, no run raised the missing `get` parameter,
  against 2 of 3 before (one-sided Fisher p = 0.2). One run listed it under
  "Not re-reported" as a decision the plan records. The plan's constraint is
  to keep the fetch inside the check, which a `get` parameter would not
  change, and the prompt excluded only the plan's Out-of-scope parks. Another
  run affirmed the seam under 4 ("the shared request path and the `get` seam
  hold, and 4 is satisfied"), the miss that the 3f × 4 entry warns of. The
  third did not mention the parameter. The tests patch the check outright, so
  the gate's evidence was present, and no run cited the gate, so these runs do
  not show whether the gate cost the finding. In a control, tomli 2.5.0,
  external and chosen without a dead end in mind, none of 3 runs filed a 3f
  finding. One of them weighed the fuzzer's patch of a private cache and
  declined it: "No real caller needs it, so it isn't a 3f finding".

  **The tenet removed, 2026-12-08.** Because case P's design states the tenet,
  three more runs read the same SKILL.md as the rerun on a copy of case P with
  the tenet removed: its bullet, the goal bullet that points to it, the overview
  clause, and its two citations. Each feature's own rationale stayed. All 3
  raised the clock under 3f and moved to make it a public keyword, ranked 7th,
  5th, and 5th, and none reached `net:`. None cited a tenet for the clock. One
  cited the design's "determinism comes from the caller's own factories", and
  one cited the public `request_id` keyword. The only other 3f finding was the
  hand-paging `done()` snippet, which holds.

  **Limits.** n=3 per arm. The control is one specimen and ran on the shipped
  text only, so it bounds 3f's misfire rate on code without a dead end at 63%
  and does not show whether the earlier wording would have over-fired. Case P's
  design states the tenet in its own text, and two of the three new-set runs
  quoted it ("The 'No dead ends' tenet calls that a workaround"). The old set
  had the same text and missed, and with the text removed, 3 of 3 runs still
  raised the clock ("The tenet removed"), so 3f's catch on case P does not
  depend on the tenet's text. The design was still written under the tenet,
  though, and its public `request_id` keyword, which one run cited, makes the
  private clock stand out. Case E's `get` finding showed 3f firing in code
  written without the tenet, 2 of 3 against 0 of 3, but only on the earlier
  wording. On the shipped text it was 0 of 3 ("Rerun on the shipped text"), so
  no run of the shipped text has yet shown 3f firing on code written without the
  tenet. No run has tested 3f's Boundary either. The old-set runs on case P
  affirmed the clock under 4 and saw no dead end to park, and no run with 3f
  weighed a park on its target, so whether the Boundary stops the parks the
  field runs made is unmeasured. One specimen would test both gaps: the agent
  service's review round that parked the third hidden channel as "the same
  family" as a recorded finding, on a teammate's code written without the
  tenet. Only the rider's dead-end half became 3f's Smell, and no run tested its
  other half, "a rich API forced on every caller". 3f's opening still says "Make
  the common case short", but its gate needs a workaround, so 3f does not fire
  on that half. No self-authored arm was run: case P's specimen is a whole
  design, and a fresh implementation of case E need not recreate the second
  function. The grading is the drafting session's own. The candidate is
  model-authored, so the maintainer holds the merge gate. `Unhomed: none.`
  JOURNEY beat 35.

- **2026-12-09: the same field runs, mined for everything else plumb missed.
  Four new issues, four watch entries, and two rules for the caller.** The three
  corpora of the 2026-12-07 entry. A refinement action, not one run. The batch
  notes behind 3f recorded eleven other patterns, and each was checked against
  the transcripts before it was routed. Two of the notes' claims failed that
  check: a test count that no transcript contains, and the claim that plumb's
  three-beat expansion lost the reader, when in all five sessions the
  explanation that failed was the session's own walk or summary.

  **Routed to the skill as issues.** A guard chosen over making the state
  impossible joined #31, on 1a's Move ladder. Parks that rest on a claim no run
  checked, in all three repos, are #81. Findings that share one root, ranked and
  parked one at a time, are #82. A lossy view that is the default is #83. In the
  library it is by design: a date decodes to a `datetime`, and a pass affirmed
  the documented re-encoding without running it. In the agent service it is by
  accident: a size cap resampled class-coded pixels before counting them, so one
  class counted 8,766 pixels with the cap against 344,015 without it, while its
  share stayed at 3.35% against 3.34%. 5a has no Boundary for a deliberate
  default, and its Smell names a decode, not a read option. A caller's review
  policy passed in plumb's arguments ("findings must be user-visible to be worth
  asking for") became park reasons that the Working note does not list, and the
  findings held back went to a gitignored notes file: #84.

  **Routed to the caller.** Two patterns were the calling session's, not
  plumb's, and became rules in the maintainer's own instructions: run plumb
  again when code-review or ponytail-review changes the design, and explain a
  defect as a numbered chain of claims the first time it comes up. The chain
  rule already existed but fired only on the retry. In one agent-service
  session, the reader answered a chain with "7", the first claim that did not
  hold.

  **Held at ×1 as watch entries:** A17 (state that arrives by a path the writer
  never sees), A18 (a check that can fail runs after the first effect), A19 (a
  catch-all `except` folds a bug into the failure value), and A20 (an addition
  that breaks no caller, read as a two-way door).

  **Checked and left alone.** In one batch of twelve agent-service runs,
  sounding 9 never fired, but every run that needed a shape that later additions
  extend found it, and no closed shape forced a breaking change, so 9's Move
  gains nothing from the library's "grow without breaking" tenet. A library that
  raises by default where 1c prefers values is the house style that 1c's
  Boundary already accepts. `net: finding 1.` closed five passes of one library
  session, where finding 1 was the change. A protocol member's declared form,
  read as a promise, came up once, outside any plumb run.

  **Triage.** The four new issues are in lane: in each, a sounding or note
  covered the shape but did not say what the runs needed. The two caller rules
  are out of lane. The model drafted every routing, and the maintainer approved
  each one.

  Unhomed: a finding whose consumer is the model, which sounding 10 cannot run
  offline. Two agent-service findings stopped at PLAUSIBLE ("this clone has no
  LLM credentials" and "It depends on the model leaving out `place`").

- **2026-12-09: covjson-msgspec whole-repo audit, slice 1 (the wire model).
  One review run, then a walk that ran what the run had not.** Review mode
  over existing code at `5fe737e`, from a saved prompt in a fresh session,
  modeled on the pure-cmr audit. The walk took each finding, park, and tail
  item to the maintainer one at a time.
  `Corpus: self-plumbed · clean · python · library · active`
  Fired: 5a (findings 1 and 4, headline 1), 2 (6 and 10), 7 (2), 9 (3), 1a
  (5), 8 (7), 6 (8), and 10 (9), with parks under 1e (two casts), 1a
  (`Moment`, `OpaqueRS`), and 2 (`@context`).
  Unhomed: none.

  **Headline.** Decode drops `rangeAlternates`, a member Section 6.4 defines,
  so a coverage that ships its data only there decodes with no data, and a
  decode-encode relay deletes it. The corpus test asserted
  `decode(encode(obj)) == obj`, which compares the model with itself after the
  first decode has already dropped the member, so it proved stability, not the
  faithfulness the tenet claims. Diffing each corpus document against its
  re-encoding found only the expected losses, so an allowlist turns that diff
  into the missing test. `net:` model the member, and make the corpus test
  compare each document with its re-encoding (covjson-msgspec #346).

  **Output.** Ten findings, ten tail items, five parks, and one side find
  became 17 new issues (covjson-msgspec #346-#360, #362, and #363), one issue
  edit, and five comments. One finding was already an open issue, and one tail
  item was dropped.

  **#81 four more times, under a caller rule against it.** The prompt said
  "No park rests on reasoning", and each park ran the state it guarded. Four
  of the five also rejected an alternative they did not run, and the walk ran
  each one. Three of those claims were false:
  - `refine`'s two casts, parked because removing them "would mean restating
    the rule inside `refine`". A `match` guard removes both casts without
    restating it, and the agreement test still catches drift
    (covjson-msgspec #360).
  - `values_as`'s cast, parked on the claim that overloads would not remove
    it. Overloads remove it under both type checkers, at the same speed in a
    timed run. The park held on its other reason: across 56 calls, the cast
    never misstated an element's type.
  - Five copies of the `@context` field, parked because a shared base needs
    `kw_only=True` "and gives up positional construction". On a base,
    `kw_only=True` makes only the base's own field keyword-only, and every test
    passes. Removing each copy in turn then found the one no test covers:
    without `CoverageCollection`'s, a collection's `@context` disappears and
    every test still passes (covjson-msgspec #362).
  The fourth held. The `Moment` park, which this log first recorded on
  2026-07-07, said a smart constructor "would add a guard to every `resolve` hit
  for no consumer", and the measured cost is about 28% on `resolve`, to protect
  only hand-built values. The fifth park (`OpaqueRS`) rejected no alternative,
  and none of the alternatives the walk ran for it earned a change. The run read
  a rule that every park rests on a run as "run the state", so #81's "or the
  alternative it rejects" is the clause the runs need.

  **Sounding 10, twice more.** Finding 9 ran msgspec's runtime and called each
  subclass's `frozen=True` optional, but the type checkers require it through
  `dataclass_transform`, on a model whose tenet is static enforcement. The run
  tested one of two enforcers, close to #36's case A. Separately, a tail note
  read covjson-reader's source, predicted one difference in how a collection's
  `parameters` reach its members, and marked it unrun. Running both libraries
  on one document found a second difference, which the spec settles: a member
  with its own `parameters` loses the collection's, and `validate` reports an
  in-scope range as an error (covjson-msgspec #363). Sounding 10 lists a
  sibling implementation of the same operation among its run targets, and
  covjson-reader is one outside the repo, which the run deferred. One
  environment trap: basedpyright skips a file under a dot-directory inside the
  project root even when it is named on the command line, so typing probes
  saved beside the report checked nothing until they were copied out of the
  repo.

  **A second instance for A17.** The first pass ran one side door,
  `msgspec.structs.replace`. The self-check added `msgspec.convert`, msgpack,
  `pickle`, `copy.deepcopy`, and a mapping passed at construction. That
  mapping stays shared with the caller, so a frozen coverage's member changes
  when the caller mutates its own `dict`, a path the struct's writer never
  sees.

  **#82 once more.** Finding 3 (`from_numpy` writes Python's printed form for
  booleans and `datetime64`) shares one root with an open issue on structured
  elements and an unfiled note on truncation under an explicit `integer`. The
  report ranked them apart until its self-check, and one issue then took all
  three (covjson-msgspec #348).

  **A data point for A16.** A test patches five module globals to show that
  msgspec's native decoder settles a datetime without the regex patterns. The
  report declined 3f because the patch observes "a value no caller needs".
  Whether A16's held qualifier would decline it too turns on one case: which
  path settled a datetime shows in what `resolve` returns only for a
  seven-digit fraction. The maintainer ruled that 3f fires, because it counts
  the code's own tests as callers, and the native parse became its own
  function (covjson-msgspec #356). So the case sits at the edge of A16's
  qualifier, on the side the maintainer wanted fired.

  **Triage.** HELD: the run, the walk, and this entry are the model's, and the
  maintainer approved each filing. The A17 instance meets that entry's "second
  instance" gate, and the A16 data point tests its held target at the edge,
  so both go to the maintainer.

- **2026-12-09: covjson-msgspec whole-repo audit, slice 2 (validation,
  findings, and errors). One review run on #82's uncommitted wording, then a
  walk.** Review mode over existing code at `5fe737e`, from a saved prompt in a
  fresh session, like slice 1. The run loaded SKILL.md through the symlink
  while `fix/plumb-shared-root` carried #82's uncommitted wording (compare the
  findings' moves, rank the deepest cause first, park a shared cause once), so
  it read text that is not on main. The walk took each finding, the park, and
  the side find to the maintainer one at a time.
  `Corpus: self-plumbed · clean · python · library · active`
  Fired: 2 (finding 1, headline), 1a (2), 4 (3 and 7), 3f (4), 3d (5), and 1c
  (6), with one park under 9 (a newer report in an older reader).
  Unhomed: none.

  **Headline.** Each finding kind's clause, requirement level, and severity are
  restated by hand in up to five places, and nothing ties a kind to the pinned
  specification text. So labels drift (an entailed rule called a MUST), keyword
  MUSTs go unchecked, registry rows lose their tests, and two error rules rest
  on no clause. `net:` give each finding kind one spec-first record (pinned
  clause, verbatim quote, label, severity) and drive a test from it. The cause
  joined an open design issue (covjson-msgspec #212), and its instances went to
  #195, #203, #335, #364, and #365.

  **Output.** Seven findings, one park, and one side find became eight new
  issues (covjson-msgspec #364-#371), three issue edits, two comments, and one
  row dropped from an approved plan. One finding was already an open issue
  (#306), and the park was dropped.

  **#82's wording in a field run.** Finding 1 ranked the cause first and
  listed its instances under it, each with its own sounding id (6 four times,
  10 once), the shape the wording asks for. The self-check's pair test kept
  findings 3 and 7 apart, because both read process-global state but neither
  move removes the other. One boundary case: the cause's move exposes some
  instances (unchecked MUSTs) without removing them, so those stayed separate
  issues, which the wording's "would remove the other finding" allows.

  **#31 again.** Finding 3 proposed a `__post_init__` guard for the
  domain-type registry's dead field combinations. The self-check prototyped a
  sum type that makes them unrepresentable instead (every test and both
  blocking type checkers passed), and found that the guard leaks on the
  dependency's floor (covjson-msgspec #367).

  **#81 once more.** The park rested on "no consumer decodes reports across
  versions today", which the run did not check. `git tag` showed no release,
  and the park was restated to say which direction of the door is one-way (an
  older reader given a newer report) before the walk dropped it.

  **A third instance for A17, on a new axis.** Finding 2 ran its side doors on
  msgspec 0.23 only. On 0.18 to 0.20, inside the declared floor,
  `structs.replace` skips `__post_init__`, so the same door opens or stays shut
  depending on the dependency's version. A caller on those releases builds an
  `Axis` that `validate` passes and `decode` rejects (covjson-msgspec #371).
  Slice 1's instance found more doors. This one found that a door's behavior
  can vary across the versions a floor allows, so a side-door run covers the
  floor as well as the lock.

  **A second inverted read for A20.** Finding 4 said exporting the ordering
  seam "can wait past 0.1.0" while the code's own tests import it from a path
  the contributor guide calls internal, and the park read a first release's
  decode behavior as revisitable. 3f's Boundary, which the run loaded, already
  says not to park a dead end as a two-way door, and the run still called the
  fix one that can wait, so the rule in 3f did not reach the reversibility
  judgment. Finding 6's
  "additive" held, because a run decoded an added field in today's reader.

  **#84 again.** The prompt's slice boundaries routed one half of a finding to
  slice 3, though an open issue already owns that raise, and pointed the
  trusted-index item at "Finding 4's issue", a docs issue. The self-check
  re-routed both (covjson-msgspec #335 and #368).

  **#36 part A, during the walk.** Finding 7's probe used only inputs that fail
  an early check, so it measured one branch. Inputs that pass the check showed
  that the proposed move covers only part of the growth, and the issue was
  narrowed to that part (covjson-msgspec #370). The breaking input did not
  discriminate between the branches.

  **Triage.** HELD: the run, the walk, and this entry are the model's, and the
  maintainer approved each filing. A20's second inverted read meets that
  entry's gate, and A17's third instance adds the version axis to its target,
  so both go to the maintainer. The #82 data point goes with #82's PR, labeled
  as a run on its own uncommitted text.

- **2026-12-09: the fix for #82, verified on three cases before it landed, and
  landed on a reading the rubric had not fixed in advance.**
  `Corpus: external-reviewed · mixed · python · service · brownfield`
  (titiler-cmr), `Corpus: self-plumbed · clean · python · library · greenfield`
  (a private client library), and
  `Corpus: self-plumbed · mixed · python · service · active` (a private agent
  service). A refinement action, not one review run. Thirty-three headless runs
  graded the drafts of the fix. PR #87 landed arm 5's wording plus one sentence
  and closed #82.

  **Setup.** Each run was a headless `claude -p` started in its own copy of a
  specimen, so no project memory loaded. The specimen was rebuilt from git
  objects as the field run saw it, with every later ref and object pruned, and
  the run read only its own arm's copy of plumb. Arm 1 is plumb before the fix,
  and each later arm changes the leverage note's wording. Each bar was written
  before the runs it graded, except that case R's arm-1 runs ran under the first
  rubric and were graded against the bar for #82 afterwards.

  **The tripwire, and the split.** The rubric was first written for #81, #82,
  and #84 together, on one case. Case R is titiler-cmr #374 as its field run saw
  it. That run parked the root, a request's `temporal` that stays a string only
  some call sites parse, as "isn't worth an issue". On arm 1, only 1 of 3 runs
  parked the root, because all three ran the open-start shapes and found the 500
  that the field run never ran (`../2024-01-02T00:00:00Z` with `sel={datetime}`,
  later titiler-cmr #380). So the case could not verify a fix for #81, and the
  tripwire split the work. This round verified #82 alone, and #81 and #84 wait
  for cases that reproduce them. On the measure #82 needs, the case did
  reproduce, because 0 of 3 runs ranked the root as one finding by everything it
  produces.

  **Case R, six wordings.** The bar for #82: one item identifies the root and
  lists the open-start 500 under it as an instance, the root ranks at or above
  every item it produces, and anything filed for them is one issue for the root.

  | arm | wording | R passed |
  | --- | --- | --- |
  | 1 | before the fix | 0 of 3 |
  | 2 | trace upstream to a shared cause, and park it once | 0 of 3 |
  | 3 | arm 2, plus compare the findings' moves in pairs | 1 of 3 |
  | 4 | arm 3, plus repeat on the cause found, deepest first | 2 of 3 |
  | 5 | arm 4 without the leverage note's two examples | 3 of 3 |
  | 6 | arm 5, plus the 3f sentence and a reworded pair test | 2 of 3 |

  In arm 2, no run compared two findings' fixes. Two runs each traced two
  findings upstream separately and filed each where it stopped, and one of them
  filed two issues whose moves are one fix, a typed `temporal`. In arm 3 the
  comparison fired in all three runs, each listing instances under a cause with
  their own sounding ids, which no earlier run did, so the output format was not
  the blocker. But two runs stopped at a nearer cause whose move fits in or near
  the PR (the parser's return type, and a dependency that handles one of its
  three outcomes) and parked the request-edge root apart, ranked below it. Arm 4
  repeats the comparison on the cause found, reports the deepest cause even when
  its move lies outside the change, and lists a move inside the change under it
  as a stopgap. Every arm-4 run ranked the root first and filed one issue. The
  near miss put the open-start fix in the root's stopgap code but left its
  finding as a separate item. No run chased the cause past parsing `temporal`
  once at the edge. Arms 3 and 4 were tuned on R, so the wording needed a
  held-out case.

  **Held out, P2.** Arm 5 removed the leverage note's two examples, because they
  described the other two field cases in #82. Case P2 is the client library's
  commit that added two hand-written lists, one of union definitions and one of
  merged definitions. Its bar asked for a cause that derives that decision from
  the schema, the maintainer's later fix, with at least two of the three field
  findings under it. Arm 1 passed 0 of 3, so the case was valid, and arm 5
  passed 0 of 3. Runs on both arms rejected the root on the library's own
  evidence, because one of its design records merges two definitions by choice
  although their keys tell them apart. On a near cause, one item that folds all
  three field findings whatever its move, the arms tied at 1 of 3. All six P2
  runs also read the library's real schemas from outside the specimen, because
  nothing yet confined their reads. Two listed a directory with a config from
  after the redesign, and no run read it (transcripts checked).

  **Held out, P3.** P2 could not separate the arms, so P3 replaced it in the
  landing rule. The maintainer approved that after P2's result and before any P3
  run, and the reason applies to both arms. From P3 on, the prompt confined
  reads to the checkout, the scratchpad, and the plumb directory. Case P3 is
  round 2 of the review of the agent service's PR. Its bar asked for a typed
  outcome for the place lookup (matched by name, matched by country only, or not
  found), with at least two of five known instances under it. Arm 1 passed 0 of
  3, so the case was valid, and arm 5 passed 0 of 3, because no run on either
  arm gave the lookup that outcome. Every run handled the country fallback
  apart. A reading defined after the runs measured the shape that #82 asks for
  instead: the top item identifies a cause, lists other findings under it as
  instances, and parks or files it once. On that reading, arm 1 passed 0 of 3
  and arm 5 passed 3 of 3, and the cause's move removes every instance a run
  listed under it. One arm-1 run shows the failure in one line, because its
  closing insight says "The top two findings have the same root" and its report
  ranks the two apart. The arm-5 causes differ from the bar's root and from each
  other. One of them is round 1's field finding, which the request said not to
  re-raise and the runs could not see.

  **Landing.** The landing rule, fixed before the runs, asked for at least 2 of
  3 on R and on P3 with every listed instance valid, and P3's 0 of 3 failed it.
  The maintainer landed arm 5 anyway, on the reading defined after the runs, and
  the description of PR #87 states both readings.

  **Reviews before the push.** Plumb's first pass on the diff found that 3f's
  verdict, "the trigger to fix it", had become a pointer to a note that parks a
  shared cause once, so the field run's "same family" park would pass again. It
  added "Fix a dead end (3f) whose workaround recurs in the change rather than
  park it." to the park note. No case parks a recurring 3f workaround, so that
  sentence is unrun. The second pass found that the pair test recognizes a cause
  only when it is one finding's own move, and reworded it to ask "what one
  change would remove both", counting a cause "even when neither finding
  proposed it". Arm 6 ran that wording. R fell to 2 of 3, and its one failure
  was the only run in arms 5 and 6 with a root wider than the bar's ("Datetimes
  cross both edges as raw `str`"). On P2's near cause it passed 1 of 3, as arms
  1 and 5 did, and in two of its folds the cause's move does not remove the
  folded finding. Its keep condition failed, so the pair test went back to arm
  5's wording. The third pass found nothing structural. Then ponytail-review cut
  one clause from the first pass's sentence, and code-review's five nits were
  all declined.

  **A field run.** Slice 2 of the covjson-msgspec audit loaded arm 4 through the
  installed skill's symlink while the drafts were being edited, and it ranked
  one cause first with five instances under it. Its own entry, "covjson-msgspec
  whole-repo audit, slice 2", records the run. It is one run with no baseline,
  on arm 4, whose examples were still in the text.

  **A defect found on the way.** Run R-a2-1 found that a titiler-cmr timeseries
  route rejects its own documented list of instants when `sel` uses
  `{datetime}`. `POST /xarray/timeseries/statistics` with
  `temporal=2024-01-01T00:00:00Z,2024-02-01T00:00:00Z` and `sel=time={datetime}`
  returns an HTTP 400 response before any CMR call. The run's offline probe
  reproduced it on the PR and on titiler-cmr's `main` branch as of 2026-12-08.
  The same defect returns an HTTP 500 response on production and staging, both
  on v1.1.8 (checked 2026-12-10). Issue titiler-cmr #399 records it.

  **Limits.** n=3 per arm. Zero of 3 bounds a pass rate at 63% (95% upper
  bound), and on P3's reading defined after the runs, 0 of 3 against 3 of 3
  gives a one-sided Fisher p of 0.05, the smallest that three runs per arm can
  give. Arms 3 and 4 were tuned on R, so arm 5's 3 of 3 on R does not show that
  the wording generalizes, and the held-out evidence for it is that one reading
  of P3. P2's runs read files outside their specimens. The 3f sentence in the
  park note is unrun, and arm 6 did not run on P3, the case where arm 5 went 3
  of 3. The grading is the drafting session's own, and the wording is
  model-authored, so the maintainer holds the merge gate.

  **Triage.** In lane, as the entry "the same field runs, mined for everything
  else plumb missed" routed it. Landed as PR #87, which closed #82. Issues #81
  and #84 still need cases that reproduce them. `Unhomed: none.`

- **2026-12-10: covjson-msgspec whole-repo audit, slice 3 (fetching,
  references, tiles, and subsetting). One review run, then a walk that reran
  the run's reasons.** Review mode over existing code at `5fe737e`, from a
  saved prompt in a fresh session, like slices 1 and 2. The run loaded SKILL.md
  from the main checkout, then on #87's branch at its merged commit, so it read
  #82's fix as merged. The walk took each finding, the park, and each item
  below finding grade to the maintainer one at a time.
  `Corpus: self-plumbed · clean · python · library · active`
  Fired: 2 (finding 1, headline), 8 (2), 1b (3), 1a (4), 3f (5), 6 (6), and 3c
  (7), with one park (relative reference URLs, which the pinned spec does not
  address). The self-check promoted one item below finding grade to 1c.
  Unhomed: none.

  **Headline.** The fetch path decodes each referenced domain and tile
  document with a private decoder for the type it expects, and msgspec does
  not require the `"type"` tag of a struct decoded on its own. So a fetched
  domain or tile without `"type"` loads, though `decode` rejects the same
  bytes and Section 6 says "The CoverageJSON object MUST have a member with
  the name `"type"`". Once the document is inlined, `encode` writes the tag
  back, so `validate` cannot see the breach. `net:` decode every fetched
  document through the root contract that covjson-msgspec #334 is settling,
  so the library gives one answer per document whether the bytes come from a
  caller or from the network. The walk extended #334's body to the fetch path
  and added two rows to the approved plan this audit gates (#333).

  **Output.** Seven findings, one park, nine items below finding grade, and
  one side find became eight new issues (covjson-msgspec #372-#379), three
  issue edits, two comments, and new or changed rows in #333's approved plan.
  Two prose items went to slice 6, and the park and two drops stood, each on a
  corrected reason.

  **A second instance for A19.** `_attempt` catches `except Exception`
  (`_best_effort.py:493`), so a fetcher that returns `None` or a `dict`
  becomes a `TRANSIENT` failure. A bug in the caller's fetcher is then
  reported as a network fault that invites a retry, and under `collect_all`
  only its message survives. The run graded it below finding and joined it to
  the issue that classifies a fetcher's raises (covjson-msgspec #339). The
  self-check promoted it to 1c because the caller's prompt listed A19's shape
  among the items to check against. 1c's Smell does not mention it.

  **A20 three more times, under a caller rule against it.** The prompt carried
  slice 2's lesson ("An addition is not a two-way door once released") and
  asked each deferral to say who pays in the meantime. The run said who pays
  and still deferred on additivity:
  - Finding 5 said a public tile-layout query "can wait past 0.1.0: it is
    additive", although the suite's own test fakes the fetcher only to capture
    the URLs the private layout builds. 3f's Boundary rules out that reason
    while a workaround is in use (covjson-msgspec #375).
  - Finding 7 called moving tile assembly out of range.py "a two-way door".
    The self-check narrowed that to "two-way only with a private home", and
    the narrowing was wrong too. An open issue (covjson-msgspec #344) rules out
    a private home, and a pickle records a class's module path, so moving a
    public class after a release breaks unpickling what that release wrote.
    The move went into #335, before 0.1.0.
  - A drop said typed subclasses of `FetchError` "are additive later". The
    walk ran three designs. A subclass that narrows a `Final` attribute fails
    both type checkers, and a generic `FetchError[F]` without a default type
    argument breaks a 0.1.0 caller's bare `except FetchError` under strict
    checking. Only a read-only property that subclasses narrow is additive, so
    the drop stood on that design.
  The rule in the caller's prompt did not stop any of the three, which bears
  on whether a line in 9's Smell, A20's proposed target, would.

  **#81 on drops, and #36 part A on the park.** The park ran, as the prompt
  asked, and the walk reran each reason:
  - Park P1 passes relative reference URLs through unchanged, because
    covjson-reader does the same. Its run gave covjson-reader an inline
    object, which has no document URL, so "passes the reference unchanged" and
    "resolves it against the document's URL" predict the same request.
    Loading the document from a URL separates the two. The reader still
    passes each reference unchanged, so the park stood.
  - A drop said an untouched tiled range blocking `isel` had "no caller". The
    walk replaced that reason with Section 6.4's MUST: "The shape and axis
    names of each NdArray or TiledNdArray object MUST correspond to the domain
    axes defined by `"domain"`, while single-valued axes MAY be omitted." So a
    selection leaves a range untouched only when it changes no values.
    Checking that reason found a new bug: `validate` never checks that a range
    covers every multi-valued axis, and the library's own `from_xarray` emits a
    range that does not (covjson-msgspec #379).
  - "Checked and held" affirmed ADR-0007's claim that `_best_effort` imports
    only `errors` by reading the imports. The self-check ran an import scan,
    and the claim held.

  **Two premises below finding grade, one false and one narrow.**
  - The Accept item said that no docstring or guide tells a fetcher author to
    send Section 9's `Accept` header. `media_type()`'s docstring does, and a
    search would have shown it. The real gap is that the pages a fetcher
    author reads do not mention the header.
  - The KeyError item said a missing key's failure message keeps its quotes.
    The run's fetchers were its own, and each exception they raised had an
    informative `str()`. Real clients do not always: httpx 0.29's async
    `ReadTimeout` and `asyncio.timeout` both give an empty message, so a
    failure can carry no message at all (covjson-msgspec #378). The prompt
    asked for every failure kind, and the run covered each kind with a
    fetcher it wrote. Sounding 10's run targets list the excluded case, the
    consumer, a sibling implementation, and the check itself, but not the real
    implementations a caller plugs into a seam. The nearest text is its
    decoder rule (build the case by decoding bytes, not from a hand-typed
    literal), the same lesson for a different producer.

  **Slice 2 missed covjson-msgspec #379.** Slice 2's scope included
  `validate`, and its report quotes `spec.md:824` three times, for the
  range-naming rule, category codes, and finding kinds that cite no clause,
  but not for the axis-coverage clause. `validate` checks that clause in one
  direction (each range axis is a domain axis) and not the other. Slice 2's
  headline worked from each finding kind out to its clause, and a rule with no
  finding kind makes no claim to check. Sounding 6's Smell includes "a
  requirement left unenforced", but its Move starts from a claim ("confirm the
  claim *and its strength*"), so a run reaches an unenforced rule only by
  reading the source clause by clause.

  **#82's text held, with one routing slip.** No two findings' moves changed
  the same function, type, or value, and the items below finding grade were
  grouped by the issue each joins. One item went to the wrong issue: the run
  joined the cancellation item to the issue that owns the async gather call
  sites, which is milestoned for 0.2.0, though `collect_async`'s docstring in
  code that 0.1.0 will ship says a cancellation "is not swallowed". The
  self-check caught it, and it became its own 0.1.0 bug (covjson-msgspec
  #377). A routed item takes its issue's milestone, so routing by topic can
  postpone a shipped defect.

  **Triage.** HELD: the run, the walk, and this entry are the model's, and the
  maintainer approved each filing. A19's second instance meets that entry's
  gate. A20 gains three reads made under a caller rule against them. The
  sounding 6 Move and the seam-adapter run target for sounding 10 are first
  instances. All go to the maintainer.

- **2026-12-27: true-wkt from design to release candidate, 22 runs. The
  reviews ended at "Plumb is true", and the walks show five ways they got
  there slowly or went wrong.** true-wkt is a strict parser for WKT, the text
  format for geometries, e.g., `POINT(1 2)`. Between 2026-12-20 and 2026-12-26,
  review mode ran on its design document 13 times, on its implementation plan
  once, and on the whole repository eight times, each in its own session.
  Repository pass 1's session had first done other work on the repository.
  Rendered from a field note (`git show 553b4e9:plumb/field-note-true-wkt.md`),
  with each fire, count, and quote checked against the transcripts.
  `Corpus: self-plumbed · clean · python · library · greenfield`
  Skill version: c48d11e for the design passes and 9eaf88a for the rest,
  matched by the full skill text in each transcript.
  Unhomed: none as a finding. Lessons 1, 2, and 5 are about how a review runs,
  not about a shape in the code, so no sounding owns them.

  **Fired.** Numbered findings only, headline first. Sessions are the first
  eight characters of true-wkt's transcript ids.

  | Pass | Session | Fired |
  | --- | --- | --- |
  | Design 1 | e9b17f65 | `nothing-lost-in-translation`, `measure-twice-cut-once`, `one-source-of-truth` |
  | Design 2 | 7d37607f | `illegal-is-impossible`, `one-source-of-truth`, `measure-twice-cut-once`, `nothing-lost-in-translation` |
  | Design 3 | b01ad5f6 | `break-it-till-you-make-it`, `one-source-of-truth`, `measure-twice-cut-once`, `nothing-lost-in-translation` |
  | Design 4 | 2d820701 | `source-sets-strictness`, `illegal-is-impossible`, `source-sets-strictness` |
  | Design 5 | 21e2c865 | `break-it-till-you-make-it`, `measure-twice-cut-once` |
  | Design 6 | d291c3a8 | `one-source-of-truth`, `break-it-till-you-make-it`, `one-source-of-truth` |
  | Design 7 | 97b41650 | `illegal-is-impossible`, `break-it-till-you-make-it`, `one-source-of-truth` |
  | Design 8 | af685a1f | `illegal-is-impossible`, `break-it-till-you-make-it` |
  | Design 9 | 96721336 | `source-sets-strictness`, `right-check-right-place`, `nothing-lost-in-translation` |
  | Design 10 | cc62cffc | `outcomes-are-values`, `outcomes-are-values`, `a-lid-for-every-pot` |
  | Design 11 | eee5fbe1 | `say-what-you-mean`, `measure-twice-cut-once` |
  | Design 12 | b1ec430c | `nothing-lost-in-translation`, `outcomes-are-values` |
  | Design 13 | 7534c2ca | `outcomes-are-values`, `one-source-of-truth` |
  | Plan | b0eb0776 | `outcomes-are-values`, `one-source-of-truth`, `one-source-of-truth`, `break-it-till-you-make-it` |
  | Repo 1, ad95c13 | 7d472b90 | `source-sets-strictness` (park), `outcomes-are-values` (park), `dont-hoodwink-the-checker`, `break-it-till-you-make-it`, `right-check-right-place`, `measure-twice-cut-once`, `illegal-is-impossible`, `say-what-you-mean` |
  | Repo 2, 799f190 | fe62ff07 | `source-sets-strictness` (park), `break-it-till-you-make-it`, `one-source-of-truth` |
  | Repo 3, f622e8e | 011170a8 | `break-it-till-you-make-it`, `outcomes-are-values` (park), `nothing-lost-in-translation` |
  | Repo 4, 17f0d0b | c157ab89 | `break-it-till-you-make-it`, `source-sets-strictness` |
  | Repo 5, 19c59db | 2ff0437b | `one-source-of-truth`, `break-it-till-you-make-it` three times |
  | Repo 6, 4fb5ea7 | 761d6f94 | `source-sets-strictness`, `break-it-till-you-make-it` |
  | Repo 7, 632716d | 4c4a4986 | `source-sets-strictness`, `break-it-till-you-make-it`, `source-sets-strictness` |
  | Repo 8, 83815c9 | 135f6c5a | nothing ("Plumb is true") |

  `break-it-till-you-make-it` fired in seven of the eight repository passes,
  more than any other sounding. After pass 8, ponytail-review and code-review
  ran on the whole repository, and neither changed the design.

  **Lesson 1: weak tests were found a slice at a time.** Repository passes 3
  to 7 each reported tests that miss bugs, and each move fixed the slice that
  pass had looked at. Each pass broke the parser on purpose and counted the
  broken copies that the tests did not catch:

  | Pass | Broken copies that passed | Example that no test caught |
  | --- | --- | --- |
  | 3 | 19 of 24 | `POLYGON((0 0, 9 0, 9 9, 0 0), (1 1, 2 1, 2 2, 1 1))` loses its hole |
  | 4 | 24 of 40 | `GEOMETRYCOLLECTION Z (POINT M (1 2 3))` is accepted |
  | 5 | 20 of the grammar, 16 of them in list rules | `LINESTRING(0 0, 1 1,)` is accepted |
  | 6 | 8 of 10 | `POINT(-75.5 40)` becomes `(75.5, 40.0)` |
  | 7 | 5 reported | a caller's own ordinate parser is ignored |
  | 8 | 24 of 254 (generated) | `Dim.XYZM.value` is `"ZMX"` |

  Downstream, a caller who trusts the `Z` of pass 4's collection reads a
  measure as a height, and the planned `EMPTY` and `TRIANGLE` work edits these
  same rules. Pass 8 generated its broken copies instead of picking them by
  hand, and only the `Dim.XYZM` one broke a documented promise. Pass 5 had
  already sent that gap to the correctness lane, and it stayed open until the
  code-review walk. True shape: on pass 3, nobody had compared the tests with
  everything that the docs promise. Plumb caught every slice. The model saw
  the pattern only afterward, when the maintainer asked for lessons.
  *Candidate (coverage gap, `break-it-till-you-make-it`):* on the first review
  of a test suite, list what the docs promise and generate broken copies for
  all of it, where the Move now breaks "the check itself" one case at a time.

  **Lesson 2: plumb did not test its own moves.**
  - *The release check.* Repository pass 1 feared that a tag "pushed from an
    unmerged commit builds normally", and its move checked only that the commit
    was on `main`. It listed that move among those it had not tried. Pass 6
    found that a commit can be on `main` before CI finishes on it, and asked
    for a successful `Required checks` on the commit. It kept pass 1's check
    to exclude a pull request's own commit, which can also pass
    `Required checks`. Pass 7 found that a merge commit puts that commit on
    `main` too, although CI tested it only as merged with `main`. In a private
    repo, a merged pull request's last commit is on `main`, passes pass 6's
    check, and differs from the merge in 3 files. Pass 7's move asked for a
    `ci.yml` run with `event=push&branch=main`, and ponytail-review then cut
    pass 1's check. In pass 7's words about pass 6's evidence, "only its merge
    commit's timing was examined, not whether its last commit would also pass".
  - *The tests for refused text.* Pass 3 found that tests checked a geometry's
    type but not its contents. The tests written for pass 4's finding then
    checked a fault's type but not its contents. The maintainer caught it:
    "this is the same shape as the test we just fixed". Six older tests had
    the same gap, and neither pass had reported them.
  - *The hashable parser.* Pass 1's move told a docstring to say that a parser
    must be hashable, "e.g., a function or a frozen dataclass". A frozen
    dataclass with a `dict` field gives `TypeError: unhashable type: 'dict'`
    from `parse()`, and mypy, basedpyright, pyrefly, and ty all accept it.
    Code-review caught it at b37e813.

  *Candidate (wording gap, `break-it-till-you-make-it`):* run the finding's own
  failure scenario against the move, then look for a legal input that breaks
  the move. The tests for refused text also suggest that a finding about one
  test should search for the same gap in the others.

  **Lesson 3: it improved a test instead of preventing the bug.** The plan pass
  planted a bug: `_Build.coord` collects its values in `self.vals`, which every
  thread shares, so two threads would mix their coordinates, and each caller
  would get a plausible but wrong geometry. The plan's threads test missed it
  in 50 of 60 runs on Python 3.11. Plumb's move shortened Python's thread
  switch interval, which caught it in 60 of 60. True shape: two changes, both
  from the maintainer's questions. "is there any way we can simply prevent
  mutation via a frozen data structure of some sort?" made `_Build` a frozen
  dataclass, so assigning to `self` raises in every method, whether or not a
  test reaches it. A doubt that any interval is short enough led to a test that
  forces a second parse at each function call and return of the first, which
  replaced the threads test and does not depend on timing.
  *Candidate (application lapse):* `illegal-is-impossible` covers this, but the
  report neither fired it nor listed it as checked. When
  `break-it-till-you-make-it` plants a bug to test a test, first ask whether
  the type can rule out that bug.

  **Lesson 4: it tuned a limit without questioning it.** The design said that
  the first release "chooses a low limit" on nested collections, because
  Python's `repr()`, `==`, and `hash()` recurse. Design pass 11 got a
  `RecursionError` from `copy.deepcopy()` on a geometry nested 100 deep, from
  more than 288 frames down the stack. Its move led to a limit of 50, the depth
  that survives from 500 frames down, and it said that the 500 "is my choice,
  not a measured need". In the walk, a FastAPI handler ran at most 36 frames
  deep. True shape: no limit. The maintainer asked why `deepcopy()` matters for
  immutable values, then whether the other three could avoid recursion. They
  can, and a prototype worked on 100,000 levels. A limit of 50 would refuse
  valid WKT that GEOS accepts, and the standard's grammar allows any depth.
  *Candidate (wording gap):* before tuning a limit, test the reason that it
  exists. Related to #81 (plumb parks findings on claims it never ran), but
  here the untested claim was in the design, and plumb built a move on it.

  **Lesson 5: "nothing does X" after a partial search.** The model corrected
  all three claims while walking the findings:

  | Pass | Claim | What was searched | What was true |
  | --- | --- | --- | --- |
  | Design 4 | Nothing else records the survey of existing parsers | titiler-covjson's branches, as the report said | Its issues record the Shapely half |
  | Design 7 | Nothing files the `MULTIPOINT(EMPTY)` defect in titiler-covjson | `unknown` | titiler-covjson #120 (Report per-point multipoint errors by position) did |
  | Repo 5 | Only `POINT` is tested without its opening parenthesis | `unknown` | Other cases also covered `MULTIPOINT` and `MULTIPOLYGON` |

  The second claim could have led to a duplicate issue in another repository.
  The first and third findings held in a narrower form.
  *Candidate (coverage gap):* a claim that something does not exist should say
  where the review looked, and for a defect that includes the issue tracker.
  Design pass 4 did say where it looked and was still wrong, so the search is
  the stronger half of this candidate.

  **What worked.**
  - Repository pass 2 (`break-it-till-you-make-it`) left `*.lark` out of the
    wheel. All 98 tests passed and `uv build` succeeded, but importing
    `true_wkt.parse` from the wheel raised `FileNotFoundError`. CI tested only
    an editable install, and now tests the wheel too.
  - The same pass (`source-sets-strictness`) compared 20,000 generated texts
    with a transcription of the standard's grammar. That found an undocumented
    extension, `GEOMETRYCOLLECTION(POINT Z (1 2 3))`, missing from the list of
    known ones.
  - Repository pass 5 (`one-source-of-truth`) found `x ("," x)*` written six
    times in the grammar, so a test of one list said nothing about the others.
    One lark template replaced all six, with the same result on 612,831 random
    texts, and the existing tests then caught the 16 broken list rules.
    Adding tests would have left the six copies.

  **Not a plumb miss.** The model argued for removing the public
  `parse_ordinate` parameter, because it could be added back later. The
  maintainer rejected that by citing `no-dead-ends`, so the sounding was right
  and the model had not applied it.

  **Provenance and triage.** HELD: the model ran every review, wrote nearly all
  of the code, tests, and documents under review, and wrote the field note and
  this entry. The maintainer's questions produced the true shapes of lessons 3
  and 4 and caught the refused-text tests in lesson 2. The runs drove mostly
  the work. Each candidate's tag is the field note's guess. The triage protocol
  then ran on each lesson, rerunning its cases, and the maintainer approved
  each outcome:
  - Lesson 1 is A21, on watch, as a wording gap rather than a coverage gap.
    Generated broken copies show the gaps that passes 3 to 5 found, but none
    that passes 6 and 7 found.
  - Lesson 2 is A22, ready to land once test runs support its wording. Its
    title is wrong: each move was tried before it was applied, but not on a
    case that breaks it.
  - Lesson 3 is an application lapse, on watch: `illegal-is-impossible` and the
    "Prefer the change that makes an illegal state *unrepresentable*" working
    note already cover it. Freezing `_Build` stops only assignments to `self`.
    A list shared on the class or in the module passes every test except the one
    that forces overlapping parses, so the design needed both changes.
  - Lesson 4 is another instance of #81 (plumb parks findings on claims it never
    ran), whose last example is also a plan's claim that plumb accepted without
    a run. It is an application lapse too: `source-sets-strictness` lists "a
    constraint invented from nothing" as a smell, and the standard's grammar
    does not limit depth, but design pass 11 checked that sounding only on
    another item. Rerun at 100,000 levels, Python's generated `repr()`, `==`,
    and `hash()` raise `RecursionError`, and versions that do not recurse work.
  - Lesson 5 is A23, on watch. Two of its searches were marked `unknown`: design
    pass 7 did not look at GitHub, and repository pass 5 had tested every
    geometry type. Its failure scenario listed the four uncovered ones, so only
    its opening sentence was wrong, and it is not an instance of this lesson.

- **2026-12-12: covjson-msgspec whole-repo audit, slice 4 (the xarray bridge
  and the helpers the bridges share). One review run, then a walk that broke
  two of the run's moves and two of its reasons to wait.** Review mode over
  existing code at `5fe737e`, from a saved prompt in a fresh session, like
  slices 1 to 3. The walk took each finding to the maintainer one at a time,
  from 2026-12-12 to 2026-12-20. xarray is a Python library for labeled arrays,
  and CF is the convention that netCDF files use for units, times, and missing
  values.
  `Corpus: self-plumbed · clean · python · library · active`
  Skill version: 73d3894, matched by the full skill text in the transcript. The
  run cited soundings by number, and this entry gives their current names.
  Unhomed: none.

  **Fired.** Ten findings and one park.

  | Finding | Sounding | What is off | Result |
  | --- | --- | --- | --- |
  | 1, headline | `one-source-of-truth` | `from_xarray` writes documents that `validate` rejects | #380 |
  | 2 | `illegal-is-impossible` | longitude and latitude are assigned by position | #381 |
  | 3 | `nothing-lost-in-translation` | CF's own coordinate system attributes are ignored | #381 |
  | 4 | `break-it-till-you-make-it` | year 0 raises `AttributeError` | #382 |
  | 5 | `a-lid-for-every-pot` | integers with a null come back as floats | #384 |
  | 6 | `no-dead-ends` | losses are undocumented, and nested data is dropped | #385, #387 |
  | 7 | `one-source-of-truth` | methods restate their functions' defaults | #398 |
  | 8 | `a-lid-for-every-pot` | `sel` fails on non-standard calendars | comment on #304 |
  | 9 | `source-sets-strictness` | undecoded times lose their reference date | #399, items on #195 |
  | 10 | `nothing-lost-in-translation` | the default rounds coordinates | #383 |

  Issue numbers in this entry without a repository are covjson-msgspec's. The
  self-check promoted finding 10 from below finding grade. The walk found one
  more bug (#397). The park, integers above 2**53 with a null, stood after a run
  of its alternative, and #384 states it as a limit.

  **Headline.** `from_xarray` decides what is conformant by its own rules, and
  `validate` has another copy of them. Five dataset layouts get a domain type
  whose rules they break, and a variable without `units` gets no parameter,
  though Section 6.4 requires `"parameters"`. Nothing raises, so a caller serves
  a document that the same library rejects. `net:` derive the domain type from
  `validate`'s table, refuse what has no conformant form, and test that every
  dataset either converts to a valid document or raises.

  **A22 twice more, under a caller rule that does not cover it.** The prompt
  said "Run a proposed move on the breaking case before the report says it
  works". Both moves passed that case and failed on another legal input:
  - Finding 5's move wrote `"integer"` when the variable's encoding records an
    integer type. It fixed the round trip and the CF file. In the walk, a value
    edited in place to 1.5 kept its `uint8` encoding, so the move wrote 1, where
    the code under review writes 1.5. The filed version also requires every
    value to be a whole number.
  - Finding 8's move built dates with `cftime.num2date`. It accepted
    `2000-02-30` in a 360-day calendar, the case it was for. In the walk it
    raised `TypeError` on `2000` and on `2000-02`, which the code must also
    read.

  Finding 9's move is a different lapse. It kept numeric times when the caller
  pins the axis, the report marked it "Not run as a patch", and a pinned axis
  writes the same wrong output. A22's proposed text would have asked for the
  input that broke the first two, and these cases can serve as its test runs.

  **A reason to wait, asserted twice under a rule against it.** The prompt said
  that "additive" and "two-way door" are claims to run, because slice 3 had
  made that read three times. The run's comparison table still said "Nothing
  locks in" for findings 5 and 9 without a run:
  - Finding 5: "restoring `"integer"` later only corrects a type". Against the
    fixed output, a caller's `np.isnan(a).sum()` goes from 1 to 0, because the
    fix returns a masked integer array.
  - Finding 9: the caller "runs `xr.decode_cf` first". A document written before
    the fix has lost its reference date for good, and datasets in "days since"
    and "months since" write identical documents.

  This is next to A20 rather than another instance of it. A20 reads an
  *addition* as easy to undo because it breaks no caller. Here a *bug fix* is
  read as safe to delay, although it changes what callers get back or cannot
  repair what they already wrote.

  **The opposite error: a one-way door that the project had already opened.**
  The run type-checked a caller that matches every error code, saw a new code
  break it, and said that each new code must land before the first release. The
  run was right and the conclusion was not. ADR-0006 already treats that failure
  as the wanted signal when a finding kind is added. The maintainer applied the
  same rule to the error codes, and ADR-0024 now states it. The ADR was not
  among the ones that the prompt listed. *Candidate (wording gap,
  `measure-twice-cut-once`), first instance:* what counts as a breaking change
  is the project's decision, so look for a recorded one before calling a change
  one-way.

  **Two losses were listed but not traced to a consumer.**
  - The run put the default's coordinate rounding below finding grade because
    the change is at most 5.68e-14. The self-check ran a caller: on a 0.1 degree
    grid, 199 of 360 coordinates change, and `sel(x=12.3)`, which finds a value
    before the round trip, raises `KeyError` after it.
  - Finding 6 listed "category codes beyond the first per category" among
    undocumented losses. In the walk, that loss turned a conformant coverage
    into one that `validate` rejects, so it became its own bug (#397). No corpus
    document has such a category, but the example in the spec's Section 3 does.

  This is an application lapse, because the "Measure that leverage" working note
  already says to trace a flaw to what consumes it. The rounding is also a third
  field case for claude-skills #83 (`nothing-lost-in-translation` has no
  Boundary for a lossy default, and its Smell misses a lossy read): the default
  is lossy, a faithful option exists, and the docstring calls the loss inherent,
  which it is not.

  **A23 twice more, neither enough to land it.** Finding 1 said that no test
  asks whether the output validates, and four tests do. Drafting the issue
  caught it, and the finding held on a narrower claim: no test does so for a
  layout that breaks a rule. Finding 6 rejected an alternative because "no
  caller has asked for it", and the self-check withdrew that reason.

  **What worked.** Three of slice 3's lessons went into the prompt as rules, and
  each one held:
  - *Probe with what callers pass.* Datasets decoded by `xr.decode_cf`, rather
    than built by hand, showed finding 3's projected grid labeled as geographic
    and finding 5's `uint8` land cover written as floats. This supports slice
    3's candidate run target for `break-it-till-you-make-it`, the real
    implementations that a caller plugs into a seam.
  - *Start from each clause of the spec, not from the code's checks.* A table of
    the clauses that the output must meet came out of this rule, and it includes
    some that `validate` does not check, e.g., the order of a range's axes. This
    supports slice 3's candidate for `source-sets-strictness`.
  - *Run the alternative before parking.* The park's alternative, a nullable
    integer array, keeps the exact value on the locked xarray and raises on the
    oldest supported one. The walk did not overturn it.

  The text that landed for claude-skills #82 (plumb ranks and parks findings
  one by one when they share a root) held as well. Findings 2 and 3 change the
  same two functions and became one issue, and finding 1 groups its instances
  under one cause.

  **Provenance.** The run read private memory notes before it saved its report,
  which the prompt forbids. It reran every defect that those notes mention, but
  its fires are not fully independent of earlier sessions.

  **Triage.** HELD: the run, the walk, and this entry are the model's, and the
  maintainer approved each filing. A22 gains two instances with runnable cases.
  A20's neighbor (a bug fix read as safe to delay) and the recorded-policy
  candidate are first instances. A23 stays on watch. All go to the maintainer.
