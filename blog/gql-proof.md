---
title: Testing a graph database against the GQL standard, all of it
publishDate: 2026-10-28
tags: ["rust", "gql", "testing", "graph-databases"]
summary: |
  GQL became an ISO standard in 2024 and every graph database now says it
  "supports GQL". Nobody can say how much. gql-proof generates queries straight
  from the standard, so the answer has a denominator. This post walks through
  how it works, and the papers each piece was borrowed from.
---

In April 2024, ISO published
[ISO/IEC 39075](https://www.iso.org/standard/76120.html), better known as GQL:
the first new ISO database language since SQL. Graph databases have been
adopting it since, and each one ships a page saying which parts of GQL it
supports.

The trouble is that "supports" is doing a lot of heavy lifting in that sentence.
Supports according to whom? Tested how? Against which parts of a standard that
runs to several hundred pages?

At HydraDB we build [hydradb](https://github.com/hydra-db/hydradb), a graph
engine with a GQL frontend, and we wanted an honest answer to that question for
ourselves. Not "we wrote a lot of tests", but "here is every construct the
standard defines for the features we claim, here is a valid query using each
one, here is what our engine did with it, and here is the list of things we
could not reach and why".

This post is about the tool we built to get that answer, [gql-proof](TODO-link).
If you have ever read a code coverage report, you already know the idea: it is
coverage, except the code being covered is the standard itself. It reads the
standard by machine and generates queries from it, so the yardstick is the
standard and not whatever we happened to think of. The post walks through the
pipeline stage by stage, and since almost every idea in it was borrowed, it
points at the paper each one came from.

---

## Motivation: the missing denominator

There are two well known ways to test a database's query language today, and
both have a hole in the same spot.

**Fuzzers** like [SQLancer](https://github.com/sqlancer/sqlancer) and, for
graphs, [GDsmith](https://arxiv.org/abs/2206.08530) generate random queries and
look for crashes or inconsistencies, for example two equivalent queries that
return different rows. They are great at finding bugs. But an engine that is
consistently wrong passes every consistency check, and a fuzzer cannot tell you
how much of the language it has exercised. "We ran it for a day" is not a
coverage number.

**Conformance suites** (a TCK, like the
[openCypher TCK](https://github.com/opencypher/openCypher/tree/master/tck) or
the one the GQL community has started) are hand written scenarios with expected
results. They are great at checking answers. But they cover what their authors
thought of, and nothing tells you how much of the standard that is.

What both are missing is a **denominator**. To say "we support 83% of GQL" you
need to know what 100% is. So the first design decision was simple: the targets
come from the standard, every target is either covered or explained, and nothing
is tagged by hand.

> [!NOTE]
> Nothing ISO owns is in the repository. ISO's grammar files are a free
> download under its customer licence, and the standard itself is a paid, single
> user PDF. gql-proof reads your own copies and keeps everything derived from
> them local.

---

## The running example

Throughout this post I'll use a tiny grammar to show what each stage does before
showing what it does to GQL. Addition, subtraction and unary minus:

```text title=toy.bnf
expr  ::= term (op term)*
op    ::= "+" | "-"
term  ::= neg | num | paren
neg   ::= "-" term
paren ::= "(" expr ")"
num   ::= digit+
```

Think of the grammar as a road map of a city. Every rule is a road, and every
query is a trip through the city. Testing a language then becomes a question
about trips: which set of trips is enough?

We will keep coming back to this city. Here is the whole journey in one place,
so you know where each section fits:

| Step | In the city                                 | What it buys                                        |
| ---- | ------------------------------------------- | --------------------------------------------------- |
| 1    | Get the official map, not a hand drawn one  | The denominator comes from the standard             |
| 2    | Drive down every road once                  | Every grammar rule is used by some query            |
| 3    | Enter every junction from every side        | Rules tested in every context they appear in        |
| 4    | Paint the no-entry signs onto the map       | Shape rules and feature claims hold by construction |
| 5    | Obey laws that need a memory, like tickets  | Queries that are valid, not just parsable           |
| 6    | Work out how many passengers are enough     | A proof that small queries see everything           |
| 7    | Mark the roads no legal trip can use        | "Never" becomes a reported answer                   |
| 8    | A second inspector checks every trip        | No generator bug gets blamed on the engine          |
| 9    | Check you arrived at the right address      | Right answers, not just accepted queries            |
| 10   | Write down the fine print                   | A claim that says what it rests on                  |

## Step 1: the map comes from the standard

ISO publishes GQL's grammar as an XML file of BNF definitions. That file is
still the 2024 one, while
[Technical Corrigendum 1](https://www.iso.org/standard/93701.html) (2026)
changed parts of the grammar, and its edits only exist in a PDF. So the first
stage downloads ISO's files, checks them against pinned checksums (a changed
file should stop the build, not quietly change what we generate), pulls the
corrigendum's grammar edits out of its PDF, and applies them.

The result is desugared into a plain context free grammar: every `[optional]`,
`{group}` and `repetition...` becomes ordinary nonterminals. For GQL that is
1,266 nonterminals and 2,658 productions. That is the city: 2,658 roads.

The same goes for features. GQL is split into optional features (`G035`, `GQ15`,
...) and the standard ties each to the grammar with conformance rules of the
form "without feature X, conforming GQL language shall not contain Y". Think of
features as districts of the city. gql-proof reads those rules out of the
standard's PDF and checks the extraction against the standard's own feature list
and tables, so a copy laid out differently fails loudly instead of silently
tagging the wrong thing.

One more thing has to be settled before generating anything: how to print a
trip as directions. We always put one space between tokens. That sounds
obviously safe, but it is not free: two tokens glued or split the wrong way can
read as something else, the way `<-` and `< -` mean different things. So
`gql-proof check-grammar` proves, once for the whole grammar, that every chunk
we print as a single token really is a single token. The directions we print
can never be misread.

## Step 2: drive down every road

The oldest idea in the pipeline is from 1972.
[Paul Purdom's sentence generator](https://doi.org/10.1007/BF01932308) finds a
small set of sentences that together use every production of a grammar at least
once. It precomputes, for every nonterminal, its shortest derivation and the
cheapest way to reach it from the start symbol, then builds sentences greedily,
each one picking up as many unused productions as it can.

For our toy grammar one sentence is enough:

```text
-(1 + 2) - 3
```

`expr` with and without a tail, both operators, and all three forms of `term`:
every road, one trip.

The only thing we added is a length budget. Purdom's sentences can get long, and
long queries are hard to read when they fail. Zheng and Wu's reference length
([as described by Xu, Zheng and Chen](https://doi.org/10.1109/SEFM.2010.21))
gives a principled cap: take, over all productions, the length of the shortest
sentence that covers it. No covering set can do better than that maximum, so it
is the tightest cap that loses nothing.

This step is cheap. On the whole GQL grammar it takes milliseconds, because it
never searches: everything is a lookup in two precomputed tables.

## Step 3: every junction, from every side

Driving down every road once is a weak test. A road can behave differently
depending on where you came from. Anyone who has debugged a parser knows this:
a `-` at the start of an expression and a `-` after another operator are the
same character and very different bugs.

So the next two criteria count **contexts**, not just roads.

**Every road from every junction.** Lämmel's
[context dependent rule coverage](https://doi.org/10.1007/3-540-45314-8_15)
(CDRC) asks for every form of a rule in every place that rule can appear. In
our toy, `term` has three forms and appears in three places, so that is nine
trips instead of one:

```text
                          a number   a minus   brackets
term at the start          1          -1        (1)
term after an operator     1 - 2      1 - -2    1 - (2)
term after a unary minus   - 1        --1       -(1)
```

**Every short chain of turns.**
[Havrikov, Kampmann and Zeller's k-paths](https://doi.org/10.1109/ASE.2019.00027)
ask for every sequence of k roads you can take in a row. Bugs like to hide in
combinations, and k-paths ask for combinations without asking for all of them.
The chain `expr → term → neg → term → paren` gets a trip of its own: `-(1)`.

Their paper also gives the algorithm we use for both, and it is the same trick
as Step 2: to cover a target, take the shortest way to get there, the target
itself, and the shortest way to finish everything else. Table lookups again.
With every feature claimed, GQL has 3,416 of these context targets and we reach
3,408. The other eight are listed, each with the reason.

## Step 4: painting the signs onto the map

So far everything is about which roads exist. But a lot of what GQL forbids is
not on the map at all. The standard has around a thousand **syntax rules**,
written in English, and 426 of them restrict what a query may contain. Think of
them as road signs: the road is there, but you may not take it.

Some of these signs only care about the shape of the trip. The standard says a
path pattern must contain at least one node, so `MATCH <- ?` (an edge that may
be absent, and nothing else) parses fine but is not valid GQL. You can decide
that by looking at the query's tree, with no other knowledge.

The usual way to handle rules like this is to generate a query and then throw
it away if it breaks a rule. We do the opposite: we redraw the map so that the
illegal turn does not exist.

Here is what that looks like on the toy. Suppose a rule said "a unary minus may
not directly follow another unary minus", so `--1` is out. We split `term` into
two copies, one for "right after a minus" and one for everywhere else, and the
copy after a minus simply has no road back into another minus:

```text title=toy-refined.bnf
term        ::= neg | num | paren
term_after  ::= num | paren          (no neg here)
neg         ::= "-" term_after
```

Every trip on the new map obeys the rule, and Steps 2 and 3 run on it
unchanged. Nobody filters anything.

This works for every shape rule, not just toy ones, because of a classic result
from 1967: a grammar combined with any finite set of checks like these is again
a grammar ([Thatcher](<https://doi.org/10.1016/S0022-0000(67)80022-9>); see
[TATA](https://inria.hal.science/hal-03367725) for the modern treatment). In
the formal language each rule is a small **tree automaton**: a state passed
down from parent to child, a state passed back up, and the right to reject a
node. Each nonterminal gets one copy per pair of states it can see, exactly
like `term` and `term_after` above.

**Features get the same treatment.** An engine's claim is a list of feature
codes, say `claims/hydradb.claim`. Every feature it does not claim becomes a
sign that reads "this district is closed". Generate from that map and you only
get queries inside what the engine says it supports. Now flip it: open exactly
one closed district at a time, and every trip through it is a query the engine
**has to reject**. A whole test suite of "you should refuse this", for free.

> [!NOTE]
> The discipline here comes from software product lines:
> [Kästner et al.'s CIDE](https://doi.org/10.1007/978-3-642-02571-6_11) only
> lets you tag parts of a grammar that are already optional, so removing a
> feature never leaves broken syntax. The standard's conformance rules turn out
> to follow the same discipline, which is what makes extracting them by machine
> work.

## Step 5: laws that need a memory

Here is where it gets hard, and where most of the work went.

Most of the rules that matter cannot be decided by looking at one spot in the
trip. You cannot ride a train without a ticket you bought earlier. In GQL terms,
`MATCH (a) RETURN b` is perfectly shaped and still invalid, because `b` was
never bound. Adding a date to a node is a type error. These rules need a
**memory** of what happened earlier in the trip, and the earlier part can be
arbitrarily far away in the query.

Ignore them and you get garbage. Hennessy and Power ran Purdom on the ISO C++
grammar and
[got 81 sentences, 7 of which were valid programs](https://doi.org/10.1007/s10664-008-9067-7).
A test suite that is 91% invalid input mostly tests the error messages.

### Attempt one: one map per pocket

The obvious move is to do what Step 4 did and put the memory into the map: a
separate copy of every road for every possible set of tickets in your pocket.
"This road, holding a node ticket called `a`, with `b` used but not yet bought,
and `c` a string."

It works. With two variable names it produced 1.7 million productions (from
2,658), took five minutes and 2.3 GB, and every query it generated was valid.
With three names it never finished in four hours. Every fact is per name, so
each new name multiplies the number of possible pockets, and the number of
copies of the map with it.
[Gopinath, Nemati and Zeller's input algebras](https://doi.org/10.1109/ICSE43902.2021.00070)
rewrite the grammar the same way and hit the same wall.

> [!NOTE]
> This is where everybody else takes a different road.
> [Xsmith](https://doi.org/10.1145/3624007.3624056), Csmith, SQLancer and
> GDsmith carry a symbol table beside the generator and consult it while
> choosing, the way a compiler would. ISLa and Fandango solve constraints over
> an untouched grammar. All of them get valid programs, and none of them keeps a
> coverage target over the valid ones: they can tell you a query is valid, but
> not which valid queries they never made. The closest precedent is
> [Harm and Lämmel's two-dimensional approximation coverage](https://www.informatica.si/index.php/informatica/issue/view/96/84),
> from 2000, which says outright that some targets become infeasible and leaves
> them to the user.

### Attempt two: think like a journey planner

The fix came from an unexpected place: train timetables.

A journey planner has our exact problem. The honest way to model a rail network
is a copy of every station for every minute of the day. That graph is far too
big to build, so [RAPTOR](https://doi.org/10.1287/trsc.2014.0534), the round
based transit router, never builds it. It works in rounds over the timetable
itself, and each round only looks again at the routes through stops that got
better in the last one.

The grammar version of "cheapest route" is older than RAPTOR:
[Knuth's grammar problem](<https://doi.org/10.1016/0020-0190(77)90002-3>) (1977)
is Dijkstra for grammars, the cheapest derivation of every nonterminal. It is
exactly what Purdom computes in Step 2.

Put together, the engine works like this:

- **Every stretch of a trip gets a receipt.** A label summarises a subtree: the
  tickets it needs from outside, the tickets it hands out, and the type of what
  it produces. The receipt only says what the stretch does, never where it will
  be used, so it is computed once and reused everywhere.
- **Tickets have no names on them.** `MATCH (a) RETURN a` and
  `MATCH (b) RETURN b` get the same receipt: "buys one node ticket, uses it".
  Names are written on at the very end. This is data independence
  ([Wolper, 1986](https://doi.org/10.1145/512644.512661)): a program that only
  asks "is this the same variable?" behaves the same under any renaming, so
  checking one naming checks them all.
- **Receipts are computed bottom up, in rounds**, and each round only revisits
  rules whose parts gained a new receipt. Database people call this semi-naive
  evaluation. RAPTOR calls it marking.
- **A rule is read left to right**, like a train route. A ticket bought in an
  earlier part pays for a ride in a later part, and a combination that can never
  be paid for is dropped on the spot, before anything is built on top of it.
- **Receipts nobody can tell apart are merged.** If no later stretch can see
  the difference between two receipts, they become one, the way tabled logic
  programs do answer subsumption
  ([Swift and Warren](https://doi.org/10.1007/978-3-642-15675-5_26)). Extraction
  makes them concrete again later.

Then, for each coverage target, we walk back down and pull out the smallest
valid query that contains it.

The difference is not subtle. At two variables the typed run went from 526
seconds to 19. At three it went from never finishing to about two and a half
minutes on a single machine. Along the way, making it faster flushed out three
bugs where the engine said "no valid query exists" for a target that had one.
For a tool whose whole pitch is honest reporting, that is the worst kind of bug.

## Step 6: how many passengers are enough?

Every number above came with "at two variables" or "at three variables"
attached. Capping the number of variables is what makes the search finite. It
also raises the obvious question: what would a fourth variable find that three
did not?

Testing theory has a name for "we tested up to size n and assume that is
enough". [Bernot, Gaudel and Marre](https://doi.org/10.1049/sej.1991.0040) call
it the **regularity hypothesis**, and in their framework it is an assumption you
pick from what you know about the program.

Here it can be more than an assumption. Remember that tickets have no names, and
rules only ever ask "are these the same ticket?". So two variables that no rule
forces apart can be folded into one without changing which roads the query
uses. Keep folding and the only variables left are ones the standard says must
be distinct, and those come in lists, like `RETURN a, b, c`. Count how many such
variables a list needs at its widest point and you get a cutoff: **3 variables
are enough to reach every road, and 4 to reach every road from every
junction.** Bigger queries can be longer, but they cannot reach anything new.

That is the same shape as cutoffs in model checking, where a register automaton
with k registers is nonempty iff it accepts a word over k + 1 values
([Kaminski and Francez](<https://doi.org/10.1016/0304-3975(94)90242-9>)).

And then we ran one past the bound anyway, because a theorem is only as good as
its assumptions. It caught one we had missed: a `YIELD` list uses two slots per
item, not one. The theorem now counts slots per item.

## Step 7: "never" is an answer

Some roads cannot be used by any legal trip. A production that exists only to
spell something a syntax rule then forbids, for example. A fuzzer never notices
these, because it never notices what it did not do. For a tool whose job is to
say "this much of the standard", they are the most important line in the
report.

So every target ends up in one of three states, a shape borrowed from code
coverage tools
([Bardin et al., ICST 2015](https://doi.org/10.1109/ICST.2015.7102607)):

- **covered**: here is a valid query that uses it,
- **proven infeasible**: no valid query can use it, and the receipts say why,
- **unknown**: we could not decide either way.

At three variables, with hydradb's claim, that is 4,399 of 4,540 productions
covered and 141 never. An audit at two variables had predicted exactly those
counts before the three variable run ever finished.

## Step 8: a second inspector

A generator bug is dangerous here. If we generate an invalid query and the
engine rightly rejects it, the report blames the engine. That is the fastest way
to lose the trust of the people whose engine you are testing.

So every query passes a **second inspector** before it goes out: a checker
written separately from the generator, that re-reads the finished query against
the grammar and the syntax rules, straight from the rule text. Two
implementations, one spec. Nothing goes out that the inspector refuses, and a
test keeps the two in agreement.

This is N-version programming, and the same instinct as
[JEST](https://doi.org/10.1109/ICSE43902.2021.00015), which runs JavaScript
engines against a mechanised spec and blames whichever side disagrees, the spec
included.

It pays off in both directions. Running the generated set against hydradb has
found queries that hydradb refused rightly, because the generator broke a rule
we had not modelled yet. Each of those became a rule, not a patch.

## Step 9: arriving at the right address

Accepting a query is not the same as answering it correctly. Parking somewhere
is not the same as parking outside the right house. The latest stage gives every
query a graph to run on and the answer it must produce there.

**The graph is built from the query.** The generator already knows, for every
variable, whether it is a node, an edge or a path, and what type it has. So
instead of hoping some test dataset happens to fit, we build a small **witness
graph** from the query's patterns so that a known row has to come back: build
the city around the trip, then check the trip arrives. This is
[reverse query processing](https://doi.org/10.1109/ICDE.2007.367896) (Binnig,
Kossmann and Lo) for graph patterns: start from the result you want and build
the database that produces it.

**The answer comes from the standard.** A reference evaluator, written from the
standard's general rules (the part of the text that says what a query means),
computes the expected result. It is slow and literal on purpose. The method
follows
[Guagliardo and Libkin's formal semantics of SQL](https://doi.org/10.14778/3151113.3151116):
write the semantics down as code, run it against real engines, and let the
standard settle every disagreement.

Run against hydradb, this found bugs no amount of "does it parse" testing would
have:

- A quantified `?` that dropped its one iteration case, so `( <- ? )` did not
  mean `{0,1}`.
- A multiset alternation `|+|` counted as a union with a remainder.
- `SUM(NULL)` answering 0, where the standard says null.

Each one was checked by hand against the text and on a three node graph before
it was called a bug.

## Step 10: the fine print

All of this adds up to a claim, and a claim is only as strong as what it rests
on. We write it the way Bernot, Gaudel and Marre frame testing
([and Gaudel and Le Gall revisit](https://arxiv.org/abs/0804.0970)). Testing
every possible input would prove the engine correct. Every step down from that
is a stated **hypothesis**: three variables are enough, the witness graphs are
representative, the engine's answers can be observed as tables and status codes.
Each hypothesis is marked as proven, built in by construction, or assumed, and
the assumed ones are listed where you can argue with them.

That is the end goal: for every feature an engine claims, evidence that every
construct the standard defines for it shows up in some valid query, that the
engine answers each one right, with the right rows or the right error, and an
honest list of what could not be reached.

---

## Where this leaves hydradb

Running this against our own engine was humbling in a useful way. On the first
typed set, hydradb accepted 52% of the queries. Some of the rest were our
generator's mistakes, which became rules. Some were hydradb's parse gaps and
planning gaps, which became fixes. Some were documented deviations, which is
fine, as long as they are documented. Today it accepts 73% of the three variable
set, and handles 89% of the valid queries that sit outside its documented
deviations.

The numbers matter less than the fact that every refusal has a cause attached,
and the list of causes comes from the standard, not from us.

## Why this matters beyond one engine

Nothing in gql-proof is specific to hydradb. Anything that accepts GQL text can
be tested with it, and it already runs against Neo4j too.

- **For engine developers**, it is a conformance yardstick you can run in CI and
  a list of exactly what is left, per feature.
- **For test suite authors**, `gql-proof cover` measures any suite of queries
  against the same targets. We measured an 11,500 query suite with it: 508
  productions our set reaches were never touched by it.
- **For the standard itself**, generating from the text finds places where the
  text is ambiguous or where the corrigendum changed a rule's meaning. Those
  readings are written down, one by one.
- **For other languages**, nothing here is specific to GQL either. Any language
  with a published grammar and conformance rules could be tested the same way.
  SQL/PGQ shares GQL's pattern language and is the obvious next candidate.

And it is complementary to what exists. A TCK checks answers we do not check
yet, and our queries are the coverage a TCK lacks.

## What we would love help with

I'm quite sure exposing this to the public will bring in some valuable scrutiny,
and that is exactly what it needs.

- **Our readings.** Where the standard can be read more than one way we picked a
  reading, and each one is written down. If you know the text, tell us where we
  read it wrong.
- **The cutoff argument.** That 3 variables are enough is a theorem with
  assumptions. Poke holes in it.
- **Engines.** Run it against yours. Every false failure is a rule we have not
  enforced yet, and every true one is a bug you would rather hear about from us
  than from a user.
- **The open parts.** A catalog (named graphs, graph types, procedures), data
  modification against a real engine, and the remaining syntax rules we do not
  model yet. Contributions very welcome.

The code is at [TODO-link](TODO-link).

Thank you for reading.

---

## References

Grammar coverage

- Paul Purdom. A sentence generator for testing parsers. BIT 12(3), 1972.
  https://doi.org/10.1007/BF01932308
- Lixiao Zheng, Duanyi Wu. A sentence generation algorithm for testing grammars.
  COMPSAC 2009. https://doi.org/10.1109/COMPSAC.2009.193
- Zhiwu Xu, Lixiao Zheng, Haiming Chen. A toolkit for generating sentences from
  context-free grammars. SEFM 2010. https://doi.org/10.1109/SEFM.2010.21
- Ralf Lämmel. Grammar testing. FASE 2001.
  https://doi.org/10.1007/3-540-45314-8_15
- Nikolas Havrikov, Andreas Zeller. Systematically covering input structure.
  ASE 2019. https://doi.org/10.1109/ASE.2019.00027
- Nikolas Havrikov, Alexander Kampmann, Andreas Zeller. From input coverage to
  code coverage: systematically covering input structure with k-paths. Preprint.
  https://publications.cispa.saarland/3572/1/tosem-codeine-arxiv.pdf
- Mark Hennessy, James F. Power. Analysing the effectiveness of rule-coverage as
  a reduction criterion for test suites of grammar-based software. Empirical
  Software Engineering 13(4), 2008. https://doi.org/10.1007/s10664-008-9067-7

Syntax rules, features and negatives

- J. W. Thatcher. Characterizing derivation trees of context-free grammars
  through a generalization of finite automata theory. JCSS 1(4), 1967.
  https://doi.org/10.1016/S0022-0000(67)80022-9
- H. Comon et al. Tree Automata Techniques and Applications. 2008.
  https://inria.hal.science/hal-03367725
- Christian Kästner, Sven Apel, Salvador Trujillo, Martin Kuhlemann, Don Batory.
  Guaranteeing syntactic correctness for all product line variants: a
  language-independent approach. TOOLS Europe 2009.
  https://doi.org/10.1007/978-3-642-02571-6_11

Valid programs and context

- William Hatch, Pierce Darragh, Sorawee Porncharoenwase, Guy Watson, Eric Eide.
  Generating conforming programs with Xsmith. GPCE 2023.
  https://doi.org/10.1145/3624007.3624056
- Rahul Gopinath, Hamed Nemati, Andreas Zeller. Input algebras. ICSE 2021.
  https://doi.org/10.1109/ICSE43902.2021.00070
- Jörg Harm, Ralf Lämmel. Two-dimensional approximation coverage. Informatica
  24(3), 2000.
- Donald E. Knuth. A generalization of Dijkstra's algorithm. Information
  Processing Letters 6(1), 1977. https://doi.org/10.1016/0020-0190(77)90002-3
- Daniel Delling, Thomas Pajor, Renato F. Werneck. Round-based public transit
  routing. Transportation Science 49(3), 2015.
  https://doi.org/10.1287/trsc.2014.0534
- Terrance Swift, David S. Warren. Tabling with answer subsumption:
  implementation, applications and performance. JELIA 2010.
  https://doi.org/10.1007/978-3-642-15675-5_26
- Pierre Wolper. Expressing interesting properties of programs in propositional
  temporal logic. POPL 1986. https://doi.org/10.1145/512644.512661
- Michael Kaminski, Nissim Francez. Finite-memory automata. Theoretical Computer
  Science 134(2), 1994. https://doi.org/10.1016/0304-3975(94)90242-9
- Sébastien Bardin et al. Sound and quasi-complete detection of infeasible test
  requirements. ICST 2015. https://doi.org/10.1109/ICST.2015.7102607

Checking and answers

- Jihyeok Park, Seungmin An, Dongjun Youn, Gyeongwon Kim, Sukyoung Ryu. JEST:
  N+1-version differential testing of both JavaScript engines and specification.
  ICSE 2021. https://doi.org/10.1109/ICSE43902.2021.00015
- Carsten Binnig, Donald Kossmann, Eric Lo. Reverse query processing. ICDE 2007.
  https://doi.org/10.1109/ICDE.2007.367896
- Paolo Guagliardo, Leonid Libkin. A formal semantics of SQL queries, its
  validation, and applications. PVLDB 11(1), 2017.
  https://doi.org/10.14778/3151113.3151116

The claim

- Gilles Bernot, Marie-Claude Gaudel, Bruno Marre. Software testing based on
  formal specifications: a theory and a tool. Software Engineering Journal
  6(6), 1991. https://doi.org/10.1049/sej.1991.0040
- Marie-Claude Gaudel, Pascale Le Gall. Testing data types implementations from
  algebraic specifications. Formal Methods and Testing, 2008.
  https://doi.org/10.1007/978-3-540-78917-8_7
