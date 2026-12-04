# fAB — edge notation spec

Oct 20, 2026 · @Ramon

**Revision of 4 December 2026.** This spec was rewritten from the tightened grammar, [`grammar-tightening.md`](grammar-tightening.md), whose reasons and rejected alternatives are the decision note [`tightening.md`](tightening.md). The earlier notes, [`joining.md`](joining.md), [`statements.md`](statements.md), [`style.md`](style.md) and [`layout.md`](layout.md), keep the reasons for what this revision did not change, in their own syntax. The implementation follows the revision of 1 November and the steps after it; step G brings it to this one. The programs and the prelude in this syntax are in [`examples/update/`](../examples/update/).

## Principles

fAB describes a diagram by its edges. Nodes need never be written: they are derived from how the edges are glued together.

- **Edges are primary.** Every edge is declared by name, and a name denotes exactly one edge.
- **Nodes are derived.** Each edge has two ends, its start and its finish. A node is a class of ends that the syntax glues together. A node may be named (`A`), but never needs to be.
- **Honesty rule.** Every edge has a name, and every node is a quotient. No construct creates an anonymous edge.
- **Collapses are written.** Anonymous ends become one node only where a pinch says so. A space joins one end to one end, a slash attaches a written node, a loop closes on its start, and nothing merges silently.
- **Declare once, refer backwards.** A bare name in a graph declares, or refers to something declared before it. Only `@`, from the root, reaches forward, and it never creates.
- **A model is not a view.** Defining a graph draws nothing. A drawing is a statement of its own, `@X :> { … }`, and one graph may be drawn several times.
- **Describe once, draw what fits.** A program states the whole system of relations once, at every level. A drawing shows the part of it that its class can show: a flow has cells like any diagram, and draws none of them.
- **Structure, then data about it.** Definitions build the structure. Descriptions give it data: how it looks, where it goes, what holds in it. Data never changes structure.
- **Topology, not geometry.** fAB says what connects to what. Nothing in the language names a direction on the page except the place layer, which exists to.
- **A bare word belongs to where it stands.** In a graph a bare word is an edge or a node; after a key, a value; in a type's braces, a value or a key. Whatever reaches into a graph from outside carries a sigil: `.x`, `&m`, `@X`.
- **Punctuation builds the tree, and each mark has one position.** A symbol is structural or an operator; an operator is a prefix, a postfix or loose, never two of them.

## Programs

### Statements

A program is a sequence of statements, one per line, unless a delimiter opens a block (see Lines and blocks). Each statement has one loose operator, and three do all the work: **`:=` defines, `::` types, `:>` draws.**

| Statement                   | Says                                                          |
| --------------------------- | ------------------------------------------------------------- |
| `G := …`                    | defines a node by its inside: a graph                         |
| `G.A := …`                  | defines the inside of G's node A                              |
| `x :: T := v`               | defines a value of type T; `x := v` reads the type from v     |
| `T :: { … }`                | defines a type by its values, or a record type by its keys    |
| `T :: A \| B`, `T :: A/B`   | defines a type as a union, or as a tuple                      |
| `&m :: &a \| &b`            | defines a motif as a union of motifs                          |
| `&m := { … }`               | defines the defaults of every element of &m                   |
| `&zone/class: k := { … }`   | a case: the defaults of the zones whose class is k            |
| `@X :> { … }`               | draws X, described by the table                               |

- **`:=` binds a name to what it is.** A node is a value of the graph, so it is defined as a named value is. `::` is the judgement "belongs to": a value to its type, a type to the set its body makes. `:>` reads "then": X, then drawn so.
- **Every definition is made once.** A node, a value, a type, a motif's defaults and a case are each defined once (*defined twice*), and the prelude's come first. A program cannot redefine `&zone :=`: what every drawing starts from is fixed, and a program styles its drawings through their tables.
- **Definitions draw nothing. Each `@X :>` makes one drawing of X,** and several make several, side by side: one graph may be drawn as a flow and as a category. A node never drawn, such as a schema's column types, is still defined, and reached with `@`.
- **A statement starts its line, and its operator is loose:** `G := f`, never `G:=f`. A key's colon touches its key: `label:`.
- **A statement inside a body is scoped to it:** a token bound in a table (`ink := #333333`) binds for what the table applies to, and a type defined in a case exists for that class only.

```
Order := */receive/Received validate? <(yes/Accepted ship/*, no/Rejected notify/*)

@Order :> {
    class: flow
    style/label: .<(yes, no) "Valid?"
}
```

### Names

**Names are read by shape.** The lexer reads shapes, not sorts; the parser and the analyser give the sorts.

| Shape              | Is                                                              | Example                         |
| ------------------ | --------------------------------------------------------------- | ------------------------------- |
| `PascalCase`       | a node in a graph; a type in a type position                    | `User`, `Caption`               |
| `kebab-case`       | an edge in a graph; a value after a key or in a type's braces   | `writer`, `solid`, `dark`       |
| `key:`, `key/`     | a key taking arguments; a key path opening the keys inside it   | `label:`, `style/`, `axiom/pk:` |
| `&kebab-case`      | a motif: a set of a graph's elements                            | `&edge`, `&stub`, `&choice`     |
| `.x`               | an element of the description's owner                           | `.User`, `.(user, org)`         |
| `@X`               | a node from the root                                            | `@T.UUID7`, `@Db`               |
| `"…"`, `$…$`, `#…` | text, math, a colour                                            | `"users"`, `#1f2328`            |
| `1`, `0.5`         | a number                                                        | `0.85`, `4!`                    |
| `*`                | the null node                                                   | `*/init`, `close/*`             |

- **A name's body** is letters, digits, `_`, `'` and non-ASCII characters, with single hyphens inside. `PASCAL` starts upper case; `KEBAB` starts lower case, with `_`, or with a non-ASCII letter, so `α` and `h'` are edge names. Greek letters are names like any other.
- **A name never starts or ends with `-`,** and never holds `--`, which starts a comment. So `-x` is never a minus sign: there are no negative numbers, and a twin is written `!`.
- **Nodes and types share PascalCase, in separate namespaces chosen by position.** A graph holds nodes, and a type position holds types. In a description an element is always written with `.`, so a bare `PascalCase` there is a type. `T := UUID7, Text` makes nodes; `@T.Text` is not the type `Text`.
- **Edges and values share kebab-case, never in one position.** A value never stands in a graph, and an edge never stands bare in a description.
- **A case mistake is a name error,** reported where the name is (*no node `user`*), not a lexing failure.
- **`#` starts a colour.** Named nodes are bare.
- **`*` is the one symbol with a meaning of its own: the null node.** Where an atom goes, `*` is the null node (`*/f` is the null node, `/`, `f`). Touching a type or a key on its left, it is the quantifier "zero or more" (`label*:`, `A*`). In a graph it is only ever the null node.
- **Derived nodes.** Comments in this spec write unnamed nodes as N1, N2, … and junctions as ◇. These are labels for derived nodes, not syntax.

### Punctuation

**Structural symbols build the tree and mean nothing on their own:** `( )`, `[ ]`, `{ }`, `,`, `/`, `.`, `:` and the space. Everything else is an operator, from the operator table (see The grammar).

| Symbol    | Spacing           | Relation                                                         |
| --------- | ----------------- | ---------------------------------------------------------------- |
| `/`       | tight             | a train: in order, each touching the next                        |
| `.`       | tight             | a path: a part of its container                                  |
| `:`       | touching its left | a key: what follows is its arguments                             |
| `,`       | loose             | and: the parts exist at the same time                            |
| the space | loose             | then: in a graph, composition; between arguments, the next one   |

The loose operators relate what the structure built:

| Operator   | Relation                                     |
| ---------- | -------------------------------------------- |
| `\|`       | or: one of the alternatives, in types        |
| `\|\|`     | the next level, in graphs                    |
| `==`, `~=` | an equation, in propositions                 |

- **`/` is one symbol, the train, read by where it stands.** In a graph it attaches a node to an edge, or a side to a cell. After a key it joins the places of a value (`/dashed/r-arrow`, `0/`, `1/2`). Before a `:`, or at a line's end, it is a path of keys (`proof/axiom/pk:`, `style/`). Any place of a train may be empty, at the ends or inside: `f/`, `/solid/`, `r-arrow//r-arrow`, and `//`, three empty places. A key path reaches its key by every part, so an empty part there is an error (*key with an empty part*, `style/: dark`).
- **`.` is tight as `/` is,** and may start a path from the owner: `.Main.init`, `.(user, org)`.
- **`:` touches the key it ends,** and is followed by a space, a line end or the first argument. `::`, `:=` and `:>` are taken whole, by longest match, and are loose: `label::` is a statement operator touching its left side, an error, never a key and a colon.
- **`,` is "and".** In a graph, `(f, g)` is a group of elements side by side, all present; in a description, several subjects at once; in a type, a product (an A and a B together).
- **`|` is "or",** and only in types: `A | B` is an A or a B. It never stands between values, which are enumerated in braces, nor between a description's arguments.
- **A group distributes under the tight symbols:** `A/(f, g)` is `A/f, A/g`; `(f, g)/B` is `f/B, g/B`; `@G.(A, B)` is `@G.A, @G.B`.
- **A group in a description is read by the key's declaration** (see Keys): against a slot of one motif it distributes, so `label: (.yes, .paid) "yes"` is two entries; against a product slot it is taken whole, so `uk: .User.(email, nick)` is one key over two columns.

### Lines and blocks

| Delimiter | Holds                                                                      |
| --------- | -------------------------------------------------------------------------- |
| `( )`     | a group; a graph spanning lines                                            |
| `[ ]`     | a loop                                                                     |
| `{ }`     | a table (a drawing's, or a named one); an enumeration; a record type       |

- **A statement is one line, unless it opens a block.** A graph spanning lines is wrapped in `( )`. A description is always a table in `{ }`; `@X :> {}` is a drawing with nothing added.
- **A block starts after a line ending in `{`, `(` or a tight `/`,** and nowhere else. Its lines are deeper than the line that opened it, all at one depth, and it ends at the first line that is not deeper, which for `{` and `(` begins with the closer.
- **A block's lines follow what opened it.** Under `(`, a line end is a space, so a graph reads as if written on one line, its branches separated by the commas they always have. Under `{`, each line is an entry. Under a key path ending in `/`, each line is one entry of that path: `style/` then `label: .User "users"` on the next line is `style/label: .User "users"`.
- **There are no empty statements:** `G := ()` is an error. `{}` is an empty table, a value.
- **A tab in indentation is an error** (*tab in indentation*): what looks deeper in one editor would not in another. Between tokens a tab is whitespace. The formatter indents by four spaces.
- **Comments run from `--` to the line's end,** as in Lean, Agda and Haskell. `/- … -/` is reserved for block comments. Neither can occur in code, since a name never starts or ends with `-`. `//` is no comment: it is a train of three empty places.

```
Order := (
    */receive/Received validate? <(
        yes/Accepted ready/Ready close/*,
        no/Rejected notify/*
    )
)

@Order :> {
    class: flow
    style/
        label: .Received "Order received"  -- one entry: style/label:
}
```

**The header** holds a file's general rules, applying to every drawing in it: the class of its graphs, whether its proofs are strict, how errors are treated (`warnings`, `broken`). The same rule may be written at three levels, and the most specific wins: **command line < header < local**. The command line follows shell conventions, derived from the header's definition: `fab check db.fab -H class=schema -H strict -H warnings=error` (`statements.md` §22.7). The header's syntax in this grammar, its boundary, and a flag forcing a rule from the command line are open.

## Graphs

### Nodes and edges

A graph has two sorts, nodes and edges, both written bare: `A/f/B` is f : A → B.

```
G := f              -- f : N1 → N2
G := f g h          -- f : N1 → N2, g : N2 → N3, h : N3 → N4
G := f, g           -- f : N1 → N2, g : N3 → N4
G := A/f/B          -- f : A → B
G := <(g, h)        -- a fork: g and h both start at one node
G := (f, g)> h      -- a join: f and g end where h starts
G := f (g, h)       -- error: one end on the left, two on the right
```

- **A bare kebab name declares an edge.** Writing the same bare name twice is an error; an edge is reached again through its ends, `<f` and `f>`.
- **A bare PascalCase name is a named node,** made at its first use; repeating the name glues: `U/f/V, U/g/W` forks at U.
- **Edge and node names are local to the node being defined,** so two graphs may each have their own `f` or `A`.

| Construct  | Name           | Meaning                                                                           |
| ---------- | -------------- | --------------------------------------------------------------------------------- |
| `s t`      | composition    | the one end on the right of s and the one end on the left of t become one node    |
| `s, t`     | side by side   | s and t, sharing nothing                                                          |
| `( … )`    | grouping       | groups a graph; `f (g h)` is the same as `f g h`                                  |
| `A/f`      | attachment     | a written node at an edge's end                                                   |
| `[ … ]`    | loop           | a composition closed back on its start                                            |
| `\|\|`     | levels         | the next level, one dimension up                                                  |

### Composition

**A space is typed.** Every graph has a left side and a right side, each holding the ends a neighbour can attach to (see Interfaces). A space joins exactly one end to exactly one end, so `f (g, h)` is an error: one against two. Several ends become one only through a pinch (`<`, `>`, `?`, `!`), which is how a collapse is declared.

**What meets at a space is edge ends.** Each side of a space is an edge end, possibly already sitting on a node: a pinch, or a named node attached by `/`. The node where they meet carries what each side brings: at most one name, and kinds that agree (see Where nodes meet). A node on its own (`A`, `*`, `@G`) never stands beside a space: `A f` is an error, written `A/f`, and two nodes are connected only through an edge, so `A B` is an error too. Nodes standing apart are separated by `,`.

**Precedence,** tightest first:

1. marks touching an atom: prefixes (`<`, `@`) and postfixes (`>`, `?`, `!`, and the quantifiers `*`, `+` in types);
2. the tight symbols `/` and `.`, read left to right;
3. the space;
4. the comma;
5. the loose operators `||`, `|`, `==`, `~=`, each at one level, mixed only through a group;
6. a key's `:`;
7. the statements.

So `f g/h` is `f (g/h)`, `@A.f>` is the finish of A's f, `x || y, z` is `x || (y, z)`, and `axiom: .a == .b` is one entry. A group isolates what it holds and stands as one element.

**Whitespace decides attachment.** A mark touches what it changes; a loose operator touches neither side.

| Written       | Meaning                                                 |
| ------------- | ------------------------------------------------------- |
| `f? <(g, h)`  | a choice node at f's finish, where g and h start        |
| `f?<(g, h)`   | error: `?` and `<` touch each other, nothing between    |
| `<(f, g)`     | the starts of f and g pinched into one node             |
| `<f`          | the start of f; `< f` is an error                       |
| `*/f`, `f/*`  | a null node holding the start of f, or its finish       |
| `* f`, `f *`  | error: `*` is a node, and a node takes a slash          |
| `f / g`       | error: `/` is tight                                     |

### Attachment: `/`

`/` attaches a written node at an edge's end: before the edge, at its start; after it, at its finish. A train alternates nodes and edges.

| Written           | Meaning                                    |
| ----------------- | ------------------------------------------ |
| `A/f`             | f : A → N1                                 |
| `f/B`             | f : N1 → B                                 |
| `A/f/B`           | f : A → B                                  |
| `f/B g`, `f B/g`  | f : N1 → B, g : B → N2: a path through B   |
| `f/B/g`           | the same, warned: write `f/B g` or `f B/g` |
| `<f/g`, `g/f>`    | g starts at f's start; g ends at f's finish |
| `<f/g/f>`         | g, parallel to f                           |
| `*/f`, `f/*`      | f starts at a null node; f ends at one     |

- **The nodes in a train** are named nodes, references to ends (`<f`, `f>`, `<(a, m)`), nodes from the root (`@G`, `@G.A`) and `*`. A named node needs nothing before it; a reference needs its edges declared before it.
- **A node continues with a space,** as any end does: `receive/Received validate` is a path through Received, and `g/<f h` continues from f's start.
- **Two edges never touch a `/`:** `f/g` is an error, since `/` attaches a node. A loop is written `[f g]`.
- **A node between two edges is attached to one of them.** `f/B g` and `f B/g` say the same, a path through B, and either reads as an edge, then where it goes; `f/B/g` is legal, and warned, *node attached on both sides*, since the train hides which edge the node belongs to.
- **An edge outside a loop starts and finishes at different nodes.** `A/f/A` is an error, *loop outside brackets*: an edge that returns to its start is written `[A/f]`. So whether an edge is a loop is read from its brackets, never found by following names.
- **Two notations, one graph.** `f, <f/g/f>` is `<(f, g)>`, and `a/N b` is `a N/b`. Both are legal, and each puts a different thing first.
- **`/` distributes over a group:** every branch is joined to the same node. `X/(g1, f, g2)` means `X/g1, X/f, X/g2`, and `f>/(p1/g1>, p2/g2>)` means `f>/p1/g1>, f>/p2/g2>`. Every branch lands on a written node, so no anonymous ends merge and no pinch is needed: gluing to a node distributes over the comma, as pushouts commute with coproducts.
- **A group is never attached to a group:** `(f, g)/(h, k)` would glue many ends to many, a collapse nobody wrote.

### Loops: `[ ]`

**A loop is a composition closed back on its start.** Inside the brackets the space keeps its meaning; the last finish meets the first start, as a space would join them.

| Written         | Meaning                                              |
| --------------- | ---------------------------------------------------- |
| `[f]`           | f : N → N, an endomorphism                           |
| `[f g]`         | f : N1 → N2, g : N2 → N1                             |
| `[f g h]`       | a directed triangle: h closes on f's start           |
| `[A/f B/g]`     | f : A → B, g : B → A                                 |
| `[f/Z g]`       | f : N1 → Z, g : Z → N1                               |
| `[A/f]`         | f : A → A                                            |
| `[A/f/B]`       | error: the loop closes A onto B, two names for one node |

- **A loop exposes its start on its left, and nothing on its right.** So `h [f g]` ends h at f's start, and in `f? <([b], e)` the pinch puts the loop b on the choice; `[f g] h` is *nothing to join*. To continue from another node of the loop, use a comma and a reference: `[f g], f>/h`.
- **A loop starts and finishes at one node,** and closing is a meeting, so its labels must agree: a loop whose first start and last finish carry two names, or two kinds that disagree, is an error where it closes.
- **`[f]` is not a special case:** it is `f` closed on itself, its start and finish one node.
- **A pair through two existing nodes** is two attachments: `<f/m/g>, g>/n/<f`.

### Undirected edges

An empty place at the end of a train makes its edges undirected: the edge is its own way back.

```
G := f/              -- f connects N1 and N2, in no direction
G := f/ g/           -- two undirected edges in a path
G := A/f/B/          -- undirected f between A and B
G := [f/ g/ h/]      -- an undirected triangle
```

- The ends are still distinguished by position: `<f` is the end written first and `f>` the end written second. References and gluing work as before.
- An undirected edge is in the motif `&bond`, which `base` draws with no heads, `arrow: &bond /solid/`. Giving it a head is an error: the drawing would show a direction the relations don't have.
- After a group there is no train to end: `(f, g)/` and `(f g)/` are errors.
- Cells may be undirected too, spelled the same way: `f/α/g/` (see Levels).

### Pinches and kinds

Every node has exactly one kind: plain, choice ◇, parallel ‖ or null ⊙. Choice and parallel are written where flow arrives, on the right: after a single edge (`f?`) or after a group (`(a, b)?`). Null comes only from `*`, and a named node is always plain. A node whose kind nothing sets is plain.

| Mark | Position | On a group                                   | On one edge                                 |
| ---- | -------- | -------------------------------------------- | ------------------------------------------- |
| `<`  | prefix   | `<(f, g)`: the starts meet in one node       | `<f`: a reference to f's start              |
| `>`  | postfix  | `(f, g)>`: the finishes meet in one node     | `f>`: a reference to f's finish             |
| `?`  | postfix  | `(f, g)?`: the finishes meet in a choice     | `f?`: f, declared, ends at a choice         |
| `!`  | postfix  | `(f, g)!`: the finishes meet in a parallel bar | `f!`: f, declared, ends at a bar          |

`<` and `>` are structural, so they have both sides. `?` and `!` are flow, and flow has a direction: a kind is written where flow arrives, so a decision is reached by its edge and a merge by its branches.

> A pinch merges one side of a group into a single node. It is the only way anonymous ends merge, so every collapse is written.

- **On a group,** the start of every branch, or the finish of every branch, becomes one node. Only the first node of each branch is pinched at the start, and only the last at the finish; inner nodes of a path stay separate.
- **A decision or a fork is a kind after an edge, then a pinch.** `f?` ends f at a fresh choice node, and `f? <(g, h)` starts g and h there. Likewise `f! <(g, h)` forks, and `(a, b)! <(c, d)` is one bar that joins and forks. Since the kind is on the node, the branches may also be written apart: `f?, f>/g, f>/h`.
- **A kind is set where its node is made.** `f?` on an edge declared earlier would change the kind of a node that already exists: *kind on a reference*. Write `f?` where f is declared.
- **On one edge, `<` and `>` are references.** `<f` is f's start and `f>` its finish, and `<(f)` is `<f`. A reference is a node, so it takes a slash: `f> g` is an error; write `f>/g`.
- **A single edge has one side.** `<f>` and `<(f)>` are errors. A group may be pinched on both sides: `<(f, g)>`.
- **An edge's first declaration fixes its ends.** Later lines may reach f's nodes and attach new edges there, never change them: no merge, no kind, no pinch makes new structure at an edge already declared.
- **A pinch over new edges declares them,** and makes its node. Over edges declared earlier it can only reach a node they already share: `<(a, m)` in a later line reaches the node where a and m start; if they start apart, it is *pinch of declared edges*, since a pinch never merges two existing nodes by surprise.
- **A pinched node continues with a space,** like any end: `f <(g, h)`, `(f, g)> h`.

```
Pair := <(f, g)>             -- a parallel pair f, g : A ⇉ B
Sq   := <(f h, g k)>         -- a square: two paths from one start to one finish
G    := f? <(g, h)? k        -- decision, two branches, merge, continue
G    := f! <(g, h)! k        -- fork, two parallel branches, join, continue
G    := (a, b)> <(c, d)      -- a bowtie: a and b end where c and d start
```

**Mathematical reading.** A group `(f, g)` is a coproduct, its ends side by side. In cospans of finite sets every point carries a special commutative Frobenius structure: merging n ends into one is its multiplication, and splitting one into n its comultiplication. A pinch is that structure, written; composition never applies it silently. `<( … )` is the topologists' wedge sum, pieces glued at one point; `<( … )>` glues both ends, which is parallel composition.

### Where nodes meet

When a space, a slash or a loop's closing joins two sides, the node they meet at carries what each side brings:

| Side                                                     | Brings                        |
| -------------------------------------------------------- | ----------------------------- |
| a free end, or a `<` or `>` pinch                        | nothing                       |
| on the right only: `f?`, `f!`, or a `?` or `!` pinch     | its kind                      |
| an end attached by `/` to a named node, or to `@G`       | that name, and the kind plain |

A null node never meets anything: `*` exposes nothing (see Interfaces).

> The node may have at most one name, and its kinds must agree.

| Written                       | Meets             | Result                                                     |
| ----------------------------- | ----------------- | ---------------------------------------------------------- |
| `f g`                         | nothing, nothing  | a fresh node                                               |
| `f? <(a, b)`                  | choice, nothing   | a choice node                                              |
| `receive/Received validate`   | name, nothing     | Received                                                   |
| `validate/Valid <(yes, no)`   | name, nothing     | a fan out of Valid                                         |
| `(a, b)> <(c, d)`             | nothing, nothing  | the bowtie                                                 |
| `(a, b)! <(c, d)`             | parallel, nothing | one bar that joins and forks                               |
| `(a?, b!)>`                   | choice, parallel  | error: kinds disagree                                      |
| `f? Valid/yes`                | choice, plain     | error: a state is not a decision; put an edge between them |
| `a/A B/b`                     | two names         | error: one node, one name                                  |

Mathematically, the labels form a partial commutative monoid with "nothing" as its unit. A space is a pushout along one node, and it is defined exactly when the join of the two labels is.

### Null nodes: `*`

`*` is a node with no name. It behaves like a named node with one difference: it is **private to one graph term**. Each `*` is a fresh null node, attached with `/`, and holds the ends on the side of the term it touches: a start if they leave it, a stop if they arrive.

```
G := */f g h/*             -- a path from a start to a stop
G := (*/f, */g)> h         -- two starts, joined where h starts
G := */(f, g)              -- one start, two edges leaving it
G := f? <(yes, no)/*       -- a decision, both outcomes ending at one stop
```

- **A node, so a slash.** `* f`, `*f` and `f *` are errors.
- **One side.** `*/` distributes over a group as `A/` does, and every free end it reaches lands on the one null node; closed branches are skipped, as when ends are counted. A null node holding ends on both sides would be neither a start nor a stop: `f/*/g` is an error, and so is a lone `*`, which holds none. Both ends of one edge null, `*/f/*`, says nothing.
- **Private.** Nothing glues to a null node and nothing refers to it: `k f/*, j/f>` is an error. Descriptions still reach it through an edge, as `<f` or `f>`.
- **It leaves the interface:** `f/*` exposes nothing on its right, so `f/* g` is *nothing to join*, and so is `h */(f, g)` on its left.
- **An edge with an end on `*` is a stub** (the motif `&stub`): a table's column, a history's first commit, a flow's start or stop.

`<(f, g)` and `*/(f, g)` are the same graph, two edges from one node. They differ in the interface: a pinch's node stays open, and `h <(f, g)` attaches to it; a null node is sealed, and drawn as a dot.

### Interfaces

Every graph term has a left side and a right side. Each side holds what a neighbour can attach to: open edge ends, or one node that ends already sit on. A space needs exactly one on each side it joins.

| Term                                 | Left side                       | Right side                  |
| ------------------------------------ | ------------------------------- | --------------------------- |
| `f`                                  | f's start                       | f's finish                  |
| `s t`                                | the left of s                   | the right of t              |
| `s, t`                               | the left of s and of t          | the right of s and of t     |
| `<(s, t)`                            | one pinched node                | the right of s and of t     |
| `(s, t)>`, `(s, t)?`, `(s, t)!`      | the left of s and of t          | one pinched node            |
| `f?`, `f!`                           | f's start                       | f's finish, with its kind   |
| `A/f`, `<f/g`                        | A; f's start                    | f's finish; g's finish      |
| `f/B`, `g/f>`                        | f's start; g's start            | B; f's finish               |
| `A/f/B`                              | A                               | B                           |
| `*/f`, `*/(f, g)`                    | nothing                         | f's finish; both finishes   |
| `f/*`, `(f, g)/*`                    | f's start; both starts          | nothing                     |
| `f/`                                 | f's first end                   | f's second end              |
| a loop: `[f g]`, `[A/f B/g]`         | its start: f's start; A         | nothing                     |
| `A`, `@G` alone                      | a lone node: it may stand as a whole branch, never beside a space | |

- **One to one.** `f (g, h)` and `(f, g) h` are errors: pinch the group, `f <(g, h)`, `(f, g)> h`.
- **Ending a branch.** A branch ends with `*` (a stop) or with a loop, and then exposes nothing on that side. Those branches are skipped when ends are counted, so `(f/*, g) h` attaches h to g only; it warns, because the space reads as joining the group. Write `f/*, g h`. A loop still exposes its start on the left, so a pinch gathers it: in `f? <([b], e)`, b loops on the choice. A branch that ends on a node (`k/<f`, `x/Done`) still exposes that node.
- **Nothing to join.** A space with nothing on one side is an error: `[f g] h`, `f/* g`, `(f/*) g`. Use a comma for separate pieces.
- **Lone nodes.** `T := UUID7, DTZ` is a discrete graph: nodes and no edges. In a group, a lone node exposes nothing on either side, so a space beside the group warns as for a stop: `(f, A) g` is `f g, A`.

### Named nodes

A named node is written bare, `A`: it adds no edge, and names the node an edge is attached to with `/`. Categorically it is the identity on A. In category theory a node's name is usually only a label, given by the style layer; a named node is for when the structure itself needs to say "this same node" twice.

```
G := A/f/B                          -- f : A → B
G := A/f g/C                        -- f : A → N1, g : N1 → C
G := A                              -- a lone object: one node, no edges
T := UUID7, DTZ, String, JSONB      -- a discrete graph: objects only
```

- **Free.** A named node needs nothing declared before it: writing it creates it, and a repeated name glues.
- **Always with a slash.** `A f` is an error.
- **A state, never a junction.** A named node is plain, so it is never a decision or a bar: `validate? Valid/yes` is an error. Put an edge between the state and the decision, and describe the decision through its canonical reference.
- **One node, one name.** `a/A B/b` is an error.
- **Naming is optional,** and decouples names from order. Both of these are the product diagram with f in the middle:

```
Pr := X/(g1, f/P, g2), P/(p1/g1>, p2/g2>)
Pr := X/(g1, f, g2), f>/(p1/g1>, p2/g2>)
```

### Nodes with insides

**There is no diagram sort. A node may have an inside, and an edge never has one.** In category theory an object may itself be a category, given by a presentation or not. A node with an inside is a **zone** (the motif `&zone`).

- **Defining a node gives it its inside,** at any depth. `G := f g` is the node G with the inside `f g`; `G.A := x y` gives G's node A its own, and A must be a node of G, defined before. `G := *` is a node with no inside. Defining an edge's inside is reserved.
- **An edge between nodes with insides is a morphism between them,** a functor where they are categories. Its action is unstated, as an edge's always is.

**Scope.**

- **A bare name binds in the node being defined,** made at its first use. Inside G, `G` is another node, G's own.
- **`@` reaches from the root, and never creates:** `@G`, `@G.A`, `@G.A.B`. Paths go down with `.`, so `@G.A` is the same node wherever it is written. Ends are reached the same way: `@Main.commit2>`, `@Main.<commit3`.
- **`@` may reach forward:** `Repo := @Main, @FeatOne` before Main is defined. A bare name never does.
- **A node is never inside itself.** `@G` inside G is an error, and so is a cycle of members through forward references (`A := @B`, `B := @A`): containment is a tree.

**Members, and reaching in.**

- **`@G`, a whole node, is a member** of the node that names it: its own node there, standing for G, drawn inside the first node that names it.
- **`@G.A`, a part, stays G's.** The container only reaches it, and does not hold G.
- **No node writes into another's inside.** Every edge of K has an end on K's own nodes, members included.

| Written                                  |                                                                  |
| ---------------------------------------- | ---------------------------------------------------------------- |
| `Db := ( Membership/user/User, … )`      | Db's own nodes; `Db.User := */(id/@T.UUID7, …)` gives User its inside |
| `FeatOne := (@Main.commit2>)/commit1 …`  | commit1 starts in Main and runs on in FeatOne                    |
| `Repo := @Main, @FeatOne`                | two members, and no edge                                         |
| `K := @G.A/f/@G.B`                       | error: an edge between G's parts, declared outside G             |

Parentheses around a reference, `(@Main.commit2>)`, change nothing: they show where the node is.

**Drawn by its style.** By default a zone is drawn as a cluster, a frame around its inside, and an edge to it reaches the frame. `style/as:` draws it otherwise: flat, as one node, or as a table. A graph whose nodes are graphs is the move cells make, one level up: there edges become nodes, here graphs do.

### Schemas

A database schema is a category presented by a graph and path equations, as in categorical databases. fAB writes one directly; the keys and constraints are facts of the class `schema` (see Proof layer).

| Schema      | fAB                                                                                  |
| ----------- | ------------------------------------------------------------------------------------ |
| Table       | a node of the database, whose inside is one start, its row: `Db.User := */( … )`     |
| Column      | an edge from the row to a type: a stub                                               |
| Type        | a named node of a shared types graph, never drawn: `@T.UUID7`                        |
| Foreign key | an edge from the table holding it to the table it references, in the database        |
| Primary key | `pk:` on one or more columns: the key, mono (injective), one per table               |
| Unique key  | `uk:` on one or more columns: another key, mono                                      |
| Nullable    | `nk:` on a foreign key: it may be empty                                              |
| Constraint  | a path equation                                                                      |

- **In a schema, an edge between two tables is a foreign key;** nothing else marks it.
- **A foreign key is one edge.** It is both the relationship, used in paths and equations, and the column that stores it. The column's type is the type of the target's key, so it is never written and cannot mismatch. Name foreign keys as relationships (`parent`, `author`); the column takes its name from the edge (see Style layer, Zones).
- **Tables hold only their own columns.** Every foreign key lives in the database, between its tables; circular foreign keys are two edges there, and a self-reference is a loop on one table: `Comment/[parent]`, the loop attached at its start.
- **One scope for foreign keys.** Edge names are local to the node being defined, so the foreign keys of one database share its scope: two tables cannot both have an edge `author`. Choose another name, and give the column its name with `label:`.
- **Shared types.** `@T.UUID7` is the same node in every table, so a foreign key's column has the same type as the key it references. T is listed explicitly, so a misspelled type is an error.

### Levels: cells

A graph is written in **levels**, separated by `||`. Level 1 holds the edges between nodes; level 2 the cells between edges (2-cells); level 3 the cells between 2-cells; and so on.

```
G := level 1 || level 2 || level 3
```

A graph with cells is a presentation graded by dimension, which mathematicians call a **polygraph** or **computad**: generators at each dimension, each with a source and a target in the dimension below. `||` writes exactly that grading. Levels are ordered by reading, since each is read against the one before it: `A || B` and `B || A` are different graphs. `||` is not `|`, which is only "or".

- **Each level uses the grammar of level 1, one dimension up.** At level k ≥ 2, a name declared at level k−1 is a side, and a new name creates a cell of level k. No sigil is needed.
- **`/` attaches a side, one level down,** as it attaches a node: `f/α/g` is α : f ⇒ g, as `A/f/B` is f : A → B. A loop of cells, `[f/α g/β]`, is the loop of edges one level up: α : f ⇒ g and β : g ⇒ f.
- **Each node keeps one table of names, each with its level.** At level k, a name not in the table is a new k-cell; a name of a lower level is a side, standing where a named node stands at level 1; a name of level k is a cell of this level, so using it again is *declared twice*. Named nodes are level 0, which is why level 1 reads them as nodes.
- **A lower side is an identity.** A side of level j < k−1 stands for its identity at level k−1, as every cell x has an identity 1_x one level up: `[A/f] || f/α/A` is α : f ⇒ 1_A, and `α/m/f` at level 3 is m : α ⇛ 1_f. 1_x has source and target x, so parallelism still holds: α : f ⇒ 1_A needs f : A → A.
- **No unnamed sides.** At level 1 a node may be unnamed, since nodes are derived. Above it, a side is a (k−1)-cell, and fAB has no nameless edges, so every side is a name: `f/α β/g` would need a 1-cell between α and β, and is an error at level 2. For the same reason there is nothing to pinch above level 1, and `*`, `?`, `!` and other nodes' parts belong to level 1 only.
- **Vertical composition** is two attachments, `f/α/g, g/β/h`, or a space landing on the shared side, `f/α g/β/h`: α's target meets g, which is named.
- **Sides are single, named cells.** Never paths, never groups around a side.
- **Undirected sides and cells.** A cell may lie on undirected edges: their endpoints must agree as an unordered pair, so undirected f between A and B is parallel to g : B → A. A cell may itself be undirected: `f/α/g/`. Neither is category theory; the definition describes them, and a proof that checks against a category flags them (Open questions, Coming).
- **`||` stands only at the top of a definition's graph,** inline or in its block. A group never holds it: `G := f (g || α)` is an error, because a level cannot live inside a branch.

| Level | Form        | Meaning                                              |
| ----- | ----------- | ---------------------------------------------------- |
| 1     | `<f/g/f>`   | g : <f → f>, a new edge between two existing nodes   |
| 2     | `f/α/g`     | α : f ⇒ g, a new 2-cell between two existing edges   |
| 3     | `α/m/β`     | m : α ⇛ β, a new 3-cell between two existing 2-cells |

```
Nat := <(f, g)> || f/α/g                 -- a natural transformation
Eq  := <(f, g)> || [f/α g/β]             -- α : f ⇒ g and β : g ⇒ f
Vc  := <(f, g, h)> || f/α/g, g/β/h       -- α then β: vertical composition
Vs  := <(f, g, h)> || f/α g/β/h          -- the same, with a space
Mod := <(f, g)> || f/(α, β)/g || α/m/β   -- two 2-cells and a modification
Id  := [A/f] || f/α/A                    -- α : f ⇒ 1_A, a side from a lower level
Ud  := A/f/B/, B/g/A || f/α/g            -- a cell on an undirected edge
```

**Composites as sources.** A 2-cell whose source is a composite, such as α : f h ⇒ g, cannot be written directly, since sides are named. The composite is named first at level 1, and the proof states that it is the composite:

```
W := <(f h, k, g)> || k/α/g

@W :> {
    proof/axiom: .k == .(f h)
}
```

Structure stays a plain graph at every level, and composites are facts stated by proofs, not shapes the syntax must express.

**Class.** Cells are defined the same way in every graph. A category draws them as 2-cells and above; a flow draws none of them, since a flow shows steps, not relations between steps. They stay part of the program: other layers can still refer to them.

## References

A description reaches a graph's elements from outside, so every reference carries a sigil: `.x` from the drawn node, `@X` from the root, `&m` a motif.

| Subject                       | Written                                | Example                                |
| ----------------------------- | -------------------------------------- | -------------------------------------- |
| the owner itself              | `.`, or nothing: the subject left out  | `class: . schema`, `label: "users"`    |
| an edge or a cell             | its name, after `.`                    | `label: .writer "author_id"`           |
| a named node                  | its name                               | `fill: .User muted`                    |
| an unnamed node               | its canonical reference                | `label: .<(yes, no) "Valid?"`          |
| a member's part               | a path                                 | `lemma/init: .Main.init`               |
| a motif                       | `&m`, or `.&m` for the owner's own     | `shape: &node round`, `pen: .&edge thin` |
| several subjects              | a group                                | `label: (.yes, .paid) "yes"`           |

**Every way of reaching a node is valid, and they are aliases.** A named node is reached by its name or by any end on it: in `yes/Accepted`, `.Accepted` and `.yes>` are one node. A pinch is reached whole or by any of its ends: `<(a, m)`, `<a` and `<m` are one node, and so are `(b, n)>`, `b>` and `n>`.

**One form is canonical,** the first that applies:

1. **the name,** for a named node: `Accepted`;
2. **the composite,** where several edges start: `<(a, m)`; where none start and several finish, `(b, n)>`;
3. **the side,** where one edge starts: `<f`; where none start and one finishes, `f>`.

Starts come before finishes, since reading goes left to right.

- In `f g`, the middle node is `<g`.
- In `<(a b, m n)`: `<(a, m)`, `<b`, `<n`, `b>`, `n>`.
- In `(a b, m n)>`: `<a`, `<m`, `<b`, `<n`, `(b, n)>`.
- In `validate? <(yes/Accepted, no/Rejected)`, the choice is `<(yes, no)`; `validate>`, `<yes` and `<no` are its aliases.

**A description using an alias is warned,** *not the canonical reference*, and the warning names the canonical form, so it teaches it. In a graph, any end reaches its node with no warning, since a graph attaches where it reads: `(@Main.commit2>)/commit1` reaches the node canonically `@Main.<commit3`.

**A drawing describes everything in it.** Its table reaches the drawn node's elements, and through paths the insides of its zones and members: `.Main.init`, `.User.id`. Nothing outside the drawing is a subject.

## Values and types

### Values

Values are written bare: a subject in a description always carries a sigil, so a bare word after a key is a value.

| Value       | Written                                  | Is                                                     |
| ----------- | ---------------------------------------- | ------------------------------------------------------ |
| Text        | `"Hello"`                                | text; inline math allowed, `"x = $\alpha$"`; `\n` breaks a line |
| Math        | `$f(x) = 1$`                             | math                                                   |
| Color       | `#ff0000`                                | a colour                                               |
| Number      | `1`, `0.5`                               | an exact decimal                                       |
| Count       | `1`, `1?`, `1+`, `0+`                    | a number quantified: exactly, at most, at least        |
| Symbol      | `solid`, `ink`, `dark`                   | a value of the type enumerating it, or a named value   |
| Train       | `/solid/r-arrow`, `0/`, `1/2`            | values joined by `/`: a tuple or a list, by its type   |
| Table       | `{ … }`                                  | keys and their values: a record type's value           |
| Proposition | `.a == .b`, a fact                       | an equation, or a fact its class admits                |

- **Nil is nothing written:** an empty place in a train (`/solid/r-arrow` has no tail), or a slot that admits nothing left out (`fill: &zone`, no fill). There is no nil literal.
- **There are no ranges:** a range is a train, `0/1`, and a cardinality is a train of two counts, `0+/1?`.
- **Text, math and colours delimit themselves and are never in a train.** A key wanting a colour and a line takes two slots.
- **A train has one place more than it has slashes.** `/solid/r-arrow` has three places, the first empty; `//` three, all empty. A train whose places share a type is also a list of it, and a single value is a list of one: `metric: 1`, `metric: 1/2`.
- **Glyphs are gone.** `<`, `>`, `|` and `*` are grammar, so arrow ends have names (`r-arrow`, `diamond`, `coal`, `hook`), and an editor offers what a slot admits.
- **A value's name is read against the slot it fills,** so two types may share one: `diamond` is a shape and an arrow end.

**Numbers are exact decimals:** fAB never computes with them, so `0.1` stays `0.1` from the source to the renderer. Digits on both sides of a point (`.5` and `1.` are errors), no exponent, at most 18 digits from the first nonzero one. Numbers are normalised, and printed so: `1.50` is `1.5`, `007` is `7`. Every number starts with a digit, so there are no negative numbers.

**A colour** is `#` and 3, 4, 6 or 8 hex digits, with alpha or without: without, it is opaque.

### Twins: `!`

**`!` on a value names its twin,** its reflection in its type's mirror (`statements.md` §28), and the unmarked spelling is the first. It never negates.

| After             | Twin                                  | Example                  |
| ----------------- | ------------------------------------- | ------------------------ |
| a line            | struck: "does not"                    | `/solid!/r-arrow` ↛      |
| a hook or harpoon | the inner side instead of the outer   | `/solid/harpoon!`        |
| an angle          | inward instead of outward             | `bend: .f 30!`           |
| a colour          | its complement, alpha kept            | `#ff0000!` is `#00ffff`  |
| a direction, a seed, a span, a step | mirrored (see Place layer) | `grid: 4!`, `span: .f 2!` |

Only a type with twins takes it, and the type says so: `T!` is T with its twins (`Line!`, `Hook!`, `Number!`). T fits `T!`, never the reverse: `size: .A 2!` is *not invertible*.

### Types

**A type is a set of values.** A few are built in; every other is defined, once.

| Built in                         | Values                                                      |
| -------------------------------- | ----------------------------------------------------------- |
| `Text`, `Math`                   | `"…"`, `$…$`                                                |
| `Color`                          | `#c0392b`, `#f00`, and the colours the prelude names        |
| `Number`                         | `2`, `0.5`: an exact decimal                                |
| `Count`                          | `1`, `1?`, `1+`, `0+`                                       |
| `Proposition`                    | equations, and the facts a class admits                     |
| the motifs                       | `&node`, `&edge`, … (see Motifs), in a key's subject slot   |

| Definition          | Is                                                   |
| ------------------- | ---------------------------------------------------- |
| `T :: { a, b }`     | an enumeration of values                             |
| `T :: A \| B`       | a union: an A or a B                                 |
| `T :: A/B`          | a tuple: an A, then a B, in one train                |
| `T :: { key: … }`   | a record type: the keys a table of it may hold       |

- **Every definition makes a new type, and nothing is an alias.** `Caption :: Text | Math` holds Text's values and Math's, but it is not Text: a Text fits a Caption, a Caption does not fit a Text, and `"x"` fits both by its shape.
- **A type is defined once.** Repeating a definition is *defined twice*, and nothing adds to a type later.
- **Values are enumerated, only types are joined:** `a | b` between values is an error.
- **A type holds values or keys, never both.** A record type's braces hold keys (see Keys).
- **A type never includes itself,** directly or through others.
- **Inside a definition or a slot, types combine further,** the postfixes counting as a regular expression does:

  | Expression | Is                                              |
  | ---------- | ----------------------------------------------- |
  | `A?`       | zero or one: an A, or nothing                   |
  | `A*`       | zero or more A, written as a train: `1/2/3`     |
  | `A+`       | one or more A, as a train                       |
  | `A!`       | A and its twins                                 |
  | `(A, B)`   | an A and a B together, taken as one             |
  | `(A+)`     | one or more A together, written as a group      |
  | `(A \| B)` | grouped                                         |

- **A value's type** is read from its shape (text, math, colour, number, train, table) or from its name: a symbol is a value of the enumeration naming it, or a named value. A type written in a definition is a contract, checked: `warn :: Color := circle` is an error. It is optional, and the language server completes from it.

### Named values

`x :: T := v` names a value, `x := v` reads its type from v. A value may name another: `warn := red` has red's type.

```
red    := #cf222e
mono   :: Arrow := r-arrow/solid/r-arrow
area   :: Flow  := 0/0
dark   := base { fill: &zone #1e1e1e }
```

A named table is a value of its record type: `base :: Style := { … }`. One table may extend another by juxtaposition (see Tables).

### Units

Lengths are numbers in **em**, relative to the text size; angles are in **degrees**; a fraction is a number from 0 to 1, a position along an edge. The prelude types them all as `Number`, so units are not checked (Open questions).

## Motifs

A motif is a set of a graph's elements, the subject a key is written about. The built-in motifs are found by fab-core from the graph alone, in three groups. Each has a generic name, so a class's keys say what they need by the graph's shape, never in the class's own words.

| Group                 | Motif                              | Covers                                                    |
| --------------------- | ---------------------------------- | --------------------------------------------------------- |
| By sort               | `&node`                            | a node                                                    |
|                       | `&zone`                            | a node with an inside                                     |
|                       | `&edge`                            | an edge                                                   |
|                       | `&cell`                            | a cell: 2-cells and above                                 |
| By shape              | `&stub`                            | an edge with an end on `*`: a column, a first commit, a start or a stop |
|                       | `&loop`                            | an edge whose two ends are one node: `[f]`                |
|                       | `&bond`                            | an undirected edge: `f/`                                  |
| By marker or position | `&plain`, `&choice`, `&parallel`   | a node by its mark: none, `?`, `!`                        |
|                       | `&start`, `&end`                   | a null node edges only leave, or only reach               |
|                       | `&out`, `&in`                      | relative to a node X (`.X.&out`): the edges leaving X, from its node and, for a zone, from its inside's start; the edges reaching X |
|                       | `&hole`                            | an element left by an analysis error                      |
|                       | `&canonical`                       | an unnamed node, labelled by its canonical reference      |

- **An element is in every motif it fits:** a node in `&node` and its kind; an edge in `&edge` and each shape it has. No one writes the motif.
- **Other motifs are unions of these,** defined with `::`: `&element :: &node | &zone | &edge | &cell`, in the prelude.
- **Motifs combine as types do** in a key's slots: `( &node | &zone )`, `(&node, &edge)`, `( &out+ )`.
- **`&canonical`** is a node whose label is its canonical reference: unnamed, and with its label nil once every layer but `&canonical`'s own is applied. So `label: .<(yes, no) "Valid?"` takes the choice out of it, and it is drawn upright.
- **A motif is a set, and reaches the whole drawing,** at any depth; `.` narrows it to the owner:

  | Written       | Reaches                                              |
  | ------------- | ---------------------------------------------------- |
  | `&edge`       | every edge in the drawing, insides and members included |
  | `.&edge`      | the drawn node's own edges                           |
  | `.User.&edge` | User's edges                                         |
  | `.&zone`      | the drawn node's own zones: its members              |
  | `.User.&out`  | the edges leaving User: its columns, and its foreign keys in the drawing |
  | `&zone.id`    | the `id` of every zone in the drawing that has one   |

  A path filters, it never demands: a zone without an `id` is not in `&zone.id`, and no error. A subject that reaches nothing is warned, *matches nothing*. The defaults rely on this: `&zone := { … }` reaches every zone of every drawing.
- **`&out` and `&in` are measured from their node,** as `&start` is, so `.Membership.&out` reaches the foreign keys written beside Membership in Db. A path itself only goes inside: `.Membership.user` is the `user` inside Membership, never a foreign key.
- **Motifs are checked against the graph, not as values.** A plain type is checked against a value's shape; a motif by two tests: **membership**, whether an element is in it, and **coherence**, whether a group of its elements shares one **anchor**. A group with several anchors is *group without one anchor*. Each motif is defined by both tests, so the motifs are a fixed set the language defines.

  | Motif                  | Anchor                                                                 |
  | ---------------------- | ---------------------------------------------------------------------- |
  | every motif but two    | the zone holding the element: a column's table, a commit's branch      |
  | `&out`                 | the node the edge leaves; for an edge leaving a zone's inside, the zone |
  | `&in`                  | the node the edge reaches                                              |

- **What a graph is, is its class:** `class: flow`, a value of the type `Class`. Classes are values, motifs are sets of elements, and the two never share a name.

**Specificity,** from general to narrow; within one layer of the cascade, where subjects overlap, the narrower wins:

1. a motif (`&node`);
2. a narrower motif: the kinds and `&start`, `&end` inside `&node`, then `&canonical`, then `&hole`; the shapes inside `&edge`;
3. a motif inside a node (`.&node`, `.User.&edge`);
4. a single element (`.f`, `.User`, `.<(yes, no)`).

Among equals, the last written wins. Errors come last among the motifs, so nothing paints over a hole; marks on issues are applied after everything.

## Keys and descriptions

### Keys

A key is declared in a record type's braces: its subject's motif first, then the types of its slots. Its postfix says what it is.

```
Style :: {
    label: &element Caption?         -- an attribute: one label per element, or nothing
    hide*: ( &node | &edge | &cell ) -- entries of a motif only: flags
}
Proof :: {
    axiom*: Proposition              -- no motif: the owner's own list
}
TableFact :: {
    pk:  ( &out+ )                   -- one per table: edges out of it, taken together
    uk*: ( &out+ )
}
```

| Postfix | Is                     | Per subject                          | Several writings                                     |
| ------- | ---------------------- | ------------------------------------ | ---------------------------------------------------- |
| none    | an attribute, required | exactly one value, once defaults apply | resolved by the cascade: the later layer, then the narrower subject |
| `?`     | an attribute, optional | at most one value                    | the same                                             |
| `*`     | entries                | any number                           | they add up                                          |
| `+`     | entries, required      | at least one                         | they add up                                          |

- **The subject.** A key declared with a motif and value slots is about each element of its motif: `label: .f "x"`, `cardinality: .parent 0+/1?`. A key of motifs only states a fact about its elements, and its subject is their anchor (see Motifs): `pk: .User.id` is User's key, `init: .Main.init` Main's first commit. A key with no motif is the owner's own: `axiom:`.
- **A flag is a key of a motif only,** true where written: `hide: .f`.
- **A key's postfix is not a slot's.** A slot's quantifier lies inside one value: `theme: &zone Style*` would be one attribute whose value is a list, replaced by a later writing; `uk*: ( &out+ )` is a list of keys, each a group.
- **An attribute without a postfix has a value for every subject,** which `base` or `&zone :=` usually supplies (`label:`, `class:`). Where nothing does, the program states it, or it is *key missing* (`pk:`).
- **In one table, an attribute written twice for one subject at one specificity is *given too often*.** Across layers, and between the tables a description composes, the later overrides; within a layer the narrower subject wins (see Specificity).
- **A table-valued attribute composes:** `style: dark` and the `style/label:` lines after it are one `Style`, dark with the entries over it, and two `Style` tables composed are a `Style`.
- **A required key is required at every anchor** whose class admits it and that has an element of its motif: `pk` at every table, `main` at a repository holding branches, never at a branch. Only axioms count: a lemma is never required.
- **A key's declaration is told by where it is,** inside a type's braces. Anywhere else a key is used.
- **A use gives the arguments in order, separated by spaces:** the subject, then the values. `label: .User "users"`.
  - **The subject may be left out,** and is then the owner: `label: "users"`, `style: dark`. That is decidable by shape, since a subject is a motif, an element (`.x`), or a group of those, and a value never is.
  - **An argument with a space in it is grouped:** `.(parent document)`, a path.
  - **An equation runs to the line's end,** its elements sigiled: `axiom: .(fix merge) == .(login session merge')`.
- **A slot's type decides how a group is read.** Against a slot of one motif, the group distributes. Against a product slot, it is one whole of that shape: `( &out+ )` takes one group of edges, never a group of groups.
- **`|` never stands between arguments:** `label: (.a | .b) "x"` is an error.
- **Keys nest by `/`.** `style/label: .Received "Order received"` is the one-line form of a `style/` block holding the entry. The flat form and the block are one entry, the same law as `G.A :=` against defining inside G.
- **A key nested in another specifies the outer one's entry.** `axiom/pk: &zone.id` is one axiom whose proposition is `pk:`. An `axiom/` block holding several keys is one axiom stating them all.
- **A path ending in a type admits it:** `axiom/FlowFact` in a case says an axiom may state FlowFact's keys. It has no colon, so it is no entry.
- **Entries are not keyed.** An entry is referred to by its line; naming entries is open.

### Tables

A table is `{ … }`, holding entries, and the tokens and types its body binds. It is a value of a record type, checked by its keys where the type expects it.

- **Tables compose by juxtaposition,** the later one overriding what both bind and adding the rest: `dark := base { … }` is base with the entries written over it. In a description, `style: dark` then entries is dark with the entries written over it: pieces of one table-valued key are one table.
- **A token is a named value bound inside a table:** `ink := #dddddd`. It binds for the drawings the table applies to, so a table rebinds the colours the style reads: `ink` (lines and text), `soft` (edge labels), `muted` (canonical labels), `accent`, and the severities `error`, `warning`, `unsupported`. A drawing's own style may rebind them too, after its tables.
- **`{}` is the empty table,** fitting any record type.

### Drawings and `Layer`

`@X :> { … }` draws X, and its table's top keys are the **layers**:

```
@Order :> {
    class: flow
    style: dark
    style/label: .<(yes, no) "Valid?"
    style/arrow: (.retry, .restock) /dashed/r-arrow
}
```

| Layer    | Type    | Says                                           | Relational?                                               |
| -------- | ------- | ---------------------------------------------- | --------------------------------------------------------- |
| `class:` | `Class` | what kind of graph it is                       | —                                                         |
| `style:` | `Style` | how things look                                | no: a style describes one element and never names another |
| `place:` | `Place` | where things go                                | yes                                                       |
| `proof:` | `Proof` | what holds: equations and facts                | yes                                                       |

- **The layers are keys on zones,** declared once in the prelude as a record type, `Layer`: `class:`, `style:`, `place:`, which `&zone :=` supplies, and `proof?:`. A layer is a key whose type holds keys; layers are not a syntax of their own.
- **`Layer` is the one name the language knows in the prelude,** as a C compiler knows `main`. A drawing's table and a motif's defaults have no type written, so the analyser reads each as a `Layer`. `Style`, `Place` and `Proof` are reached through its keys, and stay ordinary types. A prelude without `Layer` is an error in the prelude, never in a program.
- **A layer's subject is a zone,** the drawn node when left out or written `.`. So a member may be given its own: `class: .Main flow`, `style: .Main dark`.
- **A binding reaches what its subject reaches,** and nothing passes down otherwise. In `@Db :>`:

  | Written               | Reaches                                    |
  | --------------------- | ------------------------------------------ |
  | `class: . schema`, `class: schema` | Db alone                      |
  | `class: &zone schema` | every zone of Db's drawing, Db included    |
  | `class: .&zone table` | Db's members                               |

  A table bound to a zone describes that zone's drawing, so its motifs reach the zone's members as they would written there: `style: dark` gives every zone in Db dark's fill. A member's layers come after its containers', so its own drawing wins.

### Defaults, cases and the cascade

- **`&m := { … }` defines the defaults of every element of a motif.** `&zone := { … }`, in the prelude, holds what every drawn zone starts from: `class: category`, `style: base`, and the place defaults.
- **A case, `&zone/class: flow := { … }`, defines the defaults of the zones whose class is `flow`.** Its motifs reach what the zone holds, as a drawing's do. It may define its class's types (`FlowFact :: { … }`), scoped to the class, and admit them in proofs (`proof/axiom/FlowFact`). A fact is admitted by its anchor's class, so Db's proof states its tables' keys, which the table case admits; a fact no class admits there is *not admitted by the class*.
- **A case sets the class of what its zone holds, never its own:** `class: .&zone table` in schema's case makes a schema's members tables. A case's `class` reaching its own zone, through `.` or `&zone`, is *case sets its own class*, since the case could change the class that chose it. Classes resolve from the outermost zone in, so a level of a graph can be shown as a class of its own.
- **The cascade reads in order of narrowing,** each later layer overriding what both bind:

  ```
  computed  <  &zone :=  <  the class's case  <  the tables composed  <  @X :>
  ```

  Computed defaults lie below everything: a node's label from its name or canonical reference, a cell's arrow from its level, one circle diameter per zone. Within one layer, the narrower subject wins (see Motifs, Specificity). A member is styled by the defaults, then by each node holding it, outermost first, then by itself.

### The prelude

The prelude ([`examples/update/prelude.fab`](../examples/update/prelude.fab), until step G3 makes it `fab-core/src/prelude.fab`) is ordinary fAB source, compiled into `fab` and read before every program with the same analyser. It defines the motif unions, the enumerations (shapes, lines, faces, arrow ends, compass points, classes), the unions and tuples (`Caption`, `Tip`, `Arrow`, `Flow`), named colours, arrows and flows, the record types `Style`, `Place`, `Proof` and `Layer`, the table `base` and the tables extending it (`dark`, `print`, `compact`), the defaults `&zone :=`, and a case for each class. So the vocabulary is documented by being written in the language itself.

It has no powers a program lacks, except that `Layer` is known by name. Its names come first, so defining one again is *defined twice*; a program may define types, values and motif unions as the prelude does. Its diagnostics are never reported against a program. What no renderer knows how to draw (`Shape :: { blob }` in a program), a renderer reports, and draws with a fallback.

## Style layer

`style:` gives everything drawn its appearance. It never changes the graph, never refers to one element from another, and never names a direction on the page: everything is relative to the element, its text, or the zone's own shape. A graph can flow in any direction and every style still means the same.

```
G := f g

@G :> {
    style/
        arrow: .f epi
        stroke: .f #c0392b
        label: .<f $\mathbb{R}$
        shape: .<f circle
        label: .<g $\mathbb{N}$
        label: .g> $\sigma$
}
```

There is one word per concept, and text and line words are never shared: `font`, `face`, `size` and `ink` are about lettering; `pen`, `stroke`, `arrow` and `line` about lines. Three paints, one each: `ink` for text and math, `stroke` for lines and borders, `fill` for areas. Every key below is an attribute: one value per subject, which `base` supplies and the cascade overrides.

### Text

| Key      | Subject   | Values                                     | In `base`                                                       |
| -------- | --------- | ------------------------------------------ | --------------------------------------------------------------- |
| `label`  | elements  | `Caption?`: text, math, or nothing         | nothing: computed; nothing drawn for choices, parallels, starts and ends |
| `font`   | elements  | text, a font name, or nothing              | nothing: the renderer's                                         |
| `face`   | elements  | `regular` `italic` `bold` `bold-italic`    | `regular`; `italic` for `&canonical`                            |
| `size`   | elements  | number: the size of the lettering          | `1`; `0.85` for edges and cells                                 |
| `ink`    | elements  | colour                                     | `ink`; `soft` for edges and cells; `muted` for `&canonical`     |

**A label resolves in three ways.**

```
label: .f           -- nothing written: its computed name, f
label: .f "Lorem"   -- the text Lorem; math the same, $\sigma$
label: .f ""        -- no text
```

- **Nothing is the computed name,** wherever the cascade leaves `label` nil: a named node is its name, any other node its canonical reference (`<g`, `f>`), and an edge, a cell or a zone its name.
- **`""` is no text,** written on purpose. A choice, a parallel, a start or an end has no label in `base`, since each is a shape that says what it is; `label: &choice` gives their computed names back.
- **Text or math is drawn as written,** whenever it holds text, whatever else is drawn.

### Nodes

| Key                 | Subject       | Values                                                                                                                         | In `base`               |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------- |
| `shape`             | nodes         | `box` `round` `circle` `annulus` `ellipse` `stadium` `diamond` `hexagon` `parallelogram` `cylinder` `document` `bar` `point` `terminal` `bullseye`, or nothing | by kind (below)         |
| `fill`              | nodes, zones  | colour, or nothing                                                                                                             | nothing                 |
| `stroke`            | elements      | colour, or nothing                                                                                                             | `ink`; nothing for zones |
| `pen`               | elements      | `thin` `medium` `thick`                                                                                                        | `medium`                |
| `line`              | nodes, zones  | `solid` `dashed` `dotted` `double` `triple` `wavy`, or nothing                                                                 | `solid`; `dashed` for `&hole` |
| `width`, `height`   | nodes         | number, as minimums                                                                                                            | `0`: fitted to the label |
| `padding`           | nodes, zones  | number                                                                                                                         | `0.4` nodes, `1` zones  |
| `align`             | nodes         | `start` `center` `end`: the start of a line of text, whatever the script                                                       | `center`                |
| `wrap`              | nodes         | number, or nothing                                                                                                             | nothing                 |

A node with no shape is drawn as its label: the category case gives objects none.

### Edges and cells

| Key                          | Values                                                    | In `base`                                                       |
| ---------------------------- | --------------------------------------------------------- | --------------------------------------------------------------- |
| `arrow`                      | an arrow, or nothing                                      | `/solid/r-arrow` for edges; `/solid/` for `&bond`; nothing for cells: by level, `/double/r-arrow` for 2-cells, `/triple/r-arrow` for 3-cells |
| `bend`                       | `outer` `inner`, or an angle: `30` outward, `30!` inward  | `0`: straight                                                   |
| `label-start`, `label-end`   | text, math, or nothing                                    | nothing                                                         |
| `label-at`                   | `start` `center` `end`, or a fraction                     | `center`                                                        |
| `side`                       | `outer` `inner` `on`                                      | `outer`                                                         |
| `shorten`                    | number                                                    | `0`                                                             |

`stroke` and `pen` apply as for nodes. An edge has no `line`: its line is part of `arrow`.

### Zones

| Key        | Values                                  | In `base`                                           |
| ---------- | --------------------------------------- | --------------------------------------------------- |
| `as`       | `flat` `cluster` `node` `table`         | `cluster`                                           |
| `caption`  | text, math, or nothing                  | nothing                                             |
| `marks`    | `all`, or nothing                       | `all`: draw marks from the proof layer, such as ⌟   |
| `cross`    | `gap` `plain`                           | `gap`                                               |
| `alt`      | text, or nothing: for screen readers    | nothing                                             |

`fill`, `stroke`, `pen`, `line` and `padding` apply as for nodes. A zone is drawn framed only if it has a `stroke` or a `fill`: borders are always explicit. Its name is drawn either way, as its `label`; `label: .G ""` hides it. `table` draws the stubs leaving the zone's start, its row, as rows inside the frame, each showing the edge's label and its target.

**Foreign-key rows.** In a schema, each foreign key leaving a table drawn `table` is a row of that table too. Its default label is the edge's name, `_`, and the name of the key it references: `parent` referencing `Comment.id` is drawn `parent_id`. Its type is the type of the target's key, and its arrow leaves the row and ends at the target's key row. The label is the column's name; `label:` overrides it: `label: .writer "author_id"`.

### Behaviour

| Key     | Subject             | Values            | Effect                                      |
| ------- | ------------------- | ----------------- | ------------------------------------------- |
| `hide`  | nodes, edges, cells | a flag            | kept in the graph and the layout, not drawn |
| `note`  | elements            | text, math        | shown on hover, never drawn                 |
| `link`  | elements            | text (a URL)      | the subject links to it                     |
| `step`  | nodes, edges, cells | number            | reveal order when presenting                |

### Arrows

An arrow is a train of three places, `tail/line/head`: `Arrow :: Tip?/Line!?/Tip?`, with `Tip :: Head | Hook!`. Any place may be empty, meaning nothing there, but not all three: `arrow: .f //` is an error, since an edge that draws nothing is hidden with `hide:`, never emptied. `/solid/r-arrow` has no tail, `r-arrow//r-arrow` no line. The arrow only draws: the edge's direction always comes from the relations.

**Lines** are the `Line` values: `solid`, `dashed`, `dotted`, `wavy`, `double` (2-cells, ⇒), `triple` (3-cells, ⇛); no line is an empty place. The twin strikes the line: `/solid!/r-arrow` is ↛, "does not".

**Ends have names.** `r-` points toward the head end, `l-` toward the tail end, whichever end it is written at; crow's feet face outward at either end.

| End                                            | Drawn                                                    |
| ---------------------------------------------- | -------------------------------------------------------- |
| `r-arrow`, `l-arrow`                           | an arrowhead                                             |
| `r-double`, `l-double`                         | two heads                                                |
| `r-triangle`, `l-triangle`                     | a hollow triangle                                        |
| `tee`                                          | a bar                                                    |
| `ring`, `dot`                                  | a hollow circle, a filled one                            |
| `cross`                                        | a cross                                                  |
| `diamond`, `coal`                              | a hollow diamond, a filled one                           |
| `one`, `zero-or-one`, `one-or-many`, `zero-or-many` | crow's feet                                         |
| `hook`, `harpoon`                              | a hook, a harpoon: the outer side, or the inner with `!` |

A pair of harpoons ⇌ between two parallel arrows has each barb facing out, automatically.

| Arrow                                     | Reads as                        |
| ----------------------------------------- | ------------------------------- |
| `/solid/r-arrow`                          | → plain                         |
| `r-arrow/solid/r-arrow`, `mono`           | ↣ mono                          |
| `/solid/r-double`, `epi`                  | ↠ epi                           |
| `hook/solid/r-arrow`, `incl`              | ↪ inclusion                     |
| `tee/solid/r-arrow`, `mapsto`             | ↦ maps to                       |
| `l-arrow/solid/r-arrow`, `iso`            | ↔ both ways                     |
| `/dashed/r-arrow`, `unique`               | ⇢ unique existence              |
| `/double/r-arrow`, `/triple/r-arrow`      | ⇒, ⇛ cells                      |
| `/wavy/r-arrow`                           | ⇝                               |
| `/solid!/r-arrow`                         | ↛ does not                      |
| `/solid/harpoon`, `/solid/harpoon!`       | ⇀ harpoon, outer or inner       |
| `/solid/ring`, `/solid/dot`, `/solid/cross` | lollipop, solid lollipop, cross |
| `/solid/tee`, `/solid/r-triangle`         | ⊣ inhibition, generalization    |
| `diamond/solid/`, `coal/solid/`           | aggregation, composition        |
| `one/solid/zero-or-many`                  | one to zero-or-more             |

The prelude names the common arrows: `mono`, `epi`, `incl`, `mapsto`, `unique`, `iso`.

### Geometry without directions

**Inner and outer.** Sides are measured against the zone's own shape. `outer` is the side away from the region an edge borders, `inner` the side facing it. The region is the face of a loop the edge lies on, else the side facing the zone's centre. Inner and outer are invariant under every rotation and reflection, unlike left and right of travel, which flip when a layout is mirrored.

- **`side`** places labels outside by default, as mathematicians draw squares and triangles. `on` places the label on the line.
- **`bend`** bows an edge outward or inward. `<(f, g)>` with `bend: .&edge outer` bows the two arrows apart into a lens.

**Crossings.** How crossings are drawn is one decision per zone. With `cross: gap`, the default, the upper line is drawn with a gap cut around it, so the lower line visibly passes underneath; labels crossing or sitting on a line get the same gap. The upper line is the one drawn later; the gap takes the zone's background colour. `cross: plain` lets lines simply cross.

**Inside one subject,** the drawing order is fixed: gap, fill, line, label on top.

### By kind, in `base`

| Motif        | In `base`                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| `&node`      | `circle`, label inside; every circle in a zone drawn at one diameter, fitted to the longest label       |
| `&choice`    | `diamond`, no label                                                                                    |
| `&parallel`  | `bar`, no label; as wide as its busier side needs                                                      |
| `&start`     | `point` (a filled dot), no label                                                                       |
| `&end`       | `bullseye`, no label                                                                                   |
| `&hole`      | `line: dashed`, labelled by its canonical reference if it has one                                      |
| `&canonical` | `face: italic`, `ink: muted`                                                                           |
| `&edge`      | `arrow: /solid/r-arrow`, `ink: soft`, `size: 0.85`                                                     |
| `&bond`      | `arrow: /solid/`                                                                                       |
| `&cell`      | arrow by level, `ink: soft`, `size: 0.85`                                                              |
| `&zone`      | `as: cluster`, unframed, `cross: gap`, `marks: all`                                                    |

The cases add each class's look: a state machine's nodes `round`, a category's objects no shape, a git history's commits between `point`s.

**`base` binds every key for every motif,** so the style is a total function: every element always has every key, and the tables and drawings only override parts of it. What can be nothing admits it, so a later layer can take a value away: `fill: .G` with nothing written. For a computed key, nothing is the computation: `label: .f` gives back the name.

## Place layer

`place:` says where things go. Its design, and the solver that reads it, are in [`layout.md`](layout.md); this section is the vocabulary. A place states constraints and never names an algorithm: fab-layer-place resolves them, from the analysis alone, with no sizes.

**The grid is where nodes sit.** A node is placed at an anchor, a vertex of a tiling, by its barycentre; an edge joins any two anchors, not only the tiling's own edges. Steps are computed: adjacent anchors are one step apart, however far apart they are drawn.

**Directions,** two ways, one for each job. **Numbers** point relative to the grid's seed, the polygon resting on its horizontal top edge: `k` runs along edge k, from vertex k to k + 1 in the order of drawing, modulo the seed's sides, so `0` is west to east on every seed; `k!` is direction k of the mirrored seed; `k/`, with an empty place after it, is the normal to edge k, turned clockwise, so `0/` is south. **Compass points** point on the page, the same on every seed: `north`, `east`, `south`, `west`, and two adjacent ones for the direction between them, `south/east`. A direction the grid doesn't serve snaps to the nearest one it does.

| Key        | Subject | Type        | Says                                                                                     | In `&zone :=`  |
| ---------- | ------- | ----------- | ---------------------------------------------------------------------------------------- | -------------- |
| `grid`     | a zone  | `Number!`   | the seed: `4` square, `3` triangular; `4!` drawn counterclockwise                        | `4`            |
| `metric`   | a zone  | `Number!+`  | how long steps are drawn, repeating: `1/2/3` is 1 2 3 1 2 3; `1/2/3!` turns back at 3, 1 2 3 2 1 2 3 | `1` |
| `flow`     | a zone  | `Flow`      | the direction ranks grow in (below)                                                      | `normal`       |
| `span?`    | an edge | `Number!`   | how many ranks the edge crosses; `2!` against the flow                                   | `1`, stretched where branches must agree |
| `collapse*`| an edge | a flag      | edges with the same two ends, each flagged, are drawn as one route of several lines       | off            |

**The flow** is a direction, or an area: `Flow :: Number! | Number!/Number!? | Compass! | Compass!/Compass!`.

- along a direction, a number, a normal, a compass point or two (`1`, `0/`, `south`, `south/east`): a commuting square is drawn as a diamond;
- across an area, two directions of one edge k (`0/0`, `0/1`): both edges k and k + 1 advance one rank, and a commuting square is drawn upright, as tikz-cd draws it. A node with one child sends it along the first direction, then the second, down a chain: `0/0` straight east, `0/1` a stair.

Three named values, the same on every seed: `edge := 0`, `normal := 0/`, `area := 0/0`. The category case takes `flow: area`; every other class the default, `normal`.

```
Sq := <(f h, g k)>
@Sq :> { class: category }                    -- across the area: f and g leave A east and south

Ch := f g h
@Ch :> {
    place/
        flow:   edge                          -- a chain west to east
        metric: 2                             -- steps drawn twice as long
}

G := <(f g h, m n)>
@G :> {
    place/span:     .n 2                      -- n, not m, stretches to meet f g h
    place/collapse: &edge                     -- every bundle of parallel edges, one route
}
```

What is settled besides:

- **Ranks belong to edges.** A node is never moved along the flow; an edge is stretched or shrunk. Where branches must agree, the shorter branch's last edge stretches unless a `span` says otherwise.
- **Reach.** A binding reaches what its subject reaches, as in every layer: `flow: edge` is the drawn zone's, `flow: &zone edge` every zone in it. A member's own class's case and drawing come after its containers'.
- **Drawing order is source order.** Without anything in `place:`, a node's children are drawn in the order they are written, the first on the left.
- **No absolute positions.** A position is relative to another node or to nothing: a zone has no origin a program could name. Offsets between nodes are planned (`layout.md` §8).

## Proof layer

`proof:` states what holds in the drawn graph. A graph presents a theory: the cells it defines, the laws of its class, and its **axioms**. The proof gives that theory its axioms, which fAB takes as stated, and its **lemmas**, which fAB checks against it. Axioms are the standard way to give a structure its features (this square commutes, this column is a key); lemmas are questions about the structure built (is this a pushout?), and most programs need none.

```
Sq := <(f h, g k)>

@Sq :> {
    class: category
    proof/
        axiom: .(f h) == .(g k)     -- path == path: we say the square commutes
        lemma/pushout: .(h, k)>     -- fAB checks it: the square's finish is its pushout
}
```

- **A proof is a table of type `Proof`:** `axiom*:`, `lemma*:` and `require*:`, each taking any number of propositions, the proof's own keys.
- **A proposition** is an equation, or a fact: a key of a type its class admits. The class's case defines its facts (`FlowFact`, `CategoryFact`, `SchemaFact`, …) and admits them (`proof/axiom/CategoryFact`), so `axiom/pushout: .M` states a fact. An `axiom/` block holding several keys is one axiom, their conjunction.
- **How each is checked:**

| | Ill-formed | Not admitted by the class | Inconsistent, or refuted | Cannot tell |
| --- | --- | --- | --- | --- |
| `axiom` | error | error | error, when decidable | trusted, silent |
| `lemma` | error | error | error | warning |
| `require` | error | error | error | warning |

- **An axiom fits the structure, or it is an error:** its truth is never checked, since from an inconsistent theory everything follows. An axiom states what it presupposes: `axiom/pushout: .M` states its commuting square too.
- **Axioms have no order; a lemma may use every axiom and the lemmas before it.**
- **Lemmas are never required;** a lemma given must pass. Only axioms satisfy a required key.
- **A requirement is a class's rule,** written in its case only (*requirement outside a case*) and checked for every zone of the class: the table case could require that a table has no members. An axiom is trusted, so it cannot reject a drawing; a lemma is optional, so it cannot require one. What a requirement can say is a proposition's vocabulary, which waits for step η.
- **Chains of equations** state each step: `.(f h) == .(g k) == .d` is `f h == g k` and `g k == d`.
- **One level, no precedence.** `==` and `~=`, and any operator the layer adds later, share one level and read left to right. A run may repeat one operator; different operators need a group.
- **Equations** relate two paths, written with the space in diagrammatic order, their edges sigiled: `.(parent document) == .document`. Both sides must be existing paths with the same start and finish. Equations are not settled: they are written `==`, and `~=` is reserved for a weaker relation whose meaning is open.
- **Identities are equations.** `.<f` is the identity on f's start, so `.f == .<f` says that the endomorphism `[f]` is an identity. No keyword is needed.
- **Universal properties attach to a node.** `pushout: .M` takes the commuting square that finishes at M as its cocone; `pullback:` mirrors it, from the square's start. If no such square, or more than one, is found, the statement is rejected and the square must be given explicitly.
- **Checking is partial.** Whether an arbitrary equation follows cannot be decided in general (commutation is a word problem), so an undecidable lemma is a warning, never silence; what a confirmed lemma constructs, and how it is drawn, is open.
- **Composites.** Naming a composite at level 1 and stating it as an axiom (`axiom: .k == .(f h)`) is how cells get composite sources (see Levels).

### The classes' facts

| Class           | Facts                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------- |
| `flow`          | `may-end`, `must-end`, `structured` on zones; `reachable` on nodes; `exclusive` on choices |
| `state-machine` | `reachable` on nodes                                                                     |
| `category`      | `pushout` on nodes; `pullback`                                                           |
| `schema`        | `cardinality`, `nk` on its foreign keys                                                  |
| `table`         | `pk`, `uk`                                                                               |
| `git`           | `main`, `init`, `pushout`                                                                |

**Schemas.** A schema's members are tables: the schema case sets `class: .&zone table`, and the table case draws them `as: table` and admits the keys. The keys and constraints are axioms:

| Fact                         | Says                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------ |
| `pk: ( &out+ )`              | the key: mono, exactly one per table, referenced by every foreign key          |
| `uk*: ( &out+ )`             | another key: mono, any number per table                                        |
| `nk*: &edge`                 | the foreign key may be empty                                                   |
| `cardinality?: &edge Cardinality` | the cardinality at the edge's source, then at its target, `Count/Count`: `0+/1?` |

- **A key is one or more edges out of one table, taken together:** columns, foreign keys, or both. `uk: .User.(email, nick)` makes the pair a key, read as ⟨email, nick⟩ : User → String × String being mono; `uk: .(user, org)`, written in Db where the foreign keys are, does the same for Membership, their anchor. Two keys of one column each are two entries.
- **Defaults by motif.** `pk: &zone.id` gives every table that has an `id` that column as its key, each table its own anchor; `cardinality: .&edge 0+/1` every foreign key that cardinality. A fact about a single subject overrides the motif's, by specificity: `cardinality: .parent 0+/1?`. `Cardinality :: Count/Count` is the schema case's own type. Nothing is defaulted unless written, and a table without a key is *key missing*, since `pk:` is required.
- **Checked:** a target end of at most one (`1?`) needs the foreign key `nk`, and a source end of at most one needs a `uk`.
- **Derived marks attach to existing subjects.** Crow's feet come from `cardinality` but are drawn on the relationship edge, which the style layer styles as usual.

**Git.** The git case makes its members git histories (`class: .&zone git`). `main: &zone` is the main branch, one per repository whose branches are zones, drawn on top; `init?: &stub` the first commit, at most one per branch, and derivable, so it is optional; `pushout: .M` a clean merge, the least common state.

## Errors

A program that hits any of these is rejected, each with its precise cause. Warnings are marked as such. Rows marked *reserved* are errors because their meaning is still open (see Open questions); lifting one later breaks no program.

**Every drawing draws something.** A diagnostic that belongs to an element of the graph marks that element: a hole, an edge, the node where two names met. Each drawing has a border in the colour of its most severe diagnostic: error, then warning. A diagnostic with no element of its own, such as one in a definition about the drawn node, shows only as that border. A statement with a syntax error, anywhere from its first token to the next statement, is not read at all: its node counts as defined but broken, a drawing of it draws a placeholder (a small square with that border, crossed corner to corner) under its name, and what refers into it (`@G.<f`) is a hole with no error of its own. So an image embedded in a document always shows what went wrong, and never a drawing that is wrong.

### Lines and statements

| Error                              | Example                                        | Why                                                                  |
| ---------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| Tab in indentation                 | a line indented with a tab                     | Indentation is spaces; the formatter uses four                       |
| Block where none opens             | an indented line after `G := f g`              | A block starts only after a line ending in `{`, `(` or a tight `/`   |
| Statement operator touching        | `G:=f`, `label:: x`                            | `:=`, `::` and `:>` are loose; a key's `:` touches only its key      |
| Statement of no form               | `f g := A`, `"x" :: T`, `G :> { … }`           | A statement's head is a node, a value's name, a type, a motif, a case or `@X` |
| Reserved: edge defined             | `review := check approve`                      | What an edge's inside means is open                                  |
| Defined twice                      | `G := f` … `G := g`; `&zone := { … }` in a program; `Shape :: { blob }` | Each node, value, type, motif's defaults and case is defined once; the prelude's first |
| Empty graph                        | `G := ()`                                      | A definition defines something; `G := *` is a node with no inside    |
| Operators mixed without a group    | `a \| b == c`, `.f == .g ~= .h`                | Loose operators of one level mix only through a group                |
| Key with an empty part             | `style/: dark`, `style//label:`                | A key path reaches its key by every part                             |
| Warning: not the canonical reference | `label: .validate> "Valid?"`                 | Name the node canonically: `.<(yes, no)`                             |
| Warning: matches nothing           | `shape: &choice round` with no choice drawn    | A subject reaches something, or it says nothing                      |

### Graphs

| Error                             | Example                                         | Why                                                                        |
| --------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------- |
| Edge or cell declared twice       | `f g f`, `f/α/g, f/α/g` at level 2              | A bare name declares once; an endomorphism is `[f]`                        |
| Reference not declared            | `<k/g`, `gg/α/g` with k, gg undeclared          | A reference needs its edge declared before it                              |
| Forward reference                 | `<f/g f`                                        | Bare references point left; only `@` reaches forward                       |
| `/` between two edges             | `f/g`, `f/g/h`                                  | `/` attaches a node; a loop is `[f g]`                                     |
| `/` between nodes only            | `A/B`, `<g/<f`, `A/f/B/C`, `*/<(f, g)`          | `/` needs an edge between its sides                                        |
| Slash between two groups          | `(f, g)/(h, k)`                                 | Gluing many ends to many is a collapse nobody wrote; pinch one side: `(f, g)>/(h, k)` |
| Undirected group                  | `(f, g)/`, `(f g)/`, `B/`                       | An empty last place makes a train's edges undirected: `f/ g/`, `[f/ g/]`   |
| Node beside a space               | `A f`, `A B`, `* f`, `A (…)`, `f @User`         | A node is attached to an edge with `/`; nodes apart are separated by `,`   |
| Ends don't match                  | `f (g, h)`, `(f, g) h`, `(a, b) (c, d)`         | A space joins one end to one end; pinch the group: `f <(g, h)`             |
| Nothing to join                   | `[f g] h`, `f/* g`, `(f/*) g`, `A/(*/f)`        | One side exposes nothing; write `,` for separate pieces                    |
| Warning: a space reaches one branch of several | `(f/*, g) h`, `(f, A) g`, `<(g/*, h) k` | The other branches expose nothing there; move the step into the branch: `f/*, g h` |
| Pinch of declared edges           | `f g, h k, <(f, h)`                             | A pinch over declared edges only reaches a node they share                 |
| Pinched edge beside a space       | `f> g`, `k <f`                                  | A pinched single edge is a node: `f>/g`                                    |
| Single edge pinched on both sides | `<f>`, `<(f)>`                                  | A pinched edge is one node; it has one side                                |
| Pinch of a node                   | `<A`, `A?`, `(User)>`                           | A pinch merges the ends of a group; a node has none: attach it with `/`    |
| Pinch of nothing                  | `(f/*, g/*)>`, `[f g]?`                         | Every branch exposes nothing on that side                                  |
| Warning: pinch of one end         | `<(f, A)`, `(a, [b])! k`                        | The pinch merges one end with nothing; write the pieces apart: `a! k, [b]` |
| Kind on a reference               | `f?` where f is declared, `@A.f?`               | A kind is set where its node is made: `f?` where f is declared             |
| Kinds disagree                    | `(a?, b!)>`, `validate? Valid/yes`              | A node has one kind, and a named node is plain                             |
| Two names for one node            | `a/A B/b`, `[A/f/B]`                            | One node, one name; a loop starts and finishes at one node                 |
| Loop outside brackets             | `A/f/A`, `Comment/(parent/Comment)`             | An edge outside `[ ]` starts and finishes at different nodes: `[A/f]`      |
| Warning: node attached on both sides | `f/B/g`                                      | Attach the node to one edge: `f/B g` or `f B/g`                            |
| Reference to a null node          | `k f/*, j/f>`                                   | A null node is private to its term                                         |
| `*` not on one side               | `*`, `f/*/g`                                    | A null node is a start or a stop: it holds the ends of one side of one term |
| Both ends null                    | `*/f/*`                                         | An edge from nothing to nothing says nothing                               |
| Mark out of place                 | `f* g`, `f+`, `(a, b)+`, `f \| g`, `?f`         | `*` and `+` are quantifiers, `\|` is "or": none is a graph mark; `?` is a postfix |
| Tight symbol apart                | `f / g`, `< f`                                  | A tight symbol touches what it joins                                       |
| Atoms touching                    | `f(g)`, `*f`, `A(f)`                            | Only `/` and `.` join what touches; write a space for a path               |
| Value in a graph                  | `G := f "x"`, `G := 2/f`                        | Values follow keys                                                         |
| Node inside itself                | `G := @G`, `A := @B` with `B := @A`             | Containment is a tree                                                      |
| Edge between another node's parts | `K := @G.A/f/@G.B`                              | Every edge of K has an end on K's own nodes                                |
| Inside of an unknown node         | `G.X := …` with no X in G                       | `G.A :=` defines the inside of a node G already has                        |
| Undefined node                    | `@Nope`, `@T.UUDI7`, `@A.k>`                    | `@` reaches what exists; it never creates                                  |

### Levels

| Error                            | Example                                      | Why                                                             |
| -------------------------------- | -------------------------------------------- | --------------------------------------------------------------- |
| Empty level                      | `G := f \|\| \|\| m`                         | Every level declares something                                  |
| Level inside a branch            | `G := f (g \|\| α)`                          | `\|\|` stands only at the top of a definition's graph           |
| Side not declared                | `<(f, g)> \|\| f/α/B`                        | Only level 1 makes nodes; above it a named node is a side       |
| Cells between non-parallel cells | `f/α/h` in a square, `f/α/B` with f : A → B  | α : f ⇒ h needs f and h to share start and finish; 1_B starts at B |
| Path as a side                   | `(f h)/α/g`                                  | Sides are single named cells; name the composite first          |
| Unnamed side                     | `f/α β/g`, `α`, `(α, β)/g` at level 2        | Every end of a cell lands on a named cell                       |
| Two names for one side           | `f/α/g h/β/k` at level 2                     | The space puts g and h in one place; each cell keeps its own sides |
| Not a cell                       | `<(f, g)> \|\| f/α/*`, `f/α?`, `f/α/@A.X`    | `*`, kinds and other nodes' parts are level 1 only              |
| Pinch above level 1              | `<(α, β)`, `<α/β/g` at level 2               | Sides are named, so there is nothing to pinch                   |

### Values, types and keys

| Error                               | Example                                        | Why                                                                         |
| ----------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------- |
| Undefined name                      | `ink: .f wran`                                 | Every name is defined before its use                                        |
| Unknown key                         | `colour: .A red`                               | Did you mean `ink`, `stroke` or `fill`?                                     |
| Not a type                          | `warn :: Colour := red`                        | Types are defined before their use                                          |
| Values joined                       | `T :: a \| b`                                  | Values are enumerated: `T :: { a, b }`                                      |
| Keys and values in one type         | `T :: { a, key: Text }`                        | A type holds values or keys, never both                                     |
| Type including itself               | `A :: B` then `B :: A`, `A :: A+`              | A type holds other types' values, never its own                             |
| Contract broken                     | `warn :: Color := circle`                      | A type written in a definition is checked                                   |
| Wrong type                          | `shape: .A red`, `style: flow`                 | A `Color` where a `Shape` is expected                                       |
| Does not apply                      | `shape: .f box` on an edge, `span: .A 2`       | A key applies to the motifs its declaration names                           |
| Value given to a flag, value missing | `hide: .f yes`, `face: .A`                    | Flags take no value; a slot that admits no nothing needs one                |
| Not invertible                      | `size: .A 2!`, `/solid/r-arrow!`               | `!` names a twin, and only a type with twins (`T!`) has one                 |
| Key given too often                 | `class: flow` twice in one table, two `main:` in one proof | An attribute has one value per subject; in one table, write it once |
| Key missing                         | a table with no `pk:` in a schema              | A key without a postfix is required at every anchor its class admits it on  |
| Not admitted by the class           | `axiom/pk: &zone.id` in a flow                 | A fact is admitted by its class's case                                      |
| Group against a product             | `uk: (.User.(a, b), .Tag.(c))`                 | A product slot takes one whole                                              |
| Group without one anchor            | `uk: (.User.id, .Tag.id)`, `pk: .(user, Tag.id)` | A motif's group shares one anchor: a key's edges leave one table          |
| Case sets its own class             | `class: &zone table` in a case                 | A case sets what its zone holds: `.&zone`                                   |
| `\|` between arguments              | `label: (.a \| .b) "x"`                        | A description's group is "and": `(.a, .b)`                                  |
| Element as a bare word              | `label: f "x"`                                 | An element is reached with `.`: `.f`                                        |
| Name malformed                      | `-x`, `x-`                                     | A name's hyphens are single and inside it                                   |
| Number malformed                    | `.5`, `1.`, 19 digits                          | A number is digits, with digits on both sides of a point                    |
| Colour malformed                    | `#ggg`, `#12345`                               | A colour is `#` and 3, 4, 6 or 8 hex digits                                 |
| Delimited value in a train          | `#fff/solid`, `"a"/"b"`                        | Text, math and colours delimit themselves; give each its slot               |
| Prelude without `Layer`             | a prelude that never defines `Layer`           | The drawings' tables are read as `Layer` (an error in the prelude)          |

### Style

| Error                         | Example                                                  | Why                                                          |
| ----------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| Does not apply                | `fill` on an edge, `arrow` on a node, `line` on an edge  | An edge's line is part of `arrow`                            |
| Direction word                | `side: .f left`                                          | Styles never name a direction on the page                    |
| Empty arrow                   | `arrow: .f //`                                           | An arrow draws something; to draw no edge, `hide:` it        |
| Head on an undirected edge    | `arrow: .f /solid/r-arrow` with `f/`                     | The drawing would show a direction the relations don't have  |

### Places

The analysis (fab-core) rejects what the language says alone:

| Error | Example | Why |
| --- | --- | --- |
| Wrong type | `flow: north/north/east`, `flow: 0/north`, `flow: /0`, `grid: box` | Two compass points at most; numbers and compass points never mix; a normal follows its number |
| Does not apply | `span: .A 2`, `collapse: .G` | A span and a collapse are an edge's |

The place layer (fab-layer-place) rejects what depends on the seed and the graph:

| Error | Example | Why |
| --- | --- | --- |
| Seed not a tiling | `grid: 5` | The seeds are `3` and `4` |
| Number not whole | `grid: 3.5`, `flow: 0.5`, `span: .f 1.5` | Seeds, directions and spans count; only a metric's steps are fractions |
| Not an area | `flow: 0/2`, `flow: 0/1!` | An area is two directions of one edge, both mirrored or neither: `k`, then `k` or `k+1`, modulo the seed's sides |
| Directions that cancel | `flow: north/south`, `flow: south/south` | Two compass points must be adjacent |
| Step of nothing | `metric: 1/0` | Every step is drawn |
| Span of nothing | `span: .f 0` | Same-rank edges are open (`layout.md` §12) |
| Spans that disagree | `<(f g h, m n)>` with `span: .m 1` and `span: .n 1` | Both branches end at one node, so their spans must add up alike |
| Collapse between different ends | `collapse: (.f, .g)`, f : A → B, g : A → C | Only edges with the same two ends share a route; `collapse: &edge` collapses what it can, and reports nothing |
| Collapse of a cell's side | `<(f, g)> \|\| f/α/g` with `collapse: (.f, .g)` | A 2-cell is drawn between its sides |

### Proofs

| Error                                   | Example                                         | Why                                                     |
| --------------------------------------- | ----------------------------------------------- | ------------------------------------------------------- |
| Equation between non-parallel paths     | `.f == .g` in `f g`                             | Both paths must have the same start and finish          |
| Ambiguous universal property            | `pushout: .M` with two squares finishing at M   | The cocone must be determined; give the square explicitly |
| Foreign key to a table without a key    | an edge to `Tag` with no `pk:` reaching it      | A foreign key references the target's key               |
| One-to-one without a unique key         | `cardinality: .e 1?/1`, e not in a `uk`         | One-to-one needs a unique key                           |
| Optional reference not nullable         | `cardinality: .e 0+/1?`, e not `nk`             | A target end of at most one means the column may be empty |
| Requirement broken                      | a table with members, if its case requires none | A class's requirement holds in every zone of the class |
| Requirement outside a case              | `proof/require: …` in `@X :>`                   | A drawing's own check is a lemma                        |
| Path used as a key                      | `uk: .User.(email nick)`                        | The space is a path; a key is a group of columns        |

## Examples

In this spec, each line of a code block is an independent definition. A real program defines each node once.

**Mathematical diagrams**

```
Sq   := <(f h, g k)>              -- a square: f;h and g;k from A to D
Tri  := <(f g, h)>                -- a triangle: f;g and h from A to C
Iso  := [f g]                     -- f : A → B, g : B → A
Endo := [f]                       -- f : A → A
Und  := f/                        -- f connects A and B, in no direction
Cyc  := [f g h]                   -- a directed triangle: f, g, then h back to A
Pair := <(f, g)>                  -- a parallel pair f, g : A ⇉ B
Nat  := <(f, g)> || f/α/g         -- a natural transformation α : f ⇒ g
Eq   := <(f, g)> || [f/α g/β]     -- α : f ⇒ g and β : g ⇒ f
Pr   := X/(g1, f, g2), f>/(p1/g1>, p2/g2>)  -- the universal property of a product
```

**Flow diagrams**

```
If    := f? <(fg g, fh h)? k      -- decision, two branches, merge
While := f? <([b], e k)           -- body b loops on the test; e exits to k
Exit  := f? <(fg g/*, fh h k)     -- g's branch stops; only h continues to k
Loop  := f? <(fg g, fh h k/<f)    -- k : cod(h) → dom(f), back before the test
Par   := */s! <(a, b)! t/*        -- start, fork, two parallel branches, join, stop
```

**One graph, two drawings**

```
@Par :> { class: flow }
@Par :> { class: category }       -- the same graph, drawn a second time
```

### A flowchart: order fulfilment

An order is validated, then payment and stock reservation run in parallel, each with its own retry loop, before the order ships. States are named nodes. Decisions and bars are anonymous, and are described through their canonical references.

```
Order := (
    */receive/Received validate? <(
        yes/Accepted fork! <(
            charge? <(paid, [declined/Waiting retry]),
            reserve? <(reserved, [short/Backorder restock])
        )!
        ready/Ready ship/Shipped close/*,
        no/Rejected notify/*
    )
)

@Order :> {
    class: flow
    style: dark
    style/
        label: .Received           "Order received"
        label: .<(yes, no)         "Valid?"
        label: .<(paid, declined)  "Payment accepted?"
        label: .Waiting            "Wait 10 min"
        label: .<(reserved, short) "In stock?"
        label: .Shipped            "Shipped"
        label: .Rejected           "Rejected"
        label: (.yes, .paid, .reserved) "yes"
        label: (.no, .declined, .short) "no"
        arrow: (.retry, .restock)  /dashed/r-arrow
        bend:  (.retry, .restock)  inner
}
```

- `*/receive` opens the flow at a start; `close/*` and `notify/*` end it at two stops.
- `validate? <(…)` puts a decision at the end of the edge validate, and starts both branches there. A named node is never a decision, so the state Received and the decision are joined by that edge, and the decision is described through its canonical reference, `.<(yes, no)`.
- `fork! <(…)!` forks and joins on anonymous bars; `ready` leads from the join to the state Ready. Under `(`, the line end after `)!` is a space.
- `[declined/Waiting retry]` is a loop: declined leads to Waiting, and retry back to the loop's start. A loop exposes its start on the left, which the pinch makes the payment decision, and nothing on the right, so only `paid` reaches the join. The same holds for `[short/Backorder restock]`.
- The fork is matched by a join, and both loops are choice loops, so the graph is well-structured.

### A database schema: documents and comments

Users belong to organizations through memberships, projects belong to organizations, and documents live in projects, with comments that can reply to each other and tags attached through a join table.

```
T := UUID7, DTZ, String, Text, JSONB, Bool   -- defined, never drawn

Db := (
    Membership/(user/User, org/Organization),
    Project/owner/Organization,
    Document/(project/Project, author/User),
    Comment/(document/Document, writer/User, [parent]),
    Tagging/(doc/Document, tag/Tag)
)

Db.User         := */(id/@T.UUID7, email/@T.String, nick/@T.String, name/@T.String, created_at/@T.DTZ)
Db.Organization := */(id/@T.UUID7, name/@T.String)
Db.Membership   := */(id/@T.UUID7, admin/@T.Bool)
Db.Project      := */(id/@T.UUID7, name/@T.String)
Db.Document     := */(id/@T.UUID7, title/@T.String, body/@T.JSONB)
Db.Comment      := */(id/@T.UUID7, text/@T.Text)
Db.Tag          := */(id/@T.UUID7, label/@T.String)
Db.Tagging      := */(id/@T.UUID7)

@Db :> {
    class: schema
    style/
        label: .writer "author_id"
        label: .User   "users"
        fill:  .User   muted
    proof/
        axiom: .(parent document) == .document  -- a reply is on its parent's document
        axiom/pk: &zone.id
        axiom/nk: .parent
        axiom/
            cardinality: .&edge  0+/1
            cardinality: .parent 0+/1?
        axiom/
            uk: .User.(email, nick)
            uk: .Tag.label
            uk: .(user, org)
            uk: .(doc, tag)
}
```

- Every foreign key goes from the table holding it to the table it references, so foreign keys compose like functions, and `.(parent document) == .document` is a real path equation: both sides go from Comment to Document.
- The tables are Db's own nodes, given their insides by `Db.User :=` and the rest. Each inside is a fan out of one sealed start, its row, so every column is a stub; `/` distributes over the group, so every column lands on the row.
- Each foreign key is one edge in Db, drawn as a row of its table: `document` is the row `document_id`, with its arrow to `Document.id`.
- T is defined and never drawn; `@T.UUID7` reaches its nodes from the root, so every table shares them.
- `Comment/(…, [parent])` is a self-reference: a loop exposes its start, so `/` attaches Comment there, and `parent` is a loop on one table.
- Foreign keys share Db's scope, so Comment's author is `writer`, labelled `author_id` for its column.
- `class: schema` is Db's alone; the schema case makes its members tables, which the table case draws as tables.
- `pk: &zone.id` gives every table its key, each table its own anchor; `uk: .(user, org)` is Membership's, written where its foreign keys are. `cardinality: .&edge` reaches Db's own edges, the foreign keys, and the narrower `cardinality: .parent …` overrides it. Membership and Tagging are join tables; many-to-many relationships are two many-to-one foreign keys. No arrow styles are written: the crow's feet come from `cardinality`.

### A git history: commits as arrows

A commit is a change, so it is an edge from one state of the code to the next, and branches and tags are names for states. A branch is a fork, and a merge is the one place where history stops being a tree: both branches reach the merged state, and the square they form is a pushout, as in categorical theories of patches.

```
Repo := (
    */init readme/Fork <(fix/Main, login session/Feature),
    (Main/merge, Feature/merge')/Merged bump/V1 <(hotfix/Head, spike/Spike)
)

@Repo :> {
    class: git
    style/
        shape: (.Head, .Feature, .V1, .Spike) round
        fill:  (.Head, .Feature, .V1, .Spike) muted
        label: .Head    "main"
        label: .Feature "feature/auth"
        label: .V1      "v1.0"
        label: .Spike   "spike/cache"
        label: .init    "a1f3 init"
        label: .merge   "f6c3 merge feature/auth"
        arrow: .merge'  /dashed/r-arrow
    proof/
        axiom/init: .init
        axiom: .(fix merge) == .(login session merge')  -- both paths from the fork meet
        lemma/pushout: .Merged                          -- fAB checks the merge is clean
}
```

- `*/init` starts the history from nothing: before the first commit there is no state. `init` is a stub, and `axiom/init:` states it is the first commit: optional, at most one per branch, and derivable.
- `readme/Fork <(fix/Main, login session/Feature)` is a branch: the pinch fans out of Fork, main gets fix, and feature/auth gets two commits.
- `(Main/merge, Feature/merge')/Merged` is the merge. A merge commit has two parents, so it has two legs: `merge` from main and `merge'` from the feature, drawn dashed as the second parent link. The repeated names glue the legs onto the branch heads, and `/` distributes `Merged` over both.
- The refs are a group: `(.Head, .Feature, .V1, .Spike)` against a slot of one motif distributes, so each is drawn round and filled; the commits between are the class's points.
- The proof states, as an axiom, that the merge square commutes, and asks, as a lemma, whether `Merged` is its pushout. A merge conflict is exactly the case where no such pushout exists, so the checker would refute the lemma.

The same history can be written branch by branch, each branch a node of its own, and the repository as the node holding them ([`examples/update/git-simple.fab`](../examples/update/git-simple.fab)):

```
Repo    := @Main, @FeatOne, @FeatTwo

Main    := */init commit1 commit2 commit3 commit4 commit5
FeatOne := (@Main.commit2>)/commit1 commit2 commit3 commit4
FeatTwo := (@Main.commit2>)/commit1 commit2 merge/(@Main.commit3>)

@Repo :> {
    class: git
    proof/axiom/main: .Main
    proof/lemma/init: .Main.init
    style/
        label: .FeatOne "feature/cache"
        label: .FeatTwo "feature/auth"
}
```

- `Repo := @Main, …` reaches forward, from the root: the three branches are Repo's members, drawn inside it. The git case makes them git histories, and Repo's style reaches them, beneath their own.
- Each branch starts where it leaves another: `@Main.commit2>` is the state after Main's second commit, shared with Main, so both branches fork from it. The merge lands on `@Main.commit3>`. In a graph, these aliases attach with no warning; a description would name them `.Main.<commit3` and `.Main.<commit4`.
- Repo holds zones, so `main:` is required: one, `.Main`.

## Mathematical reading

A graph denotes a presentation by its edges, graded by dimension: the shape from which a free category, a commutative diagram or a higher category is built.

**Nodes as a quotient.** Let E be the declared edges. The ends are P = E × {start, finish}, and the syntax generates an equivalence \~ on P. The nodes are the classes, V = P/\~, and source and target s, t : E → V send an edge to the class of its end. In Set this quotient is a coequalizer, so a graph is obtained by gluing free edges.

**The layers.**

- **Definitions** give the free structure: the graph E ⇉ V, the cells above it, and the category of paths they generate. With levels, a definition is a **polygraph** (computad): generators at each dimension, each with source and target in the dimension below. A node with an inside is an object that is itself presented.
- **Style** is a function on the elements of that structure into the key monoid (layers composed by the cascade, identity the empty table). `base` makes it total.
- **Proofs** give a quotient: equations generate a congruence on paths, so a graph with proofs denotes F(G)/\~. Universal properties are claims about cones in that quotient. Together, relations and proofs form an Ehresmann sketch: a graph, plus the diagrams that must commute and the cones that must be limits.
- **Values and types** form an environment of typed names, single assignment; a type is a set of values.

| fAB                        | Mathematics                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| Edges first, nodes derived | Arrows-only (single-sorted) definition of a category                                       |
| `<f`, `f>`                 | s(f), t(f): the identities on f's start and finish                                         |
| `s t`                      | Composition of open graphs along one point: a pushout over a point                         |
| `s, t`                     | Coproduct in the category of graphs; in descriptions, subjects side by side; in types, a product |
| `<(s, t)`, `(s, t)>`       | The Frobenius (co)multiplication on a point: n ends merged into one; the wedge sum         |
| `<(s, t)>`                 | Parallel composition                                                                       |
| `A/f`, `<f/g/f>`           | Attaching an end to a written node: a pushout along that node                              |
| `/` over a group           | Gluing distributes over coproducts                                                         |
| `[f g]`, `[f g h]`         | A loop: the boundary of a face, which a 2-cell or an equation can fill                     |
| `[f]`                      | Endomorphism                                                                               |
| `f/`                       | An undirected edge: an edge that is its own reverse                                        |
| Where nodes meet           | A partial commutative monoid of labels (name, kind); a meeting is defined when the join is |
| `?`                        | Choice: exactly one branch, coproduct-like                                                 |
| `!`                        | Parallel: all branches, product- or tensor-like                                            |
| `*`                        | A fresh node of degree one: the end it holds leaves the interface                          |
| `\|\|`                     | The grading of a polygraph by dimension                                                    |
| `f/α/g`                    | A 2-cell α : f ⇒ g between parallel arrows                                                 |
| `G.A := …`                 | An object presented in turn: a category as an object                                       |
| `style:`                   | A total function from elements to keys                                                     |
| `proof:`                   | A congruence on paths, and limit cones                                                     |

## Open questions

**Structure**

- **Defining edges.** What an edge's inside means: a graph along an arrow, a subprocess, whose inner ends must match the edge's ends (`review := check approve`).
- **The header.** Its syntax in this grammar, its boundary, which further keys it holds (`strict`, `warnings`, `broken`), and the command line's flag to force a rule on files that opted out (`statements.md` §22.7).
- **Reaching into a zone through its boundary,** rather than to the whole.
- **Two drawings of one zone:** how they are arranged beside each other, and how a diagnostic or the language server says which one it means.
- **What a flow could draw of its cells,** if anything, and how many levels stay readable.
- **How a category draws `?` and `!`.** They are defined the same way in every graph; what a category shows of them is the renderer's to decide.
- **Well-structuredness.** Whether to warn on a `!` fork with no matching join, especially inside a loop, where tokens multiply without bound.
- **Open name sets.** Whether a graph may admit names on mention. Deferred: types are listed explicitly for now.
- **Patterns of edges.** A way to build several edges from one pattern. Not decided; every edge still has its own name.

**Motifs, values and keys**

- **Motifs beyond the built-in ones:** η's findings (`&refutable`, `&undecidable`) and flow's `&dead-end` are produced by a layer. Can a program define motifs other than unions?
- **Units:** without `Length` and `Angle`, everything is a `Number`, and units are not checked.
- **Element bundles:** a named table composed onto an element, which would need `style:` on more than zones.
- **Entries without keys:** a failed lemma is reported by its line, not its name; whether entries may be named.
- **Turning off a flag** that a lower layer set, now that `!` only names twins.

**Style**

- **The fallback for `outer`** on a lone edge that borders no region.
- **The prelude's contents** beyond the draft: more colour names and tables, and whether `base`'s sizes are right.
- **A renderer's fallback per type,** for a value or a key it cannot draw.

**Place**

- **Offsets** between nodes, probably written on edges (`layout.md` §8); **same-rank edges** (a span of 0); a metric per axis; the GJH tail, for grids beyond `3` and `4`; a member's grid inside its container; routing, loops and stacking, with the solver (`layout.md` §12).

**Proof**

- **What the checker checks,** whether statements imply others (two commuting squares imply the outer rectangle), and what is drawn for them (corner marks ⌟ ⌜, dashed unique arrows).
- **Explicit cones.** How a universal property names its square when it can't be inferred from the node.
- **Which facts each class admits** beyond the prelude's first cases.
- **What a requirement can say:** the propositions `require` needs, such as "`.&zone` is empty", with step η.
- **Equations.** They are written `==` and `~=`; what `~=` means (isomorphic objects, or commuting up to an invertible 2-cell) and the rest of their design is open.
- **Proof equations** over partial edges: `.(parent document) == .document` holds only where `parent` is defined.
- **Undirected edges in equations,** which have no composition order.
- **Referenced keys and exclusive groups:** a foreign key referencing a key other than the target's `pk`, and "exactly one of these foreign keys is set", which the earlier schema facts had (`refs`, `required`).
- **Strict proofs:** each axiom that follows from the others warned as a possible lemma, opt-in.
- **Column names for emitters.** A foreign-key row's label is its column's name; whether an emitter reads it from `label:` or from a schema key of its own is open until fAB emits SQL.

**Coming.** Decided, and due in a later revision:

- **Recovery entry by entry inside blocks.** Inside a block the parser can recover at each line or comma, so a statement with a syntax error there could still draw its good parts, with the broken one as a hole. Until then the whole statement is broken.
- **Restrictions and passes** (`statements.md` §17). Definitions describe every structure with a reading; a class narrows it. The class states what is drawn, which proofs may be posited, and which structures become findings, classed by reason: `&refutable` (contradicts the class, an error) and `&undecidable` (has no check there, a warning), each with narrower motifs per structure. A pass acknowledges a finding, by element or by motif, with an optional reason. A pass reaches only findings, never a language error; it leaves a note and never changes the exit code, and a pass that matches nothing warns.

**Reserved.** Constructs whose meaning is open are errors until decided, each marked *reserved* in Errors. Deciding one lifts its error:

- Defining an edge's inside (Defining edges, above).
- `/- … -/`, the block comment.

**Settled on 4 December** (`tightening.md`): the tightened grammar. A bare word belongs to where it stands, and descriptions reach the graph through `.x`, `&m`, `@X`; values are bare; `:=` defines, `::` types, `:>` draws, and definitions draw nothing; nodes may have insides, reached from the root with `@`; `[ ]` loops, `<` and `>` pinches, `||` levels; motifs by sort, shape and marker; keys counted by their postfix, attributes (none, `?`) resolved by the cascade and entries (`*`, `+`) added up; a binding reaching what its subject reaches; motifs checked by membership and anchor, with `&out` and `&in`; a class's rules as `require`; `Layer` the one name the language knows in the prelude; `--` comments, and blocks only after `{`, `(` or a tight `/`.

**Settled on 1 November** (`joining.md`): the grammar of joining. Composition is typed and never merges silently; pinches are the only collapse; nodes meet only when their names and kinds agree.
