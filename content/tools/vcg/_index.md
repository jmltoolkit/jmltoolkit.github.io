---
title: "VCG"
weight: 75
---

# Verification Condition Generator

{{< callout type="warning" >}}
The JMLtk VCG is **experimental**. Encoded semantics, CLI options and condition IDs may change between releases; unsupported constructs are rejected with structured diagnostics instead of being approximated.
{{< /callout >}}

The **VCG** (verification condition generator) translates a Java method or
constructor annotated with JML into a set of SMT formulas — the *verification
conditions* — that an SMT solver (Z3, via the [SMT module](../smt/)) checks to
prove the contract. It is the deductive verification backend of JMLtk: instead
of running the program, it encodes its semantics and the contract as logic.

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

Every proof obligation comes out as a *negated* assertion in its own
`push / check-sat / pop` block with a `:named` annotation — the solver must
answer **unsat** for the obligation to hold. See
[Proof Obligations & SMT Encoding](obligations/) for worked examples.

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

* **Contracts** — `requires`, `ensures`, `assignable` (frame havoc at call
  sites), class invariants (`\invariant_for`, `\static_invariant_for`) and
  `//@ assert` statements. JML `signals`/`signals_only` clauses are self-verified
  at method exit (the exception parameter is bound to the thrown value); a
  callee’s signals clauses are not yet assumed at call sites. Multiple JML spec
  cases (`also`) keep their disjunctive JML semantics (P1.1).
* **Data types** — two verification modes:
  * `UNBOUNDED` — `int`/`long` are mathematical integers (`Int` sort), no
    overflow. Loops are abstracted by invariants/loop contracts or unrolled.
  * `BOUNDED` — primitive types are bit-vectors with Java overflow, wraparound
    and binary numeric promotion semantics (JLS 5.6, like JBMC). Loops are
    unrolled or bounded.
* **Loops** — unrolling (global default depth, per-loop overrides) or
  abstraction by a (three-part) loop invariant / loop contract with
  `maintaining`, `decreases`, `breaks` and `continues` clauses.
* **Calls** — inline the callee's body, or replace the call by its JML
  contract (assert the precondition, havoc the `assignable` locations, assume
  the postcondition). Constructor contracts are applied at creation sites
  (`new T(...)`, P2.1). The supported-construct gate is also applied to inlined
  callee bodies and enum-member callees.
* **Exceptions** — `try`/`catch`/`finally` are encoded via abrupt-completion
  flags, including multi-catch (`catch (A | B e)`), the last catch's
  fall-through path after the try, and catch/`finally` rethrows.
* **Constructors** — instance field initializers and instance initializer blocks
  run in JLS 12.5 textual order before the constructor body over the JLS default
  entry state (`0` / `false` / `null`); static initializer blocks are not
  modeled.
* **Arrays** — one-dimensional initializers (`new T[]{...}`, `T[] a = {...}`)
  bind the length and every element store; `char[]` reads zero-extend while
  `byte[]`/`short[]` sign-extend. Multi-dimensional arrays remain rejected.
* **Runtime checks (on by default, P3.3)** — the encoded model never throws;
  without checks a *proven* method could still crash in Java. The six checks
  restore Java-faithful obligations: division-by-zero, array bounds, null
  dereference, reference cast, negative array size and string index.
* **References** — a `T`/`U` sort hierarchy with `subtype`/`instanceof`/`cast`
  and per-field heap selectors; arrays are ordinary nullable references (P4.2);
  class invariants are visible-state obligations at call sites (P4.1).
* **Java patterns** — `instanceof` type patterns, record patterns and pattern
  switches (including `when` guards) are lowered to guards and per-branch
  bindings. Switch *expressions* also lower type/record pattern arms and `when`
  guards; block/`yield`/`throw` arms are rejected with structured diagnostics.
  Java `assert` is checked as an assertion obligation.
* **String model (P4.3)** — under the string-index feature, common `String`
  calls become reads of an abstract per-position character model
  (`equals`, `charAt`/`codePointAt`, `concat`, `indexOf(int/char)`,
  `substring`, `startsWith`, `replace(char,char)`), so `String`-heavy methods
  verify instead of being rejected as unrefined library calls.
* **Quantifiers (P6.1)** — JML binders `\forall`, `\exists` and `\sum` are
  modeled in their classic form `Binder Type v; range; body`; every other
  binder (`\num_of`, `\min`, `\max`, `\product`, …) and the element/range-domain
  binding forms (`\forall int e : a; …`) are rejected with structured
  diagnostics. A `\sum` with a *bounded* integer range and a *direct array-read
  body* compiles to a lazily-declared recursive SMT summation that unfolds along
  the index range, so KeY's firstTouch 08 for-each sum
  (`maintaining s == \sum int j; 0 <= j && j < \index; a[j]`) verifies in both
  modes over symbolic ranges (`a.length`, the KeY `\index`). See
  [JML Binders & Quantified Expressions](binders/) for the JML↔SMT
  formalization of every form, and the [worked example](obligations/) for the
  `\sum` encoding in full.
* **Diagnostics** — constructs the engine cannot model (lambdas, method
  references, anonymous classes, try-with-resources, float/double literals and
  types, labeled statements, `synchronized` blocks, local classes,
  multi-dimensional arrays, …) are rejected with structured
  `UnsupportedFeatureException` diagnostics carrying the source range;
  contractless-and-bodyless callees are rejected loudly by default
  (`--allow-unrefined-calls` opts into a sound havoc over-approximation).

## Command line

The `jmltk` CLI exposes the `vcg` subcommand. It parses the given files with
symbol resolution and JML processing, then verifies **every** method or
constructor that carries a JML contract:

```text
jmltk vcg [options] File.java ...
```

Per-condition output lines look like

```text
  ok   KeyReverseArray#reverse()#nullcheck-1@22:29  dereference at line 22
  FAIL KeyReverseArray#reverse2(int[])#array-store-9@53:32  array store bound at line 53
  ???? KeyReverseArray#reverse()#loop-invariant-init-3@-:-  loop invariant initially valid at line 30
```

`ok` means the obligation is proven (unsat), `FAIL` that a counterexample model was found (sat), `????` that the solver could not decide. The condition id has the form `<class>#<method>(<params>)#<kind>-<n>@<line>:<column>`; the run ends with a `N conditions, M failing` summary.

{{< callout type="info" >}}
`????`/UNKNOWN is a solver-side outcome: Z3 found no model and could not prove
the (negated) obligation. Quantified bit-vector queries — e.g. a `\exists` over
array indices in BOUNDED mode — are the common case, and Z3 older than 4.15 may
search them indefinitely instead of deciding. The repository's CI installs
**Z3 4.15.4** (works on Linux/macOS/Windows), matching local development; use
4.15 or newer for reliable verdicts on quantifier-heavy contracts.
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
| `--check-string-index` | … `String`/`StringBuilder` indices in bounds (+ the P4.3 string model) |
| `--allow-unrefined-calls` | havoc the caller-visible frame for calls whose callee has neither JML contract nor body, instead of rejecting them |
| `--vcg-include GLOB` | only report conditions whose id matches this glob (repeatable) |
| `--vcg-exclude GLOB` | suppress conditions whose id matches this glob (repeatable) |
| `--vcg-cache FILE` | persist and reuse solver answers keyed by query *content* |

Individual `--check-*` flags always only *enable* a check on top of the chosen
`--checks` policy.

{{< callout type="info" >}}
The default policy (P3.3) already emits the six runtime-exception checks —
`--check-division` etc. are needed to turn them *off* via `--checks=none`, or to
re-enable a specific one. `--check-overflow` is the only check that is genuinely
off by default.
{{< /callout >}}

## Editor support

The language server exposes a **Verify method (VCG)** code lens on
JML-annotated methods. Activating it runs the generator and reports the
`proven / failed / unknown` counts (plus failing condition descriptions) in the
editor, without leaving it. See the [LSP](../lsp/) documentation.

## Examples

The repository keeps the four [KeY `firstTouch`](https://github.com/jmltoolkit/jmltk/tree/main/tools/cli/src/test/resources/key/firstTouch) teaching programs as end-to-end fixtures; the shell tests under `tools/cli/shell-tests/vcg/` pin their exact verdicts.

| Program | Demonstrates | Command | Result |
| ------- | ------------ | ------- | ------ |
| `06-BinarySearch` | sortedness `\forall`, `\exists` postcondition, loop invariant | `jmltk vcg BinarySearch.java --loop-invariant` | 20 conditions, 0 failing |
| `08-Java5` | `\sum` over `\index` and `a.length` | `jmltk vcg For.java --unbounded --loop-invariant` | 11 conditions, 0 failing |
| `10-SITA` | loop contracts and `--vcg-exclude` | `jmltk vcg SITA3.java --vcg-exclude "KeySITA3#rearrange()*"` | 20 conditions, 0 failing |
| `05-ReverseArray` | honest UNKNOWN/FAIL when the contract is too weak | `jmltk vcg ReverseArray.java --unbounded --loop-invariant` | 31 conditions, 2 failing |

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

Constructs the engine cannot model are rejected up front with a structured `UnsupportedFeatureException` instead of being silently mis-encoded: multi-dimensional array creation, lambdas, method references, anonymous classes, enums, block contracts, JML keywords outside the supported set, and every quantifier binder except `\forall`, `\exists` and `\sum` — including element/range-domain forms such as `\forall int e : a; …`, whose domain has no desugaring. A callee with neither a JML contract nor a body is rejected unless `--allow-unrefined-calls` opts into a sound havoc. `indexOf(String)` wrong-position claims are falsifiable only in UNBOUNDED mode, and BOUNDED-mode character reads compare 16-bit extracts of the 32-bit codepoint model.

## Further reading

* [JML Binders & Quantified Expressions](binders/) — which binders are
  modeled, how the range is formalized (`\forall` guards, `\exists` conjoins,
  `\sum` becomes a recursive summation), and the JML↔SMT examples.
* [Proof Obligations & SMT Encoding](obligations/) — what a proof obligation
  is, every obligation kind, and real encoded examples.
* [API](api/) — using the `Vcg`, `VcgResult` and `VcgFacade` API
  programmatically.
* The soundness pass (phases P1.1–P6.1) that closed the semantic gaps between
  the encoded model and Java/JML is recorded in `doc/vcg-semantics-plan.md` in
  the source repository.
