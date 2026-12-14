# Control: G-Star Writer 5, mock — grammar and words

Hand proofread on 14 December 2026. Keys and sentences are in `gstar-b5-writer-mock.md`, and the
texts are in `gstar-b5-writer-mock-texts.md`. The file is the same: sha256 `62a0d68e…8cab9`.

**The rule.** Level 5's target is CEFR **B1**. Writer 5 lesson *k* may use grammar from SB/PB
Starter–4, Writer Starter–4, and SB5 lessons 1 to *k*. Anything from a later SB5 lesson or from SB6
is a forward reference. This is the 30 Sep rule, applied as for Writers 3 and 4.

**How it was checked.**
- **Grammar points:** read from `data/transcriptions/gstar-sb-5/lesson-*.json`. Files 5 and 10 are
  the reviews, so printed SB5 L5–L8 are files 6–9. SB Starter–4 and SB6 points come from the
  matching `gstar-sb-*` files.
- **Forward reference:** a regular-expression pass over each lesson's text layer for every later
  SB5 point and every SB6 point. The SB6 points are past perfect continuous, *ought to*, modal
  perfects, clefts, double comparatives, *-ever* words, *having* + past participle and inversion. I
  then read every hit and every page by hand.
- **Words:** each D headword was looked up in `data/series/g-star-lexical-resolution.json`
  (1,126 rows: SB Starter–6, PB Starter–4, Writer Starter–2). The Word Corners of Writer 3 mock 2 and
  the Writer 4 first draft were searched in their PDFs, because those books are not in the core.
- Nothing paid ran.

★ marks a misuse of a taught point.

## The lessons' grammar

| Writer 5 | SB5 lesson's grammar | In the model? | Notes |
| --- | --- | --- | --- |
| L1 map text | *prefer … to*, *prefer to … rather than*; *while / whereas* | `Whereas the two parts of Huntington City were separated by Sherman River in 2010, they are now connected by a bridge.` ✓ | Not highlighted by any callout |
| L2 news article | present perfect passive; modal + *be* + past participle | Modal passive four times: `must be kept`, `will be taken`, `can be fined`, `may be required` ✓. Present perfect passive: none | See W5M-T07 for a place to model it |
| L3 poem | nonrestrictive relative clauses; *may*, *might* | `Laika, who is my doll, protects me`, `Jin, who is my backpack, greets me` ✓. They are the personification frame | Hidden Overview text keeps an older `Laika, which is my doll` (W5M-86) |
| L4 fairy tale | *wish / if only*; *I wish you would* | None. `I just want a friend` is where a wish would sit | Optional: `"I wish I had a friend," replied Elsie.` A Writer may skip its SB lesson's grammar, so this is not a fault |
| L5 letter | future perfect; *so / neither* | `I will have used Rent2Rest for five years by the end of this year` ✓; `Neither was the bathroom or the living room` (W5M-G01) | |
| L6 essay | *but for / if it weren't for / if it hadn't been for*; *expect* | `If it weren't for the costs, maybe more people would prefer …` ✓; `people expect others to keep quiet` ✓ | ★ G02 (SB5 L1) |
| L7 how-to | *suppose / what if*; *so that / in order to* | `Fold the fabric so that the edges of the hole are on top of each other.` ✓ | |
| L8 email | future perfect continuous; *despite / in spite of* | None. The callout teaches the third conditional (SB4 L7) instead, and the model uses it correctly | Earlier-book grammar, so allowed |

## Must fix

| Id | Where | Finding | Suggested change |
| --- | --- | --- | --- |
| W5M-G01 | L5 B (p26) | `The bedroom was not dirty when I left. Neither was the bathroom or the living room.` *Neither … or* is an error, and short-form *neither* (SB5 L5) should agree with one subject. The review agent raised this from should to must | `The bedroom was not dirty when I left. Neither was the bathroom.` |
| W5M-G02 | L6 B (p32) ★ | `Most people might prefer the clean and comfortable sofas or beds at home compared to the seats at movie theaters.` This mixes SB5 L1's *prefer … to* with *compared to*. The first sentence of the same essay uses it correctly: `many people prefer watching movies at home to seeing them at movie theaters` | `Most people prefer the clean and comfortable sofas or beds at home to the seats at movie theaters.` |
| W5M-G03 | L4 B (p20) | `I would like it if we become friends.` An unreal wish about the future takes the past form (SB4 L4, second conditional) | `I would like it if we became friends.` |

## Should fix

| Id | Where | Finding | Suggested change |
| --- | --- | --- | --- |
| W5M-G04 | L1 F-A (p5) | `Which buildings have been knocked down?` The present perfect passive is SB5 L2: a forward reference, read only | `Which buildings were knocked down?` |

No SB6 grammar appears anywhere in the book.

## Words

- **None of the 40 Word Corner words is taught earlier.**
  - None is in the core: SB Starter–6, PB Starter–4, Writer Starter–2.
  - None is a Word Corner entry in Writer 3 mock 2 or the Writer 4 first draft.
  - So there are no repeats, and no word comes from SB6.
- **Words a student can use in G** (the 30 Sep rule):
  - Most D lists fit their G task: L1 (*significant*, *surrounding*, *knock down*), L5 (*take
    action*, *out of order*, *shortly*), L8 (all five).
  - Weaker fits: L2 *license*, L3 *interrupt*, L4 *fortnight*, *lecture*, L6 *equal*, *election*,
    L7 *simultaneously*. They are not wrong, but a student writing the lesson's G will rarely use
    them.
- **British usage in D:** *fortnight* (L4) is British. The series uses US English. See W5M-57 in the
  main report.
- **D words in the model:** these appear in B: L1 *significant*, *surrounding*; L2 *judge*; L3
  *lullaby*; L6 *subscription*. The others do not. That is not a fault under the rule, which asks for
  words useful in G, not words taken from B.
- **Level of the models:** B1 throughout. The hardest items are L2 *witnesses*, *damages*, *fined*;
  L5 *enclosed*, *invoice*; L8 *undergo surgery*. Each is clear from context or fits the genre.
