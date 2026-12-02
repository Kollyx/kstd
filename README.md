<p align="center"><img src="https://i.imgur.com/foysFmr.png"></p>

<p align="center"><h1>Kollyx Standard Library (<code>kstd</code>)</h1></p>

The proof standard library for **Kollyx**, written in `.kxp` and checked by the native Kollyx proof kernel. Every `claim` and `define` in this repository is kernel-verified when loaded—nothing in the library is taken on faith outside the explicitly declared axioms.

For the full module reference, dependency map, and checked examples, see [docs/index.md](docs/index.md).

## Usage

Import any module in a `.kxp` file using the `std:` prefix:

```kxp
import "std:core";

claim mul_swap(a: Nat, b: Nat, c: Nat): Nat.mul(Nat.mul(a, b), c) = Nat.mul(Nat.mul(b, a), c) {
    rewrite Nat.mul_comm(a, b);
}

claim pair_back(p: Prod(Nat, Bool)): Prod.swap(Prod.swap(p)) = p => Prod.swap_swap(p);

claim half_plus_half: Rat.Equiv(Rat.add(Rat.fraction(Int.one, Nat.one), Rat.fraction(Int.one, Nat.one)), Rat.one) {
    reflexive;
}
```

- **`std:core`** ([core.kxp](core.kxp) · [docs](docs/core.md)) — Recommended everyday bundle (logic, functions, products, `Nat`, `Bool`, `Int`, `Rat`, and collections). Completely **axiom-free**.
- **`std:all`** ([all.kxp](all.kxp) · [docs](docs/all.md)) — Imports every module in the standard library, including classical logic and extensionality.

## Axioms

Most modules—including everything reachable from `std:core`—use **no axioms**. Classical and extensionality axioms are isolated to dedicated modules:

| Module | Axioms Introduced | Notes |
| --- | --- | --- |
| `std:classical` | `Classical.em`, `Classical.choice` | Excluded middle and classical reasoning |
| `std:extensionality` | `propext` | Propositional extensionality, `funext`, and `Set.ext` |
| `std:quot` | `Quot.sound` | Quotient soundness (`funext` is proved as a theorem from `Quot.sound`) |

## Modules

### Foundations & Logic
| Module | Source | Docs | Description |
| --- | --- | --- | --- |
| `std:eq` | [eq.kxp](eq.kxp) | [docs](docs/eq.md) | Equality type `Eq` and `a = b` notation |
| `std:logic` | [logic.kxp](logic.kxp) | [docs](docs/logic.md) | `True`, `False`, `And`, `Or`, `Exists`, `Not`, `Iff`, and congruence lemmas |
| `std:classical` | [classical.kxp](classical.kxp) | [docs](docs/classical.md) | Excluded middle and classical reasoning |
| `std:function` | [function.kxp](function.kxp) | [docs](docs/function.md) | Identity, composition, injective, surjective, and bijective functions |
| `std:products` | [products.kxp](products.kxp) | [docs](docs/products.md) | `Unit`, `Empty`, `Prod`, `Sum`, `Sigma`, and `Subtype` |
| `std:relations` | [relations.kxp](relations.kxp) | [docs](docs/relations.md) | Relation properties, equivalences, and reflexive-transitive closure |
| `std:wellfounded` | [wellfounded.kxp](wellfounded.kxp) | [docs](docs/wellfounded.md) | Accessibility, well-founded induction, and recursion |
| `std:quot` | [quot.kxp](quot.kxp) | [docs](docs/quot.md) | Quotient computation, induction, and `funext` |
| `std:extensionality` | [extensionality.kxp](extensionality.kxp) | [docs](docs/extensionality.md) | `propext`, `funext`, and equality of sets |
| `std:decidable` | [decidable.kxp](decidable.kxp) | [docs](docs/decidable.md) | `Decidable` class behind `decide` for connectives, booleans, and naturals |

### Numbers & Arithmetic
| Module | Source | Docs | Description |
| --- | --- | --- | --- |
| `std:nat` | [nat.kxp](nat.kxp) | [docs](docs/nat.md) | Natural numbers `Nat` |
| `std:arith` | [arith.kxp](arith.kxp) | [docs](docs/arith.md) | Addition on `Nat` and foundational lemmas |
| `std:naturals` | [naturals.kxp](naturals.kxp) | [docs](docs/naturals.md) | `Bool`, arithmetic, powers, subtraction, and algebra of `Nat` |
| `std:bool` | [bool.kxp](bool.kxp) | [docs](docs/bool.md) | Boolean operations, laws, and bridge to `Prop` |
| `std:order` | [order.kxp](order.kxp) | [docs](docs/order.md) | Total order on `Nat`, `max`, `min`, and strong induction |
| `std:divisibility` | [divisibility.kxp](divisibility.kxp) | [docs](docs/divisibility.md) | Divisibility, parity, and primes |
| `std:integers` | [integers.kxp](integers.kxp) | [docs](docs/integers.md) | Integers `Int` |
| `std:int_ring` | [int_ring.kxp](int_ring.kxp) | [docs](docs/int_ring.md) | Integer ring laws, linear-order lemmas (`omega`), and `Int.commRing` |
| `std:rationals` | [rationals.kxp](rationals.kxp) | [docs](docs/rationals.md) | Rationals `Rat` |
| `std:rat_ring` | [rat_ring.kxp](rat_ring.kxp) | [docs](docs/rat_ring.md) | Ring laws and congruence for rational fractions |
| `std:rat_value` | [rat_value.kxp](rat_value.kxp) | [docs](docs/rat_value.md) | Quotient ring of rational fractions (`Rat.Value`) |
| `std:rat_metric` | [rat_metric.kxp](rat_metric.kxp) | [docs](docs/rat_metric.md) | Distance symmetry, triangle bounds, and translation lemmas on `Rat` |
| `std:rat_bounds` | [rat_bounds.kxp](rat_bounds.kxp) | [docs](docs/rat_bounds.md) | Rational absolute-value bounds and multiplication estimates |

### Real Analysis, Algebra & Geometry
| Module | Source | Docs | Description |
| --- | --- | --- | --- |
| `std:real` | [real.kxp](real.kxp) | [docs](docs/real.md) | Cauchy reals as certified expressions |
| `std:real_ring` | [real_ring.kxp](real_ring.kxp) | [docs](docs/real_ring.md) | Cauchy equivalence, pointwise ring laws, and arithmetic on `Real` |
| `std:real_value` | [real_value.kxp](real_value.kxp) | [docs](docs/real_value.md) | Quotient ring of Cauchy reals (`Real.Value`) and `Real.Value.commRing` |
| `std:analysis` | [analysis.kxp](analysis.kxp) | [docs](docs/analysis.md) | Constructive $\varepsilon$-$N$ convergence (`Real.Tendsto`), constant sequences, and Cauchy lemmas |
| `std:algebra` | [algebra.kxp](algebra.kxp) | [docs](docs/algebra.md) | Monoids, groups, rings, fields, and modules |
| `std:groups` | [groups.kxp](groups.kxp) | [docs](docs/groups.md) | Group and ring theory, semirings, and homomorphisms |
| `std:classes` | [classes.kxp](classes.kxp) | [docs](docs/classes.md) | Notation classes (`+`, `*`, `-`, `0`, `1`, numerals), `Nat` instances, and `CommRing` |
| `std:ring` | [ring.kxp](ring.kxp) | [docs](docs/ring.md) | Ring normalization by reflection behind `ring` and `omega` |
| `std:linalg` | [linalg.kxp](linalg.kxp) | [docs](docs/linalg.md) | Vectors, matrices, and vector spaces |
| `std:topology` | [topology.kxp](topology.kxp) | [docs](docs/topology.md) | Topological spaces, closed sets, and continuous maps |
| `std:category` | [category.kxp](category.kxp) | [docs](docs/category.md) | Quivers, identity maps, and naturality squares |

### Collections & Sets
| Module | Source | Docs | Description |
| --- | --- | --- | --- |
| `std:collections` | [collections.kxp](collections.kxp) | [docs](docs/collections.md) | `Option`, `List`, `Fin`, and `Array` |
| `std:lists` | [lists.kxp](lists.kxp) | [docs](docs/lists.md) | Reversal, membership, sums, `filter`, `take`, and `drop` |
| `std:sets` | [sets.kxp](sets.kxp) | [docs](docs/sets.md) | Predicate sets, finite sets, and orders |
| `std:finsets` | [finsets.kxp](finsets.kxp) | [docs](docs/finsets.md) | Finite set membership, cardinality (`Set.FinCard`), and `Combinatorics.FinIndex` |

### Bundles
| Module | Source | Docs | Description |
| --- | --- | --- | --- |
| `std:core` | [core.kxp](core.kxp) | [docs](docs/core.md) | Axiom-free everyday bundle |
| `std:all` | [all.kxp](all.kxp) | [docs](docs/all.md) | Every module, including `std:classical` and `std:extensionality` |

## Conventions

- **Naming**: Follows Lean's core library conventions where a counterpart exists (e.g., `congrArg`, `Or.elim`, `Nat.mul_comm`, `List.append_assoc`). Propositions start with an uppercase letter (`Nat.Le`, `Set.Subset`); functions and lemmas start with a lowercase letter and are read left-to-right (`Nat.zero_mul` is `0 * n = 0`).
- **Structured equality**: Kernel equality `=` applies to inductive types with unique representations (`Nat`, `Int`, `List`). Quotient/equivalence types provide dedicated relations or quotient values—such as `Rat.Equiv` / `Rat.Value`, `Real.Equiv` / `Real.Value`, `Set.Equiv` (or `Set.ext` via `std:extensionality`), `FinSet.Equiv`, `Vector.Equiv`, and `Matrix.Equiv`.

See [docs/index.md](docs/index.md) for the full module dependency graph and [docs/fibonacci.md](docs/fibonacci.md) for additional worked examples.

## License

Licensed under the [MIT License](LICENSE).
