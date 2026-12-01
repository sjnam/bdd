# BDD and ZDD Packages for Go

[한국어](README.md)

This is a Go translation of two programs that Knuth wrote while preparing
Section 7.1.4 of *The Art of Computer Programming*:
[**BDD14**](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd14.w) and
[**BDD15**](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd15.w).
The first is a BDD package complete with variable reordering; the second
rebuilds the same skeleton as a ZDD package.

Read the two programs side by side and something interesting shows up.
Both run past 3000 lines, and they are nearly identical, almost character
for character. The array that holds the nodes, the unique table kept for
each variable, the cache that remembers computed results, the reference
counts and the garbage collection are all the same. The only real difference
is a single line: what gets reduced at the point where a branch node is made.

- **BDD** makes no branch when both branches lead to the same place.
- **ZDD** makes no branch when the 1-branch leads to the false sink.

That one line is where the world of Boolean functions and the world of
families of sets part ways. So this package keeps both engines under one roof.

## Installation

```sh
go get github.com/sjnam/bdd
```

To work on the `.gw` sources you need [GWEB](https://github.com/sjnam/gweb).
The documents are written in Korean, so they can be typeset only with LuaTeX.

```sh
make          # tangle the .gw files into Go and build
make test     # run the tests
make pdf      # typeset the literate documents
```

## A taste

```go
b := bdd.New()
x1, x2, x3, x4 := b.Var(1), b.Var(2), b.Var(3), b.Var(4)

f := b.And(b.Xor(x1, x2), b.Or(x3, x4))   // (x1⊕x2) ∧ (x3∨x4)
fmt.Println(b.Count(f))                    // 6
fmt.Println(b.Size(f))                     // 7 (number of nodes)

for sol := range b.All(f) {                // one solution at a time
    fmt.Println(sol)
}
```

For families of sets, use the ZDD side.

```go
z := bdd.NewZDD(10)                        // elements e0..e9
f := z.Universe()                          // every subset
for _, e := range edges {                  // filter by each edge
    both := z.Join(z.Elt(e.u), z.Elt(e.v))
    f = z.Diff(f, z.Join(both, z.Universe()))
}
fmt.Println(z.Count(f))                    // number of independent sets
```

## Function handles and lifetimes

A function is passed around as a `Func` handle. It is a value type, so you
may copy it and store it in slices or maps; the copies share the same node.

Knuth's programs keep a reference count in every node and maintain it by
hand. This package keeps those counts too, but leaves the counting to Go's
garbage collector. When a handle becomes unreachable, a hook registered with
`runtime.AddCleanup` fires and puts a note on a pending list saying "this
node may be released." The note is actually processed when the next
operation starts. Thanks to this one-beat delay, no node can die while an
operation is running.

```go
f := b.And(x, y)   // just drop it, and it will be released eventually
f.Free()           // or release it yourself in the middle of a big computation (calling it twice is harmless)
```

A single base must not be used from several goroutines at once.

## BDD API

Create a base with `bdd.New()`. Variables come into being when you ask for them.

| What | Methods |
| --- | --- |
| Constants and variables | `Zero() One() Var(k)` |
| Binary | `And Or Xor Not Butnot Notbut Constrain` |
| Quantifiers | `Exists(f,g) Forall(f,g) Diff(f,g) Yes(f,g) No(f,g)` |
| Ternary | `Ite(f,g,h) Median(f,g,h) And3(f,g,h) AndExists(f,g,h)` |
| Composition | `Compose(f, map[int]Func)` |
| Counting | `Count(f) *big.Int`, `Size(f)`, `Profile(f)`, `Support(f)` |
| Evaluation | `Eval(f, []bool)` |
| Enumeration | `All(f) iter.Seq[[]bool]`, `Random(f, *rand.Rand)` |

The second argument `g` of a quantifier must be a conjunction of positive
literals. `f Exists g` means existentially quantifying the variables that
appear in `g`.

The constraint operation `Constrain` is Coudert and Madre's $f\downarrow g$,
and `Yes` and `No` are the peculiar quantifiers Knuth put into BDD14.
`f Yes x` is where $f=x$, and `f No x` is where $f=\bar x$. A function $f$
is monotone if and only if `f No x_v` is 0 for every $v$.

The counting method `Count` counts over all variables currently in the base.
A variable skipped by an arrow means its value doesn't matter, so it is paid
back with a power of 2.

## ZDD API

Create a base with `bdd.NewZDD(n)`. The number of elements must be fixed in
advance — in a ZDD, "skipped" means "that element is absent," so unless you
know where the elements end, the family itself is not determined.

| What | Methods |
| --- | --- |
| Constants | `Empty()` ∅, `Unit()` {∅}, `Universe()` ℘ |
| Elements | `Elt(k)` {{e_k}}, `Var(k)` all sets containing e_k |
| Set operations | `Union Intersect Diff Xor` |
| Algebra of families | `Join` ⊔, `DisjointJoin`, `Meet` ⊓, `Delta` Δ |
| Division | `Quotient(f,g)` f/g, `Remainder(f,g)` f mod g |
| Ternary | `Ite Median And3`, `Build(e,lo,hi)` |
| Symmetric functions | `Sym(p, k)` — exactly k of the elements listed in p |
| Counting | `Count(f) *big.Int`, `Size(f)`, `Profile(f)`, `Support(f)` |
| Queries | `Contains(f, []int)` |
| Enumeration | `Subsets(f) iter.Seq[[]int]`, `Random(f, *rand.Rand)` |
| Optimization | `MaxWeight(f, w []int) ([]int, int, bool)` — the set with the largest total weight |

The join `Join` is Minato's product: `f ⊔ g = {α∪β : α∈f, β∈g}`. It is the
most natural way to build a single set — `Elt(1) ⊔ Elt(2) ⊔ Elt(3)` is
`{{e1,e2,e3}}`.

The node builder `Build(e, lo, hi)` constructs one node by hand. `e` must be
`Elt(i)`, and the roots of `lo` and `hi` must lie below level `i`. Algorithms
that assemble a ZDD from the bottom up — such as the frontier method in
`examples/simpath` — use it.

## Variable reordering

The size of a BDD hangs on the variable order. The same function may need
$n$ nodes in one order and $2^n$ in another. Rudell's **sifting** is a
heuristic that slides one variable all the way from top to bottom and leaves
it where the node count was smallest. It's a simple idea that works
surprisingly well.

```go
b.Order()          // the current order (top to bottom)
b.Swap(k)          // swap variable k with its neighbor just above
b.Sift(k)          // find the best place for variable k
b.SiftAll()        // sift every variable in turn
b.Reorder(order)   // impose an entire order at once
```

Reordering is shared by BDDs and ZDDs. When the order changes, the function
represented by a `Func` you hold stays the same — only the *way* it is
represented changes.

For example, building `x0∧x7 ∨ x1∧x8 ∨ ⋯ ∨ x6∧x13` in the worst order, the
one that separates each pair, takes 256 nodes; a few rounds of sifting bring
it down to the theoretical 16.

## Examples

```sh
go run ./examples/queens -n 8              # n queens with BDDs
go run ./examples/indep -g petersen        # independent sets with ZDDs
go run ./examples/simpath -m 8 -n 8        # count simple paths in a grid
go run ./examples/bddl                     # Knuth's BDDL/ZDDL calculator
go run ./examples/solitaire -b plus        # reachable positions in peg solitaire
go run ./examples/order                    # how variable order governs size
go run ./examples/circuit                  # equivalence of two adders, and multipliers
go run ./examples/factor                   # factoring sums of products
go run ./examples/pentomino -m 6 -n 10     # pentomino tilings with ZDDs
```

- **queens** — one variable per square, with the constraints tied together
  as a BDD. The 8-queens problem has 92 solutions. Once the constraints are
  all in place, the number of solutions is known without listing a single one.
- **indep** — collects the independent sets of a graph in a ZDD. The
  Petersen graph has 76, and the $6\times6$ grid has 5,598,861. The largest
  independent sets are found with the symmetric function `Sym`, and maximum
  weight independent sets, with weights on the vertices, with `MaxWeight` —
  setting all weights to 1 must make the two answers agree, which is a test
  in itself.
- **simpath** — a translation of Knuth's SIMPATH. There are
  789,360,053,252 simple paths from corner to corner of the $8\times8$ grid,
  and it counts them in a little over 0.1 seconds. It is also a model of
  building a ZDD by hand from the bottom up with `Build`. Given `-long`,
  `MaxWeight` finds a longest path (of length 62) — an NP-hard problem for
  graphs in general, but linear in the number of nodes once you hold the
  family.
- **solitaire** — writing a peg solitaire board as a 33-bit Boolean vector
  turns a set of boards into a single Boolean function. Write a move as a
  relation $T(x,x')$ and iterate $(\exists x)[R(x)\land T(x,x')]$, and you
  count every reachable position without drawing a single one. The answer
  for the plus-shaped board is 187,636,299. It is a miniature of the very
  computation (symbolic model checking) that proved BDDs useful to the world.
- **order** — three faces of variable order. An OR of pairs takes 22 nodes
  when the pairs are kept together and 2048 when they are split, and
  `SiftAll` brings it back to 22. A symmetric function has the same size in
  every order, so sifting has nothing to do. The hidden weighted bit function
  is exponential in every order, so even when sifting cuts 820,000 nodes down
  to 28,000, exponential stays exponential.
- **circuit** — why BDDs became a tool of the semiconductor industry. It
  proves that a ripple-carry adder and a Kogge–Stone prefix adder compute
  the same function at 64 bits in 10 milliseconds (`Func.Equal` merely
  compares node indices). For a circuit with a one-character bug, `Random`
  produces a counterexample; and the middle bit of a multiplier blows up
  ninefold every time $n$ grows by 2, showing the ceiling of BDDs.
- **factor** — where ZDDs were born. It factors sums of products with
  Minato's division $f/g$ and $f \bmod g$. `ae+af+ag+bce+bcf+bcg+bd`
  (17 literals) becomes `(a+bc)(e+f+g)+bd` (8), and the result is expanded
  again and checked with `Func.Equal`. It also measures how the same family
  of cubes, put in a BDD, grows in proportion to the size of the universe,
  while the ZDD stays at twelve nodes.
- **pentomino** — exact cover with ZDDs. The frontier method builds the
  entire answer as one lump. The 9,356 solutions for the $6\times10$ board
  fit into a ZDD of 26,984 nodes, after which counting and uniform sampling
  (`Random`) come for free. Contrast backtracking, which spits out solutions
  one at a time.
- **bddl** — a calculator that imitates the command language of BDD14 and
  BDD15. Instead of printing node numbers, it prints size, profile, number of
  solutions and the list of solutions. Type `help` for the syntax.

```text
$ go run ./examples/bddl
> f1=x1^x2
> f2=x3|x4
> f1=f1&f2
> p 1
f1: 노드 7개, 6개
> S
> O
[1 2 4 3]
```

(The calculator's messages are in Korean; `f1: 노드 7개, 6개` reads
"f1: 7 nodes, 6 solutions.")

## Literate programs

The `.gw` files are the only sources. `gtangle` extracts the Go code and
`gweave` produces TeX for typesetting. Each document is written to be read
on its own from beginning to end.

The nine examples are literate programs as well. Running `make pdf`
typesets all thirteen documents together.

As a rule, generated files are not checked in, with one exception: the four
`.go` files of the library API. We can't ask people who fetch this package
with `go get` to install GWEB. Test files, the examples' `.go` files and the
typeset output are not checked in, so to run the examples from a fresh
clone you need to run `make` once.

| File | Contents |
| --- | --- |
| `common.gw` | Common ground: node array, variables and unique tables, cache, reference counts, handles, garbage collection, sanity checks |
| `bdd.gw` | BDD engine: binary and ternary operations, quantifiers, function composition, counting and enumeration |
| `zdd.gw` | ZDD engine: algebra of families, division, symmetric functions, counting and enumeration, optimization |
| `reorder.gw` | In-place swaps and Rudell's sifting |
| `examples/queens/queens.gw` | n queens with BDDs |
| `examples/indep/indep.gw` | Independent sets with ZDDs |
| `examples/simpath/simpath.gw` | Counting simple paths with the frontier method |
| `examples/bddl/bddl.gw` | A calculator that speaks Knuth's command language |
| `examples/solitaire/solitaire.gw` | Peg solitaire as symbolic reachability |
| `examples/order/order.gw` | How variable order governs BDD size |
| `examples/circuit/circuit.gw` | Circuit equivalence checking and the multiplier explosion |
| `examples/factor/factor.gw` | Factoring sums of products, Minato's division |
| `examples/pentomino/pentomino.gw` | Pentomino tilings, exact cover with ZDDs |

The tests are tangled from the same sources. `gtangle bdd.gw` emits
`bdd.go` and `bdd_test.go` together.

## What changed in the move to Go

Knuth manages memory by hand. He allocates a huge array called `mem`, piles
nodes at the bottom and 4096-byte pages at the top, and scatters the unique
tables and caches over those pages. Pointers are squeezed into 32 bits. None
of this is needed in Go.

The biggest reduction, though, is elsewhere. Knuth's `mem` has a fixed size,
so nodes can run out, and about half of every recursive routine is the story
of "giving up midway because there's no room." Slices grow when they run
short, so that half disappears entirely. What remains is surprisingly short,
and the skeleton of each algorithm is far easier to see.

Other changes:

- **Hash codes come from a multiplication.** Knuth embedded 22 random bits in
  every node to get hashing for free. The price was that there could be no
  more than 1024 variables. A single multiplication is as cheap as drawing
  random numbers in advance, and it frees all four bytes for the level, so
  the ceiling on the number of variables disappears.
- **Tables are not rehashed in place.** Knuth could not allocate new pages,
  so he had to pull off Rudell's trick. Here we just allocate a new slice.
  The trickiest part — deleting an entry under linear probing (a variant of
  TAOCP Algorithm 6.4R) — disappears for the same reason.
- **The sinks are immortal.** Their references aren't counted, so the bizarre
  state "a sink has died" can never arise.
- **The cache key for ternary operations** is formed by shifting the third
  operand by four bits. Knuth did the same thing by relying on the fact that
  pointers lie on 16-byte boundaries. As a result, this package can handle up
  to $2^{27}$ nodes.
- **Counting and enumerating solutions are built in.** Knuth's programs
  didn't have them — other programs did that job — but a library needs them
  here.

## Sanity checks

A BDD package stands on layer upon layer of redundant data structures. The
unique tables, the caches and the reference counts are all things "the answer
comes out without," so when something goes wrong it doesn't show right away.
So, following Knuth, there is `Check()`.

```go
if err := b.Check(); err != nil {
    log.Fatal(err)
}
```

It recounts every reference, checks that every node can be found in the
unique tables, verifies the reduction rules and the level order, and counts
to make sure no nodes have leaked. It isn't cheap, so use it only for testing
and debugging. This package's tests call it in between thousands of random
operations.

## References

- D. E. Knuth, *The Art of Computer Programming*, Volume 4A, Section 7.1.4 (BDDs)
- R. E. Bryant, "Graph-based algorithms for Boolean function manipulation,"
  *IEEE Trans. Computers* **C-35** (1986), 677–691
- S. Minato, "Zero-suppressed BDDs for set manipulation in combinatorial
  problems," *DAC* (1993), 272–277
- R. Rudell, "Dynamic variable ordering for ordered binary decision diagrams,"
  *ICCAD* (1993), 42–47
