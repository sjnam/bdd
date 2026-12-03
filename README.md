# BDD and ZDD Packages for Go

[한국어](README.ko.md)

A Go translation of Knuth's
[BDD14](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd14.w) and
[BDD15](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd15.w). It handles
Boolean functions as BDDs and families of sets as ZDDs, with variable reordering
for both.

## Installation

```sh
go get github.com/sjnam/bdd
```

## Usage

```go
// BDD: Boolean functions
b := bdd.New()
x1, x2, x3, x4 := b.Var(1), b.Var(2), b.Var(3), b.Var(4)
f := b.And(b.Xor(x1, x2), b.Or(x3, x4))    // (x1⊕x2) ∧ (x3∨x4)
fmt.Println(b.Count(f))                    // number of solutions: 6

// ZDD: families of sets. The number of elements is fixed in advance.
z := bdd.NewZDD(5)
g := z.Universe()                          // every subset
for i := range 5 {                         // drop sets with two adjacent vertices of a pentagon
    edge := z.Join(z.Elt(i), z.Elt((i+1)%5))
    g = z.Diff(g, z.Join(edge, z.Universe()))
}
fmt.Println(z.Count(g))                    // number of independent sets: 11
```

- An unused `Func` is released automatically. In a big computation you can
  release it right away with `f.Free()`.
- A single `BDD` or `ZDD` must not be used from several goroutines at once.
- The limit is $2^{27}$ nodes.

## API

| | BDD | ZDD |
| --- | --- | --- |
| Constants and variables | `Zero One Var` | `Empty Unit Universe Elt Var` |
| Basic operations | `And Or Xor Not Butnot Notbut Constrain` | `Union Intersect Diff Xor` |
| Ternary | `Ite Median And3 AndExists` | `Ite Median And3 Build` |
| Specific | `Exists Forall Diff Yes No Compose` | `Join DisjointJoin Meet Delta Quotient Remainder Sym` |
| Solutions | `Count All Random Eval` | `Count Subsets Random Contains MaxWeight` |
| Structure | `Size Profile Support` | `Size Profile Support` |
| Reordering | `Order Swap Sift SiftAll Reorder` | `Order Swap Sift SiftAll Reorder` |
| Diagnostics | `Check Stats` | `Check Stats` |

BDD quantifiers (`Exists`, `Forall`, and so on) take as their second argument the
conjunction of the variables to quantify.

## Examples

Clone the repository, run `make` once, then run an example with, say,
`go run ./examples/queens`.

| Example | What it does |
| --- | --- |
| `queens` | n queens |
| `indep` | Independent sets of a graph |
| `simpath` | Counting simple paths in a grid |
| `solitaire` | Reachable positions in peg solitaire |
| `order` | How variable order affects BDD size |
| `circuit` | Adder equivalence checking, and the size of multipliers |
| `factor` | Factoring sums of products |
| `pentomino` | Pentomino tilings |
| `bddl` | A calculator modeled on Knuth's command language |

## Development

This package is a literate program. The `.gw` files are the source, so don't edit
the `.go` files directly. Building requires [GWEB](https://github.com/sjnam/gweb);
typesetting also requires LuaTeX. The documents are in Korean.

```sh
make          # extract the Go code from the .gw files and build
make test     # run the tests
make pdf      # typeset the documents
```

## Reference

- D. E. Knuth, *The Art of Computer Programming*, Volume 4A, Section 7.1.4
