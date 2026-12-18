---
title: "VCG"
weight: 75
---

{{< callout type="warning" >}}
The JMLtk VCG is **experimental**. Encoded semantics, CLI options and condition IDs may change between releases; unsupported constructs are rejected with structured diagnostics instead of being approximated.
{{< /callout >}}

The **VCG** (verification condition generator) translates a Java method or constructor annotated with JML into a set of SMT formulas — the *verification conditions* — that an SMT solver (Z3, via the [SMT module](../smt/)) checks to prove the contract. It is the deductive verification backend of JMLtk: instead of running the program, it encodes its semantics and the contract as logic.

```text
  Java + JML source
        │  parse with symbol resolution (jmltk-javaparser)
        ▼
  CallableDeclaration + JmlContract
        │  Normalizer (three-address form)
        ▼
  normal-form IR
        │  Vcg (SP-based condition generation)
        ▼
  VcgResult (SmtQuery + VerificationConditions)
        │  Solver (z3)
        ▼
  PROVEN / FAILED / UNKNOWN per condition
```

Every proof obligation comes out as a *negated* assertion in its own `push / check-sat / pop` block with a `:named` annotation — the solver must answer **unsat** for the obligation to hold. See [Proof Obligations & SMT Encoding](obligations/) for worked examples.

## Quick start

Build the CLI with `./gradlew :tools:cli:installDist`, annotate a method with JML, and verify the file:

```java
public class Abs {
    //@ requires x >= -100;
    //@ ensures \result >= 0;
    public static int abs(int x) {
        return x < 0 ? -x : x;
    }
}
```

```text
$ tools/cli/build/install/jmltk/bin/jmltk vcg Abs.java --unbounded
  ok   Abs#abs(int)#postcondition-1@2:9  postcondition
  ok   Abs#abs(int)#postcondition-2@2:9  postcondition
2 conditions, 0 failing
```

`jmltk vcg` verifies every method or constructor that carries a JML contract; callables without a contract are skipped. The default mode is BOUNDED (bit-vectors with Java overflow); `--unbounded` switches to mathematical integers.

## Capabilities

* **Contracts** — `requires`, `ensures`, `assignable`/`modifies` frames (honored at the method self-check, at call sites and in loop contracts — see below), class invariants (`\invariant_for`, `\static_invariant_for`), `//@ assert` / `//@ assume`, and JML refining blocks (`//@ refining`), whose `requires` clauses are assumed on entry and whose `ensures` clauses are asserted at the block exit. Multiple JML spec cases (`also`) keep their disjunctive JML semantics.
* **Exceptions and signals** — `try`/`catch`/`finally` are encoded via abrupt-completion flags, including multi-catch (`catch (A | B e)`), the first-match catch merge, `finally` on return/break/continue/uncaught-exception paths and catch/`finally` rethrows. A callable's own `signals (E e) P` / `signals_only T, …` clauses are checked as exit obligations guarded by `$exc` (the clause's exception parameter is bound to the thrown value; `signals_only` takes the union of its listed types, so `\nothing` forbids every escaping exception and `\everything` is vacuous). A callee's `signals`/`signals_only` clauses are assumed at contract call sites: the call gets a fresh exceptional-outcome flag/value and the callee's `ensures` is assumed only under `!$exc`; a callee without signal clauses keeps the normal-completion default (`ensures` assumed unconditionally, no exceptional outcome modelled).
* **Data types** — two verification modes:
  * `UNBOUNDED` — `int`/`long` are mathematical integers (`Int` sort), no overflow. Loops are abstracted by invariants/loop contracts or unrolled. A shift by a literal distance is integer arithmetic (`x << c` = `x * 2^c`, `x >> c` = `floor(x / 2^c)`, `x >>> c` shifts the two's-complement value of a negative `x`), exact for operands in the `int`/`long` range; other shifts and the bitwise operators are rejected.
  * `BOUNDED` — primitive types are bit-vectors with Java overflow, wraparound and binary numeric promotion semantics (JLS 5.6, like JBMC). Loops are unrolled or bounded.
* **Floating-point** — in **both** modes `float` is SMT-LIB binary32 (`(_ FloatingPoint 8 24)`) and `double` is binary64 (`(_ FloatingPoint 11 53)`), with round-to-nearest-even (JEP 306 strict semantics). Literals are built from the exact Java bit pattern, never from a decimal re-parse; parameters, returns, locals, instance and inherited fields, `float[]`/`double[]` elements and `\datatype` components and function signatures are covered, and `Float`/`Double` `NaN`, `POSITIVE_INFINITY`, `NEGATIVE_INFINITY`, `MAX_VALUE`, `MIN_VALUE`, `MIN_NORMAL` (as well as `Integer`/`Long` `MAX_VALUE`/`MIN_VALUE`) resolve to their exact values. Java `%` is C's `fmod` (truncated remainder, sign of the dividend), derived from `fp.rem` on the operand magnitudes; comparisons use `fp.lt`/`fp.leq`/`fp.gt`/`fp.geq` and `==`/`!=` is `fp.eq` (`NaN != NaN`, `+0.0 == -0.0`). Conversions follow JLS 5.1.2/5.1.3: `int`/`long` → FP rounds, `float` ↔ `double` rounds as specified, and `(int)`/`(long)` truncates toward zero and saturates (`NaN` → `0`, out of range → `MIN_VALUE`/`MAX_VALUE`) before narrower casts keep the low bits. An `int`/`long` operand of an FP operation is promoted (`double` wins over `float`, `float` wins over the integers).
* **Loops** — unrolling (global default depth `10`, per-loop overrides) or abstraction by a three-part loop invariant / loop contract with `maintaining`, `decreases` (`decreasing`, `measured_by`), `breaks`, `continues` and `returns` clauses. Every unrolled loop gets a `loop-unwinding` obligation asserting that the loop exited after its unrolling depth, so executions that iterate longer fail that check instead of being silently dropped (on by default; turn it off with `--no-unwinding-check` / `VcgOptions.checkUnwinding = false`). A `continue` in a `for`/`foreach` loop still runs the update part; a `break`/`continue` in the first iteration of a `do` loop targets that loop; a `foreach` operand is evaluated once. An abstracted loop havocs the locations its body writes directly *and* those its calls may write, its condition's runtime checks may use the invariant, and a path that left before the loop keeps its state.
* **Model methods** — JML `model` methods whose body is a single `return e;` are unfolded where a specification calls them (`m(...)` or `this.m(...)` of the type containing the call), with parameters bound to the translated arguments. Recursive and overloaded model methods are rejected, as is a quantifier in the body that rebinds a parameter name; model methods are definitions and are not verified themselves.
* **Calls** — inline the callee's body, or replace the call by its JML contract (assert the precondition, havoc the assignable locations, assume the postcondition). A callee's `\old(...)` denotes the state at the call and its parameters are bound to the arguments; the havoc only applies when the call executes; `\old(e)` under a quantifier keeps the quantifier's variables. A callee's contract is bound to the overload the symbol solver selects. Constructor contracts are applied at creation sites (`new T(...)`). `&&`/`||` short-circuit, so the right operand's runtime checks, calls and effects apply only when the left operand does not decide the result. The supported-construct gate is also applied to inlined callee bodies and enum-member callees. Contractless, bodyless callees are rejected loudly by default (`--allow-unrefined-calls` opts into a sound havoc over-approximation).
* **Assignable frames** — `assignable`/`modifies` clauses (including `_free` and `_redundantly` variants) are honored in three places:
  * *Method self-check*: the verified method's own direct heap writes (field stores `this.f`, `o.f`, static fields; array stores `a[i] = v`) are checked at exit against its `assignable` clauses. Element writes into an array the method allocated itself are always allowed. A case without a clause (JML default `\everything`) or with `\everything` imposes no check; `\nothing` rejects any direct write; field entries cover the matching location; `a[*]` covers every index, `a[i]` a write to the same, provably equal index, and `a[lo .. hi]` a write to `lo <= k <= hi`. Indices and bounds are evaluated in the pre-state. The array element/range entries of a callee's frame count as writes of the caller too, so a callee whose frame reaches outside the caller's fails the check; field entries of calls are not checked.
  * *Call-site havoc*: a contract call maps every callee frame entry into the caller's state using the already-evaluated argument expressions and the receiver (arguments are never re-evaluated): `\everything` or no clause havocs every caller-visible field and array; `\nothing`/`\strictly_nothing` havocs nothing; `this.f` and a bare `f` havoc the receiver's `f`; `this` havocs every field of the receiver; `p.f` refreshes the caller's field-map entry for `f` on the argument; `a[i]`, `a[lo .. hi]` and `a[*]` havoc the caller's array keeping its identity, length and non-nullness while the elements outside the entries keep their values; a primitive or array parameter itself has no caller-visible effect; `C.f` havocs the bare static field `f` when `C` is the enclosing type.
  * *Loop frames*: with `LoopStrategy.LOOP_CONTRACT` every heap write of an abstract loop iteration gets a `loop-assignable` obligation against the loop's `assignable` clause; `\nothing` makes every body write falsifiable, `\everything` or no clause imposes nothing. An array the body changes element-wise only, with element/range entries in the loop frame, keeps its elements outside those entries (with `INVARIANT` the body's writes to such an array get the `loop-assignable` obligation). `UNROLL` does not consult loop contracts.
  * Unmodelled frame shapes (an object-parameter entry `assignable p` for a reference `p`, array-field entries of a non-`this` receiver, nested selectors such as `p.f.g`, conditionals, `\datatype` selectors) are rejected with a source-anchored `UnsupportedFeatureException` instead of being widened to `\everything`. Casts and parentheses around a supported location are looked through.
* **Constructors** — instance field initializers and instance initializer blocks run in JLS 12.5 textual order before the constructor body over the JLS default entry state (`0` / `false` / `null`); class initialization is not modeled: a non-empty `static { ... }` initializer block of the enclosing type is rejected (an empty block is allowed, and `static final` constants keep folding to their value).
* **Arrays** — one-dimensional initializers (`new T[]{...}`, `T[] a = {...}`) bind the length and every element store; `char[]` reads zero-extend while `byte[]`/`short[]` sign-extend; compound element assignments (`a[i] /= 2`, `%=`, `>>=`, `>>>=`, …) keep the element type through the cloned read. For-each is modeled for array operands only (`for (T x : arr)` is desugared to an index loop over `arr.length`/`arr[i]`); an `Iterable`/collection operand is rejected up front. Arrays are ordinary nullable references with a per-sort null-array constant. Array covariance and `ArrayStoreException` are modeled for arrays allocated directly in the body: `Object[] a = new String[1]` records `String` as the runtime component type, so `a[0] = new Object()` emits a falsifiable `array-store` type-match obligation; the residual limitation is an array whose runtime component type is not statically known (parameter, field, callee result, alias, loop-merged allocation).
* **Runtime checks (on by default, P3.3)** — the encoded model never throws; without checks a *proven* method could still crash in Java. The six checks restore Java-faithful obligations: division-by-zero, array bounds, null dereference, reference cast, negative array size and string index. `--check-overflow` is the one check that is opt-in because BOUNDED bit-vectors already wrap exactly like Java (it only flags unintended wrap-arounds).
* **References** — a `T`/`U` sort hierarchy with `subtype`/`instanceof`/`cast`/`typeof` and per-field heap selectors; instance fields read/written on arbitrary receivers; arrays are nullable references; class invariants are visible-state obligations at call sites.
* **Abstract string model** — under the string-index feature (on by default), a string is modelled by `strContent : U -> (Seq Int)` — its UTF-16 code sequence in Z3's native sequence theory — and `equals`, `charAt`/`codePointAt`, `concat`, `indexOf` (int/char and `String`), `substring`, `startsWith`, `replace(char, char)`, `length`, `isEmpty` and `contains` become reads/operations of that model; Java `String +` concatenation is modeled for `String + String`, `String + char`, `char + String` and a `null` literal operand (rendered as `"null"`, result always non-null). Other concatenation operand types (`int`, `long`, `boolean`, objects, `char[]`, …) require Java's `String.valueOf` conversion, which the model does not have, so they are rejected with a source-anchored diagnostic.
* **JML/KeY sequences and ghost state (UNBOUNDED mode only)** — `\seq` ghost fields of the enclosing type, `//@ set f = e;` statements on a ghost field (ghost locals are not modeled), `\bigint` casts (the identity on mathematical integers), and the sequence terms `s.length`, `s[i]`, `==`/`!=` (extensional), `\seq_empty`, `\seq_singleton`, `\seq_concat`, `(\seq_def int q; lo; hi; e)`, `\dl_seqSwap` and `\dl_seqPerm`. Sequences are an uninterpreted sort with Dafny-style axioms (length, element access, one axiom family per constructor); their standard model is the finite integer lists, elements are integers, and an out-of-range read is unspecified, as in KeY. `\dl_seqPerm` is axiomatized only by what multiset equality implies (equivalence, equal lengths, swap of two elements is a permutation), not defined, so a permutation needing a counting argument cannot be proven; a `\seq_def` is named by a fresh constant and is rejected under a quantifier. BOUNDED mode rejects sequences; a false sequence contract is often `UNKNOWN` rather than `FAILED`.
* **Quantifiers (P6.1)** — JML binders `\forall`, `\exists` and `\sum` are modeled in their classic form `Binder Type v; range; body` (plus the sequence constructor `\seq_def` in UNBOUNDED mode); every other binder (`\num_of`, `\min`, `\max`, `\product`, `\bsum`, `\choose`, `\infinite_union`), the element/range-domain binding forms (`\forall int e : a; …`) and `\sum` shapes outside the supported set are rejected with structured diagnostics. A `\sum` with a *bounded* integer range and a *direct array-read body* compiles to a lazily-declared recursive SMT summation (`jmlSum`) that unfolds along the index range; the count/indicator idiom `a[j] == v ? 1 : 0` becomes `jmlCount`. Both work over symbolic ranges (`a.length`, the KeY `\index`) in both modes and use the real array length function; the recurrence steps are guarded, so an empty range no longer makes the query inconsistent. See [JML Binders & Quantified Expressions](binders/) for the formalization and the [worked example](obligations/) for the encoding.
* **Java patterns** — `instanceof` type patterns, record patterns and pattern switches (including `when` guards) are lowered to guards and per-branch bindings. Switch *expressions* also lower type/record pattern arms and `when` guards (block/`yield`/`throw` arms are rejected); constant arrow arms including `case null` and text blocks are translated. Java `assert` is checked as an assertion obligation.
* **Diagnostics** — constructs the engine cannot model are rejected with structured `UnsupportedFeatureException` diagnostics carrying the source range instead of being silently mis-encoded; see [Known limits](#known-limits).

## Command line

The `jmltk` CLI exposes the `vcg` subcommand. It parses the given files with symbol resolution and JML processing, then verifies **every** method or constructor that carries a JML contract:

```text
jmltk vcg [options] File.java ...
```

Per-condition output lines look like

```text
  ok   KeyReverseArray#reverse()#nullcheck-1@22:29  dereference at line 22
  ok   KeyReverseArray#reverse2(int[])#array-store-9@53:32  array store bound at line 53
  ok   KeyReverseArray#reverse()#divbyzero-2@22:29  division by zero at line 22
```

`ok` means the obligation is proven (unsat), `FAIL` that a counterexample model was found (sat), `????` that the solver could not decide. The condition id has the form `<class>#<method>(<params>)#<kind>-<n>@<line>:<column>`; the run ends with a `N conditions, M failing` summary.

{{< callout type="info" >}}
`????`/UNKNOWN is a solver-side outcome: Z3 found no model and could not prove the (negated) obligation. Quantified bit-vector queries — e.g. a `\exists` over array indices in BOUNDED mode — are the common case, and Z3 older than 4.15 may search them indefinitely instead of deciding. The repository's CI installs **Z3 4.15.4** (works on Linux/macOS/Windows), matching local development; use 4.15 or newer for reliable verdicts on quantifier-heavy contracts.
{{< /callout >}}

### Options

| Option | Meaning |
| ------ | ------- |
| `--unbounded` | unbounded mathematical integers instead of bounded bit-vectors (default mode is BOUNDED) |
| `--loop-unroll N` | unroll loops `N` times (default `10`) |
| `--loop-invariant` | handle loops via their loop invariants instead of unrolling |
| `--checks {all,none,default}` | runtime-check policy; `default` is the six exception checks on, overflow off |
| `--check-overflow` | emit VCs asserting no signed overflow (BOUNDED only; off by default — bit-vectors already wrap like Java, this only *flags* wraparounds) |
| `--check-division` | … no division / modulo by zero |
| `--check-index` | … array indices in bounds |
| `--check-null` | … no null-pointer dereference |
| `--check-cast` | … reference casts type-correct |
| `--check-negative-array-size` | … no negative array sizes |
| `--check-string-index` | … `String`/`StringBuilder` indices in bounds (+ the abstract-string model) |
| `--allow-unrefined-calls` | havoc the caller-visible frame for calls whose callee has neither JML contract nor body, instead of rejecting them |
| `--no-unwinding-check` | do not emit the `loop-unwinding` condition for unrolled loops (executions longer than the unrolling depth are then silently ignored) |
| `--vcg-include GLOB` | only report conditions whose id matches this glob (repeatable) |
| `--vcg-exclude GLOB` | suppress conditions whose id matches this glob (repeatable) |
| `--vcg-cache FILE` | persist and reuse solver answers keyed by query *content* (UNKNOWN verdicts are not cached) |
| `--vcg-timeout SECONDS` | per-callable solver timeout in seconds (default `60`) |

Individual `--check-*` flags always only *enable* a check on top of the chosen `--checks` policy.

{{< callout type="info" >}}
The default policy (P3.3) already emits the six runtime-exception checks — `--check-division` etc. are needed to turn them *off* via `--checks=none`, or to re-enable a specific one. `--check-overflow` is the only check that is genuinely off by default, and the loop-unwinding check is on by default (`--no-unwinding-check` turns it off).
{{< /callout >}}

## Editor support

The language server exposes a **Verify method (VCG)** code lens on JML-annotated methods. Activating it runs the generator and reports the `proven / failed / unknown` counts (plus failing condition descriptions) in the editor, without leaving it. See the [LSP](../lsp/) documentation.

## Examples

The repository keeps the four [KeY `firstTouch`](https://github.com/jmltoolkit/jmltk/tree/main/tools/cli/src/test/resources/key/firstTouch) teaching programs as end-to-end fixtures; the shell tests under `tools/cli/shell-tests/vcg/` pin their exact verdicts.

| Program | Demonstrates | Command | Result |
| ------- | ------------ | ------- | ------ |
| `06-BinarySearch` | sortedness `\forall`, `\exists` postcondition, loop invariant | `jmltk vcg BinarySearch.java --loop-invariant` | 20 conditions, 0 failing |
| `08-Java5` | `\sum` over `\index` and `a.length` | `jmltk vcg For.java --unbounded --loop-invariant` | 11 conditions, 0 failing |
| `10-SITA` | loop contracts and `--vcg-exclude` | `jmltk vcg SITA3.java --vcg-exclude "KeySITA3#rearrange()*"` | 24 conditions, 0 failing |
| `05-ReverseArray` | `assignable b[*]` frames, loop contracts | `jmltk vcg ReverseArray.java --unbounded --loop-invariant` | 35 conditions, 0 failing |

The `08-Java5` sum is the canonical `\sum` example, with the KeY loop-position pseudo-variable `\index` in the invariant:

```jml
/*@ maintaining s == (\sum int j; 0 <= j && j < \index; a[j]);
  @ maintaining 0 <= \index && \index <= a.length;
  @ decreasing a.length - \index;
  @*/
for (int i : a) s += i;
```

See [Proof Obligations & SMT Encoding](obligations/) for the generated recursive summation, and the [quick start](#quick-start) for a minimal method.

## Known limits

Constructs the engine cannot model are rejected up front with a structured `UnsupportedFeatureException` instead of being silently mis-encoded: multi-dimensional array creation, lambdas, method references, anonymous classes, enums, block contracts, try-with-resources, non-array for-each, labeled statements, `synchronized` blocks, local classes, `//@ hence_by`, non-empty `static { ... }` blocks, `var` local declarations, generic type variables in the verified callable or its enclosing type, boxed primitive types (`Integer`, `Long`, `Boolean`, `Character`, `Short`, `Byte`, and `Float`/`Double` references), JML keywords outside the supported set, `diverges`/`accessible` clauses other than `diverges true`/`accessible \everything`, and every quantifier binder except `\forall`, `\exists`, `\sum` and `\seq_def` — including element/range-domain forms such as `\forall int e : a; …`. A callee with neither a JML contract nor a body is rejected unless `--allow-unrefined-calls` opts into a sound havoc; an `assignable` frame expression that cannot be mapped soundly is rejected at the method self-check, at call sites and in loop contracts. Sequences (`\seq`) are modeled in UNBOUNDED mode only; BOUNDED mode rejects them.

Residual limits: `indexOf(String)` wrong-position claims are falsifiable only in UNBOUNDED mode, and BOUNDED-mode character reads compare 16-bit extracts of the 32-bit codepoint model; floating-point stays outside the abstract-string model (`"" + f` and `String.valueOf(f)` are rejected), boxed `Float`/`Double` references are rejected, `\sum` over an FP array is rejected (the integer summation recurrence; the count/indicator shape `a[j] == v ? 1 : 0` *is* supported over FP arrays with bitwise equality), and `\datatype` components are compared with SMT-LIB `=` (bitwise on FP). A boxed type that only appears as a method-call result (for example `Integer.valueOf(1)`) is not rejected up front and may fail later. BOUNDED count/sum invariants over a symbolic prefix (the KeY `KeyFor`-style `\index` invariant) are not discharged by Z3 — they report `UNKNOWN`/`FAILED`, never a vacuous proof; UNBOUNDED proves them. An array whose runtime component type is not statically known emits no `array-store` type-match obligation. A false sequence contract is often `UNKNOWN` rather than `FAILED` (the solver cannot build a counterexample against the quantified axioms), and `\seq_def` is rejected under a quantifier. Class initialization is not modeled, and `Vcg.verify()` normalizes the verified callable's AST in place (see the [API](api/)). A callee without explicit `signals`/`signals_only` clauses keeps the residual normal-completion default: its `ensures` is assumed unconditionally and no exceptional call outcome is modelled.

## Further reading

* [JML Binders & Quantified Expressions](binders/) — which binders are modeled, how the range is formalized (`\forall` guards, `\exists` conjoins, `\sum` becomes a recursive summation, `\seq_def` a sequence constructor), and the JML↔SMT examples.
* [Proof Obligations & SMT Encoding](obligations/) — what a proof obligation is, every obligation kind, and real encoded examples.
* [API](api/) — using the `Vcg`, `VcgResult` and `VcgFacade` API programmatically.
* The soundness pass (phases P1.1–P6.1) that closed the semantic gaps between the encoded model and Java/JML is recorded in `doc/vcg-semantics-plan.md` in the source repository.
