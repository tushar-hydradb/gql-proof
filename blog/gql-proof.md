---
title: Testing a graph database against the GQL standard, all of it
publishDate: 2026-10-28
tags: ["rust", "gql", "testing", "graph-databases"]
summary: |
  Every graph database says it "supports GQL". Nobody can say how much. So we
  taught a machine to read the standard and write the queries itself. It took a
  road map, a train timetable, and a lot of tickets.
---

In April 2024, ISO published
[ISO/IEC 39075](https://www.iso.org/standard/76120.html), better known as GQL:
the first new ISO database language since SQL. If you have seen Cypher, GQL
will look familiar:

```text
MATCH (a)<-[e]-(b) RETURN a, e
```

Find every node `a` with an edge `e` pointing into it from some node `b`, and
return them. Graph databases have been adopting GQL since, and each one ships a
page saying it supports GQL, usually with a nice green checkmark.

Supports according to whom? Tested how? Against which parts of a standard that
runs to several hundred pages? The checkmark has a numerator, the things someone
tested, but no denominator. I will call this the `missing denominator`, and the
rest of this post is about finding it.

At HydraDB we build [hydradb](https://github.com/hydra-db/hydradb), a graph
engine with a GQL frontend, and we wanted an honest answer for ourselves. So we
built [gql-proof](https://github.com/tushar-hydradb/gql-proof). If you have ever
read a code coverage report, you already know the idea: it is coverage, except
the code being covered is the standard itself.

> [!NOTE]
> Almost every idea in here is borrowed. I link the paper each one came from
> as we go, and they are all collected at the end.

---

## Motivation

There are two usual ways to test a query language, and both have a hole in the
same spot.

**Fuzzers** like [SQLancer](https://github.com/sqlancer/sqlancer) and, for
graphs, [GDsmith](https://arxiv.org/abs/2206.08530) throw random queries at an
engine and look for crashes, or for two equivalent queries that disagree. They
find real bugs. But an engine that is consistently wrong passes every
consistency check, and "we ran it for a day" is not a coverage number.

**Conformance suites** (a TCK, short for technology compatibility kit, like the
[openCypher TCK](https://github.com/opencypher/openCypher/tree/master/tck)) are
hand written queries with expected answers. They check answers well. But they
cover what their authors thought of, and nothing tells you how much of the
standard that is.

What I actually want is a report that says, for every feature an engine claims
(GQL splits the language into optional features with codes like `G035`):

| for feature G035                                | status                           |
| ----------------------------------------------- | -------------------------------- |
| every construct the standard defines for it     | used by at least one valid query |
| the engine's answer to each of those queries    | checked against the standard     |
| constructs no valid query can ever reach        | listed, each with the reason     |

where every row is backed by something you can look at. For the query above, a
line of that report reads:

| construct                     | query                            | engine's answer          |
| ----------------------------- | -------------------------------- | ------------------------ |
| an edge pointing left, `<-[e]-` | `MATCH (a)<-[e]-(b) RETURN a, e` | matches the standard    |

---

## The map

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

Read `::=` as "is made of", `|` as "or", `*` as "any number of", `+` as "one or
more", and anything in quotes as literal text. So a `term` is a `neg`, a `num`
or a `paren`.

Think of the grammar as a road map of a city. Every choice in a rule is a road:
`term` has three roads leaving it, one to `neg`, one to `num`, one to `paren`.
Every query is a trip through the city. Testing a language then becomes a
question about trips: which trips do we need to take before we can say we have
seen the whole city?

For GQL the map is the grammar ISO publishes alongside the standard. It has
2,658 roads.


## Every road, once

The oldest idea here is from 1972.
[Paul Purdom's sentence generator](https://doi.org/10.1007/BF01932308) finds a
small set of sentences that together use every road at least once. It
precomputes, for every rule, the shortest way to finish it and the cheapest way
to reach it from the start, then greedily builds trips that pick up as many new
roads as they can.

For our toy, one trip is enough:

```text
-(1 + 2) - 3
```

`expr` with and without a tail, both operators, all three roads out of `term`.
Every road, one trip. On all of GQL it takes milliseconds, since it never
searches, it only looks things up in two tables.

So we are done, right? ...right?


## Every junction, from every side

Driving down every road once is a weak test, because a road behaves differently
depending on where you came from. Anyone who has written a parser knows this: a
`-` at the start of an expression and a `-` right after another `-` are the
same character and very different bugs.

So call each place a rule can show up a **junction**, and ask for every road
out of every junction
([Lämmel calls this context dependent rule coverage](https://doi.org/10.1007/3-540-45314-8_15)).
In the toy, `term` shows up at three junctions and has three roads out, so one
trip becomes nine:

| `term` shows up...  | as a number | as a minus | in brackets |
| ------------------- | ----------- | ---------- | ----------- |
| at the start        | `1`         | `-1`       | `(1)`       |
| after an operator   | `1 - 2`     | `1 - -2`   | `1 - (2)`   |
| after a unary minus | `- 1`       | `--1`      | `-(1)`      |

[Havrikov, Kampmann and Zeller's k-paths](https://doi.org/10.1109/ASE.2019.00027)
go one further and ask for every chain of k roads in a row, since bugs like to
hide in combinations. Their paper also hands us the algorithm: shortest way in,
the target, shortest way out. Still table lookups, still fast.

Now we have a lot of trips. Time to find out how many of them are legal.


## Rules the map doesn't show

The grammar is only the map. The rules of the road live somewhere else.

GQL has around a thousand **syntax rules**, written in English, and 426 of them
forbid things the grammar happily allows. For example, a path pattern must
contain at least one node. The grammar does not know that, so this is a
perfectly good trip on the map:

```text
MATCH <- ?
```

`<-` is an edge pointing left, and `?` makes it optional: it may be there or
not. So this matches an edge which may or may not exist, between no nodes at
all. Very zen. Parses fine. Not GQL.

The obvious fix is to generate, then throw away whatever breaks a rule. That
works, but it quietly defeats the point: if the only trip that used some road
got thrown away, we just lost coverage without noticing.

So instead we paint the signs onto the map. Take the toy, and pretend a rule
said "no unary minus directly after another unary minus". We split `term` into
two copies, and the copy that comes after a minus simply has no road back into
another minus:

```text title=toy.bnf del={4} ins={5-6}
expr        ::= term (op term)*
op          ::= "+" | "-"
term        ::= neg | num | paren
neg         ::= "-" term
neg         ::= "-" term_after
term_after  ::= num | paren
paren       ::= "(" expr ")"
num         ::= digit+
```

`--1` is now not a trip you can take. Nobody filters anything, and every step
so far runs on the new map unchanged.

That this always works is a result from 1967
([Thatcher](<https://doi.org/10.1016/S0022-0000(67)80022-9>)): a grammar
combined with any rule of this kind is again a grammar. "This kind" means a
rule that can be checked by passing a small note along the tree. Here the note
is "you are right after a minus": it is handed down from `neg` to the `term`
below it, and that `term` refuses to be another `neg`. The formal name for such
a rule is a **tree automaton**, and painting it onto the map gives each rule one
copy per note it can receive, exactly like `term` and `term_after`.

**Features get the same paint.** An engine's claim is the list of feature codes
it supports, and every feature it does not claim becomes a sign: "district
closed", a set of roads that vanish. Generate from that and you only get
queries inside the claim. Now flip it. Open exactly one closed district, and
every trip through it is a query the engine **must reject**. A whole suite of
negative tests, for free, yay :D

Painting does make the map bigger. With every sign for hydradb's claim painted
on, its map has 4,540 roads, copies like `term_after` included.

> [!NOTE]
> This trick works because the standard's feature rules only ever tag parts of
> the grammar that are already optional, so closing a district never leaves a
> broken road behind. Software product lines call this discipline
> [CIDE](https://doi.org/10.1007/978-3-642-02571-6_11), and the standard turns
> out to follow it.


## Tickets, please

Here is where it gets hard, and where most of the work went.

Painting signs works for rules whose note only needs to travel from a road to
its neighbours. Most of the rules that matter need to look much further. The
big one: a variable has to be declared before it is used.

```text
MATCH (a) RETURN b
```

Perfect shape, and still invalid, because nobody declared `b`.

From here on, think of variables as train tickets. Declaring a variable buys a
ticket. Using a variable rides on it. A ride needs a ticket bought earlier in
the same trip, and one ticket is good for as many rides as you like.

Here is the trip above as a tree:

```text
                 query
               /       \
          MATCH         RETURN
            |              |
           (a)             b
     buys ticket a    rides on ticket b   (never bought)
```

The purchase and the ride sit in different branches. In a real query there can
be whole subqueries between them, many levels apart. A painted sign only passes
its note between neighbours, so it has no way to check this.

Types are the same story with a bit more on the ticket: a node ticket cannot be
used where a date is expected.

Ignore these rules and you get garbage. Hennessy and Power ran Purdom on the ISO
C++ grammar and
[got 81 sentences, 7 of which were valid programs](https://doi.org/10.1007/s10664-008-9067-7).
A test suite that is 91% invalid mostly tests the error messages.


### One map per pocket

The obvious move is to do what we just did, and paint the tickets onto the map
too. A copy of every road for every possible pocket full of tickets:

```text
return_item  [a: node ticket, b: no ticket, c: string ticket]  ::= ...
return_item  [a: node ticket, b: edge ticket, c: string ticket]  ::= ...
return_item  [a: edge ticket, b: no ticket, c: string ticket]  ::= ...
...
```

It works. With two variable names it produced 1.7 million rules (from 2,658),
took 5mins and 2.3GB, and every single query it generated was valid.

With three names it did not even finish, and I got impatient after four hours.
Every pocket is per name, so each new name multiplies the pockets, and the
copies of the map with them.

> [!NOTE]
> This is where everybody else takes a different road.
> [Xsmith](https://doi.org/10.1145/3624007.3624056), Csmith, SQLancer and
> GDsmith keep a symbol table beside the generator, the way a compiler would.
> ISLa and Fandango solve constraints over an untouched grammar. They all get
> valid programs. None of them can tell you which valid programs they never
> made, which is exactly the number we are after.


### Receipts, not pockets

A journey planner has the same problem. The honest model of a rail network is a
copy of every station for every. _damn_. minute of the day. Trivially accurate,
but there's already a RAM shortage, and we ain't got all day to generate a
single query. So journey planners never build it, and neither do we.

Instead of carrying a whole pocket around, every branch of the tree gets a
**receipt** with two lines: the tickets it bought, and the rides it still owes
a ticket for.

One more thing before we read any receipts: **tickets have numbers, not
names**. Within a receipt, the first name you meet becomes ticket #1, the next
new name #2, and the same name always gets the same number. A receipt for
`MATCH (a) RETURN a` and one for `MATCH (b) RETURN b` come out identical, and
the real names are only written on at the very end. A query only ever asks "is
this the same variable?", so this loses nothing, and it is what stops the
multiplication: a receipt does not care what you called anything.

Now let's settle the bill for `MATCH (a) RETURN a`, one branch at a time:

1. `(a)` buys a node ticket. Receipt: **bought #1, owes nothing.**
2. `RETURN a` rides on `a`. Receipt: **bought nothing, owes a ride on #1.**
3. Glue them, left to right. Tickets bought on the left pay for rides on the
   right, and the left bought #1. Receipt: **bought #1, owes nothing.** Valid.

And the broken one, `MATCH (a) RETURN b`:

1. `(a)` buys a node ticket, #1.
2. `RETURN b` rides on `b`, a different name, so a different number: **owes a
   ride on #2.**
3. Glue them. Nobody bought #2. Receipt: **bought #1, owes a ride on #2.** The
   query is finished and still owes something, so it is invalid.

The search builds these receipts from the leaves up, and keeps them cheap:

- It works in rounds, and each round only looks again at rules where some part
  got a new receipt last round.
- A combination that can never be paid for is dropped on the spot, before
  anything is built on top of it.
- Two receipts that no later step can tell apart are merged into one.

Then, for each junction we want, we walk back down and pull out the smallest
valid query that goes through it.

> [!NOTE]
> The lineage, for the curious. Rounds that only revisit what changed are how
> [RAPTOR](https://doi.org/10.1287/trsc.2014.0534), the round based transit
> router, avoids the every-minute copy; database people call the same thing
> semi-naive evaluation. Cheapest derivations of a grammar are
> [Knuth's grammar problem](<https://doi.org/10.1016/0020-0190(77)90002-3>),
> Dijkstra for grammars. Numbers instead of names is
> [data independence](https://doi.org/10.1145/512644.512661). Merging receipts
> is what tabled logic programs call
> [answer subsumption](https://doi.org/10.1007/978-3-642-15675-5_26).

The difference is not subtle. At two variables: 526s down to 19s. At three: from
"I got impatient" to about 2.5mins.

Making it faster also flushed out three bugs where the tool said "no valid query
exists" for a junction that had one. For a tool whose whole pitch is honest
reporting, that is the worst kind of bug, and I am glad the speed work found
them before anyone else did.


## Side Quest: how many tickets are enough?

Every number above came with "at two variables" or "at three variables". The cap
is what makes the search finite. It also begs the question: what would a fourth
variable find that three did not?

This one is a proof, so if you only care about how the queries get made, feel
free to skip to the next section.

If you have ever done a proof by induction, you know the move. Show it for the
base case, show one step, and every bigger case is the same step again. Testing
has the same shape. Say you are testing sums:

```text
a + b + c
a + b + c + d
```

The second one has an extra variable, but if the code computing it is a fold,
it is just one more turn of the same loop. It tests nothing new.

Most GQL tickets behave like that. A rule only ever asks "same ticket or not?",
so two tickets that no rule forces apart can be merged into one, and the query
still drives down exactly the same roads. Keep merging until you can't.

What is left are tickets the standard says must be different, and those come
in lists. In `LET x = 1, y = 2, z = 3` the three names have to be distinct. So
the question becomes: how long a list does any road need?

- The grammar spells a list as a first item, then a road for "another item",
  then a road that ends the list. Driving the "another item" road takes three
  items: one before it, one on it, one to end on. **3 tickets.**
- Driving that same road from every junction includes the one where it leads
  into itself, which takes one more item. **4 tickets.**

No road needs a longer list, so with one ticket per item, 3 tickets drive every
road and 4 drive every road from every junction. Bigger queries can be longer,
but they cannot reach anything new.

Testing people call "we checked up to size n and assume that's enough" a
[regularity hypothesis](https://doi.org/10.1049/sej.1991.0040). Here it gets to
be a theorem instead.

And then we ran one past the bound anyway, because a theorem is only as good as
its assumptions. It caught one:

```text
MATCH (x)-[y]->() YIELD x, y FINISH
```

`YIELD` passes some variables on out of a pattern, and `FINISH` ends the query
without returning anything. This is fine with 4 tickets and refused with 3,
because each item in a `YIELD` list costs two tickets, not one: the variable
itself, and the name it is passed on under. The theorem now counts tickets per
item, so a `YIELD` list needs twice the tickets of any other list, and 3 is the
cap for everything else.


## "Never" is an answer

Some roads cannot be used by any legal trip. A fuzzer never notices these,
because it never notices what it did not do. For us they are the third row of
the report we wanted at the start.

Here is one. The grammar lets a sort key be any value expression, including a
nested query:

```text
MATCH (n) RETURN n ORDER BY EXISTS { MATCH (m) }
```

and the standard's syntax rules then forbid exactly that. So the road exists,
and no legal trip can ever take it. The report says so, and says why:

| road                               | status | why                                                            |
| ---------------------------------- | ------ | -------------------------------------------------------------- |
| a sort key containing `EXISTS {...}` | never  | 14.10 Syntax Rule 4: a sort key may not contain a nested query |

Every road ends in one of three states, a shape borrowed from code coverage
tools ([Bardin et al.](https://doi.org/10.1109/ICST.2015.7102607)): **covered**,
with a query to show for it; **never**, with the reason; or **unknown**, when we
could not decide.

At three tickets, hydradb's 4,540 roads come out as 4,399 covered and 141 never.
Five of those are `YIELD` lists waiting for more tickets. The rest are forbidden
by a syntax rule, like the one above, or by one of our written-down readings of
the standard. And an audit at two tickets had predicted exactly those counts,
before the three ticket run ever finished. That one felt good.


## Side Quest: who checks the generator?

If the generator makes an invalid query and the engine rightly rejects it, the
report blames the engine. That is the fastest way to lose the trust of the
people whose engine you are testing.

So every query passes a second inspector before it goes out: a checker written
separately from the generator, that reads the finished query against the
grammar and the syntax rules straight from their text. Two implementations, one
spec. Nothing goes out that the inspector refuses.

Same instinct as [JEST](https://doi.org/10.1109/ICSE43902.2021.00015), which
runs JavaScript engines against a spec written as executable code and blames
whichever side disagrees, the spec included. And it pays off: some queries
hydradb refused turned out to be refused rightly, because the generator broke a
rule we had not painted yet. Each of those became a rule, not a patch.


## Did we arrive at the right address?

Accepting a query is not the same as answering it right. Parking somewhere is
not the same as parking outside the right house.

So every query now gets a graph to run on, and the answer it must produce
there. The graph is built **from the query**: the generator already knows which
variables are nodes, edges and paths, and their types, so we build a tiny
**witness graph** where a known row has to come back. Build the city around the
trip, then check the trip arrives.

Take the query from the very top:

```text
MATCH (a)<-[e]-(b) RETURN a, e
```

The witness graph is exactly what the pattern asks for, and nothing else:

```text
(n1) <--e1-- (n2)
```

so the answer must be one row, `a = n1, e = e1`. An engine that returns no
rows, two rows, or `n2` is wrong, and we know it without anyone writing an
expected answer by hand. This is
[reverse query processing](https://doi.org/10.1109/ICDE.2007.367896), for graph
patterns: start from the result you want and build the database that produces
it.

For bigger queries the expected answer comes from a reference evaluator written
straight from the standard's rules for what a query means. It is slow and
literal on purpose, the way
[Guagliardo and Libkin](https://doi.org/10.14778/3151113.3151116) did for SQL:
write the semantics down as code, run it against real engines, and let the
standard settle every disagreement.

Against hydradb, this found bugs no amount of "does it parse" testing would
have:

| query       | what hydradb did                                                             |
| ----------- | ---------------------------------------------------------------------------- |
| `( <- ? )`  | the optional edge, "zero or one times", lost its one-time case               |
| `\|+\|`     | `A \|+\| B` should return every match of A and every match of B, duplicates included; hydradb counted it as a union with a remainder |
| `SUM(NULL)` | answered 0, where the standard says null                                     |

Yes, that is our zen friend `<- ?` from earlier, back as a real bug. Each of
these was checked by hand against the text, on a three node graph, before we
called it a bug.

---

## Where this leaves hydradb

Running this against our own engine was humbling, in a useful way. On the first
typed set, hydradb accepted 52% of the queries. Some of the rest were our
generator's mistakes, which became rules. Some were hydradb's parse and planning
gaps, which became fixes. Some were documented deviations, places where hydradb
deliberately does something different and says so in its docs, which is fine,
as long as they are documented.

Today hydradb accepts 73% of the three variable set. Leave out the queries that
hit a documented deviation, and it handles 89% of the rest.

The numbers matter less than the fact that every refusal has a cause attached,
and the list of causes comes from the standard, not from us.

Nothing in here is specific to hydradb. Anything that takes GQL text can be
tested with it, and it already runs against Neo4j. `gql-proof cover` also
measures any existing query suite against the same map: we ran an 11,500 query
suite through it and found 508 roads that our set drives and that suite never
does. And nothing is very specific to GQL either. SQL/PGQ, the graph query part
of SQL, shares GQL's pattern language and is the obvious next city.


## The fine print

This is not a proof that hydradb is correct. Testing every possible query would
be, and every step down from that is a stated **hypothesis**
([Bernot, Gaudel and Marre](https://doi.org/10.1049/sej.1991.0040)): the ticket
cap is enough, the witness graphs are representative, the engine's
answers can be observed as rows and status codes. Each one is marked as proven,
built in, or assumed, and the assumed ones are written down where you can argue
with them.

And where the standard can be read more than one way, we picked a reading, and
wrote that down too.


## Conclusion

We set out to put a denominator under "supports GQL", and along the way we
needed a 1972 parser tester, a 1967 theorem about tree automata, and a train
router. I am sure there are holes we have not found yet.

However, I am quite sure that exposing this to the public will bring in some
extremely valuable scrutiny, and that is exactly what it needs:

- **Our readings.** If you know the text, tell us where we read it wrong.
- **The cutoff argument.** Poke holes in it.
- **Your engine.** Run it. Every false failure is a rule we have not painted
  yet, and every true one is a bug you would rather hear about from us than
  from a user.
- **The open parts.** A catalog (named graphs, graph types, procedures), data
  modification against a real engine, and the syntax rules we do not model yet.
  Contributions very welcome.

The code is at
[github.com/tushar-hydradb/gql-proof](https://github.com/tushar-hydradb/gql-proof).

Thank you for reading.

---

## References

Grammar coverage

- Paul Purdom. A sentence generator for testing parsers. BIT 12(3), 1972.
  https://doi.org/10.1007/BF01932308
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
