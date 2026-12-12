# Plumb soundings

A sounding is one principle plumb checks a design against. Every finding plumb
reports starts with the short name of the sounding it found broken.

*Copied from [SKILL.md](SKILL.md), which wins where the two differ. The table
gives the names in the order of SKILL.md's headings, each "What it asks" cell
is the opening sentence of the linked section, and the example under "Reading
a finding" is the example in SKILL.md's Output section, so a commit that
changes any of these in SKILL.md copies the change here too.*

| Name | What it asks | Sources | Was |
| --- | --- | --- | --- |
| **[correct-by-construction](SKILL.md#correct-by-construction)** | Push correctness into the types themselves, so the static type checker rejects bad states before the code runs, instead of tests chasing them at runtime. | [sources](REFERENCES.md#correct-by-construction) | 1 |
| [illegal-is-impossible](SKILL.md#illegal-is-impossible) | Shape the type so a bad value can't be built in the first place: invariants hold by construction, not by remembering to check them. | [sources](REFERENCES.md#correct-by-construction) | 1a |
| [not-stringly-typed](SKILL.md#not-stringly-typed) | Give a closed-set or structured value its own named type instead of a general-purpose primitive (a plain string, number, or positional tuple), so misuse is a type error and the meaning is legible. | [sources](REFERENCES.md#correct-by-construction) | 1b |
| [outcomes-are-values](SKILL.md#outcomes-are-values) | Return each meaningful outcome as its own typed case with its payload, so no caller can ignore a case and nothing is lost to a bare null or boolean. | [sources](REFERENCES.md#correct-by-construction) | 1c |
| [no-case-left-behind](SKILL.md#no-case-left-behind) | Handle every variant, and make adding a new one a type error until it's handled too, so the unforeseen case can't slip through a silent default. | [sources](REFERENCES.md#correct-by-construction) | 1d |
| [dont-hoodwink-the-checker](SKILL.md#dont-hoodwink-the-checker) | Keep the declared types honest, with no catch-all "any" or unchecked cast to launder past them, so the static type checker sees the real shape and can enforce the rest. | [sources](REFERENCES.md#correct-by-construction) | 1e |
| [one-source-of-truth](SKILL.md#one-source-of-truth) | Keep each piece of knowledge in one authoritative home and derive the rest, so nothing drifts out of sync and a change lands in exactly one place. | [sources](REFERENCES.md#one-source-of-truth) | 2 |
| **[good-fences](SKILL.md#good-fences)** | Carve the system so each part has one job and connects through narrow, honest interfaces that still reach every value a caller needs, so you can change one part without breaking the others or locking a caller out. | [sources](REFERENCES.md#good-fences) | 3 |
| [imports-flow-downhill](SKILL.md#imports-flow-downhill) | Let dependencies flow one direction through public surfaces only, so a change in one module doesn't ripple through the rest. | [sources](REFERENCES.md#good-fences) | 3a |
| [hide-the-how](SKILL.md#hide-the-how) | Let callers depend on what a thing *means*, not how it's stored, so you can change the representation without breaking them. | [sources](REFERENCES.md#good-fences) | 3b |
| [one-job](SKILL.md#one-job) | Give each unit a single job you can name without an "and," so it's easy to find, understand, and change. | [sources](REFERENCES.md#good-fences) | 3c |
| [functions-follow-fields](SKILL.md#functions-follow-fields) | Put a behavior where the data it leans on lives, so logic doesn't reach across a boundary to reassemble what the owner should compute itself. | [sources](REFERENCES.md#good-fences) | 3d |
| [have-it-or-eat-it](SKILL.md#have-it-or-eat-it) | Let a method either return a value (a query, with no observable mutation) or cause a change (a command), never both, so a query is safe to call and a command's effect is visible at the call site. | [sources](REFERENCES.md#good-fences) | 3e |
| [no-dead-ends](SKILL.md#no-dead-ends) | Make the common case short, and leave a public path to every other value a caller needs, so that no caller has to reach for a private name, a patch, or a copy of the internals. | [sources](REFERENCES.md#good-fences) | 3f |
| [effects-at-edges](SKILL.md#effects-at-edges) | Keep decisions in a pure core and inject I/O, the clock, and randomness through seams at the rim, so a test supplies its own stand-in at the seam (a fixed clock, an in-memory store) rather than a mocking library, and one core runs the same whether sync or async. | [sources](REFERENCES.md#effects-at-edges) | 4 |
| **[there-and-back-again](SKILL.md#there-and-back-again)** | Preserve what you took in and mirror the operations that carry data in and out, so a value survives a round-trip unchanged. | [sources](REFERENCES.md#there-and-back-again) | 5 |
| [nothing-lost-in-translation](SKILL.md#nothing-lost-in-translation) | Store the input so it reproduces exactly, and keep any lossy interpretation as an opt-in view, so you never silently discard what you read. | [sources](REFERENCES.md#there-and-back-again) | 5a |
| [a-lid-for-every-pot](SKILL.md#a-lid-for-every-pot) | For every operation with a natural inverse (encode/decode, to/from, set/get), provide and align its partner, so the pair actually round-trips. | [sources](REFERENCES.md#there-and-back-again) | 5b |
| [source-sets-strictness](SKILL.md#source-sets-strictness) | Enforce each rule as strongly as its source demands, and verify that strength at the source rather than guess it, so you land neither over- nor under-strict. | [sources](REFERENCES.md#source-sets-strictness) | 6 |
| [say-what-you-mean](SKILL.md#say-what-you-mean) | Let a name tell you the kind of thing it is (a union, a value, a result), so the shape is legible at the call site and a lying name can't mislead. | [none fits exactly](REFERENCES.md#say-what-you-mean) | 7 |
| [right-check-right-place](SKILL.md#right-check-right-place) | Place cheap local invariants (O(1), single-object) at construction and cross-cutting or data-scanning checks in an opt-in pass, so loading stays permissive and each check runs where its scope and cost fit. | [none fits exactly](REFERENCES.md#right-check-right-place) | 8 |
| [measure-twice-cut-once](SKILL.md#measure-twice-cut-once) | Tell hard-to-undo decisions (a public API, a wire format, stored data) from easily reversible ones and spend care in proportion, so a wrong guess stays cheap to walk back. | [sources](REFERENCES.md#measure-twice-cut-once) | 9 |
| [break-it-till-you-make-it](SKILL.md#break-it-till-you-make-it) | Find the legal input that breaks the design's assumption and actually run it, so "that can't happen" is tested, not hoped for. | [none fits exactly](REFERENCES.md#break-it-till-you-make-it) | 10 |

A bold row is a cluster: it groups the facets listed under it, and a finding
cites one of those facets, never the cluster. "Was" is the id plumb printed
before these names. [DOGFOOD-LOG.md](DOGFOOD-LOG.md) entries before 2026-07-22,
and [JOURNEY.md](JOURNEY.md) text before beat 12 (the combine), use an older
numbering, which the "Was" column does not decode. So do
[CORPUS.md](CORPUS.md) and [LANDSCAPE.md](LANDSCAPE.md).
[REFINEMENT.md](REFINEMENT.md) and
[TIGHTENING-SIGNALS.md](TIGHTENING-SIGNALS.md) mix the two. In them, a number
with a letter (`3f`), or any number in an entry dated after 2026-07-22, is one
of these ids, and a number above 10 never is.

## Reading a finding

1. **illegal-is-impossible** (`store.py:88`): Two producers write one key with
   no coordination. **Move:** make the pairing a single owned type.
2. **no-dead-ends** (`client.py:42`): Tests patch `_build_request` to see the
   URL. **Park:** the fix belongs to the HTTP module, outside this change, so it
   goes to a filed follow-up issue.
3. **not-stringly-typed** (`orders.py:12`): An order's status stays a string
   that three call sites compare by hand. **Park:** a `Status` enum touches the
   billing schema, outside this change, so it goes to a filed follow-up issue.
   **Move:** as a stopgap, route this change's comparisons through one
   `is_open()` helper.
   - **no-case-left-behind** (`ship.py:40`): The `if/elif` chain has no branch
     for `"returned"`. **Move:** the stopgap's helper handles it.
   - **one-source-of-truth** (`report.py:9`): It keeps its own copy of the
     status list. **Park:** with the cause.

[SKILL.md's Output section](SKILL.md#output) defines **Move** and **Park**, and
says when a finding carries both or lists others as bullets under it.

## Where the names come from

Some names borrow a phrase, and each still makes sense without it. One name
borrows nothing, and its entry gives images of its idea instead.

- `illegal-is-impossible`: Yaron Minsky's "make illegal states unrepresentable",
  cut to three words.
- `not-stringly-typed`: programmers' pun on "strongly typed", for a string that
  stands in for a type.
- `outcomes-are-values`: Rob Pike's "Errors are values" (the Go blog, 12 January
  2015), widened to outcomes because "not found" is not an error.
  <https://go.dev/blog/errors-are-values>
- `no-case-left-behind`: a play on "no one left behind".
- `dont-hoodwink-the-checker`: *hoodwink* is *hood* + *wink* ("to close one's
  eyes"). From the mid-16th century it meant "to blindfold", and figuratively
  "to deceive". An `Any` blindfolds the checker, and a `cast` deceives it.
  <https://en.wiktionary.org/wiki/hoodwink>
- `one-source-of-truth`: borrows nothing, because "single source of truth" is
  plain engineering usage, but two older images make its point. The *San Diego
  Union* (20 September 1930), in the line now called Segal's law: "a man with
  one watch knows what time it is, and a man with two watches could never be
  sure". And the Surangama Sutra's second moon, in Master Sheng-yen's words:
  "what ordinary sentient beings really see is a second moon, a false moon, a
  shadow of what is real" (*Ch'an Newsletter* No. 68, October 1988).
  <https://en.wikipedia.org/wiki/Segal%27s_law>
  <https://chancenter.org/chanctr/ddp/channews/10-1988.html>
- `good-fences`: "Good fences make good neighbours," from Robert Frost's
  "Mending Wall" (*North of Boston*, 1914). In the poem the neighbor says it and
  the speaker doubts it. Plumb takes the neighbor's side.
  <https://www.gutenberg.org/ebooks/3026>
- `one-job`: "You had one job."
- `functions-follow-fields`: a twist on the architect Louis Sullivan's "form
  ever follows function" (1896), usually remembered as "form follows function".
- `have-it-or-eat-it`: the proverb "you can't have your cake and eat it". An
  early record is a letter from Thomas, Duke of Norfolk, to Thomas Cromwell
  (14 March 1538): "a man can not have his cake and eat his cake". A query
  leaves the cake whole and a command eats it, so a method should not be both.
  <https://en.wikipedia.org/wiki/You_can%27t_have_your_cake_and_eat_it>
- `there-and-back-again`: the subtitle of J. R. R. Tolkien's *The Hobbit, or
  There and Back Again* (1937).
- `nothing-lost-in-translation`: the idiom, because decoding is a translation.
- `a-lid-for-every-pot`: the proverb "there's a lid for every pot", said of
  finding a partner. An older German form, "a crooked pot takes a crooked lid"
  (Friedrich Petri, 1604-05), says the lid must fit the pot it closes.
  <http://www.zeno.org/Wander-1867/A/Topf>
- `say-what-you-mean`: the March Hare's advice to Alice at the Mad Tea-Party
  (Lewis Carroll, *Alice's Adventures in Wonderland*, 1865). The Hatter adds
  that meaning what you say is "Not the same thing a bit!"
  <https://www.gutenberg.org/ebooks/11>
- `measure-twice-cut-once`: the carpenter's proverb. A cut can't be undone, and
  plumb takes its name from the plumb line, another builder's tool.
- `break-it-till-you-make-it`: the saying "fake it till you make it" (first
  attested before 1973), with faking swapped for breaking.

## Naming a new sounding

A name for a new sounding meets these rules:

- A name is a memory aid, not a definition. It may be vague, but it must not
  point at a different sounding or read as the opposite rule.
- A name states the desired state, not the problem, because findings sit under
  "Soundings violated".
- A name may borrow a phrase, as `there-and-back-again` borrows *The Hobbit*'s
  subtitle, if a reader who misses the borrowing still gets the idea.
- The form is lowercase with hyphens. It cannot be a Python identifier, so it
  is never confused with a symbol in the code under review, and it equals the
  GitHub anchor of a heading with the same text.
