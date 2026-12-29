# Plumb: the build journey

*The narrative of how plumb was built and refined, kept **separately** from the working
artifacts because those lose it. [DOGFOOD-LOG.md](DOGFOOD-LOG.md) is an append-only ledger of
runs (granular, not a story); [LANDSCAPE.md](LANDSCAPE.md) is overwritten to stay current (it
erases how the thinking changed); [CORPUS.md](CORPUS.md), [TIGHTENING-SIGNALS.md](TIGHTENING-SIGNALS.md),
and [REFINEMENT.md](REFINEMENT.md) hold the current state, not the beliefs they replaced. This
file preserves the **reversals**: the wrong turns, who caught them, and the lesson each one
bought. The goal is a story worth telling others about building a skill that encodes
**judgment**, not a mechanical check.*

*Status: living draft, appended at each real turning point. Framing and voice are still open.*

---

## The spine (the one idea)

Plumb judges structural design against an *ideal*. Building it well required applying plumb's
**own** discipline to plumb's **own** construction, recursively:

- *Judge against the ideal, not the incumbent* → the soundings list can't just be "what was in
  one head"; it has to be judged against the canon.
- *Hunt the breaking edge* → we had to hunt the breaking edge of our own validation method, and
  found it (a corpus that pre-avoids the sins plumb hunts).
- *Don't trust a claim you haven't run* → "this repo is clean," asserted from reputation, was
  exactly the unearned claim plumb forbids.
- *Model outcomes; treat a label as a hypothesis* → a quality tag (`clean`/`poor`) is a prior to
  be tested, not a fact to reason from.

Each beat below is the same shape: we trusted something convenient, found it was **biased**,
**blind**, or **unearned**, and the fix was a principle plumb already preaches, turned back on
plumb itself. A judgment tool has to be built by the method it embodies. That self-similarity
is the story, and it is the transferable part: it is a method for building any non-mechanical
skill.

## How this file is kept

Append a beat at each turning point. A beat is: **Believed** (what we trusted) · **Broke** (what
exposed it) · **Corrected** (what changed) · **Lesson** (the transferable principle), plus *who
caught it*. Much of the value is that several turns were **the user catching the model**, not the
model self-correcting: the honest story shows the reversals and their source, not a triumphal
march.

---

## Sources and dating (primary-source recon, 2026-07-21)

The beats are reconstructable from local Claude Code transcripts, which capture the actual
dialogue, so *who voiced what* is visible (the same way beats 5 and 7 are legible in the
session that produced them). Where each beat's source lives:

- **Beats 0-1 (origins):** `covjson-msgspec` transcripts, 215 sessions, done exclusively on
  this machine (a complete record). Repo work starts **2026-06-22**; the word **"plumb" first
  appears 2026-06-24** (about two days in, so plumb shaped the library from near day-one,
  which is itself the root of the fire-frequency bias); the **"sounding" vocabulary appears
  ~2026-07-02**, so the *concept* predates the *metaphor* by roughly eight days.
- **Beats 2-4 (bias, blindness, gap-finders):** `claude-skills` transcripts, 5 sessions from
  **2026-07-08**; the signals (`corpus`, `selection bias`, `coverage audit`, `unhomed`,
  `bias-suppress`) are present.
- **Beats 5-7:** the **2026-07-20/21 session** that first created this file, in the conversation
  itself.
- **Beats 8-9 (+ the earthaccess real-1 whole-repo audit):** the **2026-07-21 session**, a
  **separate, later transcript** from the 5-7 one. Beat 8 = the second canon pass; beat 9 = the
  CxC proxy-source catch (and its same-session `nsidc`-vs-`earthaccess-dev` echo). The
  "(this session)" tags on beats 5-9 therefore point at **two different transcripts** — a
  boundary the origins-mining pass must respect, since attribution is per-transcript. (The
  earthaccess audit itself is *not* a beat: it is a confirmation, and DOGFOOD-LOG already holds
  it; the journey records only what the working docs erase.)
- **Beats 10-11:** a **later same-day (2026-07-21) session**, a **third distinct transcript** from
  beats 5-7 and 8-9, running gen-3 (the generated Go `spend` CLI) and real-4 (the `rust-simple-httpd`
  audit). Beat 11 (the `obstore` clean-prior catch) is a **verbatim user question** in this
  transcript, so its attribution is firm; beat 10 (the sounding-3 / must-consume refinement) is
  **model-proposed and user-directed**, flagged for the author's confirmation. The per-transcript
  attribution boundary from beats 5-9 applies here too. (The gen-3 and real-4 *saturation-held*
  results are confirmations in DOGFOOD-LOG, not beats; only the wording refinement and the
  selection catch turned.)

**The bias, quantified from the recon:** `faithful` and `round-trip` appear in ~102 of the 215
covjson-msgspec sessions (~half), because covjson-msgspec *is* a faithful-serialization
library. Sounding 7 looks universally load-bearing from this corpus precisely because the
corpus is a faithfulness library: beat 1 with a number attached.

**Deep narrative + attribution: a focused mining pass (pending).** The dates above are
recon-level (grep, not read). The real conception narrative and the per-beat "who caught it"
come from reading the genesis sessions. Attribution *is* reconstructable from the dialogue,
but two things need the author's verification **after** drafting, not before: (a) transcripts
show the *exchange*, and a reversal is often collaborative (model raises tentatively, user
sharpens, or vice versa), so labeling a single catcher is a judgment call; (b) transcripts
cannot see *off-transcript* thinking, an insight formed between sessions and typed as a
conclusion looks like "user stated it" but its texture is known only to the author. This is
the same plumb discipline the journey is about: do not assert what you can verify, and let the
party who can confirm (the user) verify the claim the model cannot cleanly self-confirm.

---

## The beats

### 0. The bootstrap: a soundings list from one head
- **Believed:** a first list of soundings, drawn from what the author already knew about
  structural design, was a fine place to start.
- **Broke:** nothing yet, but it was a convenience sample of one person's knowledge, suspect by
  construction. You must start somewhere; the error would be trusting the start as the truth.
- **Corrected:** held the list provisional from the outset, every sounding carries a `[combine?]`
  marker, nothing frozen.
- **Lesson:** a judgment tool's seed is a hypothesis, not a spec. Name it provisional or you will
  defend it later out of habit.

### 1. Dogfooding, and the fire-frequency trap
- **Believed:** how often a sounding *fires* when we run plumb on our own code measures how
  *important* it is; a sounding that never fires can be cut.
- **Broke:** the corpus was almost entirely two Python libraries written *by the author while
  applying plumb*. Fire-frequency there measures importance × how often *this* corpus commits the
  sin, and the second factor is near zero for precisely the sins we were careful to avoid. A cold
  sounding looked unimportant when it was actually **pre-avoided**.
- **Corrected:** stopped reading raw fire-frequency as a value signal (leads into beat 2).
- **Lesson:** a metric measured on a sample shaped by the very thing you are measuring is
  circular. Fire-frequency is confounded by the corpus's provenance.

### 2. Naming the bias: corpus representativeness
- **Believed (briefly):** we could still use fire-frequency to cut soundings if we were careful.
- **Broke:** the confound is not fixable by care; it is structural. A sounding cold on
  self-plumbed code may be the hottest one on mock-heavy or brownfield code we never sampled.
- **Corrected:** wrote [CORPUS.md](CORPUS.md); **froze** the §C cut/keep decisions until the
  corpus is representative; defined a five-axis `Corpus:` tag (provenance, quality, language,
  shape, maturity) so fire-frequency can be **stratified** instead of pooled; planned an
  adversarial batch that deliberately samples the empty cells (generated + real, non-Python,
  brownfield, mock-heavy).
- **Lesson:** when a metric is confounded, do not average it away; **stratify** by the confounder
  and refuse to act on the pooled number. Name the bias in writing so the freeze has teeth.

### 3. The blindness: what fire-frequency can never see
- **Believed:** a good-enough corpus would eventually tell us which soundings matter.
- **Broke:** even a perfect corpus only reports on soundings we *have*. It is silent about
  soundings we are *missing*. The sharpest example: **primitive-obsession**. Because we already
  model with types, we never commit the smell, so it never fires, so by fire-frequency it looks
  unimportant, when it is simply **invisible** to the method.
- **Corrected:** added a **deductive** gap-finder, the canon coverage audit in
  [LANDSCAPE.md](LANDSCAPE.md), walking external catalogs (Fowler, the type-driven / CxC canon,
  Ousterhout, NTCoding) to ask "does plumb have a probe for each principle?", independent of our
  code, so immune to the corpus bias. It nominated primitive-obsession, corroborated immutability
  and sound-typing, and surfaced illegal-transitions.
- **Lesson:** an inductive method (learn from runs) is blind to what your sample never contains.
  Pair it with a **deductive** sweep of the field's canon, which does not depend on your data at
  all.

### 4. Two gap-finders, complementary
- **Believed:** one good gap-finding mechanism should suffice.
- **Broke:** the inductive `Unhomed:` line (findings from real runs with no sounding home) and the
  deductive canon walk catch *different* misses: one finds what real code does that we did not
  model; the other finds what the canon knows that we forgot.
- **Corrected:** kept both, and made them feed the same candidate list (deductive **nominates**;
  adversarial dogfooding **confirms and ranks** by real leverage).
- **Lesson:** blind spots have more than one source; you need a finder aimed at each. Induction
  and deduction are not rivals here, they are two lamps pointed at different corners.

### 5. (this session) The single-module mirage
- **Believed:** reviewing one well-chosen module of pydantic (`color.py`) let me call the repo
  `clean` and treat it as a specificity control.
- **Broke:** the user asked, "if you haven't fully audited pydantic, how can you claim it to be
  clean?" `color.py` is one deprecated module, ~3% of the package. I had reasoned *from* a quality
  prior as if the audit had already confirmed it. **Caught by the user.**
- **Corrected:** quality tags are **a-priori priors the audit tests**, never verified properties;
  a repo's role (control vs fire-source) is an **output** of the audit, not a pre-assignment;
  relabeled the `color.py` review a *seed*, not a repo claim.
- **Lesson:** do not reason downstream from a convenient label as if it were established. The same
  "run it, don't assert it" discipline plumb applies to code applies to your claims about the code.

### 6. (this session) Measurement humility: not everything wants to be statistical
- **Believed (question raised):** should we push the batch toward statistical significance?
- **Broke:** two things. Reaching a real fire-rate would need tens of repos per cell (hundreds of
  audits, infeasible by hand). And more fundamentally, it is a **single-rater judgment
  instrument**: I both design the soundings and score whether they fire, so a significance number
  would be false precision, correlated subjective judgments dressed as measurement.
- **Corrected:** the analysis is a **saturation-based signal read**, not a frequency table:
  existence ("does it ever fire off-self?", one counterexample settles it), contrast
  (hot-on-poor vs quiet-on-clean), and stopping by saturation (add diverse cells until no new
  `Unhomed:` candidate appears), never a p-value. If real rates are ever wanted, that is an
  automation project, not hand-dogfooding.
- **Lesson:** match the rigor claim to the instrument. A judgment tool yields *directional* signal;
  pretending it yields statistics is the same false-precision sin as reading module counts as
  rates.

### 7. (this session) Complete the instrument before you measure
- **Believed (default plan):** run the repo audits, and let the deductive canon pass happen later.
- **Broke:** the user pointed out the order was backwards: the soundings are the measuring
  instrument; if the later canon pass adds or changes a candidate, every audit already run was
  blind to it, re-work, or a confounded taxonomy. **Caught / proposed by the user.**
- **Corrected:** gated the repo audits behind a **second canon pass** over the un-walked canon
  (connascence, CQS, full GRASP/SOLID, temporal coupling, design-by-contract), scoped by the same
  saturation rule. This completes **nomination** only; promotion (§A) and combines (§C) still gate
  on batch data, so canon-first does not jump either downstream gate.
- **Lesson:** finish the instrument's candidate set before you measure with it. Changing the ruler
  after taking readings invalidates the readings.

### 8. (this session) The OO canon mostly folds: plumb is type-first
- **Believed:** the un-walked canon still to sweep — connascence, CQS, the rest of SOLID/GRASP,
  temporal coupling, design-by-contract — was a large body of famous principles, so it might
  nominate several new soundings.
- **Broke:** it nominated **one** (CQS). Almost everything else *folds*, and for a common
  reason: plumb's **type-first stance already absorbs the OO canon**. LSP dissolves into the
  preference for a closed sum over a subtype hierarchy; OCP is the mirror image of totality (a
  closed exhaustive sum is *deliberately* closed to extension); design-by-contract's
  postconditions lift into the type (`NonEmpty<T>` over an asserted "returns non-empty").
  Plumb steers *away from* the shapes — inheritance hierarchies — where half those warnings
  even apply. **Caught by the model** (the deductive walk itself); no user catch this beat.
- **Corrected:** recorded the folds *with their reasons* rather than as omissions (a reasoned
  non-gap is a result, not a blank), broadened the Tier-2 illegal-transitions candidate to
  cover temporal coupling generally, and promoted **CQS** to a Tier-1 candidate — it was both a
  deductive miss and a real earthaccess unhomed fire, the same deductive+inductive convergence
  that earned primitive-obsession its slot in beat 3.
- **Lesson:** a deductive canon sweep pays off even when it mostly folds — the folds *locate the
  skill* (they told us plumb is a type-driven lens, not an OO one), and the lone escape (CQS,
  like primitive-obsession before it) re-earns the method's keep. Saturation is a finding, not a
  failure to find.

### 9. (this session) The proxy canon: a sweep is only as good as the source you read
- **Believed:** "CxC" was a canon I could sweep plumb against — the first pass cited it four
  times (immutability, sound-typing, primitive-obsession, typestate), and I'd offered to do a
  systematic second sweep "against the public type-driven canon (Wlaschin / King / Hickey)."
- **Broke:** the user asked, "where *specifically* are you reading CxC from?" I had no artifact
  — only the plumb docs' own secondary citations plus general training knowledge wearing a
  citation's coat. Worse, the *first pass had done the same thing weeks earlier*: its "CxC"
  citations are all textbook type-driven canon, and they miss the real guide's **load-bearing**
  idea entirely — *recoverable vs unrecoverable invariants*, which is original to the guide, not
  in any textbook. A proxy sweep is structurally blind to exactly the source's own contribution.
  **Caught by the user**, with one question.
- **Corrected:** the user pointed me at the real file
  (`digital-garden/content/correct-by-construction.md`); read in full, the faithful sweep
  nominated the recoverable/unrecoverable candidate (Tier-2), corroborated immutability and
  sound-typing from a genuine second source, and yielded six named riders — materially more than
  the proxy, and *different* in kind. Flagged the first-pass citations as proxy-sourced in
  LANDSCAPE.
- **Lesson:** a deductive canon walk inherits the authority of the canon it *actually opens* —
  not the canon it *names*. Citing a source you reconstructed from memory is the same unrun-claim
  sin as calling a repo clean from its reputation (beat 5), one level up: it launders priors as
  authority and goes blind to precisely what's new. Open the source, or label the proxy as a
  proxy — never let a remembered catalog impersonate the real one.
- **Echo, same session (the pattern, not a one-off):** the identical slip recurred within the
  hour. Starting the earthaccess audit I reached for `nsidc/earthaccess` — the *apparent*
  canonical upstream — and the user corrected it again: "that's old/deprecated, use
  `earthaccess-dev`." **Two source-provenance catches by the user in one session**, same shape
  each time: a solo model reaches for the *plausibly-authoritative* source (the famous canon, the
  official upstream) over the *actually-current* one, and the person who knows the real provenance
  is the one who catches it. The recurrence is the real datum — this is a **systematic** failure
  mode of solo model work, not a stray miss, which is exactly why the human-in-the-loop is
  load-bearing and why the transferable method must name "verify the source is the live one" as a
  step, not a footnote.

### 10. (this session: gen-3 Go + real-4 Rust) The soundings smuggle language assumptions; a language flip audits their wording
- **Believed:** sounding 3 states its guarantee as "adding a case *forces* the update
  (compiler-checked exhaustiveness)," and sounding 2's Boundary states "the raise belongs at the
  edge" as a uniform rule. Both were phrased as language-independent design properties, the way a
  plumb line is meant to measure against a language-neutral ideal.
- **Broke:** running plumb across a language-*family* boundary (Python, then Go, then Rust) showed
  both are language-*dependent* premises. Go (gen-3): the compiler-checked-exhaustiveness guarantee
  is *absent* for error-values, `amt, _ :=` and a bare call both compile clean and `go vet` is
  silent (RAN), so totality degrades to a linter. Rust (real-4): the guarantee is *present*
  (`Result` is `#[must_use]`), but a codebase opts out idiomatically: `let _ = stream.write(...)` to
  silence the warning, `.unwrap()` to consume-by-panic, a macro `Default` fallback to swallow a
  parse-fail (RAN). And Rust exposed a fact neither Python nor Go did: a buried panic does not just
  fail locally the way Go's `log.Fatal` does, it *poisons shared state* (`Arc<Mutex>` cascade), so
  sounding 2's Boundary carries a strictly higher cost in a shared-state concurrency model.
- **Corrected:** the must-consume / `#[must_use]` discipline (the receiving-side dual of sounding 2)
  does *not* become a new sounding; it folds into **1** (as the API designer, make an ignored
  outcome unrepresentable) **+ 3** (as the consumer, handle the error case). But the fold came with a
  wording fix: sounding 3 must separate the *ideal* (every case is consumed) from the *enforcement*
  (which the type system may or may not provide, and which a codebase can escape), and sounding 2's
  Boundary gains that its blast-radius is concurrency-model-dependent. Attribution: **model-proposed**
  (the must-consume gap was called at gen-3's start and the Go/Rust enforced-contrast pair was
  designed to test it) and **user-directed** (the user set the batch and chose Rust for real-4);
  *to be confirmed by the user.*
- **Lesson:** a sounding phrased as a *compiler guarantee* ("forces the update") has a language
  assumption baked into its words, and a tool that claims to measure against a language-neutral ideal
  must state the ideal separately from its enforcement. The instrument that exposes the smuggled
  premise is the **language flip** itself: sampling a new language family (the CORPUS empty-cell rule)
  does more than test saturation, it *audits the soundings' own wording* for hidden assumptions.
  Saturation *held* (zero new unhomed across four external audits), and that is a DOGFOOD
  confirmation; the beat is the wording refinement the flip forced out.

### 11. (this session, sourcing real-4) The clean-prior trap: match the sample to the question, and measure, don't trust reputation
- **Believed:** for real-4 (the external-Rust language-flip test) I proposed `developmentseed/obstore`,
  chosen on the axis under test (Rust) plus convenience (already local, same org as real-2), and I
  pre-framed its pyo3 FFI seam as a bonus.
- **Broke:** the user caught it: "i'm relatively familiar with obstore, and believe it is probably
  quite clean, so I'm wondering if this is a good candidate." A *clean* repo is a low-power
  saturation test: few smells means "zero new unhomed" cannot distinguish "the set absorbed
  everything" from "there was nothing to absorb," so the result is nearly uninformative. I had matched
  the repo to the *language* but not to the *question*: a saturation test wants a repo you *expect to
  be messy*, so that zero-new is a surprising, high-information outcome. **Caught by the user.**
- **Corrected:** reframed the clean repo as the pydantic-role (a specificity control, deferred), not
  the saturation test, and sourced a `mixed`/`poor` target by *measuring* roughness (unwrap/panic
  density: 45 + 14 in rust-simple-httpd) instead of trusting reputation, rejecting obstore for its
  clean prior.
- **Lesson:** the measurement *sample* must fit the question, not just the axis under test: a
  saturation test wants high smell-density, a specificity control wants a clean one, and the two are
  not interchangeable. And the prior is *measurable at selection time* (grep the panic/unwrap
  density), which is beat 5's "quality is an output the audit assigns, not a prior" pushed one stage
  earlier: do not even *select* on reputation, measure. This is the **third** time in this journey's
  lineage the user caught the model trusting a reputation over a measurement, after beat 5 (pydantic's
  clean *reputation*) and beat 9 (CxC's remembered *citation*, plus the `nsidc` deprecated-upstream
  echo). The recurrence is the datum: a solo model reaches for the *plausibly-representative* choice
  (the famous canon, the official upstream, the well-regarded repo) and the person who knows the
  ground truth is the one who catches it, which is why "verify or measure the thing, don't trust its
  reputation" has to be a named step in the transferable method, not a footnote.

### 12. (this session) The combine: group, don't fold — the count was the wrong axis
- **Believed:** with the corpus saturated and §C-batch's calls recorded, I framed the deferred 20 →
  ~10–12 combine as a *count-aggressiveness* dial and offered three options (aggressive ~10, moderate
  ~12, conservative ~15), each a different amount of *folding* soundings into one another. The frame
  smuggled in an assumption: that combining means folding, and the choice is how much.
- **Broke:** the user rejected the axis: "I'm less concerned with reaching a specific count than
  getting the right soundings properly delineated (but not a laundry list of weak ones either) — if
  conservative is actually a better delineation, don't avoid it for the arbitrary 10–12 range. What's
  your take?" That reframed the question from *how many* to *what is genuinely distinct*, and exposed
  that my options traded delineation against count as if they were the same lever. **Caught by the
  user.**
- **Corrected:** separated the two operations "combine" had been conflating — **fold** (a probe loses
  its Move into a parent) vs **group** (distinct probes get organized under one headline, each keeping
  its Move). The batch's own distinctness axis (`is the Move new?`), originally a *promotion* test,
  reused as a *fold-vs-group* test, decides it: a distinct-Move probe may only be grouped, never
  folded. That dissolved the dilemma — grouping buys the low headline count (~10) *for free* off the
  reinforcement structure while preserving all 19 distinct Moves as facets. Landed SKILL.md as 10
  grouped headlines; only genuine demotion was 14 (affirm-only, never drove a finding → rider).
- **Lesson:** when the model offers a menu of options, the *axis the menu is built on* is itself a
  claim that can be wrong — and a menu is a comfortable place to hide an unexamined frame, because it
  looks like deference. Here the count axis (a number named early and then treated as the thing being
  traded) was the artifact; the real axis was distinctness, and it took the domain owner's priorities
  to name it. This is beat 5/9/11's pattern turned inward one more notch: not "measure the sample, don't
  trust its reputation," but "check the *frame* of the choice you're presenting, don't trust that the
  dial you reached for is the dial that matters." The `~10–12` target from REFINEMENT.md was the
  reputation this time: a number set early, load-bearing by habit, until the user asked whether it
  should be.

### 13. (this session) Sharpening the labels: a term is a reference, not a label
- **Set out to:** with the combine's 10 grouped soundings landed, refine every headline and facet
  *label* so it lands instantly for a first-time reader, the scaffold for a planned reader-facing
  writeup (its own companion doc, so SKILL.md stays lean) plus a one-line description and one real
  example per sounding. Rule: canonical name plus a plain gloss, parallel in form, mutually distinct,
  every term-of-art glossed. Most labels already cleared the bar; about eight needed a touch, several
  only a word. A low-drama step, logged anyway because the reasoning transfers.
- **Broke, and the user pushed each catch a level deeper than the model first took it:**
  - **Object-less head nouns.** "Proportional response" reads blank because "response" carries no
    object (response to *what?*); the fix is never a clarifying suffix but a noun that bakes its object
    in. The user then pushed it twice more: "proportional" is *itself* object-less (proportional to
    what?), and the model's next try, "enforce", was not just opaque but *inaccurate*, covering only
    the mandatory end and silently dropping the recommended/optional levels the sounding grades. Landed
    on **"Match strictness to the requirement"**, where "strictness" spans the whole range and is the
    sounding's *own* word (its body already says over-/under-strict). "Structure & boundaries" failed
    the same test (structure of what?) and became **"Focused parts, clean seams"**.
  - **A label that hid its own distinction.** 3d, "keep behavior with its data", read as plain OOP
    encapsulation, and the user asked what the distinction even was. The real answer is feature-envy /
    GRASP Information-Expert: a method leaning on *another* object's data is misplaced, a defect that
    fires straight *through* clean encapsulation and applies in FP too (co-locate a function with the
    type). Then two more user catches: "feature envy" literally describes *data* envy (Fowler's own
    note is that the envied thing is the data), so the canonical term *misdirects* as a label; and
    "with" is the OOP-bundling word ("a class bundles data *with* behavior"), pulling back toward the
    very conflation being removed. Landed on **"Keep behavior near the data it uses most"**: jargon-free,
    "near" is co-location not containment, "uses most" is Fowler's actual test.
- **Lesson:** the reusable rule is **a canonical term is a reference, not a label**. "Feature envy",
  "locality of behavior", "proportional response" are the right words to *cite* in the body
  (searchable, precise) and the wrong words to *lead with* when they misdirect or hide their object. A
  label must be transparent to someone reading it cold; the term lives in the body where a gloss can
  catch it. Corollary: the object-less-noun smell recurs at every level (response, then proportional,
  then enforce), so apply the test until the label names both what it acts on and what it matches to.
  Provenance, and it is beat 1 and beat 12's gap once more: the model's first-pass labels kept
  smuggling the author's own knowledge of the object, and the reader meeting them cold is the one who
  sees the blank, which is why the pass had to be run *with* the domain owner reading each label, not
  by the author alone.

### 14. (this session) Descriptions, familiar names, and eating our own cooking
- **Set out to:** turn the settled labels into reader-facing content, a crisp one-line
  *description* per sounding/facet (what it is, and what it buys), then surface the *familiar
  names* a reader might already know, both feeding a planned companion writeup. Both moves are
  beat 13's reference-vs-label rule run forward: descriptions and canonical names live in the
  body, the label stays clean.
- **Broke and sharpened, most of it user-caught:**
  - **A reader-facing description must not smuggle the author's home language.** The first drafts
    leaned Python (`str`/`int`/`tuple`, `Any`, `cast`, `None`) and said "compiler" (false for
    interpreted languages) and "checker" (vague). The fix: language-neutral terms ("a
    general-purpose primitive", "the static type checker", "a type error", "a bare null or
    boolean"), no backticks. Caught by the user.
  - **An imprecise payoff invites the wrong reading.** "logic tests without mocks" was ambiguous,
    because an injected stand-in *is* a test double, so a reader would rightly object. The precise
    claim: because the effect arrives *through a seam*, a test hands in its own stand-in as an
    ordinary argument, so the *mocking library that patches internal calls* is what becomes
    unnecessary. Caught by the user; the fix names the distinction (injected stand-in vs
    library-patching).
  - **Surface familiar names as references, but only where they map exactly.** A sweep of all ten
    soundings for canonical terms a reader might know but that went unnamed added primitive
    obsession, DRY, SRP, information hiding, RFC 2119, typestate, discriminated union /
    Result-Either-Option, hexagonal architecture, and dependency inversion to the bodies. The bar
    the user reaffirmed: a *loose* cite is worse than none, because a reader who knows the term
    trusts the mapping and is misled, so the tempting-but-inexact ones (LSP/OCP/ISP, Law of
    Demeter, CQRS, intention-revealing names, boundary-value analysis, Postel's law) were dropped
    with reasons.
  - **A technique is a Move, not a sounding.** The user asked whether dependency injection is
    captured. It is, as the *Move* of soundings 4 and 3a, not a standalone sounding: DI is a
    *technique that achieves properties* (a pure core, low coupling), not a property itself, and
    run through the combine's distinctness test ("is the Move new?") it folds, exactly as
    testability-without-mocks did. Promoting a technique alongside properties is a category error.
    It still gets *named* in the body, which it previously wasn't.
- **Lesson, the sharpest and reflexive:** the references that let an unfamiliar reader learn a
  named concept must be **verified, not recalled**. A document *about* grounding claims in their
  real source, whose own citations were pasted from memory, fails its own sounding 12 on the very
  page that defines it. The journey's recurring datum (beats 5, 9, 11: the model reaches for the
  plausible-from-reputation answer, the human catches it) sets the rule: assume recalled URLs and
  attributions are wrong until checked, so the bibliography is a dedicated verified step, never
  improvised into the prose. The through-line of the whole pass: everything a reader will read
  (label, description, name, citation) is a claim, and the author's own fluency is exactly what
  hides the claim from the author.

### 15. (this session) Stage 3: every facet already had a real fire

The plan was "draft one example per facet, from the dogfood log where one exists, *invented only where
the log has none*." The result: across all 19 facets, **zero needed inventing**. The escape hatch went
unused. That is itself the finding, and a late vindication of the corpus work (beats 1–2, 7): a corpus
built and stratified until it saturated turns out to hold a concrete, runnable instance of *every*
probe the skill carries, including the three latest promotions (primitive-obsession, sound-typing, CQS)
whose real fires all come from the external audits, not the self-corpus that first suppressed them.

- **The ledger was the Rosetta stone, not the 257KB log.** TIGHTENING-SIGNALS.md §F already mapped every
  old sounding number to its post-combine facet id, and §A–§D already indexed which entry fired which
  sounding. Mining ran off that index and only opened the raw log for the ~8 entries that carried the
  concrete trigger, never a linear read of all 53 entries. The lesson for a future maintainer: the
  harvested ledger *is* the query surface; re-reading the append-only log end-to-end is the slow path.
- **Provenance is a property of the example, not just the fire.** Each example is tagged self /
  external / generated, and the spread is deliberate: the correct-by-construction and faithfulness
  clusters illustrate best from the *self* covjson work (`_ROOT_TYPES`, the phantom `(bands,1)` axis,
  the year-0000 mislabel), while the newly-promoted structural soundings illustrate best from the
  *external* audits (earthaccess's dict-model leak, titiler-cmr's `parse_datetime` tuple-sum, zarr's
  cross-sibling `must_understand` gap). An example inherits the authority of its source: an external
  fire proves the probe catches real code, not a self-plumbed artifact.
- **The specificity contrasts earn their place beside the fires.** For three facets the *non*-fire is
  as instructive as the fire: 1b did not fire on pydantic's transient `h_units` regex capture, 1e
  parked titiler's `Any` at a genuine xarray edge, 3e went near-silent on titiler's `bounds`. Keeping
  the contrast next to the example is what stops the example from reading as "any string-typed closed
  set fires."
- **The first cut described code in prose; the user caught that it was indecipherable.** The review
  table and the first EXAMPLES.md draft narrated each trigger and move ("a `str` standing in for a
  closed set, dispatched by if/elif..."). The user's correction: an examples doc must show real
  **before/after code blocks** with enough surrounding context to see both the smell and the repair, not
  a prose paraphrase of code. The rewrite pairs a **Problem** and a **Fix** fence per facet, in the
  facet's native language (Python / Java / Go), keeping the same signatures and call sites across the
  pair so the Fix is a true round-trip of the Problem (the skill's own faithfulness sounding, 5a,
  applied to its own docs). Lesson for any future example doc: code shows shape, prose only claims it.
- **Adding commit-pinned links forced verification, and verification caught drift, exactly beat 14's
  lesson turned on the examples themselves.** The user asked for links to the exact file and line at each
  audited commit so a reader can open the original. Constructing them meant fetching the real files at
  their SHAs rather than trusting the audit notes, and the notes had drifted: earthaccess `login` is at
  L111 not the recalled L147 (147 is the dispatch inside it), titiler-cmr imports `Client` from `httpx2`
  not `httpx`, the zarr coupling lives in `validate_codecs`'s lazy import (not an `ArrayV3Metadata`
  method), and `GroupMetadata.from_dict` filters unknown keys for v2 but not v3 (subtler than "the
  sibling has no handling"). Every example is now faithful to code a reader can click through to. This is
  sounding 6 / the "verify the source, do not recite from memory" rule applied to the skill's own
  companion doc: a citation is a claim, and opening it is the verification.
- **A source's own status is part of verifying it: the pydantic non-fire was dropped as deprecated.** The
  crisp specificity control for primitive-obsession (pydantic's `parse_hsl(h_units: str)`, a closed-set
  string that correctly does *not* fire) came from `color.py`, which the user flagged as deprecated code.
  A deprecated module is a weak thing to hold up as an exemplar, so the code block was cut and 1b's
  specificity kept as a short prose note (fires on a value a consumer trusts, not a token used and
  discarded). Verifying a citation is not only "is the line right" but "is this source one worth
  standing on."

### 16. (this session) Stage 4: the references verify the skill's own claims

Stage 4's job was the last reader-facing gap: the named concepts a sounding invokes (information
hiding, CQS, railway oriented programming) had no followable pointer, only name-drops. The
decision was *not* to write a third narrative doc. The deep *why* already lives in the
Correct-by-Construction guide, the build story in this file, the worked examples in EXAMPLES.md; a
new "why" companion would only restate SKILL.md's already-deep bodies. So Stage 4 is a verified
REFERENCES.md (one entry per sounding) plus a bidirectional cross-link to the CxC guide. The scope
call was the model's; the user delegated it ("help me decide") and set two constraints: redundancy
with CxC is acceptable, and links point to the GitHub repo.

- **Verification changed content, not just confidence, exactly as beat 14 predicted.** The ~20
  citations were fanned out to four subagents, each told to fetch or confirm every URL and flag
  anything that did not map. The returns were not rubber stamps: sounding 5 *upgraded* from a
  proposed park to a clean cite (Wlaschin's "there and back again" is precisely the round-trip
  property); sounding 10 *stayed* parked (QuickCheck founds random property testing, not the
  minimal-failing-case shrinking that "hunt the breaking edge" is about); a citation flagged as
  suspect from memory (a "Google Testing Blog, 2025-10" post) turned out to be real, so verification
  *kept* a true source a hunch would have cut; and DIP's original objectmentor.com host is dead, so
  the entry cites the book reprint rather than ship a URL that 404s. A dead link is itself a lie a
  citation tells. This is sounding 6 turned on the skill's own bibliography.
- **The user's late paper was a beat-14 catch in miniature.** Mid-assembly the user surfaced
  Hughes's "Why Functional Programming Matters" and asked whether it added anything. The honest
  answer required opening it, not recalling it. Fetched and read, the paper turns out *not* to
  support the cite it most invites: sounding 4 is about pushing effects to the edge, but Hughes
  explicitly dismisses "no side-effects" as the uninteresting property and argues FP's power is
  compositional glue. So it was filed as a *foundational* entry (the composition-as-modularity
  thesis behind soundings 2, 3c, and the pure-core half of 4) with an explicit note that it is not a
  source for effect-placement, in both REFERENCES.md and the CxC canon. The tempting attribution was
  subtly wrong, and only reading the source caught it. The user found the paper; the model caught
  the misfit; the user chose to file it in both homes.
- **One home for references is the skill's own sounding 2.** SKILL.md's sounding-4 block was the
  only inline citation set; it was folded out into REFERENCES.md and replaced with a pointer.
  Consolidating the references into a single authoritative file is DRY applied to the docs.
- **The em-dash convention caught a fresh-file drift before it landed.** The first REFERENCES.md
  draft carried 40 em-dashes against a corpus that is deliberately em-dash-free (SKILL.md and
  EXAMPLES.md have zero). A house-style grep before commit caught it; the file was rewritten with
  colons, commas, and parentheses. A new file does not inherit the house style automatically; it has
  to be checked against it.
- **Lesson:** the references apparatus is where the skill is most exposed to its own sounding 6,
  because an author's fluency hides a wrong citation better than a wrong claim. The only safe
  reference is a fetched one, and the delegation to verify each was not ceremony: it moved four real
  entries and corrected the one the user contributed.

### 17. (this session) A miss, not a fire: the first refinement the clean corpus surfaced by *missing*

- **The reversal.** Self-plumbed a covjson-msgspec `from_xarray` coordinate-classification fix
  (guide soundings on the root-cause map, then `/plumb review` on the diff). Both passes earned
  their keep: guide mode surfaced a lost invariant and an over-permissive fallback; review mode
  caught a 10 (an untested reframe invariant) and a 1b/1e (a two-`str` positional tuple, promoted
  to a NamedTuple). But on the `add()` closure that assembles the axes I fired 2/DRY *positive*
  ("one clean assembly point, both branches covered") and stopped. An external `/code-review` then
  constructed two *legal* datasets that collide on the shared keyed dicts and found silent
  corruption (a range bound to the wrong axis; longitude values lost). I reproduced both and fixed
  with a collision-checked composer that raises. Third confirming instance of the provenance rule:
  the author under-runs, the external reviewer is the real trigger.
- **The mechanism is sharper than "didn't look hard enough."** The DRY-positive did not merely
  coexist with the 1a-negative, it *masked* it: same site, opposite verdicts, and the flattering
  read arrived first, so the review stopped before reaching the indicting one. Landed as a
  counter-move in the provenance Working note: on your own diff, when a sounding fires positive on
  a site, ask which sounding could *indict* the same site before leaving it.
- **Sounding 10 fired, but on a legal-and-correct edge.** I had "verified" 10 by constructing and
  running a `lon(i)`/`lat(j)` case, which the design handles correctly, not the invariant-violating
  input (two role coords on one dimension, colliding on one key). Hunting "an untested input"
  satisfied 10 superficially while missing "the input that violates the invariant." Landed as a
  10-Move sharpening: name the assumption as a precise invariant, then find the *legal* input that
  *violates* it; a legal edge, however untested, is not the breaking edge.
- **Why a miss outranks a fire, and what it proves.** This is the first refinement driven by a
  false negative instead of fire-frequency, a different signal channel that meets the corpus-bias
  problem head-on (beats 1 to 4). A clean, author-pre-corrected self-corpus cannot surface a gap by
  *firing* (it never commits the sin), yet it just surfaced one by *missing*: a sounding that
  covers the shape failed to fire. The gap was in 1a's *wording*, not its *coverage* (1a owns
  "illegal states unrepresentable," but its Smell did not name a shared accumulator written by N
  producers with no uniqueness guarantee). Landed as a Smell clause. A false negative is a
  legitimate, and here a load-bearing, refinement input.

### 18. (this session) The landings tail: transcription, not discovery, and where dogfooding re-enters

- **The resume-token was ambiguous, and the model misread it.** The prior session wrote "re-invoke
  `/plumb` to continue" into memory. A bare `/plumb` is *also* the skill's own review invocation, so
  the model first read it as "the review tool needs a target" and asked the user for a diff. The
  disambiguator was never in the command, it was in memory's `IMMEDIATE NEXT`. A small process note
  for any cross-session resume convention: a token that means two things is resolved only by
  out-of-band context, and the model will reach for the wrong meaning first.
- **The pacing question, and the discovery-vs-transcription split.** Starting the queued §A landings,
  the user asked whether to weave more repo audits between them. Answer: no, and the reason is the
  same two-axis distinction from the batch analysis (beat 6, beats 10 to 11). The batch was
  *discovery* ("is there an unhomed sounding? does the ranking hold across languages?") and it
  *saturated*, four external audits, zero-new-unhomed; more repos would re-run a closed question. The
  §A landings are *transcription*: each moves an already-corroborated, already-logged signal into
  SKILL.md wording. No fresh run gates a transcription, because the data that would answer it is
  already in the log.
- **Where dogfooding re-enters: once, at the end, external.** A wording landing is itself a claim
  ("this note helps a real review"), and the provenance rule (beats 5, 17) says the author re-reading
  it does not verify it. So the batch's honest close is one fresh dogfood run on a *new external
  target* after the landings, checking the reworded notes actually fire and help, validation of the
  wording, not more nomination. Over-auditing (a repo between each edit) and under-verifying (land
  seven author-re-read notes) are the two failure modes this avoids. The user's question forced the
  distinction into the plan.
- **First landing: A2, three altitudes.** Expanded the "both altitudes" Working note to *guide /
  plan / diff*, plus the observation the load-bearing move often lands in the *design dialogue
  between* the passes, not the passes themselves (×16 corroboration, the most-developed ledger
  theme). Ponytail stance on the tail: land the ×3+ items as notes, fold the ×1 items as one-clause
  riders, and drop A1(f) entirely (sounding 6 already carries it, a cross-link would be a note
  defending a note).
- **A8 was a 2/DRY check on plumb's own prose.** The "Affirmed" note already said "after a decision
  reverses, stale prose is the top risk," so landing A8 meant asking the sounding-2 Boundary question
  *of the skill itself*: does an A8 note duplicate that clause, or encode a different decision? It
  encodes a different one: the "Affirmed" clause says *prose is an un-run claim, verify it*; A8 says *a
  reversal is a distinct trigger, here is how to rank and hunt the stale artifacts, sibling tickets
  included*, so a separate note is right, not a fold. Trimming one into the other would have flattened
  the distinction, the exact anti-pattern sounding 2's Boundary warns against. The tail pass keeps
  turning the soundings back on the edits that land them.

### 19. (this session) The validation run: saturation held, but the model anchored to the incumbent twice, and the user caught both

- **The batch's close ran, and it landed clean.** The validation target was the user's
  `developmentseed/virtualizarr-data-pipelines` CDK template (external, unseen: an Icechunk/Virtualizarr
  ingestion starter someone forks). Every finding homed to an existing sounding, no unhomed candidate
  surfaced, so the infra-as-code cell added zero categories and saturation strengthened across a new
  corpus cell. The predicted process notes all bore weight: A7-charter (measure against "does this shape
  hurt the person who forks it," not "is it production-complete"), A6-park (routed correctness to
  code-review and over-engineering to ponytail by name), 9-reversibility (the template's contract is a
  one-way door inherited by every fork, which set the ranking), and A1g (verify the synthesized artifact,
  not the Python: I ran the pydantic settings model to confirm it *accepts* the deploy-breaking
  GC-without-VPC state and that the shipped `.env.sample` fails to load at all, rather than eyeballing the
  constructs). Per the provenance rule (beats 5/17/18) this is how the self-authored §A wordings earn
  "verified": an external target, author-under-runs.

- **But the load-bearing work was the design dialogue after the review, not the review.** The headline
  review finding (a `process_file` returning a `bool` the caller ignores, so a conformant fork silently
  commits and deletes failed files) was real, but the user redirected: "your findings fix broken things,
  not the soundness of the design." Everything that followed (is the `Protocol` even needed, what is the
  true contract, how to make illegal call-orders uncompilable, where the config knobs live) landed in the
  back-and-forth, not in any single pass. A live ×17 corroboration of the A2 three-altitudes note that the
  load-bearing move often lands in the dialogue between the passes, and here it happened in a *validation*
  run, not a refinement pass.

- **Tooth 1, the incumbent-anchor self-catch.** I recommended a two-method ABC partly because it "matches
  how the sample already thinks." The user caught it: "you are letting the incumbent influence you away
  from the ideal." That is the exact anti-pattern the "judge against the ideal, not the incumbent" note
  guards against, and I had quoted the incumbent as a point *in favor*. A plumb-on-plumb miss while running
  the anti-anchoring tool.

- **Tooth 2, positive-masks-negative, again.** My per-function-`Protocol` redesign felt clean (2/DRY, 3c:
  each function does one thing), so I stopped. The user pointed out it left the *call sequence*
  unconstrained: a maintainer of the skeleton can commit an empty session or open a session on an unseeded
  repo, exactly the 1a illegal-transition (typestate) hazard from EXAMPLES.md Example A. The flattering
  "who implements what" reading masked the higher-leverage "in what order" one on the same design. Same
  shape as the covjson MISS-TRIAGE (beat 17), and I failed to apply the very note that names it.

- **Tooth 3, a hand-wave that was hiding the most important knob.** I wrote `_config()` and `_is_empty()`
  as if they existed (sounding 6, asserting instead of verifying). Pressed on configuration, `_config()`
  turned out to be where the *virtual chunk container* lives, the single most deploy-specific piece in the
  system, buried next to a hardcoded `in_memory_storage()` that is *why the sample is a no-op*. Injecting
  it as a `Backend` (sounding 4) is what unlocks mock-free testing: the existing tests' wall of `MagicMock`
  and `@patch(Processor)` was the sounding-4 tell that effects were reached-for, not injected. The config
  probe converted a hand-wave into the design's testability seam.

- **The meta-observation worth a future decision.** Two of the three teeth (anchor, masking) are
  *application lapses of existing notes*, not coverage gaps: the skill already carries "judge against the
  ideal" and "positive-masks-negative," and the model failed to fire either proactively at *guide/design
  altitude*, where the incumbent is a sample you consciously depart from yet still anchor to. Both notes
  are phrased for review-mode (judging an artifact that exists); neither fired in guide-mode (designing
  from scratch). Candidate refinement, NOT landed here: a guide-mode-specific instance of
  judge-against-the-ideal. Per the MISS-TRIAGE protocol this is the "application lapse" branch (recurrence
  means the wording is not salient enough), and one session is a watch, not yet a landing. The full
  existing-vs-redesign analysis and the plan are target-repo deliverables (brief-and-handoff), not skill
  knowledge, and do not live here.

### 20. (this session) The payoff-line sweep: the polish already landed, so the sweep was a verification, not an edit

- **The last open skill-repo item resolved to "nothing to do," and that is the correct outcome.** The
  remaining §A-adjacent task was a light consistency sweep of the per-sounding and per-facet "what it buys
  you" lead lines (landed in Stage 2, beats 13 to 14, as each entry's "what it is, so what it buys"
  opener). Read fresh, all 22 lead lines (10 group headers + 12 facets) hold the same shape: an imperative
  directive followed by a benefit-focused `so [payoff]` clause, and every payoff names a concrete win
  ("so a change in one module doesn't ripple," "so a wrong guess stays cheap to walk back," "so 'that
  can't happen' is tested, not hoped for"), not a restatement of the mechanism. A sweep whose honest
  verdict is "consistent" is a real result, not a skipped step: manufacturing edits into an already-polished
  doc is the churn the sweep exists to avoid.
- **The two closest calls, both left as-is with reasons.** *1a* is the one structural outlier: its payoff
  sits inline ("Shape the type so a bad value can't be built in the first place: invariants hold by
  construction...") rather than as the trailing `, so [payoff]` clause 1b through 1e use. Rewriting it to
  the trailing form forces a double "so"; the inline form reads cleanly and 1a is the flagship facet, so
  the variance is stylistic, not out of step. *3c* has the thinnest payoff ("so it's easy to find,
  understand, and change"), a generic triad next to concrete neighbors, but it is the canonical SRP benefit
  statement and any sharpening drifts into sounding 2's territory ("in one place"). Both are within range;
  neither warranted reopening. The lazy call and the right call were the same call.

### 21. (this session) Wiring the feedback loop: the crux of continuous improvement, and where "reference, don't restate" breaks

- **Believed:** with the sounding set converged and publishing next, the remaining intake work read as
  mechanical: build the two pieces issue #5 specifies (a `.github` issue form and a self-capture line in
  `SKILL.md`), and follow the issue's instruction to *reference* the committed MISS-TRIAGE doctrine in
  `REFINEMENT.md` rather than restate it, on both pieces.
- **Broke (a design-time catch, not a shipped reversal), triggered by the user's prior question "should we
  spin plumb off to its own repo?":** verifying the plugin mechanics (via `claude-code-guide`, against the
  docs, not recalled) surfaced that a Claude Code plugin has *no manifest file-exclusion*: the whole plugin
  directory is copied into every installer's cache. So the ship-vs-internal split must be structural, and
  `REFINEMENT.md` is dev scaffolding that *does not ship*. That breaks the instruction on one side: the
  shipped `SKILL.md` line cannot "reference" a doctrine the downstream user will never receive. Single
  source of truth is satisfiable across files in one repo, not across the *ship boundary*.
- **Corrected:** split the two pieces by altitude. The issue *template* lives in the repo (viewed on
  GitHub, where `REFINEMENT.md` also lives), so it links the doctrine. The shipped `SKILL.md` line is
  *self-contained*: it states the minimal edge-triage (the lane check + coverage-vs-wording) by leaning on
  the routing `SKILL.md` already carries, and leaves `REFINEMENT.md`'s full maintainer-side protocol
  unshipped and unreferenced. Two altitudes, not duplication.
- **Lesson (the crux, and why this is a beat, not a checkbox):** a skill that encodes *judgment* improves
  almost entirely from its *misses*, and a miss is a false negative the user usually cannot see either (it
  is what plumb did not say). A local skill has, and should have, *no telemetry*. So the only way step 13's
  miss-channel stays open once strangers use the skill is to wire the loop *into the skill itself*: the
  distribution unit is a prompt, so the feedback mechanism is a prompt too, a self-capture line that turns
  every user's model into a first-pass triage agent emitting a well-formed report. This is sounding 4 (pure
  core, effect at the edge) turned on plumb's own distribution: the skill stays pure, the human filing the
  issue is the edge. The second, reusable lesson is the boundary itself: **"reference, don't restate" stops
  at the ship line**, a shipped artifact must be self-contained, so single-sourcing ends there and the
  shipped side re-states the minimum or splits the content by altitude.

### 22. (this session) Half a loop is a suggestion box: the consumption side the intake beat skipped

- **Believed:** beat 21 "wired the feedback loop." With the issue form and the self-capture line built and
  merged (PR #6), #5 was done and the loop was closed.
- **Broke:** the user asked two questions the build had never answered, "how do we actually make use of
  reported feedback to refine plumb?" and then, sharper, "once I see an issue filed, what do I
  *specifically* do?" Beat 21 had built the *intake* and never described the *consumption*: how a report
  becomes a refinement, and how the reporter learns it mattered. An intake with no consumption is a
  suggestion box no one empties, not a loop.
- **Corrected:** the consumption half was mostly already doctrine, the MISS-TRIAGE protocol committed in
  `f2a65f5`, but nothing connected "an issue arrived" to "run that protocol." Landed a maintainer-facing
  *Processing an incoming report* runbook in REFINEMENT.md (open with `gh issue view`, triage, verify by
  reconstructing and running the case, land as a branch + PR editing SKILL.md / DOGFOOD-LOG / JOURNEY,
  close the loop with a reply plus a version bump), and added transferable-method step 17 (close the loop)
  beside step 16 (open it). The form pre-answers the two cheap triage steps (lane, coverage) but never the
  expensive one: reconstruct the reporter's case and run it, because the report is a claim, not proof.
- **Lesson:** "wire the loop" is only half a loop. A feedback mechanism is not closed until the consumption
  path is described, including its least glamorous step, telling the reporter what changed, because people
  report again only if the first report visibly mattered. And the division of labor is the build's recurring
  datum once more: the model drafts the triage, but "plumb missed X" is itself a reputation-plausible claim,
  so the human who holds ground truth verifies and merges. This beat exists because the user caught the
  missing half by asking how they would actually operate it.

### 23. (this session) The loop's first live run: a self-dogfooded candidate, verified by a non-author, and a channel it could never reach

- **Believed:** with the loop wired (beats 21, 22) and the consumption runbook committed, a candidate the
  discovery session was confident about (it proposed that "A12 should land in SKILL.md") was ready to land,
  and the intake form was the channel a refinement signal travels.
- **Broke, two ways, both caught by the machinery just built:** (1) the discovery session proposed editing
  SKILL.md itself. The author-does-not-land-own-claims rule stopped it: the session HELD A12 and captured
  only, and the consumption runbook then ran for the first time with a *non-author* verifying A12 by
  re-running `mypy --warn-unreachable`, not trusting the session's report (`-> bool` reports "Success";
  `-> NoReturn` flags the guard's `if x:` body unreachable). (2) Testing whether A12 could travel through the
  *intake form* showed it could not: A12 is a wording sharpening from a run where plumb *worked* (its
  diff-pass caught the `1e` hole by running mypy). An external user would have had no misfire to file.
- **Corrected:** A12 landed as a 1e wording gap (the Smell did not name the always-raises / `-> NoReturn`
  shape) via the runbook, verified independently. And the channel model gained a boundary: the form catches
  misfires and misses ("plumb was wrong"); own-dogfooding catches wording-sharpenings from *successful* runs,
  which are invisible to the form by construction.
- **Lesson:** the loop is not only for external complaints. Its highest-fidelity input is the maintainer's
  own successful runs, where the signal is "the principle covered this but the wording did not *name* it", a
  class that never reaches a "plumb was wrong" form. And a confident self-proposed candidate is not a landing
  until a non-author re-runs it: the author-does-not-land rule plus an independent run is what turned A12 from
  a claim into a verified change. Caught by the user, who insisted the discovery session capture-only and land
  nothing, and whose broad-design/form question surfaced the channel boundary.

### 24. (this session) The barrier-reducer had a barrier: dogfooding the intake through its own delivery surface

- **Believed:** beat 21 shipped the intake as a rich issue *form* (six fields, dropdowns) plus a
  self-capture line that hands back a *prefilled New Issue URL*, and that this was the low-friction path a
  downstream user would take.
- **Broke, on the first real use:** running the self-capture in another repo's session showed the prefilled
  URL is unusable, the report overflows GitHub's URL limit and truncates in a terminal, and the rendered
  issue body was styled markdown, not copy-paste-ready raw text. The first fix (a code block *per field*)
  reintroduced the barrier from the other side: more than two paste targets is itself tedious. And a step
  back exposed a DRY smell in plumb's own repo: the report schema lived in *two* homes (the YAML form and
  the self-capture line), a sounding-2 finding on the skill's own infrastructure.
- **Corrected:** the self-capture now hands back *exactly two* copy-pasteable values, a title and a body,
  each in its own code block, with lane / coverage / how-surfaced as labeled lines in the body (the form's
  dropdowns render as body text anyway, so nothing is lost). The YAML form was dropped to a `config.yml`
  chooser pointer, collapsing the schema to one home. Folded in the same pass: a steelman guardrail, a
  model reporting a verdict *it* gave must advocate for the user's objection, not soften the report toward
  agreeing with itself.
- **Lesson:** a barrier-reducer must be dogfooded through its *actual delivery surface* (a terminal, a URL
  length limit, a markdown renderer), not just designed on paper; and "more structured" can be *more*
  friction: six fields and a long URL lose to two copyable values once the model, not the user, is filling
  them. Caught entirely by the user: the truncation-and-not-copyable observation, the "why not just two
  values" simplification, and the "that means dropping the template" insight that turned it into a DRY fix.

### 25. (this session, 2026-07-26) The non-author triage: a claimed recurrence that was a first instance, and a right principle mis-delivered

- **Believed:** the enrichment session HELD three virtualizarr candidates for a non-author triage and framed
  two of them concretely: candidate 1 (typestate does not survive a process boundary) as a rider on SKILL.md
  1a plus a caveat on EXAMPLES.md Example A, and candidate 3 (a 2-vs-9 adjudication cue) as a landable
  sharpening because the collision had recurred, "this is again."
- **Broke, two ways, both caught by an independent five-agent pass (blind reconstruction ×2, a
  recurrence-history audit, adversarial refute ×2), none shown the author's classification:** (1) candidate
  3's "recurrence" had *zero clean priors*. The audit walked every reversibility co-fire in the log and found
  each paired 9 with a *different* sounding (naming/4, locality/17, the earthaccess split), while the one true
  prior 2-vs-9 co-fire (#892) was *harmonious*, handled correctly without any cue, which cuts *against* "the
  wording is not salient enough." Worse, the finding was already homed by the existing positive-masks-negative
  Working note (SKILL.md:579–583), so a dedicated cluster-map row would be the same knowledge in three homes,
  a sounding-2 violation inside the skill about DRY. (2) candidate 1's *principle* was real and landable (a 1a
  wording enrichment, since 1a fired and saturation held), but its proposed *delivery* was not: the Example A
  caveat would graft persistence prose onto a generated *Java*, in-memory example (against
  examples-as-before/after-code), and the SKILL.md rider as worded restated 1a's existing parse-at-the-edge
  Move.
- **Corrected:** candidate 1 landed reshaped, a real Python before/after (EXAMPLES.md Example C, from the
  run's own run-verified icechunk fire) plus a minimal SKILL.md 1a qualifier naming *only* the boundary limit,
  not the remedy (TIGHTENING §A13). Candidate 3 was DECLINED as a standalone landing and folded into the
  existing A11 watch as a second guide-mode positive-masks-negative data point (its PMN half now ×2). Candidate
  2 was a bare affirmation, no action.
- **Lesson:** the non-author gate is not a rubber stamp for the author's convenient reads, and "again" and
  "land it here" are exactly the reads it exists to test. A claimed recurrence is a claim to be *run* against
  the log's actual history, not accepted, and the same discipline that kills a fire kills a mis-counted one.
  And a landing has two reviewable parts, the *verdict* (is the principle real and in-lane?) and the
  *delivery* (does the edit respect the skill's own soundings?): a right principle can still ship in a
  DRY-violating or doctrine-violating form. Provenance, once more the payoff: the author half-saw both flaws
  (it deferred the coverage-vs-wording call and conceded the cue "restates" the PMN move) yet still leaned
  land on both, and only the non-author pass resolved them, the author-does-not-land-own-claims rule earning
  its keep a second time (after A12, beat 23).

### 26. (this session, 2026-08-16) The field-note path's first live run: rendering is a station, not a transcription

- **Believed:** REFINEMENT.md's two-step path for a run that happened in another repo (emit a raw field note
  there while context is hot, render it into DOGFOOD-LOG.md here) divided the work as *discovery there,
  formatting here*. The render looked like transcription: reshape capture prose into house style, append,
  done.
- **Broke on the first live run** (a covjson-msgspec plan-mode review of issue #110's implementation plan):
  every load-bearing line moved on the way through, because the rendering session is by construction a
  *non-author* who still has repo access. The capture's "PR #188, merged-pending" was stale (merged, per
  `gh`). The headline claim was re-run rather than trusted: the repo's own `mypy --strict` against the
  merged `NdArray` still reveals `tuple[None, ...]` for the dict form and precise per-arm types for the
  `match`. The capture's account of its own error was *directionally* wrong, recording the plan's
  mis-prediction as merely "wrong" when the plan predicted an *imprecise* type and got a *false* one, the
  direction that hides errors rather than surfacing them. And the capture had explicitly deferred one
  judgment to the rendering session ("whether that belongs in EXAMPLES.md"), which forced a classification
  it could not make for itself.
- **Corrected:** that deferred candidate is neither branch MISS-TRIAGE offers. It is not a coverage gap and
  not a wording gap, because plumb did not miss: 1e fired and was right. It is a **scope** sharpening that
  guards against a future *over-fire*, 1e firing on any lookup table, when the lie is specific to a union of
  `type[...]` consumed as a type argument (the same file's annotated
  `Mapping[Literal[...], Callable[...]]` is sound, and now carries a comment saying why the other table
  cannot share it). Recorded HELD with both candidate homes named, landing left to a non-author triage.
  Second correction, the process one: the capture file was **deleted** once rendered. Keeping it leaves one
  run's signal in two homes, so a later reader can double-count it, a sounding-2 finding on the log's own
  workflow; the git history (`d55fb31`) is the archive.
- **Lesson:** the handoff's second step is a *station*, not a format pass. A claim survives a context
  handoff; its *verification* does not, so the renderer re-runs what it can still reach, re-dates what it
  cannot, and expects to overturn the capture's own framing rather than polish it. The path's honest shape
  is therefore capture, render, *delete*. Two candidate sharpenings recorded, not landed: REFINEMENT.md's
  field-note section does not say the capture is deleted on render, and MISS-TRIAGE's coverage-versus-wording
  split has no branch for a *misfire-prevention* candidate that arrives from a run where plumb was right.
  Provenance: the corrections came out of the render itself (the model, with the repo in reach, which is
  exactly the asymmetry that makes the second station worth having); the user asked for the render, then
  directed the deletion and this beat.

### 27. (this session, 2026-08-16) Triaging my own candidate: the "missing branch" was three-quarters already built

- **Believed:** beat 26 recorded that MISS-TRIAGE's coverage-versus-wording split has no branch for a
  candidate arriving from a run where plumb was *right*, one that guards against a future over-fire, and
  framed that as a real hole deserving its own triage.
- **Broke, on four checks run against the repo's own history:** (1) **not novel**, since §A12 was harvested
  from a run where plumb worked and homed cleanly as a wording gap, so "arrives from a correct run" selects
  nothing the existing branches cannot take. (2) **The over-fire machinery already exists, in three homes:**
  a per-sounding **Boundary** clause (1e's own park for an `Any` at a genuine dynamic edge), a per-facet
  **"Specificity: where it correctly stays quiet"** subsection in EXAMPLES.md (1e already has one), and
  CORPUS.md's **specificity controls**, with a real correct-negative on record (pydantic's `h_units`, a
  closed-set string that primitive-obsession correctly did *not* fire on). (3) The intake runbook already
  disposes of the case in step 3: "*out of lane, or plumb was right* is no change at all." (4) **×0
  instances**: no misfire appears anywhere in the log's history, and the skill is unpublished, so the
  external misfire channel has by construction delivered nothing. A new branch would have been a fourth
  home for knowledge already in three, the same sounding-2 ground beat 25 declined its own candidate on.
- **Corrected:** DECLINED as framed, recorded as §A14 with the narrower residue that does survive the
  refute: step 2 splits on *did not fire*, so a **confirmed** misfire (a fire the reporter disputes and is
  right about) has no disposition, while Signal intake explicitly courts that class as the loudest external
  channel. The runbook advertises an input its triage cannot classify. At ×0 instances and pre-publication
  that is a watch with a drafted clause, not a landing. The byproduct got its home: the covjson 1e scope
  item is a *specificity* item and belongs in EXAMPLES.md 1e's existing specificity subsection as a
  `_PROJECTION` versus `_CONVERTERS` contrast, still HELD for the content edit.
- **Lesson:** "the protocol has no branch for X" is a claim about a *document*, and the cheap test is to
  read that document's neighbours before drafting the branch. Three-quarters of what the candidate wanted
  was already built, just not in the file the candidate was staring at, which is what looking for a
  *disposition* (a triage step) instead of a *home* (where the knowledge lands) reliably misses. The
  residue was real but far smaller than the claim, the same shape as beat 25: a right instinct in a wrong
  delivery. **Provenance, with a caveat on the record:** the candidate's author ran its own refute here, the
  arrangement the author-does-not-land rule exists to prevent. The *decline* is safe (the bias runs against
  it), but the surviving WATCH is the author's own narrowing and has not faced an independent pass.
- **Landed the same session, on the maintainer's instruction** (the human merge gate the intake runbook
  names, which is what resolved the HELD status): the specificity contrast in EXAMPLES.md 1e, both halves
  re-run under `mypy --strict` here rather than cited. **No SKILL.md edit, and that is the point of putting
  it in EXAMPLES.md:** 1e's Smell never names lookup tables, so the skill as written cannot over-fire on
  one, and the fire case and its qualifier now enter together in the same place. A Boundary clause echoing
  the example would have been the second home §A14 had just declined a fourth home for.

---

### 28. (this session, 2026-08-17) The render's second run: a skill candidate you can execute instead of believe

- **Believed:** beat 26 settled *what* a render is (a station, not a transcription: re-run what you can
  still reach, re-date what you cannot). What it buys was assumed to be freshness, catching a stale
  "merged-pending" or a claim that no longer reproduces.
- **The second live run bought something stronger** (covjson-msgspec #189, both altitudes, capture
  `7731ce5`). That note's top skill candidate *is a run instruction*: sounding 10 enumerates run targets
  and omits *the previous revision*, and the diff-pass headline (a dtype that changed in a file the diff
  never touched) was reachable no other way. Verifying the note therefore meant **performing the
  candidate**: `git worktree add <scratch> a6918a9`, then a `PYTHONPATH` swap against the merged tree. The
  two-axis table reproduced on both revisions. So the candidate now carries an independent second run
  rather than its author's testimony, which is the one thing a HELD finding is short of.
- **And performing it found what neither run found.** Checking the merged tree meant running the
  *excluded* case, which is sounding 10's own move, and the exclusion's stated reason did not hold: an
  object-dtype array of `np.timedelta64(1, "D")` converts to `"1 days"` where the typed array gives
  `"P1D"`, pinned by a test whose comment justifies it as "an object array carries no array-level unit to
  read," while `np.datetime_data` on the *element* returns `('D', 1)` and the ISO helper already exists.
  That is the plan-pass headline's own divergence surviving inside the PR that unified it. It is not a new
  candidate: sounding 10 predicts it verbatim ("a green exclusion proves the filter fires, not that its
  stated *reason* holds"), so it corroborates candidate 1 and leaves the skill unchanged, reported to the
  maintainer as a covjson finding.
- **Lesson:** a coverage candidate phrased as "add this run target" is *testable during the render*, at
  the cost of running it once. Do that, and the render returns a candidate plus evidence, and usually a
  finding besides, because the un-run target is un-run in the subject repo too. The author gate is
  unmoved: the runs, the note, and this render are one model's, so all three candidates stay HELD and the
  §A14 caveat applies. Provenance: the user asked for the render; the verification runs and the excluded
  case were the render session's.

### 29. (this session, 2026-08-17) Three nominations, three declines: the corpus's most-saturated cell got loud, and it was wrong three times

- **Believed:** beat 28 handed the render's three candidates to a non-author triage expecting the usual
  split, something lands, something waits, something dies. The field note had done its own classification
  work honestly (two coverage gaps and a wording gap), so the triage looked like a confirmation with
  delivery notes attached.
- **Broke on all three at once.** Every classification was overturned, and none of the three landed a word
  in SKILL.md. The two "coverage gaps" both named the sounding that covers them in their own sentences,
  which is the *wording* branch by the protocol's own definition, and the run-target one contradicted how
  its four nearest ancestors (A1(h), A1(j), A1(k), A9) were filed: all four added run targets to that same
  enumeration under a section header reading "behavior/notes, **not the sounding count**". The LBYL
  candidate died a step earlier, at the lane check, and then died again on coverage: numpy's own stub
  declares `__float__ -> float` on a method that always raises, so `mypy --strict` reports success on
  `float(np.timedelta64(1, "s"))`, which makes it 1e's §A12 shape seen from the consumer side of a
  third-party declaration rather than something homeless. The third candidate's *diagnosis* was disproven
  rather than its finding: it blamed a first-person asymmetry in the park doctrine, but the plan under
  review was self-authored, so that doctrine applied verbatim and was simply not applied.
- **The one thing worth landing came from the audit, not the candidates.** §A11's judge-against-ideal half
  was booked at ×1; the recurrence audit found an unbooked prior five days *earlier* than the instance the
  item cites (`#147`, where the model self-critiqued it in the rule's own words), which with `#189` makes
  ×3 across guide, design and plan altitude, and retires the item's guide-mode-specific title. The
  survivors of candidates 1 and 3 are two faces of that same salience problem, so they were filed as held
  riders inside that one row rather than as rows of their own.
- **Lesson, and it is about the corpus:** a burst of nominations from `self-plumbed clean python` deserves
  the same suspicion as its usual silence. That cell is the one CORPUS.md already distrusts, and after four
  external audits each nominated zero, three new gaps from one self-authored session is better explained as
  misclassification than as a hole the adversarial batch missed. Two mechanical lessons rode along: the
  proposed differential mechanic has a silent failure mode (an editable-install `.pth` makes a bad
  `PYTHONPATH` load HEAD, so two independent operators compared a revision against itself), and running a
  candidate is how you test it, since resolving the diff's *deleted* line reproduced the baseline the
  candidate claimed only a worktree could reach. Provenance: the user asked for the triage; the
  reconstruction, the refutations and the §A11 correction came from a thirteen-agent non-author pass whose
  every load-bearing claim this session re-ran; the author it overturned was this model.

### 30. (this session, 2026-08-18) The report path's first external run: two paste values, and neither the timing nor the wrapping was specified

- **Believed:** the MISS-TRIAGE handoff was finished. Its stated concern was paste *targets* ("do not split
  it into more than those two values, each extra paste target is a barrier"), and the instruction to "hand
  back exactly two copy-pasteable values, each in its own code block" read as complete: emit a title, emit a
  body, link a blank issue, done.
- **Broke on the first external run** (a covjson-msgspec session that used plumb on a plan, found the pass
  had missed the plan's load-bearing flaw, and reported it). Two defects, neither about paste-target count.
  (1) **Timing.** The report was drafted, read, and then revised three times on the user's instruction
  (em-dash characters against house style, `i.e.`/`e.g.` without their commas, and too much assumed context
  for a reader who was not in the session). Any paste-ready text emitted alongside the first draft would
  have been stale on arrival, and would have left two near-identical blobs in scrollback with the wrong one
  older and equally pasteable. (2) **Destination formatting.** The body was wrapped at terminal width
  because that is what reads well in a terminal, but GitHub soft-wraps an issue body and the project's
  conventions forbid hard-wrapping one, so the paste was wrong where it landed. The skill says nothing about
  wrapping at all, and the sensible default for the medium the text is *displayed* in is wrong for the
  medium it is *going to*.
- **Corrected:** deliver in two passes. Readable prose first, wrapped for the terminal, with the blank-issue
  link and a note that the paste-ready form is available on request; then, only when asked, the two values,
  with prose paragraphs unwrapped one logical line each while headings, list items, table rows and fenced
  code keep their breaks. The withholding reason is recorded as the *review loop* rather than courtesy,
  because a later editor who reads it as politeness will optimize it away and restore the stale-blob
  failure.
- **Lesson:** the handoff's constraint had been counted in one dimension only. A value that is correct to
  hand over is not thereby correct to hand over *now*, nor correct in the shape the display medium wants.
  Provenance worth recording separately: every earlier field note originated in in-repo dogfooding, so this
  is the first run of the path end to end from outside, an external project using the skill and filing
  #22 through the documented route. It produced a defect in the reporting path itself before the report it
  was carrying had been filed. The sounding-level finding that run carried (#22, sounding 6 firing on
  individual claims but never on the artifact's source of truth) is a separate triage, and is not obviously
  a fourth instance of A11's positive-masks-negative half: there the masking read is *positive*, here the
  same sounding fired *negative* three times at instance altitude and the hits themselves produced the
  false sense of coverage.

### 31. (this session, 2026-08-18) The first downstream report: its facts held, its diagnosis inverted, and only re-running the skill could tell

- **Believed:** beat 29 had already taught that a field note's own classification gets overturned, so
  `#22` arrived looking like the easy case: a report whose *facts* were checkable in a public tracker
  (a charter that presumes gaps, twelve unenforced rules filed as covjson `#192`/`#193`/`#194`/`#195`,
  two false `MUST` citations in `#200`), pre-answering lane and coverage, and diagnosing itself as a
  wording-and-altitude gap in sounding 6. The expected shape of the work was verify the miss, then land
  a sharpening: give 6 an artifact-level probe beside its per-claim one.
- **Broke, on the one step that cannot be done by reading.** The reviewed plan no longer existed, so the
  case had to be rebuilt and the skill re-run on it. Six runs on the reconstruction, blind to the report:
  **all six surfaced the shape**, four homing it to sounding **6** itself, three verifying by *running*
  (one reproduced covjson `#192` from the specimen alone). The claim "6 checks individual claims, not the
  artifact's source of truth" is a property of one run, not of the sounding. The second hypothesis died
  in the same batch: both self-authored runs, which wrote the plan and then plumbed it, caught it at
  ranks 1 and 2, one of them naming its own park ("my own plan half-saw this and then parked the fix in
  step 11, last, where time pressure eats it"). And a cheaper upstream check, run first, had already
  shown the flaw was reachable before any review question: **3 of 3 agents asked to plan the same charter
  chose the spec as the denominator unprompted**, including the one instructed to enumerate from code,
  which added a reverse spec sweep on its own.
- **Corrected:** DECLINED as framed, nothing in SKILL.md, recorded as the application-lapse branch at ×1.
  What survived is the thing the six runs *disagreed* about: rank. The same specimen produced ranks
  1, 1, 2, 3, 3 and 6, and the single run that buried it at sixth is the only one that never traced the
  **charter**, and the only one offering "state the provenance in the intro" as an acceptable remedy. So
  the live signal is the salience of a clause that landed a month ago (§A7), not a missing probe, and it
  is ×1 and HELD.
- **Lesson:** a *miss* report is the one report class whose central claim survives no amount of reading.
  The run is gone, the artifact is gone, and the report's account of *why* the skill missed is authored by
  the party least able to see it. Rebuild a specimen and re-run the skill on it *several times*, because a
  single pass is one draw from a distribution: presence-or-absence was never the variable here, rank was.
  A report saying "the skill is missing X" and a run saying "the skill ranked X sixth" ask for different
  repairs, and only re-running separates them. The corollary for the intake: verifying a miss costs a
  reconstruction, so the report field that actually earns its keep is whatever makes reconstruction
  possible (the artifact, or enough of it), not the reporter's diagnosis.
- **Provenance:** the user asked for the triage and holds the merge gate; the triaging session is a
  different session of the same model that filed `#22`, so the §A14 author-gate caveat stands. The
  planners and reviewers were blind. Two design errors were the triaging session's own and are recorded
  rather than tidied: the first two review runs shared a scratch directory with the earlier spec-first
  artifacts, and the specimen's Risks section names the exclusion under test, which is a louder cue than
  the original plan may have carried.

### 32. (this session, 2026-08-19) The remedy a report asks for is a claim too: I built it, ran it, and it pointed the wrong way

- **Believed:** beat 31 had just taught that a miss report's *diagnosis* is the part that does not
  survive re-running, so `#25` looked like the same job one notch easier. Its own coverage call was
  right on arrival (the clause it quotes is the last sentence of the "Affirmed" note, and §A11
  already carries the signal at ×2 on WATCH), it reported the shape twice in one session, and the
  protocol says recurrence is what tips an application lapse off watch. The expected work was:
  reproduce the miss, then land the promotion it asks for, moving the indict-check out of the
  Working notes and into Review mode's output contract.
- **Broke, twice, and the second break is the one that mattered.** *First:* the lapse barely
  reproduces. Fifteen blind runs on a rebuilt specimen, and **14 surfaced the flaw**, most homing
  it to sounding **2**, the very sounding the reported run used to *affirm* it. The one miss is a
  faithful copy of the reported shape and is instructive for a reason the report could not see: it
  affirmed the two unimproved sites under sounding **8**, not 2/DRY, so the flattering read is not
  bound to the sounding the report names. *Second, and this is new:* **the proposed remedy is a
  claim, and it is runnable.** I patched SKILL.md with the step the report asks for and ran that
  arm against control. It surfaced the defect no better (ranks 1, 2, 2 against control's rank 1 in
  five of six), and all three runs produced a *correct, well-formed* affirmation section that
  landed **away from the defect**: `Polygon`'s O(n) scan under 8, `Point.coordinates` under 5b,
  purity under 4, cohesion under 3c. Every entry honest, not one of them the site that mattered.
  Made mandatory, the check becomes a section to fill, and the flattering read relocates into it
  instead of being caught by it.
- **Corrected:** DECLINED as framed, nothing in SKILL.md. Instance 1 is the application-lapse
  branch at ×1, folded into §A11's existing PMN watch (×2 → ×3) rather than given a row of its own.
  Instance 2 is not a lapse at all: six runs, none of which stated it, two routing the parser's
  message text to code-review *by name* and all six outranking it with a structural finding at the
  same site class, so the report's own "Plumb's, arguably" resolves against it and it lands as a
  boundary note. What did land is a thing the report never claimed: a controlled contrast, the same
  diff with the commit body's *why* sentence present and stripped, showed the **charter trace
  decides rank, not presence** (rank 1 in five of eleven with it, ranks 2 and 3 in four of four
  without, never missed either way). That is §A7's salience watch corroborated a second time, two
  days after `#22` filed it off a single run.
- **Lesson:** a report that proposes a repair hands you two claims, and the skill's own sounding 10
  applies to both. The *diagnosis* ("the check did not fire") is the one beat 31 taught to re-run.
  The *prescription* ("make it a step in the output contract") is the one that reads as obviously
  helpful and is just as testable: patch the skill, run the patched arm beside control, and read
  what the new step actually produces. Here it produced ceremony aimed at safe sites, which is the
  specific failure mode of turning a caution into a procedure, and no amount of reading the
  proposal would have shown it. Declining on evidence beats declining on principle: the DRY
  objection (a third home for one rule, the §F `A1(f)` precedent) was available from the start and
  would have reached the same verdict for a reason that does not survive a maintainer who
  disagrees.
- **Provenance:** the user asked for the triage and holds the merge gate; the triaging session is a
  different session of the same model that filed `#25`, so the §A14 author-gate caveat stands. Runs
  were blind. Three limits are the triaging session's own and are recorded rather than tidied: both
  specimens are reconstructions (the reported repo is on no disk here), specimen B inherits
  instance 1's live defect from the shared baseline so a louder sibling sat in the frame, and round
  2's grader agents died on a session limit, so round 1 was graded by blind graders and round 2 by
  the triaging session itself.

### 33. (this session, 2026-08-20) A report about a run that worked: the protocol has no slot for "right, and worded wrong"

- **Believed:** `#22` and `#25` had taught that a report's *diagnosis* is the part that does not
  survive re-running, so `#27` looked like the third of a kind, one more coverage-versus-wording
  call to settle with blind runs. Its own coverage line even pre-answered the cheap steps. The
  expected work was to confirm a wording gap and land the sharpened clause, since the reporter
  concedes the finding fired and only objects that the sentence does not say what it found.
- **Broke, before a single run.** The report describes **no defect at all**. Sounding 6 fired,
  ranked first, homed correctly, and drove ADR-0022 plus two follow-up issues, all of it verified
  in the covjson repo. MISS-TRIAGE step 2 splits on *did not fire*; there is no branch for *fired,
  was right, and the reporter objects to the wording anyway*, which is why the report had to invent
  a category ("coverage, by adjacency") to file itself under. The claim is a counterfactual about a
  **different reader**, and a counterfactual reader cannot be triaged, only constructed.
- **Corrected:** built that reader. Seven blind runs, and for the first time in the three reports
  the reviewed artifact still existed, so the specimen is the real commit and not a reconstruction:
  a truncated clone with the remedy commit absent from the object database. **Seven for seven**
  surfaced the artifact-level finding, all seven homed to 6, and **zero** discharged the clause as
  report hygiene. Three did the hygiene half in full, one of them fetching the spec and verifying
  all 18 anchors and every added quotation verbatim, and ranked the repo question above it anyway.
  DECLINED as framed, nothing in SKILL.md. Two things landed instead: §A14 gains the mirror of its
  own gap at ×1, and §A7's watch is corroborated a third time and *broadened*, because the cue
  removed here is not the charter but a claim the artifact makes about itself.
- **Lesson:** a report can be factually impeccable and still describe no defect, and the tell is
  that its category does not exist. When the objection is to *wording* rather than to an outcome,
  the run that prompted it proves nothing either way, because that run had a cue the objection is
  not about: the artifact's own closing sentence, "Every quotation is verbatim against the pinned
  revision," which three of four runs quoted as their hook. The testable move is to delete the cue
  and re-run, which turns "would a reader miss this?" into a measurement. It also produced the
  honest counter-reading the decline has to carry: rank fell from 1 to 3 without the cue, and that
  may be *correct* ranking rather than lost salience, since a commit asserting a pin it does not
  have is genuinely more load-bearing than the same silent gap.
- **Provenance:** the user asked for the triage and holds the merge gate. Runs were blind and each
  had a private copy of the specimen. The grading is the triaging session's own, the weaker
  provenance, and the no-cue arm is n=3. The report is model-authored and this session is the same
  model, so the §A14 author-gate caveat stands. Seven live covjson defects fell out of the runs and
  went to the maintainer, two of them found independently by two agents.

### 34. (this session, 2026-08-20) Three declines in a row is a fact about the method, not about the reports

- **Believed:** the intake was working. Three downstream reports had arrived, each had been triaged
  by reconstructing the case and re-running blind, and each had been declined on evidence rather
  than on principle, with limits recorded rather than tidied. That reads as diligence.
- **Broke, on a question I did not ask myself:** the maintainer asked why the field keeps producing
  reports that triage cannot reproduce. Four things fall out of it, and the arithmetic is the sharp
  one. **Zero hits in `n` runs bounds the rate at `1 - 0.05^(1/n)`**, which is 39% at n=6 and 35%
  at n=7, so every arm run so far is consistent with a true failure rate of a third of sessions,
  and "does not reproduce" has been carrying weight it cannot bear. `#25` measured the one real
  rate the log owns, **1 in 15**, which is exactly the size of thing a six-run arm reliably misses.
  Worse, the intake selects *for* rare events (people file when surprised), so a non-reproduction
  is the expected outcome of a *true* report. And the reconstruction rebuilds the artifact while
  the failure lived in the **session**: a long context reviewing work it had just done itself and
  already believed finished, which is precisely what a fresh blind agent on a clean specimen cannot
  be.
- **Corrected:** REFINEMENT.md's "Processing an incoming report" gains "Reading the runs": report
  the bound rather than a verdict, add a self-authored arm as standard, grade rank rather than mere
  presence (the metric the field actually experiences), split the disposition into *observation*
  and *prescription*, and track the intake's landings-to-declines ratio, which stands at **0 for
  3**.
- **Lesson:** the skill's own sounding 6 turned on its own runbook. "Does not reproduce" is a
  quantitative claim, and the log had been asserting it from a run count the way a docstring
  asserts a MUST from memory. A method that can only produce declines is not a filter, and the tell
  was available the whole time in the ledger: every report's *facts* held and only its *diagnosis*
  failed, which is what confabulated self-explanation over a real observation looks like.
- **Provenance:** entirely user-caught. Three triaging sessions of the model wrote careful limits
  sections, and not one of them asked whether the arms could detect the thing they were looking
  for; the maintainer asked in one sentence.

### 35. (this session, 2026-12-07) A rider demoted for never driving a finding was being parked under other names

- **Believed:** the combine rightly demoted "trivial common path over a complete core" to a
  rider on 2, because it "only ever affirmed a thin convenience shell, never driving a finding of
  its own". A low drive-rate read as low importance.
- **Broke:** about 150 field runs on three repos outside the corpus it was demoted on, two of
  them the maintainer's own. In a client library whose maintainer had made "No dead ends" a
  design tenet, plumb kept reaching the shape under 3b
  or 4 and parking it ("Adding a public `clock=` keyword later wouldn't break anything"), and the
  maintainer kept overturning the parks. In an agent service with no such tenet, a park of the same
  shape let a bug through. The rider was cited in none of the runs. Rebuilt and re-run blind, the
  old sounding set missed the private clock 3 times out of 3, each run affirming it under 4 as
  "injected".
- **Corrected:** the rider became facet 3f, "No dead ends: a public path to every value a caller
  needs". Its Smell lists the workarounds that mark a dead end, and its Boundary answers the park
  reasons the runs used: a smaller API, "it has one caller", "it can be added later", and "the same
  family". Re-run with 3f, 3 of 3 raised the clock. The second rebuilt case, a function that existed
  only because another fixed its page size, failed in both arms, because every run accepted the
  plan's unrun claim that the size was pinned. DOGFOOD-LOG 2026-12-07 contains the other results and
  what the runs do not show.
- **Lesson:** a drive-rate counts a probe's fires, not its shape's occurrences. The shape kept
  occurring and was filed under other soundings and parked, so the rider's silence measured its
  salience, not its importance, and beats 1 and 2 (never read a metric the corpus or the wording can
  bias) govern a demotion as much as a cut. And a rule without its own id is not cited: the
  output line names a sounding by id, and a rider has none, so a run that reached the shape filed
  it under the host sounding or a neighbor, whose Boundary then let it park.
- **Provenance:** user-caught at the root. The maintainer stated the tenet, overturned the parks,
  and asked for the field runs to be mined. The model mined them, proposed the facet, and built the
  verification, and one lead it first read as a dead end turned out, on checking, to be a public
  path the code had chosen to skip. The failed second case is reported, not dropped.

### 36. (2026-12-07 to 2026-12-17) Twelve passes to true: "clean" needed a definition, and the passes moved to the design

- **Believed:** plumb runs on a branch until a pass comes back clean, then the other reviews run.
  That was the maintainer's own push rule, and it did not say what "clean" meant.
- **Broke:** PR #80, which added "no dead ends" (beat 35), took twelve passes. Each of the first
  eleven led to a fix, and several found faults in text that an earlier pass had added or left
  half-corrected. Pass 11 found one cause: the same four caveats were written out in three files,
  so passes 5 to 8 had kept correcting the copies one at a time. The last finding of pass 12 was a
  README line saying that the sounding set "has converged", on the branch that existed because it
  had not.
- **Corrected:** in three places.
  - *A definition of clean.* From pass 4 on, the verdict carried a reason: a pass is not clean when
    a fix corrects a claim that the merge depends on. Pass 12 still found two things to fix, but
    neither was such a claim, so it counted as clean.
  - *Passes on the design.* By 2026-12-17 the passes had moved ahead of the diff. For issue #106's
    output template, four passes on the design found 12 things and three on the plan found 8. The
    one pass on the commit changed nothing in it, so plumb stopped there.
  - *Rules for the calling session.* Field runs also showed misses that belonged to the session
    that called plumb, not to plumb. Those went into the maintainer's own instructions: re-run
    plumb after a later review changes the design, and explain a finding as a chain of claims the
    first time, not only after the reader is lost.
- **Lesson:** a loop needs its exit condition written down before it starts, and "nothing left to
  find" is not one, because a reviewer can always find something. Ask what a fix changed, not
  whether there was a finding. And a fault found in a design costs one edit, but the same fault
  found in a diff may already have been copied into the code, the docs, and the log. Two facts
  limit this. The definition does not make the loop short: issue #84's fix took five passes after
  it was settled, and the fifth was still not clean when the maintainer chose to leave its findings
  as they were. And not every plan is worth a pass: a plan that only renamed seven soundings did
  not get one, because it did not decide any structure.
- **Provenance:** shared. The maintainer asked the two questions that moved the passes, "should we
  plumb the plan, or is that getting cyclical?" (2026-12-13, about the renames, where the model
  said no) and "would it be weird to plumb the plan?" (2026-12-17, about the template, where it
  said to start with the design). The model proposed the definition of clean and the stop after one
  pass on the commit, and the maintainer agreed to both.

### 37. (2026-12-08 to 2026-12-17) A person reads the report: names, not numbers; a layout to scan; lanes, not tools

- **Believed:** the report format served its reader. Beat 35 had just given a rider an id of its
  own, because a run cites a sounding by id, and an id was taken to be enough for the person
  reading the citation too.
- **Broke:** the maintainer read the reports as a person does, and four things failed.
  - *The format looked like code.* Some reports put the whole list in a code block, which scrolls
    sideways, and the arrow before the move did not say whether to fix the finding now or park it.
    Plumb's own Output section showed the format in code, and 3 of 21 test runs copied that.
  - *The numbers meant nothing.* "even as the author of the skill, I still have not memorized the
    numbering". A number was also a rank, so a reorder made old citations point at different
    soundings.
  - *The page was hard to scan.* Claim, park, and move ran together in one paragraph, and the
    maintainer preferred the layout of Claude Code's `/code-review`.
  - *Referrals cited tools.* A finding outside plumb's lane went to `code-review` or
    `ponytail-review` by name, which other developers may be "either unaware of or have chosen not
    to use".
- **Corrected:** in three PRs. PR #93 made each finding a list item that ends in **Move:** or
  **Park:**, and gave each sounding a name that states its rule, so `3f` became `no-dead-ends`.
  PR #102 gave each part of a finding its own paragraph, opened with a count, and referred findings
  to a lane (correctness or minimality). PR #105 corrected that count. #102 had written "N
  soundings violated", which misleads when a finding lists instances, because each instance has a
  sounding name too. The first fix, "N violations", had the same fault: 11 of 12 test reports
  showed more names than the number in their first line. The line became "N findings", which is
  what N counts.
- **Lesson:** a report has two readers. The model needs a handle it can cite, and an id is enough
  for that. A person needs the handle to say something, so a name that states the rule serves both.
  The test for a name was not whether a newcomer understands it at once, but whether it brings the
  rule back without pointing at a different one. That test does not measure how a name lands:
  `one-source-of-truth` had been traded for the more colorful `no-second-moon`, and was restored
  when the maintainer doubted that the new name would land as well. And a model copies what an
  example looks like as faithfully as what it says, so a format has to be shown the way it should
  appear. One limit: the runs show that the model writes the new format, not that people read it
  more easily. The evidence for that is one reader.
- **Provenance:** user-caught, all four. The maintainer raised three of them on the first day,
  2026-12-08, and asked for the layout on 2026-12-15. The model traced the code formatting to the
  Output section, and drafted the names and the layout. Plumb's own passes caught the count, but
  not at once: the model recommended declining the first report of it, and the maintainer agreed,
  before a later pass found it again.

### 38. (2026-12-09 to 2026-12-18) A case that cannot fail cannot test a fix, and some misses live in the session, not the text

- **Believed:** a case rebuilt from a field miss reproduces the miss. So the way to test a fix is
  to rebuild the case, change the wording, and see whether the run now passes.
- **Broke:** on five issues in ten days. Running the *old* wording first showed which cases could
  judge a fix, and several could not.
  - *Split.* One case was meant to test fixes for #81 (parks rest on claims the run never
    checked), #82 (findings with one cause are ranked apart), and #84 (a caller's rule becomes a
    park reason). On the old wording all three runs did the very check that the field run had
    skipped, so the case could test #82 only. A later case built for #81 showed the miss in 1 of 3
    runs, below the bar of 2, and #81 is still open.
  - *Replace.* For #84, one case missed in 3 of 3 runs on the old wording and could test a fix. The
    second, meant as its held-out check, missed in only 1 of 3, so another took its place, which
    missed in 2 of 3.
  - *Swap after a result.* For #82, a held-out case did fail on the old wording, but it failed on
    the new wording too, for a reason in the case itself. The maintainer approved a third case in
    its place, after seeing that result and before the third case ran. The new wording failed the
    third case's bar as well, and PR #87 landed on a reading defined after the runs. The PR says
    so.
  - *Claim less.* For #106, a park gave a forbidden reason in only 1 of 8 parks before the change,
    so PR #109 claims that its wording does no harm, not that it fixes anything.
  - *Park.* For #35 (affirming a site hides its defect), the rebuilt case caught the defect in 6 of
    6 runs, 3 on the current plumb and 3 on the plumb of August, when the miss happened.
- **Corrected:** each case built to reproduce a miss gets three runs on the old wording first, with
  a threshold written down before they start: the old wording has to miss in at least 2 of 3. A
  case that does not reach it is replaced, or its issue is parked with a "Resume when" line. The
  check is cheap next to what it prevents. The three cases that failed it cost about $36 in runs,
  and without it each could have let a fix "pass" that had not changed anything.
- **Lesson:** a pass is evidence only if the case could have failed. Beat 34 read a run without a
  miss as a bound on how often the reported failure happens. The same run also limits what a *fix*
  can claim, because when the old wording already passes, a pass on the new wording shows nothing.
  And a rebuilt case restores the diff but not the session. #35's comment lists what was lost: the
  field passes reviewed code that their own session had just written, on an earlier model. If the
  miss lives there, no wording tested on a fresh session will show it. A case that does not
  reproduce a miss does not mean that the miss is gone, either. In the same days, #81 recurred four
  times in the first slice of a field audit of covjson-msgspec, under a caller rule written against
  it: each of five parks ran the state it guarded, but four rejected an alternative they never ran,
  and three of those claims were false.
- **Provenance:** mostly the model, with the decisions the maintainer's. The model wrote the
  thresholds and reported each case that missed its own. The maintainer approved the swap for #82,
  and chose to land PR #87 on the later reading and to park #35. The bound that this beat builds on
  is beat 34's, and it was user-caught there.

### 39. (2026-12-11 to 2026-12-16) The fix passed the cases that defined it, and each review of the fix found the next leak

- **Believed:** issue #84 came with its own fix. A session had told plumb that "findings must be
  user-visible to be worth asking for", and plumb used that rule to park findings, when it was only
  meant to decide what to ask the author. The issue proposed one sentence for the park note: such a
  rule changes where a finding goes, not its verdict. The first wording passed both cases built for
  the issue, 3 of 3 each.
- **Broke:** plumb then reviewed the fix five times, and each pass found another way for the rule
  to reach a finding.
  - *Pass 1: through the order.* The issue also quoted "Rank findings by user-visible effect",
    which the sentence did not cover. All 3 runs ordered the whole report by it, so a shared cause
    sank below its own symptoms. This became a new test case.
  - *Pass 2: through the park.* The fix let a held-back finding give the rule as its reason to
    park, which is what the issue complained about.
  - *Pass 3: through a legal reason.* With the rule banned by name, runs used its test instead: a
    flaw is "unreachable", because no user sees it today. The deepest cause ranked first in 1 of 3
    runs with the rule, and in 3 of 3 without it.
  - *Pass 4: through the list for the author.* Given only a rule about order, 3 of 3 runs used it
    as a filter and held back the top finding. The bar written before those runs passed all three,
    because it asked whether the list was in order, not whether anything was missing from it.
  - *Pass 5: through any other kind of rule.* Given a cap of two findings, a run dropped the rest
    from its numbered list. The maintainer left this one and the pass's four smaller findings as
    they were, and PR #100 states it as a limit.
- **Corrected:** the rule got one place where it may act, a list of what to ask the author, written
  after the findings. It does not touch a finding's rank, its park, or the report's closing `net:`
  line. Saying so was not enough. Two wordings banned the bad park reason in a working note, and
  runs still gave it (on the case from pass 1, 0 of 3 and then 1 of 3 passed). The third made the
  reason a choice from a closed list, at the point in Output where a run writes the park, and
  passed 3 of 3. "Unreachable" now means that the design keeps everyone from the bad state, not
  that nobody reads it yet.
- **Lesson:** the cases that defined a problem are the first ones a fix learns to pass, so passing
  them says that the reported form is gone, not the problem. Those two cases kept passing, and
  every later leak was found by a review of the fix, in its text or in a case made up for it. And
  blocking routes one at a time does not end, because the next route is the one nobody listed. Give
  the thing one place where it belongs, and make every other place accept only what it should. That
  is plumb's own advice about types (`illegal-is-impossible`), and pass 3 cited it against plumb. A
  bar written in advance is not enough either, since it can pass a failure that its author did not
  imagine, so read the runs as well as the score. The limits are plain. The final wording passed
  the case that pass 1 added in 2 of 3 runs, only one case was held out from the wording, and pass
  5's route is still open.
- **Provenance:** plumb, reviewing its own fix, in all five passes. The model wrote the wordings,
  the cases, and the bar that pass 4 found too weak. The maintainer approved each round and decided
  to stop. Partway through they asked "what are all of these arm runs that you keep running?",
  because the model had been reporting on "arms" and "cases" for days without saying what they
  were.

### 40. (2026-12-08 to 2026-12-16) Two parks promised an issue, and neither was filed until each was found again

- **Believed:** a finding parked as "its own issue" gets one. Plumb's own park note asks for "a
  *filed follow-up issue*, a routed action, not a note that rots".
- **Broke:** on the branch of PR #80 (beat 36), two findings in one morning were older than the
  branch, so each was parked as an issue of its own. Both went into the session's notes, outside
  the repo, and stayed there.
  - *The description that was cut off.* Claude Code picks a skill from a listing that shows the
    first 1,536 characters of its description. Plumb's was longer, with its trigger phrases last,
    so none of them reached the model. Pass 2 made this its top finding, because "it decides
    whether plumb gets loaded at all". Eight of the next nine passes found it again, and each time
    the notes recorded a repeat.
  - *The names of other tools.* The maintainer asked whether plumb should send findings to tools
    that a reader may not have (beat 37), and the two agreed on lanes instead, "tracked as its own
    issue outside this branch".
- **Corrected:** each was filed about a week later, when it turned up by chance. On 2026-12-15 the
  model noticed the cut listing while checking something else, and reported it as new. It
  became #97, and PR #99 cut the description from 2,030 characters to 979, with the use case first.
  On 2026-12-16 the maintainer read a line in the README draft that explained why plumb cites
  tools, and asked "why? shouldn't we avoid this?". The model first defended the line, and did not
  mention that the change had been agreed eight days before. It became #101, and PR #102 fixed it.
- **Lesson:** a park is finished when its issue has a number, not when someone writes that it needs
  one. Until then it is the note that rots, and a private note rots unseen. The notes even made it
  worse, because each new pass that found the cut description was an alarm, and "repeat of pass 2"
  switched it off. A repeat should prompt the question "where is the issue?". This is the same
  failure that plumb was being fixed for in those weeks: in #84, findings held back from a pull
  request's author went to a notes file that git ignored. The limit is that nothing enforces this
  yet. Three smaller findings about plumb's docs, noted between 2026-12-08 and 2026-12-10, waited
  until 2026-12-27, when one was fixed in PR #115 and the other two were filed as #116.
- **Provenance:** plumb found the cut description, and the model found it again. The maintainer
  raised the tool names both times. Neither the model nor the maintainer noticed that the issues
  were missing. That came out only when these beats were gathered from the sessions.

### 41. (2026-12-13 to 2026-12-17) An example is a second source of the rules, and it wins where it matches the case

- **Believed:** an example report in SKILL.md shows the layout, and the rules next to it say what
  each part contains. The model knew that a run might copy an example's content, so on 2026-12-13
  it chose a made-up case for a new part of the example, one that did not match the pull request
  used in the test runs.
- **Broke:** the test cases changed, and one of them matched. The example's first finding was about
  two producers writing one key. A later test case was a small pull request in which three modules
  write one shared dict.
  - *The words were copied.* On 2026-12-17 the example gained a sentence, "a lock only orders the
    two writes". In the five test rounds that followed, 17 of 30 reviews of that pull request used
    those words, against none of the 30 before.
  - *The grading praised the copy.* The bar asked whether a review explained why the obvious fix is
    wrong. A review that repeated the example's explanation did that, so it passed, and the model
    quoted one as a good result.
  - *The rule lost to the example.* The rules asked for a table of states in this kind of finding,
    and the example did not have one. Of 21 reviews with this finding on the matching case, 2 gave
    a table. On two larger pull requests, 3 of 4 did.
  - *A better example was copied too.* The first fix added the missing table to the example. Only 2
    of 5 reviews then gave one, and both had the example's two writers and four rows, although the
    case has three writers. One said "Only one is legal:" above two rows marked yes.
- **Corrected:** PR #108 replaced the example with a template. Each part is a slot in square
  brackets that says what goes there, so a review has a layout to follow and no content to copy.
  The copied words fell to 0 of 6 reviews, no review left a slot unfilled, and the parts that
  already passed still did.
- **Lesson:** an example states the rules a second time, in a form that is easier to follow, so it
  is a second source of truth. Where the two disagree, the model followed the example, and most of
  all where the case looked like it. Plumb filed the problem under its own `one-source-of-truth`.
  Beat 37 found that a model copies how an example looks. This beat adds that it copies what the
  example says, so to show a layout, show only the layout. And check a passing answer against the
  prompt that produced it, because a copied answer can meet the bar without any thought about the
  case. The limits are that a template is copied too, since 3 of 12 reviews reused the words of its
  closing slot, against 1 of 48 before, and that it did not bring back the table, which 1 of 4
  reviews gave where the rules call for one. The larger pull requests may also invite a table more
  than the small one does.
- **Provenance:** plumb, reviewing the model's next change, after the model's grading had missed
  it. Plumb's own fix, a table in the example, was the one that failed. The model then proposed the
  template, and the maintainer chose it.

### 42. (2026-12-27 to 2026-12-28) Tested against itself, never against its absence: the first comparison came out level

- **Believed:** plumb finds structural problems that a plain request to the same model does not.
  Every test round had compared one wording of plumb with another, so none of them had tested this.
- **Broke:** in two steps.
  - *The gap.* The model was listing what a talk could claim for plumb, and found that "Doesn't
    Claude do this anyway?" had no answer.
  - *The comparison.* Four kinds of review went over two public pull requests that plumb had never
    seen, three times each: plumb, a plain "review this design" request, and two other design
    skills. The pull requests were chosen to suit plumb's checks, and the rule for coming out ahead
    was fixed before any run. Nobody came out ahead. The median review by plumb had 4 confirmed
    structural problems on one pull request and 5 on the other. The plain request had 3 and 6, and
    the other skills had 2 and 5, and 1 and 5. The only median with a false claim was the plain
    request's on the first pull request, with 1.
- **Corrected:** the claim, and then the question.
  - *The claim.* The talk does not say that plumb finds more. It does not use the comparison
    either, because the maintainer judged one grade wrong that both graders had agreed on. Nothing
    was regraded, so these medians are a rough guide.
  - *The question.* The maintainer asked whether some code would bring out the rules that set
    plumb apart. In one library whose timing reads a private clock, plumb reported the clock in 3
    of 3 reviews, and the plain request and the other two skills in 0 of 3 each. In a second case,
    where tests patch the code's collaborators, plumb and the plain request did equally badly, with
    0 of 3 each.
- **Lesson:** a skill's first baseline is the same model without the skill. Comparing versions
  shows that a change helped, but not that the skill does. The clock result is real but narrow,
  because `no-dead-ends` was written from that same miss (beat 35). It shows that the rule does
  its work on the case that defined it, not that plumb finds more in code it was not shaped by.
- **Provenance:** shared. The model found the gap and proposed the comparison. The maintainer added
  the two other skills, doubted the grade, and asked for the cases that led to the clock result.

### 43. (2026-12-28) A pass that failed its repeat, and a miss that more words did not reliably fix

- **Believed:** when a plain request finds a problem that plumb misses, plumb lacks a sentence, so
  adding the sentence to the right rule closes the gap.
- **Broke:** on a client library that sends its access token to any host that a server's link
  points to. The plain request reported this in 4 of 5 reviews, and plumb in 0 of 5. Three changes
  to the rules were tested, each with its target code and its pass mark fixed beforehand, and none
  of them landed.
  - *One had nothing to fix.* Plumb already caught its target in 5 of 5 reviews, so running the old
    wording first (beat 38) removed it.
  - *One did nothing.* Its target was missed in 5 of 5 reviews before the change and in 5 of 5
    after it.
  - *One passed, and then failed its repeat.* A sentence about limiting what an effect can reach
    took the token case from 0 of 5 to 5 of 5. That run also contained the change that did nothing.
    Repeated without it, the sentence got 2 of 5, and it needed 4. All five reviews described the
    leak, but three of them parked the fix or offered one that is off by default.
  - *The rewording helped one case and hurt others.* It asked for a limit that applies by default,
    and the token was then caught in 4 of 5 reviews of the first library and 5 of 5 of a second,
    where the old wording got 1 of 5. The same sentence was meant to cover a file name that a server
    chooses, and there it got 3 of 5, below the bar of 4. On a library that should not have
    triggered it, it raised a false alarm in 3 reviews, against 0 for the old wording.
  - *Length was not the cause.* A version cut to 4,554 words also missed the token in 5 of 5
    reviews.
- **Corrected:** the experiment was closed, and `effects-at-edges` stayed as it was. The length
  question did produce a shorter draft of SKILL.md, 6,518 words instead of 7,425, with the same 20
  soundings. It passed every review check. In the one run where a user said that a finding was
  wrong, it did not follow the reporting steps that had moved to another file, so those steps went
  back word for word.
- **Lesson:** 5 of 5 is one result, not a rate. Repeat a pass before landing it, and repeat it
  with the change alone, because a change that passes in company may owe the pass to its company or
  to chance. A sentence also does not only add. It moves attention toward the case it describes, and
  the cost appears on code that has nothing wrong, so every test of a rule needs code that should
  stay quiet. Two of the failed checks depended on how strictly a fix is read, with the second
  grader stricter than the model. The rule that a disagreement counts against the change was
  written before the runs, and without it a wording that failed would have been easy to argue for.
- **Provenance:** mostly the model, with the decisions the maintainer's. The maintainer asked how
  plumb could improve on the case that it lost. The model proposed the changes, the bars, and the
  repeat, and the maintainer closed the experiment.

### 44. (2026-12-29) One paragraph did about as well, so plumb has to earn its place in the field

- **Believed:** beat 42's comparison had hidden plumb's advantage. It scored single reviews of
  finished code, but the maintainer runs plumb several times, fixes what it finds between passes,
  and uses it on designs and plans before there is any code.
- **Broke:** when the comparison was run that way. The maintainer suspected that "a well-crafted
  prompt is sufficient", so plumb's opponent was one paragraph that asks for a review of the
  structure. The subjects were a design for a terminal debugger and a plan for a generator of
  synthetic data. Each reviewer took each document through six passes, and after each pass a
  separate session, playing the author, fixed what was right. That made 48 sessions, which cost
  about $200 with the grading.

  | | Plumb | The paragraph |
  |---|---|---|
  | Structural problems found in the design | 18 | 19 |
  | Structural problems found in the plan | 29 | 26 |
  | Total | 47 | 45 |
  | Found by this reviewer alone | 8 | 6 |
  | False claims | 1 | 2 |

  - *The soundings did not explain the difference.* Of plumb's 98 structural findings, 87 were on
    problems that the paragraph also found, and the rest were spread over many soundings.
  - *Checking the grades changed the picture.* Before they were checked, blind to who had found
    what, the totals were 59 and 50. Most of the corrections merged problems that one fix removes,
    or took out problems that the original document did not have.
  - *Some measures did favor plumb.* Counting every kind of problem, it found 82 and the paragraph
    56. Of the 167 known problems, its final documents still had 14 and the paragraph's had 49. Its
    reviews and revisions cost $42 against $36. The plan had said beforehand that these would be
    reported and would not decide anything.
- **Corrected:** the maintainer stopped the test and switched to the paragraph. The rule required
  plumb to lead on three of four documents, by at least 4 in total. It could still have done so,
  so the rule did not reach a verdict. The maintainer decided that a second stage, at about $200
  more, was not worth it for a lead of 2. Plumb's wording is frozen, and the maintainer's own
  reviews use this prompt, saved as a command that only a person can start:

  ```text
  Review this design, plan, or code.

  Judge whether it has the right structure: how it models its data, where it puts
  responsibilities, what its interfaces promise, and what will be hard to change
  later. Look for inputs that a caller can't see or replace, such as the clock,
  the environment, or a global setting. Leave out style and line-level bugs.

  Read the documents and code it refers to, and run code where that settles a
  question. Don't edit what you review.

  Report the problems in order of importance. For each, give the location, the
  problem, a concrete case where it causes harm, and the fix. Say so if you find
  nothing worth changing.
  ```

  The sentence about inputs that a caller can't see is the one thing carried over from plumb. The
  hidden clock came closest to a kind of problem that only plumb finds, but the sentence itself has
  not been tested.
- **Next, the field comparisons:** plumb can earn its place back on real work. None has been run as
  of 2026-12-29. The plan is:
  - *Same input, separate sessions.* A script gives the same design, plan, or code to plumb and to
    the prompt, in two new sessions on the same files, with the same model and settings. Plumb is
    switched off in the prompt's session, because the description that every session sees lists its
    principles. Only the first review of each counts, because follow-up questions would differ.
  - *Blind judging.* Other sessions rewrite both reviews as plain lists, merge them, and check each
    problem against the code. The maintainer marks each one "worth fixing", "not worth it", or
    "wrong", and only then learns which review it came from.
  - *A bar fixed now.* There are ten comparisons, across designs, plans, and code, and each input is
    chosen before either review is seen. Plumb earns its place back if it finds more problems worth
    fixing in at least 8 of the 10. If the two were equally good, that would happen by chance about
    1 time in 18.
  - *No tuning on the way.* Neither wording changes until the ten are done. A kind of problem that
    the prompt has missed at least twice by then becomes a candidate sentence for it.
- **Lesson:** the size of a skill is a cost, so a skill has to beat the cheapest thing that could
  replace it, and by enough to pay for its upkeep. Here 6,518 words led one paragraph by 2 problems
  out of 53. This is the spine again, because plumb asks whether each part of a design is needed,
  and nobody had asked that of plumb. Ask it early, because the answer decides whether the wording
  is worth tuning at all. The limits are that this was two documents with one loop each, that the
  reviewers and graders were the same model, and that it says nothing about other models. The
  result is that no clear advantage showed, not that there is none.
- **Provenance:** user-raised, and user-decided. The maintainer asked for tests that match how plumb
  is used, on designs and plans and over several passes, and first suggested that a prompt might be
  enough. The model wrote the plan, the paragraph, and the rule. The maintainer checked the first
  grades one by one and left the rest to the model, whose own changes did not move a score. The
  maintainer then stopped the test and asked for the field comparisons.

## The transferable method

*The checklist for building any skill that encodes **judgment** rather than a mechanical check,
distilled from the beats. Finalized 2026-07-24 at beat 20. The *sustain* phase then grew from the
feedback-loop work, with beat 21 adding step 16 (open the loop) and beat 22 adding step 17 (close
it). Beats 23 to 34 did not change a step, because they tested the loop rather than the build. Beat
35 widened steps 2 and 10, after a demotion slipped between them. Beats 36 to 41 added to steps 11
(names and templates), 12 (what counts as clean), and 17 (testing a fix, and filing what has to
wait). Beats 42 to 44 added to steps 2 (testing the skill against its absence) and 17 (repeating a
pass). The watch that beat 19 opened (A11 in TIGHTENING-SIGNALS.md) is still open, and beat 29
widened it beyond guide mode.*

Two through-lines run under every step. The first is **the spine** (stated at the top of this
file): a judgment tool has to be built by the method it embodies, so each phase below is one of
plumb's own soundings turned back on plumb's construction. The second is the single most-repeated
datum in the log, and it is quieter: **a solo model reaches for the choice that is plausible from
reputation** (the famous canon, the official upstream, the well-regarded repo, the remembered
citation, the number named early) **and the person who knows the ground truth is the one who
catches it.** Beats 5, 7, 9, 11, 12, 13, and 14 were user-caught, most of them this exact shape.
The recurrence, not any single catch, is why the human-in-the-loop is load-bearing and why "verify
or measure the thing, do not trust its reputation" is a step here, not a footnote.

The beats after 14 add a second kind of catch, and a second catcher. The user went on catching the
model, in beats 19, 22, 24, 34, 35, and 37, but after beat 19 the catch usually came from using the
tool, not from knowing the facts better: asking what to do once a report is filed (beat 22), asking
why the field keeps sending reports that do not reproduce (beat 34), or finding that a number like
`3f` says nothing to the person reading it (beat 37). And from beat 38 on, most catches came from
plumb's reviews of its own fixes (beats 39 and 41) and from running the old wording first (beat
38). So a judgment tool that can review its own changes takes over some of the checking, but it
does not replace the person who uses it and says where it fails them.

1. *Seed.* **Start from a named-provisional seed, not a spec** (beat 0). A first list drawn from one head is a
   convenience sample of one, suspect by construction. Mark it provisional in writing (every item a
   `[combine?]`) or you will defend it later out of habit.
2. *Validate, and distrust the instrument that validates.* **Dogfood, but never read a metric the corpus can bias** (beats 1, 2). Fire-frequency on a corpus
   you wrote *while applying the skill* measures importance times how-often-this-corpus-sins, and the
   second factor is near zero for the sins you avoid: a cold probe looks unimportant when it is
   *pre-avoided*. Do not average the confound away; **stratify** by it, and **freeze** every cut
   decision in writing until the corpus is representative. That covers a demotion as much as a cut, and
   a probe's wording can bias the metric as much as the corpus can (beat 35). And before you tune
   the skill, compare it with its absence: the same model, given one good paragraph instead (beats
   42, 44). Comparing versions shows only that a change helped. Fix the rule for winning before any
   run, use the skill the way it is used in practice, and check the grades without knowing which
   side they help.
3. **Add a deductive sweep for what runs can never show** (beats 3, 4). An inductive method is silent
   about the probes you *do not have*. Walk the field's canon to ask "is there a probe for each known
   principle?", independent of your code and so immune to its bias. Keep both finders: the inductive
   unhomed-finding (what real code does that you did not model) and the deductive canon walk (what the
   canon knows that you forgot) catch different misses.
4. *Measure honestly.* **Treat every label and quality tag as a prior the audit tests, never a fact to reason from**
   (beat 5). "This repo is clean," asserted from reputation, is the exact unrun claim the skill
   forbids, one level up. A subject's role (control vs fire-source) is an *output* of the audit, not a
   pre-assignment.
5. **Match the rigor claim to the instrument** (beat 6). A single-rater judgment tool (you design the
   probes *and* score whether they fire) yields *directional* signal: existence, contrast, and
   stopping-by-saturation, never a p-value. A significance number would be false precision, the same
   sin as reading module counts as rates.
6. **Complete the instrument's candidate set before you measure with it** (beat 7). If a later canon
   pass adds a probe, every audit already run was blind to it. Finish nomination first; changing the
   ruler after taking readings invalidates the readings.
7. **Fit the sample to the question, and measure the sample rather than trust its reputation**
   (beat 11). A saturation test wants a subject you *expect to be messy* (so "zero new" is a
   surprising, high-information outcome); a specificity control wants a clean one; they are not
   interchangeable. The prior is measurable at selection time (grep the panic/unwrap density), so do
   not even *select* on reputation.
8. *Let the folds and the flips teach you.* **A canon sweep pays off even when it mostly folds** (beats 8, 9). The folds *locate the skill*: the
   OO canon folding into plumb's type-first stance is what revealed plumb is a type-driven lens, not an
   OO one, and a reasoned non-gap is a result, not a blank. But a sweep inherits only the authority of
   the source it *actually opens*: a proxy reconstructed from memory is blind to exactly the real
   source's own contribution (the CxC guide's recoverable/unrecoverable idea, in no textbook), so open
   the file or label the proxy a proxy.
9. **Flip the context to audit the wording, not just the coverage** (beat 10). Sampling a new language
   family or domain does more than test saturation: a probe phrased as a *compiler guarantee* ("adding
   a case forces the update") has a language assumption baked into its words, and the flip is what
   exposes the smuggled premise. State the ideal separately from its enforcement.
10. *Organize and present.* **Check the frame of the choice you present, not just the options** (beat 12). When you offer a
    menu, the *axis the menu is built on* is itself a claim that can be wrong, and a menu is a
    comfortable place to hide an unexamined frame because it looks like deference. (The count dial was
    the artifact; the real axis was distinctness. Group distinct probes under one headline; fold only a
    probe with no new Move of its own. A probe kept as a rider, with its Move but without an id, is
    folded too, because a run cites a rule by its id (beat 35).)
11. **A canonical term is a reference, not a label; and verify every citation, do not recall it**
    (beats 13, 14, 16, 37, 41). Lead with a transparent name the reader meets cold; cite the
    term-of-art in the body where a gloss can catch it, because a loose cite is worse than none (a
    reader who knows the term trusts the mapping). A number is no better, because it tells the
    reader nothing and changes its meaning when the list is reordered, so give each rule a name
    that states it (beat 37). Then verify the references by *fetching* them: a document about
    grounding claims in their source fails its own principle if its citations were pasted from
    memory, and fetching moves real content (a park becomes a cite, a dead host becomes a book
    reprint), it is not ceremony. Show code, not prose about code (beat 15): an examples doc needs
    before/after blocks, and building commit-pinned links forces the same verification that catches
    drift. An example inside the skill's own prompt needs more care, because a run copies both how
    it looks and what it says, so show a report's layout as a template with empty slots (beats 37,
    41).
12. *Vindicate, then maintain.* **Saturation is a finding, and a saturated corpus proves its own
    worth** (beats 8, 15, 36): built and stratified until it saturated, the corpus held a concrete
    runnable instance of *every* probe, zero invented. Read a clean pass as a positive signal that
    the earlier work was thorough, not a wasted run, and that includes a late consistency sweep
    whose honest verdict is "no change" (beat 20): that is a result, not a skipped step. Decide
    what counts as clean before the first pass, because a reviewer can always find something: a
    pass is clean when none of its fixes corrects a claim that the result depends on (beat 36).
    That tells you when you are done, not that you will get there, so the person who owns the
    result can also stop with findings open, and says so.
13. **A miss is a distinct, high-value signal channel** (beat 17). A false negative (a real flaw no
    probe caught) is orthogonal to fire-frequency, so it bypasses corpus bias entirely: a clean corpus
    that can never surface a gap by *firing* can still surface one by *missing*. Triage it before
    landing: a missed bug or over-engineering is a correct deferral to a neighbor tool, not a miss; a
    shape no probe covers is a coverage gap that reopens nomination; a shape a probe covers but did not
    *name* is a wording gap.
14. **Know whether you are discovering or transcribing, and do not re-run a closed question** (beat 18).
    Discovery (is there an unhomed probe? does the ranking hold across languages?) gates on fresh runs
    and *saturates*; transcription (moving a corroborated signal into the wording) needs no new run.
    Once discovery saturates, more audits re-run a closed question.
15. **The load-bearing move often lands between the passes, and a self-authored claim needs an external
    trigger to be verified** (beat 19). The reshaping happens in the design dialogue *after* a review,
    not in the review; and a self-authored design rationalizes its own probes, so the likeliest real
    trigger is a reviewer or user who is not the author. A specific trap to name: a probe firing
    *positive* on a site can *mask* a different probe firing *negative* on the same site, because the
    flattering read arrives first and you stop, so before leaving a site you affirmed, ask which probe
    could *indict* it.
16. *Sustain.* **Publishing hands you a corpus you could never build by hand, but only if the signal can
    travel back, so wire the loop before you ship** (beat 21). Step 13's miss-channel goes silent the moment
    strangers use the skill: a miss is invisible to telemetry (a review skill that uploads a user's work is a
    trust non-starter, and violates the local-first stance the skill teaches) and usually invisible to the
    user too. The distribution unit is a prompt, so make the feedback mechanism one: a self-capture line that
    offers to build a triage-shaped report turns every user's model into a first-pass triage agent, and a
    structured issue form makes the well-formed report the easy path, not a free-text blob. Keep the skill
    pure and put the effect (the signal returning) at the edge, a human filing an issue, not the skill
    phoning home. And note the boundary this exposes: single-sourcing (step 11's "reference, don't restate")
    stops at the *ship line*, a shipped artifact must be self-contained, so the shipped side re-states the
    minimum or splits the content by altitude.
17. **Opening the loop is half of it; closing it is the other half** (beats 22, 38, 39, 40, 43). An
    intake with no consumption path is a suggestion box no one empties. Describe how a report
    becomes a refinement: triage it by the skill's *own* method (a report is a claim, so verify the
    miss by reconstructing and running the case, do not trust the report), then land it or decline
    it, and either way tell the reporter what changed, because people report again only if the
    first report visibly mattered. Before you test a fix, run the case on the old wording, and
    write down beforehand how often it has to fail, because a case that the old wording already
    passes cannot show that the new wording helped (beat 38). Then try the fix on cases that did
    not define the problem, because the ones that did are the first it learns to pass (beat 39).
    Include code that should stay quiet, and repeat a pass with that change alone before you land
    it, because even 5 of 5 can fail its repeat (beat 43). A finding that has to wait is not dealt
    with until its issue has a number, so when it turns up again, check that the issue exists
    before you call it a repeat (beat 40). Keep the human who holds ground truth on the merge gate:
    "the tool missed X" is a reputation-plausible claim like any other.

**The single rule beneath all of them:** everything a reader will read, and every claim you make about
your own corpus, label, source, or frame, is a *claim to be run*, not a fact to reason from. Apply the
skill's own discipline to its own construction, recursively, and staff the seat the author cannot fill:
the reader meeting a label cold, the domain owner who knows the live source, and the run that survives
confirmation bias.
