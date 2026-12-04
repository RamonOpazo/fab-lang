# fAB design decisions, 2026-12-04: the tightened grammar

Decided in the design sessions of 20 November to 4 December 2026. This note records why the grammar was tightened, what was decided, and what was weighed and rejected. What the language now is, rule by rule, is stated in [`grammar-tightening.md`](grammar-tightening.md); this note gives the reasons, and cites its sections. The spec ([`spec.md`](spec.md)), [`grammar.ebnf`](grammar.ebnf), [`style.md`](style.md) and [`layout.md`](layout.md) are rewritten from the two (step G1). The programs and the prelude in the new syntax are `examples/update/`. The code does not implement it yet (step G2).

It replaces the syntax of the earlier notes, listed in §15. §16, settled after the spec's first rewrite, refines §9–§11: keys as attributes or entries, reach, `&out` and `&in`, and `require`. Their meanings stand unless a section here says otherwise: what a pinch is, what a cascade does, what a twin is, what a place means.

Status words as before: **Decided**, **Open**, **Rejected**.

---

## 1. The principles behind it

**Decided.** The graph calculus was sound; the rest of the language had grown beside it as a parallel syntax. Four sub-languages (terms, brackets, types, records) used the same symbols with different meanings, `:` marked four things, `!` and `+` two each, brackets held five sorts, and every diagram defined was drawn. The tightening follows from four principles:

1. **A bare word belongs to where it stands, and whatever reaches into a graph from outside carries a sigil.** In a graph a bare word is an edge or a node; after a key, a value; in a type's braces, a value or a key. A description reaches the graph only through `.x`, `&m` and `@X`. Once that holds, no other marking is needed.
2. **Punctuation builds the tree and computes nothing.** A symbol is structural, or it is an operator with one position; none is both.
3. **The grammar knows shapes; a table knows the operators,** as Tacet's grammar does. The parser is a permissive superset, and the analyser rejects what the language does not mean.
4. **A model is not a view.** Defining a graph draws nothing; a drawing is a statement of its own.

The test of each decision was whether a reader, and the parser, can tell what a line is from its position and the mark beside it, with no surrounding context. Every reading in the examples was derived that way while the design was made.

## 2. Names

**Decided** (`grammar-tightening.md` §1).

- **Names by shape:** PascalCase a node or a type, kebab-case an edge or a value, `&kebab` a motif, `@X` from the root, `.x` the owner's, `"…"` `$…$` `#…` text, math and colour.
- **Nodes and types share PascalCase, in separate namespaces,** chosen by position: a description writes elements with `.`, so a bare PascalCase there is a type.
- **Edges and values share kebab-case and never one position:** a value never stands in a graph, and an edge never stands bare in a description.
- **`#` starts a colour; named nodes are bare.**
- **A name never starts or ends with `-`.** A kebab name's hyphens are single and inside it. So `-x` is never mistaken for a minus sign, which fAB does not have (a twin is `!`), and `--` is free for comments (§6).

**Rejected.**
- `#A` for named nodes and `:Type`, `:attr` sigils: the sigils marked sorts the position already gives.

## 3. Statements

**Decided** (§2).

- **`:=` defines, `::` types, `:>` draws.** A node is a value of the graph, so it is defined with `:=` as a named value is; `::` is the judgement "belongs to".
- **Each `@X :>` makes one drawing,** and several make several, side by side. A program may define graphs, types and values and draw only some of them, and draw one graph twice under two classes. The schema's `T` (its column types) is defined and never drawn.
- **A motif's defaults and the cases are definitions,** `&zone := { … }` and `&zone/class: flow := { … }`. A motif takes its type with `::` (`&element :: &node | …`) and its table with `:=`, the pair `x :: T := v` already is. Being definitions, they are made once: a program cannot redefine `&zone :=`, so no program silently changes what every drawing starts from. This makes the language safer; a program styles its drawings through their tables (`style: dark`).
- **A statement inside a body is scoped to it:** a token bound in a table, a type defined in a case.

**Rejected.**
- **`:>` for defaults and cases as well as drawings.** It gave `:>` two meanings: repeated on a zone it multiplied drawings, repeated on a motif it accumulated through the cascade.
- **Keywords** (`draw`): fAB has none, and the statement operators are enough.

## 4. Graphs

**Decided** (§3).

- **No zone sort. A node may have an inside;** an edge never has one. `G := …` gives G its inside, `G.A := …` A's, `G := *` none.
- **`@` references from the root, may reference forward, and never creates.** A bare name binds in the node being defined. Containment is a tree. `@G` whole is a member; `@G.A` stays G's.
- **A space composes, and needs an edge on at least one side.** `A B` is an error: two nodes connect only through an edge. Nodes standing apart are separated by `,`.
- **`/` attaches a node at an edge's end,** or a side at a cell's, one level down: `A/f/B`, `k/α/g`. An empty side makes the edge undirected: `f/`.
- **`[f g]` is a loop,** f then g back to f's start; `[f]` an endomorphism; `[f/α g/β]` the loop of cells. The old slash cycle `f/g` was hard to read once nodes were attached inside it, so `/` was left to attach and the loop got its own bracket, freed by bare values (§7).
- **`*` is the null node, a symbol with a meaning of its own,** the only one in the grammar. It attaches as any node: `*/receive`, `close/*`, `*/(id/…)`.
- **`||` separates levels.** Levels are ordered (each is read against the one before), so they are not an "or", and `|` is left to mean only that.

**Rejected.**
- **`A/` for a node standing alone,** proposed to force the comma: the rule that a space needs an edge already forces it.
- **`|` between levels:** it read as a commutative "or".

## 5. Marks and canonical references

**Decided** (§6, §7).

- **Every mark has one position:** `<` a prefix; `>`, `?`, `!` postfixes; `*` and `+` postfix quantifiers, never graph marks.
- **`<(…)` and `(…)>` pinch the left or right ends into one node; `(…)?` and `(…)!` into a choice or a bar.** `f? <(g, h)!` is f ending in a choice, fanning out to g and h, which join at a bar. A kind is always on the right, so the node a fan leaves from is made by the edge before it.
- **`<` and `>` replace `+`,** which was both a pinch (`+(a, b)`) and a reference (`+f+`). On one edge, `<f` and `f>` reach its ends.
- **Every way of reaching a node is valid, and they are aliases:** a named node by its name or any end on it; a pinch whole or by any of its ends (`<(a, m)`, `<a`, `<m`). A pinch is made once, where its edges are declared, so a later `<(a, m)` can only reach it.
- **One form is canonical:** the name; else the composite where several edges start (`<(a, m)`), or end when none start (`(b, n)>`); else the side, `<f` before `f>`. Starts come first, since reading goes left to right.
- **A description using an alias is warned,** *not the canonical reference*, and the warning names the canonical form, so it teaches it. A graph attaches where it reads, so in a graph any end is accepted with no warning.

**Rejected.**
- **Referring to a named node by an end as an error,** the earlier rule: the end is a true name of the node, and the warning teaches without refusing.
- **Requiring the canonical form in descriptions:** `.validate>` says what a reader means.

## 6. Structure, operators and comments

**Decided** (§4, §12).

- **Structural symbols:** `( )`, `[ ]`, `{ }`, `,`, `/`, `.`, `:` and the space. They build the tree and mean nothing on their own. Everything else is an operator.
- **`/` is one symbol, the train,** read by where it stands: attaching in a graph, a value's places after a key, a key path before `:` or at a line's end. Any place may be empty, inside or at the ends, `//` included. In a key path an empty part is an error.
- **`,` is "and", `|` is "or".** `|` never stands between values or a description's arguments.
- **A group distributes under the tight symbols,** and in a description the key's declaration decides how a group is read: against one motif it distributes, against a product it is taken whole.
- **Comments run from `--` to the line's end,** as in Lean, Agda and Haskell, the languages of fAB's readers. `/- … -/` is reserved for block comments. Neither can occur in code, since a name never starts or ends with `-`.

**Rejected.**
- **`//` comments.** A train of empty places is written `//` (`something: //` is three nils), and an arrow with no line `r-arrow//r-arrow`. Any comment opener made of structural symbols collides with a train.
- **`//` with a spacing rule** (a comment only at a line's start or after whitespace): `something: //` defeats it, and the rule would have to be learned.
- **`#`** (colours), **`%`** (free, TeX's, but rejected as ugly), **`;`** (reads as a terminator), **`/:`** (free, but used by no language, and it looks like a key path with an empty part), **`(* *)`** (`(*/(…))` is a group).
- **`=>` for a key's colon:** it is the natural implication, should propositions need one, and it is heavier where keys are densest. `:` became structural instead.

## 7. Values

**Decided** (§9.1).

- **Values are bare.** Brackets were there to tell values from edges, and principle 1 already does: subjects in a description are always sigiled, so a bare word after a key is a value. One rule replaced a sub-language.
- **Glyphs are gone.** `<`, `>`, `|` and `*` are grammar outside brackets, so arrow ends have names (`r-arrow`, `diamond`, `coal`, `hook`). The picture `[>/solid/>>]` was the price; an editor offers what a slot admits, by its type.
- **Nil is nothing written:** an empty place in a train, or a slot that admits nothing left out (`fill: &zone`). Brackets are loops now, so there is no nil literal.
- **No ranges:** a range is a train, `0/1`. A cardinality's end is a **count**, a number quantified: `1`, `1?`, `1+`, `0+`, crow's-foot notation as values.
- **Trains:** values joined by `/`, a tuple or a list by the type. Text, math and colours delimit themselves and are never in a train; a key wanting a colour and a line takes two slots.
- **`!` on a value is its twin** (`statements.md` §28), never a negation.

**Rejected.**
- **Bracketed values** (`[solid]`, `[0.85]`, `[base]`), the r3 design: redundant once subjects are sigiled, and brackets held five sorts.
- **`[]` as nil, and `Reps` / `Multiplicity`** (`[*]`, `[+]` as values): `*` and `+` became quantifiers, and nil needs no spelling.
- **Ranges `[0..*]`.**

## 8. Types

**Decided** (§9.2).

- **A type is a set of values.** It is defined by enumerating its values in braces, as a union with `|`, as a tuple `A/B`, or as a record type by its keys.
- **Every definition makes a new type; nothing is an alias; a type is defined once.** A Text fits a Caption, a Caption does not fit a Text.
- **The postfixes count as a regular expression does:** `A?` zero or one, `A*` zero or more, `A+` one or more, `A!` and its twins; `(A, B)` a product, `(A+)` one or more together. Lists come back as `A*` and `A+`, written as trains.
- **Two types may share a value's name,** since a value is read against the slot it fills: `diamond` is a shape and an arrow end.

**Rejected.**
- **A value belonging to one enumeration only:** it came from bracketed names, which had no slot to tell them apart.
- **`(A...)`** for one or more: `A+` says it, as a regular expression does.

## 9. Motifs

**Decided** (§8).

- **Classes are renamed motifs,** sets of a graph's elements, and `Class` is the type of what a diagram is (`class: flow`). Motifs are sets, classes values; they never share a name.
- **Built-in motifs are found by fab-core from the graph alone, in three groups, with generic names:** by sort (`&node`, `&zone`, `&edge`, `&cell`), by shape (`&stub`, `&loop`, `&bond`), by marker or position (the kinds, `&start`, `&end`, `&hole`, `&canonical`). A kind's keys say what they need by the graph's shape, never in the kind's own words.
- **`&stub`, an edge with an end on `*`,** (keys moved to `&out`, §16) is what a column, a first commit, and a flow's start and stop have in common. It settled three problems at once: a primary key is counted per zone holding stubs, so every table needs one and the database around them never does; `init` is counted per branch that starts from `*`, so a branch forked from another needs none; and "one init per repository" became stateable.
- **`&loop`** is an edge whose two ends are one node; **`&bond`** an undirected edge, which `base` draws with no heads (`arrow: &bond /solid/`) instead of a renderer's special case.
- **Other motifs are unions,** `&element :: &node | &zone | &edge | &cell`.
- **A motif reaches the whole drawing,** at any depth, and `.` narrows it to the owner (`.&edge`, `.User.&edge`). A path filters and never demands (`&zone.id` holds the ids of the zones that have one); a subject reaching nothing is warned. The defaults need this: `&zone := { … }` reaches every zone of every drawing.

**Rejected.**
- **Kind-specific motifs** (`&column`, `&table`): `&stub` is the general case, and a zone holding stubs is a table without a name of its own.
- **`&link`** for an undirected edge: it reads as directional.
- **Names for zones by what they hold** (a table, a container): the counting rule finds them from their subjects.
- **A motif reaching only the owner's elements:** the defaults could not reach members.

## 10. Keys

**Decided** (§10).

- **A key is declared with its subject's motif first, then its slots' types:** `label*: &element Caption?`. A key with a motif only is a flag, true where written; a key with no motif is the owner's own (`axiom*: Proposition`).
- **A key counts its entries with the same postfixes, per zone holding its subject** (revised in §16: per anchor, attributes and entries): none, exactly one, so required; `?` at most one; `*` any number; `+` at least one. The postfixes mean the same on keys and in slots. Required keys state what could not be stated before: every table has a primary key, a repository whose branches are zones has one main.
- **A key a default supplies is `?`,** (replaced in §16: an attribute is one value after the cascade) its count what one description writes; the cascade keeps the last. Required keys are those nothing supplies: facts.
- **The layer decides what several entries mean** (replaced in §16: the postfix decides): a style or a place keeps the last by the cascade, then by source order; a proof keeps every proposition.
- **Keys nest by `/`, entries are not keyed, a path ending in a type admits it** (`axiom/FlowFact`), and **tables compose by juxtaposition** (`dark := base { … }`).

**Rejected.**
- **A key with no postfix meaning "at most once":** under the regular-expression reading it is `?`, and "exactly one" lets the language require.
- **Symbols as flags, negated with `!`** (`[shown!]`): a flag is a key's presence, and `!` only a twin.
- **Keyed entries** (`axiom.[a]`).

## 11. Descriptions and `Layer`

**Decided** (§11).

- **A drawing's table holds the layers,** `class?:`, `style?:`, `place?:`, `proof?:`, which are keys whose types hold keys. Layers are not a syntax of their own.
- **`Layer` is the one name the language knows in the prelude,** as a C compiler knows `main`. A drawing's table and a motif's defaults have no type written, so each is read as a `Layer`. `Style`, `Place` and `Proof` are reached through its keys and stay ordinary types. A prelude without `Layer` is an error in the prelude.
- **The cascade:** `computed < &zone := < the kind's case < the tables composed < @X :>`, and within a layer the narrower subject wins.

**Rejected.**
- **Collecting a drawing's keys structurally,** every key declared with `&zone` as its subject: any record type could add a key to every drawing, and no one could read in one place what a drawing accepts.

## 12. Delimiters, blocks and lines

**Decided** (§5).

- **`( )` a group, and a graph over several lines; `[ ]` a loop; `{ }` a table, an enumeration or a record type.** A description is always a table in braces.
- **A block starts after a line ending in `{`, `(` or a tight `/`,** and nowhere else. Its lines are deeper than the opening line, at one depth; under `(` its line ends are spaces, under `{` each line is an entry, under a key path each line is one entry of the path.
- **A tab in indentation is an error;** between tokens it is whitespace. The formatter indents by four spaces.

**Rejected.**
- **Indented bodies everywhere,** Python's way (r2, r3): braces make a table's extent explicit, the indentation that remains is three cases, and tree-sitter needs a scanner only for them.
- **Counting a tab** as up to the next multiple of four: a file's meaning would depend on an editor's setting.

## 13. The grammar and the lexer

**Decided** (§12).

- **A loose grammar of about a dozen rules:** lines, blocks, statements, entries, sequences, lists, applications, trains and parts, atoms and groups. Two structural symbols fix how far things reach: `,` binds tighter than every loose operator, and a key's `:` looser than `||`, `|`, `==`, `~=` but tighter than the statements.
- **An operator table** gives each operator its role (by spacing: a prefix touches its right, a postfix its left, a loose operator neither), its level, and where it is allowed. No operator is both a postfix and an infix, so a run of touching symbols splits one way. Adding an operator is one row.
- **A state-machine lexer,** as `std.zig.Tokenizer` is: one state per token shape, one byte at a time, no backtracking. The operator table is compiled at `comptime` into its longest-match trie. The lexer knows no indentation: a line end carries the next line's column, and the parser makes blocks. `*` is lexed once, and the parser makes it a quantifier where it touches an atom on its left.

**Rejected.**
- **A grammar that encodes meanings,** as `grammar.ebnf` does today (over thirty rules): every operator grew the grammar.
- **INDENT and DEDENT from the lexer:** whether indentation matters depends on the line before, which only the parser sees.

## 14. Open

What the rewrite does not need, kept in `grammar-tightening.md`'s Open list:

1. How two drawings of one zone are arranged, and how a diagnostic names one.
2. Motifs produced by layers (η's findings, flow's `&dead-end`), and whether a program can define motifs other than unions.
3. Units: without `Length` and `Angle`, units are not checked.
4. Element bundles: a named table composed onto an element.
5. Entries without keys: a failed lemma is reported by its line.

And, as before: what equations mean, and the header's syntax (`statements.md` §22.7), which needs a form in the new syntax before the header is implemented.

## 15. What this replaces

The syntax of these, wherever it differs; their meanings stand unless a section above changes them:

- **[`spec.md`](spec.md):** the whole surface syntax (names, statements, chains, markers, values, types, layers, kinds and cases), rewritten in G1.
- **[`grammar.ebnf`](grammar.ebnf):** replaced by the loose grammar and the operator table (§13).
- **[`joining.md`](joining.md):** `+` as pinch and reference (now `<`, `>`); `*` touching as a marker (now a node attached by `/`); cycles by slashes (now `[ ]`); `#` for named nodes. Pinches, the typed space and the label join stand.
- **[`statements.md`](statements.md):** §2 (values and the bracket token); §3 (`|` between levels, now `||`); §5.3 (markers); §6 (classes, now motifs); §21–§24 where they write types, records, layers, kinds and cases in the old syntax (`:Type`, `:attr`, `G :kind [flow]`, `&zone :kind [k] :> { … }`, now `&zone/class: k := { … }`); §28 where it writes twins in brackets (`[30!]`, now `30!`); the canonical-reference errors of §22.10 and step 9c2 (now aliases and a warning, §5 above).
- **[`style.md`](style.md):** values in brackets and arrow ends as glyphs (now bare, and named).
- **[`layout.md`](layout.md):** values in brackets and compass letters (`[S]`, now `south`).

## 16. Attributes, entries and reach

Settled after the spec's first rewrite, from what its examples left in tension: when a key's writings override each other and when they add up, and when what is written for a zone reaches what it holds.

**Decided.**

- **A key's postfix says what it is.** None or `?`: an **attribute**, one value per subject, required or optional. `*` or `+`: **entries**, a list per subject, zero or more, or one or more. The key's postfix counts entries; a slot's quantifier lies inside one value: `theme: &zone Style*` is one list, which a later writing replaces, while `uk*: ( &out+ )` is a list of keys, each a group.
- **A key's subject.** A key declared with a motif, then value slots (`label: &element Caption?`, `cardinality?: &edge Cardinality`), is about each element of the motif. A key of motifs only (`pk: ( &out+ )`, `init?: &stub`, `hide*: &node`) states a fact about its elements, and its subject is their anchor (below). A key with no motif is the owner's own (`axiom*: Proposition`).
- **Attributes resolve by the cascade.** A later layer overrides; within a layer the narrower subject wins. In one table, an attribute written twice for one subject at one specificity is *given too often*, except that a table-valued attribute composes: `style: dark` and the `style/label:` lines after it are one `Style`, and two `Style` tables composed are a `Style`, so typing stays strict. The proof layer resolves its attributes the same way: `cardinality: .parent 0+/1?` overrides `cardinality: .&edge 0+/1`.
- **Entries add up,** in every layer.
- **Reach is inheritance.** A binding reaches what its subject reaches, and nothing passes down otherwise. In `@Db :>`, `class: . schema` (or `class: schema`) is Db's alone; `class: &zone schema` every zone of Db's drawing, Db included; `class: .&zone table` Db's members only. A table bound to a zone describes that zone's drawing, so its motifs reach the zone's members as they would written there: `style: dark` gives every zone in Db dark's fill. A member's layers come after its containers', so its own drawing wins.
- **`.` alone is the owner,** for when the subject should be written.
- **A case sets the class of what its zone holds, never its own:** `class: .&zone table` in schema's case. A case's `class` reaching its zone (`.`, `&zone`) is *case sets its own class*, since a case could then change the class that chose it. Classes resolve from the outermost zone in.
- **Levels shown as classes.** A schema's members are tables: the schema case makes them so, the table case draws them as tables and admits the keys. `table` joins `Class`. Git's case makes its members git histories, so branches are drawn as Repo's.
- **Motifs are not plain types.** A plain type is checked against a value's shape; a motif against the graph, by two tests: **membership** (is the element in it) and **coherence** (does a group share one **anchor**). The anchor is the zone holding the element, for every motif but `&out` (the node the edge leaves) and `&in` (the node it reaches). A group of several anchors is *group without one anchor*: `uk: (.User.id, .Tag.id)`. Each motif is defined by both tests, so motifs stay a fixed set the language defines.
- **`&out` and `&in`,** by position, relative to a node X: `.X.&out` is the edges leaving X, from its node in the graph holding it and, for a zone, from its inside's start; `.X.&in` the edges reaching it. They are measured from X, as `&start` is, so `.Membership.&out` reaches foreign keys written in Db; a path itself still only goes inside.
- **A key is a family of edges out of one table,** mono taken together: `pk: ( &out+ )`, `uk*: ( &out+ )`. Columns and foreign keys mix (Membership's key may be `(user, org)`). A key is written from where its edges are: `uk: .(user, org)` in Db, `uk: .User.(email, nick)`; its anchor is the table. `pk: &zone.id` gives each table its own `id`, each table its own anchor.
- **A fact is admitted by its anchor's class,** so Db's proof states its tables' keys, which the table case admits.
- **A required key is required at every anchor** whose class admits it and that has an element of its motif: `pk` at every table, `main` at a repository holding branches, never at a branch.
- **`require*: Proposition`,** the third list of `Proof`, written only in a case: the class's rule, checked for every zone of the class, *requirement broken* when false. An axiom is trusted, so it cannot reject a drawing; a lemma is optional, so it cannot require one. What propositions can say waits for η.
- **A cardinality is one value, a train of two counts:** `Cardinality :: Count/Count`, the schema case's type, written `0+/1?`, the source's end first.
- **Lemmas are never required;** a lemma given must pass. Only axioms satisfy a required key. `init` is derivable, so `init?: &stub`.
- **From the examples' review:** a loop exposes its start, so `/` attaches to it and a pinch gathers it (`[declined/Waiting retry]`, `Comment/(…, [parent])`), as the old chains did; a token is a value in the drawings its table applies to; a cell `f/α/g` warns nothing, since f and g are its sides.

**Rejected.**

- **Counting every key per zone,** the first draft: `cardinality: &edge …` and `.parent …` contradicted each other instead of the narrower overriding, and `style: dark` with `style/label:` lines were two entries of a key allowed one.
- **The declaration's shape deciding attribute or fact** (a motif with values, against a motif alone): the postfix already says it.
- **Attributes always inherit, entries never:** a zone's label would caption every member, and `pk: &zone.id` written in Db must reach its tables.
- **An inheritance flag on keys:** `.` against a motif says it.
- **`&child`, `&member`:** `.&zone` is a zone's members.
- **A motif splitting by counted zone** against a product slot: the anchor makes it unneeded.
- **`&leg`** (a cone's or a span's), **`&column` and `&field`** (a schema's words), **`&exit`** (a flow's), **`&outgoing`** (longer, says no more).
- **Paths through foreign keys** (`.Membership.user` for an edge written in Db): a path would mean two things.
- **A class's rule as an axiom or a lemma.**
- **A cardinality as two arguments** (`cardinality: .e 0+ 1?`): one value of the edge, so one train.
