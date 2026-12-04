# Tightening the grammar, 2026-11-20 (revised 2026-12-04)

A refinement of `spec.md` toward a tighter grammar: fewer sorts, sigils that each do one thing, punctuation that only builds the tree, and one way to describe anything. The graph calculus was sound, but the rest of the language grew beside it as a parallel syntax:

- four sub-languages (terms, brackets, types, records) used the same symbols with different meanings;
- `:` marked types, descriptors and the three statements, and the zone was a sort beside the node;
- `!` meant a parallel node in terms and a twin elsewhere, and `+` both a pinch and a reference;
- brackets held names, numbers, glyphs, tuples and nil alike;
- braces meant a table and also "keep reading past the line end";
- subjects came before descriptors, with a distribution rule of their own;
- every diagram defined was drawn, so a definition could not be reused without being drawn;
- the grammar encoded meanings, so it grew with every operator.

This document holds **what is settled**, and lists at the end what is still open; why each was decided, and what was rejected, is the decision note [`tightening.md`](tightening.md). It is folded into `spec.md` (revision of 4 December), which states the language; this note keeps the design's shape. The programs in this syntax, and the prelude, are in `examples/update/`; they replace the `.r2`, `.r3` and `.r4` drafts. `make examples` reads only `examples/*.fab`, so it skips them until the code speaks this syntax, when they become the examples.

**The principle: a bare word belongs to where it stands, and whatever reaches into a graph from outside carries a sigil.** In a graph, a bare word is an edge or a node; after a key, a value; in a type's braces, a value or a key. A description reaches the graph through `.x`, `&m` and `@X`, never bare. So values need no brackets, and the parser decides every reading from the position and the mark beside it. The grammar itself is loose (§12): it knows shapes, and an operator table gives the operators.

## 1. Names by shape

| Shape              | Is                                                         | Example                         |
| ------------------ | ---------------------------------------------------------- | ------------------------------- |
| `PascalCase`       | a node in a graph; a type in a type position               | `User`, `Caption`               |
| `kebab-case`       | an edge in a graph; a value after a key or in a type's braces | `writer`, `solid`, `dark`    |
| `key:`, `key/`     | a key taking arguments; a key opening a block of keys      | `label:`, `style/`, `axiom/pk:` |
| `&kebab-case`      | a motif: a set of a graph's elements                       | `&edge`, `&stub`, `&choice`     |
| `.x`               | an element of the description's owner; `.` the owner       | `.User`, `.(user, org)`         |
| `@X`               | a node from the root                                       | `@T.UUID7`, `@Db`               |
| `"…"`, `$…$`, `#…` | text, math, a colour                                       | `"users"`, `#1f2328`            |
| `1`, `0.5`         | a number                                                   | `0.85`, `4!`                    |
| `*`                | the null node                                              | `*/init`, `close/*`             |

- **The lexer reads shapes, not sorts.** `PASCAL` (upper case first) and `KEBAB` (lower case, `_` or non-ASCII first) share one name body (letters, digits, `_`, `'`, non-ASCII, `-`). Sigils are symbols touching a name. The parser and the analyser give the sorts.
- **A name never starts or ends with `-`,** and `--` starts a comment, so a name never holds it either. A kebab name's hyphens are single and inside it: `r-arrow`, never `-x`, `x-` or `a--b`. So `-x` is never a minus sign: there are no negative numbers, and a twin is written `!`.
- **`*` is a symbol with a meaning of its own: the null node.** It is the only one in the grammar. Where an atom goes, `*` is the null node (`*/f` is NULL_NODE, `/`, KEBAB); touching a type or a key on its left, it is the quantifier (§6). In a graph it is only ever the null node.
- **Comments run from `--` to the line's end,** as in Lean, Agda and Haskell. `/- … -/` is reserved for block comments: neither can occur in code, since a name never starts or ends with `-`. `//` is no comment: it is a train of three empty places (§9.1).
- **Nodes and types share PascalCase, in separate namespaces chosen by position.** A graph holds nodes, and a type position holds types. In a description an element is always written with `.`, so a bare `PascalCase` there is a type. `T := …, Text, …` makes a node Text; `@T.Text` is not the type `Text`.
- **Edges and values share kebab-case, never in one position.** A value never stands in a graph, and an edge never stands bare in a description. A value's own name is checked against the slot it fills (§9).
- **A case mistake is a name error,** reported where the name is (*no node `user`*), not a lexing failure.
- **`#` starts a colour,** and named nodes are bare.

## 2. Statements

| Statement                   | Says                                                       |
| --------------------------- | ---------------------------------------------------------- |
| `G := …`                    | defines a node by its inside                               |
| `x :: T := v`               | defines a value of type T; `x := v` infers the type        |
| `T :: { … }`                | defines a type by its values, or a record type by its keys |
| `T :: A \| B`, `T :: A/B`   | defines a type as a union, or as a tuple                   |
| `&m :: &a \| &b`            | defines a motif as a union of motifs                       |
| `&m := { … }`               | defines the defaults of every element of &m                |
| `&zone/class: k := { … }`   | a case: defines the defaults of the zones whose `class:` is k |
| `@X :> { … }`               | draws X, described by the table                            |

- **`:=` defines, `::` types, `:>` draws.** A node is a value of the graph, so it is defined with `:=`, as a named value is. `::` is the judgement "belongs to": a value to its type, a type to the set its body makes (§9). `:>` reads "then": X, then drawn so.
- **A motif's defaults are a definition, as a value's is.** `&element :: &node | …` gives a motif its type, and `&zone := { … }` its table: the same pair as `x :: T := v`. So they are made once: a program cannot redefine `&zone :=` (*defined twice*), and the prelude's defaults are fixed, as a standard library's are. A program styles its drawings through their tables (`style: dark`). Each `:` statement keeps one meaning: `:=` binds a name, or a motif, to what it is; `:>` makes a drawing.
- **Every statement starts its line, and its operator is loose:** `G := f`, never `G:=f`. A key's colon touches its name.
- **Definitions draw nothing.** A program defines graphs, types and values, and draws only what it describes: **each `@X :>` makes one drawing of X**, and several make several drawings, side by side. One definition can so be drawn twice, as a flow and as a category. A motif's defaults and the cases are what every drawing starts from (§11).
- **A statement inside a body is scoped to that body:** a token bound in a table (`ink := #333333`) binds for what the table applies to, and a type defined in a case (`FlowFact :: { … }`) exists for that kind only.

## 3. Graphs

### 3.1 Nodes and edges

- **A graph has two sorts, nodes and edges, both bare.** `A/f/B` is f : A → B.
- **There is no zone sort. A node may have an inside, and an edge never has one.** In category theory an object may itself be a category, given by a presentation or not. Cells lie between edges, never in them.
- **Defining a node gives it its inside,** at any depth. `G := f g` is the node G with the inside `f g`, and `G.A := x y` gives G's inner A its own. `G := *` is a node with no inside. Defining an edge stays reserved.
- **An edge between nodes with insides is a morphism between them,** a functor where they are categories. Its action is unstated, as an edge's always is.

### 3.2 Scope and `@`

- **A bare name binds in the node being defined,** made at its first use. `G` inside G is another node, G's own.
- **`@` references from the root, and never creates:** `@G`, `@G.A`, `@G.A.B`. Paths go down with `.`, so `@G.A` is the same node wherever it is written.
- **`@` may reference forward:** `Repo := @Main, @FeatOne` before Main is defined. A bare name never does.
- **A node is never inside itself.** `@G` inside G is an error, and so is a cycle of members through forward references (`A := @B`, `B := @A`): containment is a tree.

### 3.3 Members, and reaching in

- **`@G`, a whole node, is a member** of the node that names it: its own node, standing for G, drawn inside the first node that names it.
- **`@G.A`, a part, stays G's.** The container only reaches it.
- **No node writes into another's inside.** Every edge of K has an end on K's own nodes, members included.

| Written                                    |                                                      |
| ------------------------------------------ | ---------------------------------------------------- |
| `Db := ( Membership/user/User, … )`        | Db's own nodes; `Db.User := */(id/@T.UUID7, …)` gives User its inside |
| `FeatOne := (@Main.commit2>)/commit1 …`    | commit1 starts in Main and runs on in FeatOne        |
| `K := @G.A/f/@G.B`                         | error: an edge between G's parts, declared outside G |

Parentheses around a reference, `(@Main.commit2>)`, change nothing: they show where the node is.

### 3.4 Joining

| Written       | Is                                                                   |
| ------------- | -------------------------------------------------------------------- |
| `f g`         | composition: g follows f, through a new node                          |
| `A/f`, `f/B`  | `/` attaches a node at an end: A at f's start, B at its finish        |
| `f/`, `A/f/B/`| an empty side: the edge undirected                                    |
| `[f g]`       | a loop: f then g, back to f's start; `[f]` is an endomorphism         |
| `[A/f B/g]`   | a loop through named nodes                                            |
| `A, B, C`     | nodes standing apart: nothing joins them                              |
| `*`           | the null node, attached as any node: `*/receive`, `close/*`           |

- **A space composes, and needs an edge on at least one side.** `A B` is an error: two nodes are connected only through an edge. Nodes apart are separated by `,`.
- **`[ ]` is the loop, and only the loop.** It replaces the old slash cycle: `f/g` is now `[f g]`, and `/` is left to attach. A loop is a composition closed back on its start, so inside the brackets the space keeps its meaning.
- **`*` is a node.** It attaches with `/` like any other: `*/init`, `close/*`, `*/(id/…, email/…)`. Each `*` is one null node, so `*/(f, g)` starts f and g at the same one.

### 3.5 Levels

A level is a whole graph read against the level before it, one dimension up: its new names are cells, its sides names of the level below. `||` separates the levels.

```
Nat := <(f, g)> || f/α/g
Eq  := <(f, g)> || [f/α g/β]
Mod := <(f, g)> || f/(α, β)/g || α/m/β
```

- **`/` attaches a side, one level down.** `k/α/g` is α : k ⇒ g, as `A/f/B` is f : A → B; a loop of cells, `[f/α g/β]`, is the loop of edges one level up.
- **Levels are ordered by reading,** since each is read against the one before it: `A || B` and `B || A` are different graphs. `||` is not `|`, which is only "or" (§4).

## 4. Punctuation

**Structural symbols build the tree and mean nothing on their own:** `( )`, `[ ]`, `{ }`, `,`, `/`, `.`, `:` and the space. Everything else is an operator, from the table (§12).

| Symbol    | Spacing         | Relation                                                         |
| --------- | --------------- | ---------------------------------------------------------------- |
| `/`       | tight           | a train: in order, each touching the next                        |
| `.`       | tight           | a path: a part of its container                                  |
| `:`       | touching its left | a key: what follows is its arguments                           |
| `,`       | loose           | and: the parts exist at the same time                            |
| the space | loose           | then: in a graph, composition; between arguments, the next       |

The loose operators relate what the structure built:

| Operator  | Relation                                                         |
| --------- | ---------------------------------------------------------------- |
| `\|`      | or: one of the alternatives, in types                            |
| `\|\|`    | the next level, in graphs                                        |
| `==`, `~=`| an equation                                                      |

- **`/` is one symbol, the train, read by where it stands.** In a graph it attaches a node to an edge, or a side to a cell. After a key it joins the places of a value (`/dashed/r-arrow`, `0/`, `1/2`). Before a `:`, or at a line's end, it is a path of keys (`proof/axiom/pk:`, `style/`). Any place may be empty, at the ends or inside: `f/`, `/solid/`, `r-arrow//r-arrow`, and `//`, three empty places. In a key path an empty place is an error, *key with an empty part* (`style/: dark`): a path reaches a key by every part.
- **`.` is tight as `/` is,** and may start a path from the owner: `.Main.init`, `.(user, org)`.
- **`:` touches the key it ends,** and is followed by a space, a line end or the first argument: `label: .User "users"`. `::`, `:=` and `:>` are taken whole, by longest match, and are loose, so `label::` is a statement operator touching its left side, an error, and never a key and a colon.
- **`,` is "and".** In a graph, `(f, g)` is a group of different elements, all present. In a description, a group is several subjects at once. In a type, `(A, B)` is a product: an A and a B together (§9).
- **`|` is "or".** In a type, `A | B` is an A or a B. It never stands between a description's arguments, so `label: (.a | .b) "x"` is an error. It never stands between values either: a set of values is enumerated in braces (§9).
- **A group distributes under every tight separator:**
  - `A/(f, g)` is `A/f, A/g`, and `(f, g)/B` is `f/B, g/B`;
  - `@G.(A, B)` is `@G.A, @G.B`, and `.(f h)` is `.f .h`.
- **In a description, the key's declaration decides how a group is read** (§10). Against a slot of one motif, a group distributes: `label: (.yes, .paid) "yes"` is two entries. Against a product slot, it is taken whole: `uk: .User.(email, nick)` is one key over two columns.

## 5. Delimiters and lines

| Delimiter | Holds                                                                  |
| --------- | ---------------------------------------------------------------------- |
| `( )`     | a group; a graph spanning lines                                        |
| `[ ]`     | a loop                                                                 |
| `{ }`     | a table (a description's, or a named one); an enumeration; a record type |

- **A statement is one line, unless it opens a delimiter.** A graph spanning lines is wrapped in `( )`; a description is always a table in `{ }`, and `@X :> {}` is a drawing with nothing added.
- **A block starts after a line ending in `{`, `(` or a tight `/`,** and nowhere else. Its lines are deeper than the line that opened it, all at one depth; it ends at the first line that is not deeper, which for `{` and `(` begins with the closer.
- **A block's lines follow what opened it.** Under `(`, line ends are spaces, so a graph reads as if written on one line, its branches separated by the commas they always had. Under `{`, each line is an entry. Under a key path ending in `/`, each line is one entry of the path: `style/` then `label: .User "users"` is `style/label: .User "users"`.
- **A tab in indentation is an error,** *tab in indentation*: what looks deeper in one editor would not be in another. Between tokens a tab is whitespace. The formatter indents by four spaces.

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
        label: .Received "Order received"
}
```

## 6. Marks

A mark is a single symbol touching what it changes. Each has one position.

| Mark | Position | In a graph                                    | In a type or a key            |
| ---- | -------- | --------------------------------------------- | ----------------------------- |
| `<`  | prefix   | the left ends meet in one node: `<(f, g)`, `<f` | —                           |
| `>`  | postfix  | the right ends meet in one node: `(f, g)>`, `f>` | —                          |
| `?`  | postfix  | the right ends meet in a choice: `f?`, `(…)?` | zero or one: `Caption?`       |
| `!`  | postfix  | the right ends meet in a parallel bar: `f!`, `(…)!` | the twins: `Number!`, `hook!` |
| `*`  | postfix  | — (`*` is the null node, §1)                  | zero or more: `label*:`, `A*` |
| `+`  | postfix  | — (an error)                                  | one or more: `( &stub+ )`, `1+` |

- **A pinch is one node.** `f? <(g, h)!` is f ending in a choice, fanning out to g and h, which join at a bar. A kind is always on the right, so the node a fan leaves from is made by the edge before it (`f?`), and `<(` only gathers the branches there.
- **On one edge, `<` and `>` reach its ends:** `<f` is f's start, `f>` its finish. That is a reference, as `+f` and `f+` were (§7).
- **`*` and `+` are quantifiers, never graph marks.** `*` is first the null node, a symbol (§1); as a mark it is only a postfix in types, keys and counts. `close*` is now `close/*`.
- **The graph's `?` and `!` are not the data's,** but they never share a position: a graph mark touches an edge or a group in a graph, a type mark a type or a key. `?` is a choice there and "or nothing" here; `!` a parallel bar there, a twin here.
- **Operators touch what they change.** Statements, `,`, `|`, `||` and the relations (`==`, `~=`) are loose.

## 7. Canonical references

- **`<` and `>` reach a node by the ends that meet there,** since a pinch is always one node.
- **Every way of reaching a node is valid, and they are aliases.** A named node is reached by its name or by any end on it: in `yes/Accepted`, `.Accepted` and `.yes>` are one node. A pinch is reached whole or by any of its ends: `<(a, m)`, `<a` and `<m` are one node, and so are `(b, n)>`, `b>` and `n>`. A pinch is made once, where its edges are declared, so a later `<(a, m)` can only reach it.
- **One form is canonical,** the first that applies:
  1. **the name,** for a named node: `Accepted`;
  2. **the composite,** where several edges start: `<(a, m)`; where none start and several end, `(b, n)>`;
  3. **the side,** where one edge starts: `<f`; where none start and one ends, `f>`.

  Starts come before ends, since reading goes left to right.
  - In `f g` the middle node is `<g`.
  - In `<(a b, m n)`: `<(a, m)`, `<b`, `<n`, `b>`, `n>`.
  - In `(a b, m n)>`: `<a`, `<m`, `<b`, `<n`, `(b, n)>`.
  - In `validate? <(yes/Accepted, no/Rejected)`, the choice is `<(yes, no)`; `validate>`, `<yes` and `<no` are its aliases.
- **A description using an alias is warned,** *not the canonical reference*, naming the canonical form: the warning teaches it. In a graph, any end reaches its node with no warning, since a graph attaches where it reads: `(@Main.commit2>)/commit1` reaches the node canonically `@Main.<commit3`.

## 8. Motifs

A motif is a set of a graph's elements, the subject a key is written about. The built-in motifs are found by fab-core from the graph alone, in three groups. Each has a generic name, so a kind's keys say what they need by the graph's shape, never by the kind's own words:

| Group                 | Motif                              | Covers                                                    |
| --------------------- | ---------------------------------- | --------------------------------------------------------- |
| By sort               | `&node`                            | a node                                                    |
|                       | `&zone`                            | a node with an inside                                     |
|                       | `&edge`                            | an edge                                                   |
|                       | `&cell`                            | a cell, an edge between edges                             |
| By shape              | `&stub`                            | an edge with an end on `*`: a column, a first commit, a start or a stop |
|                       | `&loop`                            | an edge whose two ends are one node: `[f]`                |
|                       | `&bond`                            | an undirected edge: `f/`                                  |
| By marker or position | `&plain`, `&choice`, `&parallel`   | a node by its mark: none, `?`, `!`                        |
|                       | `&start`, `&end`                   | a node edges only leave, or only reach                    |
|                       | `&hole`                            | an element that failed                                    |
|                       | `&canonical`                       | an unnamed node, named by its end                         |

- **An element is in every motif it fits:** a node in `&node` and its kind; an edge in `&edge` and each shape it has. No one writes the motif.
- **Other motifs are unions of these,** defined with `::`: `&element :: &node | &zone | &edge | &cell`, in the prelude.
- **Motifs combine as types do** in a key's slots: `( &node | &zone )`, `(&node, &edge)`, `( &stub+ )` (§10).
- **A motif is a set, and reaches the whole drawing,** at any depth; `.` narrows it to the owner, as it always means "from the owner":

  | Written       | Reaches                                              |
  | ------------- | ---------------------------------------------------- |
  | `&edge`       | every edge in the drawing, members' insides included |
  | `.&edge`      | the owner's own edges                                |
  | `.User.&edge` | User's edges                                         |
  | `&zone.id`    | the `id` of every zone in the drawing that has one   |

  A path filters, it never demands: a zone without an `id` is not in `&zone.id`, and no error. A subject that reaches nothing is warned, *matches nothing*. The defaults rely on this: `&zone := { … }` reaches every zone of every drawing.
- **A zone may be drawn as a node** (`style/as: node`): its motif says what it is, its style how it looks.
- **What a diagram is, is its class:** `class: flow`, a value of the type `Class`. Classes are values, motifs are sets of elements, and the two never share a name.

## 9. Values and types

### 9.1 Values

Values are written bare.

| Value      | Written                                | Is                                                    |
| ---------- | -------------------------------------- | ----------------------------------------------------- |
| Text       | `"Hello"`                              | text                                                  |
| Math       | `$f(x) = 1$`                           | math                                                  |
| Color      | `#ff0000`                              | a colour                                              |
| Number     | `1`, `0.5`                             | an exact decimal                                      |
| Count      | `1`, `1?`, `1+`, `0+`                  | a number quantified: exactly, at most, at least        |
| Symbol     | `solid`, `ink`, `dark`                 | a value of the type enumerating it, or a named value  |
| Train      | `/solid/r-arrow`, `0/`, `1/2`          | values joined by `/`: a tuple or a list, by its type  |
| Table      | `{ … }`                                | keys and their values: a record type's value          |
| Proposition| `.a == .b`, a fact                     | an equation, or a fact its kind admits                |

- **Nil is nothing written:** an empty place in a train (`/solid/r-arrow` has no tail), or a slot that admits nothing left out (`fill: &zone`, no fill). There is no nil literal.
- **There are no ranges:** a range is a train, `0/1`, and a cardinality's end is a count.
- **Text, math and colours delimit themselves and are never in a train.** A key wanting a colour and a line takes two slots (`Color Line`).
- **`!` on a value is its twin** (`4!`, `hook!`): its mirror (`statements.md` §28). It never negates.
- **Glyphs are gone.** `<`, `>`, `|` and `*` are grammar, so arrow ends have names (`r-arrow`, `diamond`, `coal`, `hook`), and an editor offers what a slot admits.

### 9.2 Types

A type is a set of values, as in set theory.

| Definition          | Is                                                   |
| ------------------- | ---------------------------------------------------- |
| `T :: { a, b }`     | an enumeration of values                             |
| `T :: A \| B`       | a union: an A or a B                                 |
| `T :: A/B`          | a tuple: an A, then a B, in one train                |
| `T :: { key: … }`   | a record type: the keys a table of it may hold       |

- **Every definition makes a new type, and nothing is an alias.** `Caption :: Text | Math` holds Text's values and Math's, but it is not Text: a Text fits a Caption, a Caption does not fit a Text, and `"x"` fits both by its shape.
- **A type is defined once.** Repeating a definition is *defined twice*, and nothing adds to a type later.
- **Values are enumerated, only types are joined:** `a | b` between values is an error.
- **Two types may share a value's name,** since a value is read against the slot it fills: `diamond` is a shape and an arrow end.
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

- **A record type's braces hold keys, never values** (§10). A type holds values or keys, never both.
- **Built in:** the values of §9.1, and the motifs (§8).

## 10. Keys

A key is declared in a record type's braces, with its subject's motif first, then the types of its slots:

```
Style :: {
    label*: &element Caption?         -- on an element, a label, or nothing
    hide*:  ( &node | &edge | &cell ) -- a motif only: a flag
}
Proof :: {
    axiom*: Proposition               -- a type only: the owner's own key
}
SchemaFact :: {
    pk:  ( &stub+ )                   -- exactly one per table: one or more columns, together
    uk*: ( &stub+ )
}
```

- **A flag is a key with a subject only,** true where written.
- **A key without a subject motif is the owner's own:** `style:`, `axiom:`.
- **A key's declaration is told by where it is,** inside a type's braces. Anywhere else a key is used.
- **A key counts its entries with the postfixes,** per zone holding its subject:

  | Key     | Entries                 | Example                                         |
  | ------- | ----------------------- | ----------------------------------------------- |
  | `key:`  | exactly one: required   | `pk:`, one per table; `main:`, one per repository |
  | `key?:` | at most one             | `grid?:`, `class?:`                             |
  | `key*:` | any number              | `label*:`, `axiom*:`                            |
  | `key+:` | at least one            |                                                 |

  - **The counted zones are found by the subject's motif.** `pk: ( &stub+ )` counts in every zone holding stubs, so every table and never the database around them; `init: &stub` in every branch starting from `*`, and not in a branch forked from another.
  - **A key a default supplies is `?`:** its count is what one description writes, and the cascade keeps the last. Required keys are those nothing supplies: facts.
  - **The layer decides what several entries mean.** A style or a place keeps one per subject and key: the cascade's order first (§11), then the last written among equals. A proof keeps every proposition.
- **A slot's type decides how a group in a use is read.**
  - Against a slot of one motif, the group distributes.
  - Against a product slot, it is one whole of that shape: `( &stub+ )` takes one group of columns, never a group of groups, and the type checker rejects anything else.
- **A use gives the arguments in order, separated by spaces:** the subject, then the values. `label: .User "users"`.
  - The subject may be left out, and is then the owner: `label: "users"`, `style: dark`. It is decidable by shape, since a subject is a motif, an element (`.x`), or a group of those, and a value never is.
  - An argument with a space in it is grouped: `.(parent document)`.
  - An equation runs to the line's end, its elements sigiled: `axiom: .(fix merge) == .(login session merge')`.
- **Keys nest, by `/`.** `style/label: .Received "Order received"` is the one-line form of a `style/` block holding the entry (§5). The flat form and the block are one entry. This is the same law as `G.A :=` against defining inside G.
- **A key nested in another specifies the outer one's entry.** `axiom/pk: &zone.id` is one axiom whose proposition is `pk:`. An `axiom/` block holding several keys is one axiom stating them all.
- **Entries are not keyed:** `axiom.[a]` goes.
- **A path ending in a type admits it:** `axiom/FlowFact` in a case says an axiom may state FlowFact's keys. It has no colon, so it is no entry.
- **Tables compose by juxtaposition, the later one overriding** what both bind and adding the rest. `style: dark` then entries is `dark` with the entries written over it. A named table is a value of its record type, `base :: Style := { … }`, and one table may extend another: `dark := base { … }`.

## 11. Descriptions and layers

`@X :> { … }` draws X, and its table's top keys are the layers:

```
@Order :> {
    class: flow
    style: dark
    style/label: .<(yes, no) "Valid?"
    style/arrow: (.retry, .restock) /dashed/r-arrow
}
```

- **The layers are keys on zones,** declared once in the prelude as a record type, `Layer`: `class?:`, `style?:`, `place?:`, `proof?:`.
- **`Layer` is the one name the language knows in the prelude,** as a C compiler knows `main`. A drawing's table (`@X :> { … }`) and a motif's defaults (`&zone := { … }`, the cases) have no type written, so the analyser reads each as a `Layer`. `Style`, `Place` and `Proof` are reached through its keys, and stay ordinary types. A prelude without `Layer` is an error in the prelude, never in a program. Describing single nodes later only adds keys to `Layer`.
- **A layer is a key whose type holds keys.** Layers are not a syntax of their own: `layer@`, `:style { … }` go.
- **`.` marks the owner's elements:** `.User`, `.writer`, `.(user, org)`. A bare kebab name in a description is a key or a value, never an element, so `.Tag.label` (a column), `label:` (a key) and `label` (a value) never clash.
- **`&m :=` defines the defaults of every element of a motif.** `&zone := { … }` holds them: `class: category`, `style: base` (an ordinary named table), and the place defaults.
- **A case, `&zone/class: flow := { … }`, defines the defaults of the zones whose `class:` is `flow`,** and passes down to the diagrams they hold. It may define its kind's types (`FlowFact :: { … }`), scoped to the kind, and admit them (`proof/axiom/FlowFact`).
- **The cascade reads in order of narrowing,** then by source order among equals:

  ```
  computed < &zone := < the kind's case < the tables composed < @X :>
  ```

  Within one layer, a narrower subject wins: an element over its motif, `&canonical` over `&node`.
- **Proofs are a layer like the others.** `axiom:` and `lemma:` each take many propositions. Axioms are stated, and lemmas checked against the axioms and the lemmas before them.

## 12. The grammar

The grammar knows shapes, never meanings, as Tacet's does: atoms, structural symbols, groups, and operators by their spacing. Which operators exist, and how they bind, is a table. The analyser rejects what the shapes admit but the language does not (`*` or `+` as a mark in a graph, `|` in a graph, `A B`, operators mixed without a group), so the parser is truly permissive.

```
program = { line } EOF ;
line    = [ stmt ] EOL [ block ] ;
block   = INDENT { line } DEDENT ;             -- only under a line ending in `{`, `(` or a tight `/`

stmt    = entry { _ DEFN _ entry } ;           -- :=  ::  :>
entry   = [ tight ~ COLON ] [ _ seq ] ;        -- a key, then its arguments
seq     = list { _ OPER _ list } ;             -- ||  |  ==  ~=   (the table orders them)
list    = apply { [ _ ] COMMA [ _ ] apply } ;
apply   = tight { _ tight } ;
tight   = [ part ] { ~ ( SLASH | DOT ) ~ [ part ] } ;   -- at least one symbol; a place may be empty
part    = { PREFIX ~ } atom { ~ POSTFIX } ;

atom    = PASCAL | KEBAB | MOTIF | NUM | STR | MATH | COLOR | NULL | group ;
group   = L_PAR ( [ seq ] | EOL block ) R_PAR  -- a block's line ends are spaces
        | L_BRA [ seq ] R_BRA
        | L_CUR ( [ seq ] | EOL block ) R_CUR ;
```

`~` is touching and `_` apart, as in `grammar.ebnf`. A train's places may be empty at either end and inside, which `tight` admits.

**Two structural symbols fix how far things reach.** `,` binds tighter than every loose operator, so `T := A, B` is `T := (A, B)` and `x || y, z` is `x || (y, z)`. A key's `:` binds looser than `||`, `|`, `==` and `~=`, and tighter than the statements, so `axiom: .a == .b` is one entry, and `&zone/class: flow := { … }` a case whose head is `&zone/class: flow`.

**The operator table:**

| Operator           | Role    | Level                | Where                                     |
| ------------------ | ------- | -------------------- | ----------------------------------------- |
| `:=`, `::`, `:>`   | loose   | the statement        | at the top of a line; `::` then `:=` chain |
| `\|\|`             | loose   | `seq`                | graphs                                    |
| `\|`               | loose   | `seq`                | types                                     |
| `==`, `~=`         | loose   | `seq`; not associative | propositions                            |
| `<`                | prefix  | `part`               | graphs, references                        |
| `@`                | prefix  | `part`               | from the root                             |
| `>`, `?`, `!`      | postfix | `part`               | graphs; `?` `!` also types and values     |
| `*`, `+`           | postfix | `part`               | types, keys, counts; never graphs         |

- **An operator's role is its spacing:** touching on the right only, a prefix; on the left only, a postfix; touching neither side, loose. No operator is both a postfix and an infix, which the table is checked for, so a run of touching symbols splits one way: postfixes, then one structural `/` or `.`, then prefixes (`f>/(…)`, `@Main.<commit3`, `label*:`).
- **Several loose operators of one level, mixed, need a group** (`a | b == c` is an error).

**The lexer is a state machine,** as `std.zig.Tokenizer` is: a labeled `switch` with one state each for a name, a number, text, math (`\$` escaped), a colour, a comment, an operator, a line end. It reads one byte at a time, never backtracks, and produces:

| Token | Is |
| --- | --- |
| `PASCAL`, `KEBAB`, `MOTIF` | names by shape; `MOTIF` is `&` and a kebab name |
| `NUM`, `STR`, `MATH`, `COLOR` | literals |
| `NULL` | `*` |
| `OPER` | an operator, by longest match in the table, with its index |
| `L_PAR` … `R_CUR`, `COMMA`, `SLASH`, `DOT`, `COLON` | the structural symbols |
| `EOL` | a line end, carrying the next line's indentation |
| `INVALID` | anything else |

- **The operator table is compiled at `comptime`** into its longest-match trie, so adding an operator is one row: no grammar change, no new lexer state.
- **The lexer knows no indentation.** `EOL` carries the next line's column, and the parser makes a block only under a line ending in `{`, `(` or a tight `/` (§5). A tab in that column is the lexer's to report.
- **`*` is lexed once,** as `NULL`; the parser makes it a quantifier where it touches an atom on its left (`label*:`, `A*`).
- **Touching is read from the spans,** never classified by the lexer.

## 13. Examples

```
T := UUID7, DTZ, String, Text, JSONB, Bool   -- defined, never drawn

Db := (
    Membership/(user/User, org/Organization),
    Comment/(document/Document, writer/User, parent/Comment)
)

Db.User    := */(id/@T.UUID7, email/@T.String, nick/@T.String)
Db.Comment := */(id/@T.UUID7, text/@T.Text)

@Db :> {
    class: schema
    style/
        label: .writer "author_id"
        label: .User   "users"
    proof/
        axiom: .(parent document) == .document
        axiom/pk: &zone.id
        axiom/cardinality: .parent 0+ 1?
        axiom/
            uk: .User.(email, nick)
            uk: .(user, org)
}

Par := */s! <(a, b)! t/*     -- start, fork, two parallel branches, join, stop

@Par :> { class: flow }
@Par :> { class: category }  -- the same graph, drawn a second time

Repo    := @Main, @FeatOne
Main    := */init commit1 commit2 commit3
FeatOne := (@Main.commit2>)/commit1 commit2

@Repo :> {
    class: git
    proof/axiom/main: .Main
}
```

## Open

**The graph**

1. **Two drawings of one zone:** how they are arranged beside each other, and how a diagnostic or the language server says which one it means.

**Motifs**

2. **Motifs beyond the built-in ones:** η's findings (`&refutable`, `&undecidable`) and flow's `&dead-end` are produced by a layer. Can a program define motifs other than unions?

**Types and values**

3. **Units:** without `Length` and `Angle`, everything is a `Number`, and units are not checked.

**Keys and descriptions**

4. **Element bundles:** git-history's `:ref` became a group. A named table composed onto an element would need `style:` on more than `&zone`.
5. **Entries without keys:** a failed lemma is reported by its line, not its name.
