---
title: "Proof Obligations & SMT Encoding"
weight: 2
---

A **proof obligation** (verification condition, VC) is one logical formula that must hold for the program to be correct. The generator produces one obligation per contract clause, `assert` statement, loop-invariant maintenance step, frame check and runtime check, encodes each as an SMT formula over the model of the program state, and hands the whole set to a solver.

## The shape of a query

Every generated query has the same skeleton:

```lisp {filename="VcgExamples#abs(int) — abridged"}
; declarations of the state model (sorts T/U, typeof/subtype/cast, per-field
; heap selectors, per-class static constants) ...

; assumptions: the merged `requires` clauses of every inlined/replaced callee,
; plus the runtime-check *assumptions* baked into the state
(assert (and (and true (>= x 0)) ...))

; one block per proof obligation, asserting the NEGATED obligation
(push)
(assert (! (not (=> <path condition> <obligation>)) :named v<N>))
(check-sat)
(pop)
```

Each obligation sits in its own `push / check-sat / pop` block under a `:named` annotation, so the solver answers are position-independent — answer *N* belongs to condition *N*. If the solver can satisfy the negated formula it has found a *model* (a counterexample): the obligation is **violated**. If it proves unsatisfiable, the obligation **holds**.

## How to read the answers

Run Z3 directly on a generated query and read one verdict per `check-sat` block:

```text
$ z3 substringLen__U_STR.smt2
unsat
unsat
unsat
unsat
unsat
unsat
```

| Answer | Meaning | Status |
| ------ | ------- | ------ |
| `unsat` | the negated obligation is unsatisfiable — the obligation holds | PROVEN |
| `sat` | a counterexample model exists — the obligation is violated | FAILED |
| `unknown` | the solver gave up (timeout / incomplete combination of theories) | UNKNOWN |

The golden files under `tools/vcg/src/test/resources/golden/` are real, end-to-end queries for the fixture methods; they are regenerated with `UPDATE_GOLDEN=1` and serve both as regression snapshots and as faithful examples of the encoding.

## Obligation kinds

The `kind` of a condition is the machine-readable category in its id (`<class>#<method>(<params>)#<kind>-<n>@<line>:<column>`). `Vcg` emits these kinds:

| Kind | When it is emitted | Typical SMT shape |
| ---- | ------------------ | ----------------- |
| `precondition` | at a contract call / contracted constructor invocation — the callee's `requires` disjunction must follow from the caller's state | `⇒ (path) (requires₁ ∨ requires₂ ∨ …)` |
| `postcondition` | at normal method exit — the `ensures` clauses must follow from the exit state | `⇒ (pre ∧ requires_i ∧ path ∧ ¬$exc) (ensures[result/old])` |
| `assert` | JML `//@ assert` statements and Java `assert` | `⇒ (path) (expr)` |
| `invariant` | at a call to a non-helper instance method — the receiver's class invariants must hold before the call | `⇒ (path) (invariant)` |
| `signals` | the callable's own `signals (E e) P` clause at an exceptional exit | `⇒ (requires ∧ $exc ∧ typeMatch($excval, E)) P[e := $excval]` |
| `signals-only` | the callable's own `signals_only T, …` clause at an exceptional exit | `⇒ (requires ∧ $exc) ⋁ typeMatch($excval, Tᵢ)` |
| `assignable` | the method's own direct heap writes against its `assignable` frame (and array element/range entries of callee frames treated as caller writes) | `⇒ (requires ∧ writeGuard) (covered₁ ∨ …)` |
| `loop-invariant-init` | before the first iteration of a loop with an invariant | `⇒ (pre) (invariant)` |
| `loop-invariant-preserved` | one arbitrary normal iteration must preserve the invariant | `⇒ (invariant ∧ guard ∧ normal) (invariant')` |
| `loop-invariant-continue` | a `continue` reaches the loop head | `⇒ (guard) (invariant)` |
| `variant` | a `decreases` clause: the variant must be non-negative and decrease over one normal iteration | `⇒ (normal) (variant ≥ 0 ∧ variant' < variant)` |
| `break-clause` / `continue-clause` | a loop contract's `breaks`/`continues` clause at the `break`/`continue` point | `⇒ (guard) (clause)` |
| `returns-clause` | a loop contract's `returns` clause at a `return` inside the loop | `⇒ (guard) (clause)` |
| `loop-assignable` | a loop-frame check (`LOOP_CONTRACT`, or `INVARIANT` with element/range entries): every heap write of the abstract iteration must be covered | `⇒ (writeGuard) (covered₁ ∨ …)` |
| `loop-unwinding` | once per unrolled loop when `checkUnwinding` is on (default): the loop has exited after its unrolling depth | `⇒ (loop entry ∧ ¬$exc) (¬condition)` |
| `divbyzero` | every `/`, `%`, `/=`, `%=` | `⇒ (path) (divisor ≠ 0)` |
| `array-bound` | every array read `a[i]` | `⇒ (path) (0 ≤ i < a.length)` |
| `array-store` | every array element store `a[i] = v`: index bounds (`checkIndex`) and, for directly allocated arrays, the covariant type match `instanceof(v, component)` | `⇒ (path) (0 ≤ i < a.length)` / `⇒ (path) (instanceof v C)` |
| `nullcheck` | every dereference (receiver, field, element read/store), storing a possibly-null value into an object-array element or a `non_null` location, and null String arguments | `⇒ (path) (ref ≠ null)` |
| `castcheck` | every reference `(T) e` (`checkCast`) | `⇒ (path) (instanceof/type-test ok)` |
| `negative-array-size` | every `new T[n]` | `⇒ (path) (n ≥ 0)` |
| `string-index` | `charAt`/`codePointAt`/`substring` index arguments under the string model | `⇒ (path) (0 ≤ i ≤ s.length)` |
| `overflow` | every arithmetic operation, only with `--check-overflow` (BOUNDED) | sign-extension overflow test |

The six runtime-exception checks (`nullcheck`, `divbyzero`, `array-bound`, `castcheck`, `negative-array-size`, `string-index`) are **on by default** — the encoded model never throws, so a proven method could still crash in Java without them. `overflow` is opt-in; `loop-unwinding` is on by default. See the [overview](..) for the full check matrix.

## Examples (from the golden suite)

### Postcondition — `abs` (UNBOUNDED)

```jml
//@ requires x >= 0;
//@ ensures \result >= 0;
public int abs(int x) {
    if (x >= 0) {
        return x;
    } else {
        return -x;
    }
}
```

The postcondition obligation arrives already negated. `$ret$3` and `$result$3` are the return-guard and result of the `abs` body path that reaches the `return`:

```lisp {filename="abs__U.smt2"}
(push)
(assert (! (not (=> (and (and true (>= x 0)) $ret$3) (and true (>= $result$3 0)))) :named v1))
(check-sat)
(pop)
```

The `(>= x 0)` conjunct is the folded `requires`; the obligation says *from a state satisfying the requirement on the `return` path, `\result >= 0` must hold*. Z3 answers `unsat` — proven.

### Arithmetic overflow — `boundedAdd` (BOUNDED)

```jml
//@ requires x >= -1000 && x <= 1000 && y >= -1000 && y <= 1000;
//@ ensures \result == x + y;
public int boundedAdd(int x, int y) {
    return x + y;
}
```

In BOUNDED mode `int` is a 32-bit bit-vector, so `x + y` **wraps** exactly like Java. The overflow check reconstructs the true mathematical result by sign-extending both operands to 33 bits and comparing:

```lisp {filename="boundedAdd__B_OVF_DIV.smt2"}
(push)
(assert (! (not (=> true (not (not (= (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y))
                                          ((_ sign_extend 1) (bvadd x y)))))))
         :named v1))
(check-sat)
(pop)
(push)
(assert (! (not (=> (and (and true (and (and (and (bvsge x (bvneg ((_ int2bv 32) 1000))) (bvsle x ((_ int2bv 32) 1000))) (bvsge y (bvneg ((_ int2bv 32) 1000)))) (bvsle y ((_ int2bv 32) 1000)))) $ret$1) (and true (= $result$1 (bvadd x y)))))
         :named v2))
(check-sat)
(pop)
```

The `(not (= …))` double negation encodes *the extended sum equals the extended wrapped sum*, i.e. no overflow occurred. With the `requires` bounding `x` and `y` to ±1000 this is `unsat` (no overflow); the `postcondition` block `v2` afterwards proves `\result == x + y` on 32-bit arithmetic.

### Null dereference — arrays (UNBOUNDED)

```jml
//@ ensures true;
public void derefNullableArray(int[] a) {
    int v = a[0];
}
```

Arrays are ordinary nullable references; `null` on an array sort is the per-sort constant `$null_array_<sort>`, and reading `a[0]` emits a null check and an index bound:

```lisp {filename="derefNullableArray__U.smt2"}
(declare-const $null_array_ArrayIntInt (Array Int Int))
...
(push)
(assert (! (not (=> true (not (= a $null_array_ArrayIntInt)))) :named v1))
(check-sat)
(pop)
(push)
(assert (! (not (=> true (and (>= 0 0) (< 0 (int$length a))))) :named v2))
(check-sat)
(pop)
```

Nothing in the state prevents `a` from being the null array (or an empty array), so `v1` and `v2` are `sat` — the method is correctly reported as *failing*, and the solver's model is a counterexample (`a` = `$null_array_ArrayIntInt` for the null check, or an array of length 0 for the index bound).

### The string model — `stringSelfEquals`

```jml
//@ requires s != null;
//@ ensures true;
public boolean stringSelfEquals(String s) {
    //@ assert s.equals(s);
    //@ assert !s.equals(null);
    return true;
}
```

Under the string-index feature the query declares `strContent : U -> (Seq Int)`, the UTF-16 code sequence of a string in Z3's native sequence theory. `equals` becomes equality of those sequences (so reflexivity and `!s.equals(null)` discharge without a quantified axiom):

```lisp {filename="stringSelfEquals__U_STR.smt2"}
(declare-fun strContent (U) (Seq Int))
...
(push)
(assert (! (not (=> true (and (not (= s null)) (= (strContent s) (strContent s))))) :named v2))
(check-sat)
(pop)
(push)
(assert (! (not (=> true (not (and (not (= null null)) (= (strContent s) (strContent null)))))) :named v4))
(check-sat)
(pop)
```

String **literals** bind their content with native sequence operations (`seq.unit` for each code unit, `seq.++` for concatenation):

```lisp {filename="literalStartsWith__U_STR.smt2"}
(declare-const strlit_0 U)
(assert (not (= strlit_0 null)))
(assert (= (strContent strlit_0) (seq.++ (seq.++ (as seq.empty (Seq Int)) (seq.unit 97)) (seq.unit 98))))
```

Here `startsWith` on a literal prefix becomes `(seq.prefixof (strContent strlit_0) (strContent s))`, and a literal receiver's known content also discharges the string bounds (`(>= (seq.len (strContent s)) 2)`, `(= (seq.nth (strContent s) 0) 97)`).

### Slice reads — `substringLen`

```jml
//@ requires s != null && 0 <= i && i <= s.length();
//@ ensures \result == s.length() - i;
public int substringLen(String s, int i) {
    return s.substring(i).length();
}
```

`substring(i)` allocates a fresh non-null string whose content is `seq.extract` of the receiver's content from `i` to the end; its length is `seq.len` of that extract:

```lisp {filename="substringLen__U_STR.smt2"}
(declare-fun strContent (U) (Seq Int))
(assert (and (and (not (= s null)) (<= 0 i)) (<= i (seq.len (strContent s)))))
(declare-const str$c1 U)
(assert (not (= str$c1 null)))
(assert (= (strContent str$c1) (seq.extract (strContent s) i (- (seq.len (strContent s)) i))))
(declare-const $result$1 Int)
(assert (= $result$1 (seq.len (strContent str$c1))))
...
(push)
(assert (! (not (=> true (and (<= 0 i) (<= i (seq.len (strContent s)))))) :named v3))
(check-sat)
(pop)
...
(push)
(assert (! (not (=> (and (and true (and (and (not (= s null)) (<= 0 i)) (<= i (seq.len (strContent s))))) $ret$1) (and true (= $result$1 (- (seq.len (strContent s)) i))))) :named v6))
(check-sat)
(pop)
```

Because the `requires` bounds `i` (`0 <= i` **and** `i <= s.length()`), both the string-index bounds obligation (`v3`) and the postcondition `\result == s.length() - i` (`v6`) discharge through `seq.len (seq.extract …)` — all six `check-sat` blocks answer `unsat`.

### JML `\sum` and `\sum` counts

A JML `\sum` with a *bounded* integer range and a *direct array-read body* is the generalized-quantifier shape the VCG models — this is KeY's firstTouch 08-Java5 for-each sum (the KeY loop-position pseudo-variable `\index` binds the type-tagged loop-counter register in the loop contract):

```jml
//@ requires a != null;
//@ ensures \result == (\sum int j; 0 <= j && j < a.length; a[j]);
int sum() {
    int s = 0;
    /*@ maintaining s == (\sum int j; 0 <= j && j < \index; a[j]);
      @ maintaining 0 <= \index && \index <= a.length;
      @ decreasing a.length - \index;
      @ assignable \strictly_nothing;
      @*/
    for (int i : a) s += i;
    return s;
}
```

`\sum int j; lo <= j && j < hi; a[j]` becomes an application of a *recursive summation* over the array, declared once per query (`I`/`E` are the mode's index/element sorts: `Int` in UNBOUNDED, `(_ BitVec 32)`/`(_ BitVec 64)`/… in BOUNDED; the base-case `0` has the element sort):

```lisp {filename="jmlSum, UNBOUNDED — abridged"}
(define-fun-rec jmlSum ((a (Array Int Int)) (lo Int) (hi Int)) Int
  (ite (<= hi lo) 0 (+ (jmlSum a lo (- hi 1)) (select a (- hi 1)))))
(assert (forall ((a (Array Int Int)) (lo Int) (hi Int))
  (! (=> (<= lo hi) (= (jmlSum a lo (+ hi 1)) (+ (jmlSum a lo hi) (select a hi))))
     :pattern ((jmlSum a lo (+ hi 1))))))
```

The `define-fun-rec` *definition* unrolls the sum downwards (`hi <= lo` → `0`; otherwise the sum up to `hi − 1` plus `a[hi − 1]`). The quantified *recurrence* with its `(+ hi 1)` E-matching trigger hands Z3 the induction step — it drives the invariant-preservation and postcondition obligations over **symbolic** upper bounds (`a.length`, `\index`), and without the trigger the recurrence stays inert. The recurrence is **guarded** by `lo <= hi` (and, in BOUNDED, by `hi != INT_MAX` where `hi + 1` would wrap); an unguarded step also constrains the empty range and would make the whole query inconsistent. In BOUNDED mode the same pattern uses `(_ BitVec 32)`/`(_ BitVec 64)` and `bvadd`/`bvsle`.

The count/indicator idiom `\sum T j; lo <= j && j < hi; a[j] == v ? 1 : 0` (also `v == a[j]`, parenthesized, or with `v` an outer binder) becomes a recursive `jmlCount` whose result sort is the array's **index** sort:

```lisp {filename="jmlCount, UNBOUNDED — abridged"}
(define-fun-rec jmlCount ((a (Array Int Int)) (lo Int) (hi Int) (v Int)) Int
  (ite (<= hi lo) 0 (+ (jmlCount a lo (- hi 1) v) (ite (= (select a (- hi 1)) v) 1 0))))
(assert (forall ((a (Array Int Int)) (lo Int) (hi Int) (v Int))
  (! (=> (<= lo hi) (= (jmlCount a lo (+ hi 1) v) (+ (jmlCount a lo hi v) (ite (= (select a hi) v) 1 0))))
     :pattern ((jmlCount a lo (+ hi 1) v)))))
```

Both functions use the real per-sort array length function in both modes; the earlier BOUNDED fold into an undeclared `$len_<symbol>` constant (which Z3 rejected and which was not tied to the array's actual length) has been removed, so a `\sum` bounded by `a.length` can use the known length. Counts accept every element sort (including FP, compared bitwise with `=`); direct `\sum` accepts integer element sorts and rejects FP. Known solver limitation: the BOUNDED KeyFor-style loop invariant over a symbolic prefix (`jmlSum`/`jmlCount` at an abstract `\index`) is not discharged by Z3 — it reports `UNKNOWN`/`FAILED`, never a vacuous proof; UNBOUNDED proves it.
