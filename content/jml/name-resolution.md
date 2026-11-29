---
title: Name resolution
type: docs
weight: 80
---

JMLtk's symbol solver resolves the names inside JML contracts and KeY proof constructs against the enclosing Java source. Resolution runs only when a symbol resolver is configured, and JML processing must be enabled (`setProcessJml(true)`) for the JML comments to become AST nodes.

```java
var configuration = new ParserConfiguration()
        .setProcessJml(true);
configuration.setSymbolResolver(new JavaSymbolSolver(typeSolver));
```

## Lookup order inside JML

A name in a JML expression is resolved in this order:

1. **Binder and contract-local variables** — `\forall`/`\exists`/`\sum` binders, `\let` bindings, `signals (E e)` parameters, and quantified element/range domains. A binder shadows an outer declaration with the same name.
2. **Locals and parameters** of the annotated method or constructor, including local ghost variables (`//@ ghost int g;`).
3. **Members of the enclosing type** — real fields and methods, plus model/ghost fields and model methods.
4. **Static imports and the enclosing compilation unit's type scope.**

`\old(e)` resolves names in the pre-state; `\result` has the annotated method's return type and is only in scope in `ensures`/`signals` clauses. A loop contract sees the method parameters and the locals declared before the loop.

## `instanceof` pattern variables

Pattern variables follow Java's flow scoping (JLS 6.3.1.1): a variable is in scope where the pattern is *definitely matched*. Inside JML clauses this works exactly as in Java expressions.

```java
class PatternVariables {
    //@ requires x instanceof B y && y.test() > 0;
    void conjunction(A x) {}

    //@ requires x instanceof B y ==> y.test() > 0;
    void implication(A x) {}

    //@ requires y.test() > 0 <== x instanceof B y;
    void backward(A x) {}
}
```

- `a && b` — a pattern variable introduced by `a` is in scope in `b`.
- `a ==> b` — a pattern variable introduced by the antecedent `a` is in scope in the consequent `b`.
- `a <== b` is `b ==> a`, so a pattern variable introduced by `b` is in scope in `a`.
- A pattern variable introduced by an `if`/`while` condition is in scope in the respective body; `switch` guards and labels work the same way.

Because the JML comment is parsed as an expression, the same rules apply in `requires`, `ensures`, `//@ assert`, loop invariants and quantified bodies.

### Duplicate pattern variables

JMLtk accepts two patterns with the same name in one expression and resolves uses to the **first** declaration:

```java
//@ requires x instanceof B y && z instanceof B y && y.test() > 0;
```

The Java Language Specification rejects this (a pattern variable must not be redeclared in its scope), but the JML validator does not check it. Use distinct names and translate to the Java equivalent if you need the JLS behaviour.

### Chained implications

`a ==> b ==> c` is parsed **left-associatively**, i.e. `(a ==> b) ==> c`. In the consequent `c` a pattern variable from `a` is not definitely matched, so it does not resolve:

```java
//@ requires x instanceof B y ==> y.test() > 0 ==> y.test() < 10;   // second use of y does not resolve
//@ requires x instanceof B y ==> (y.test() > 0 ==> y.test() < 10); // neither does this
//@ requires x instanceof B y ==> y.test() > 0 && y.test() < 10;    // use && inside the consequent
```

Use `&&` (or the parenthesised form with a shared antecedent) when you need the binding in the whole consequent.

## KeY constructs

- **`ccatch` branches** — the parameter of a KeY `ccatch` branch is visible in the branch body, for both `ccatch(SomeException t)` and `ccatch(\Return int val)`:

  ```java
  ccatch(\Return int val) { return val + 1; }
  ccatch(Throwable t)     { return t.hashCode(); }
  ```

- **Predicates and lemmas** — parameters of a class-body `predicate`/`lemma` declaration resolve inside its body; `use_lemma` arguments resolve against the enclosing proof-script scope.
- **Proof scripts** — names inside a `\by { … }` script resolve against the method parameters, locals and the KeY schema context.

## Crossing into Java

JML-only declarations are not visible from Java code. Using a ghost local or model field in a plain Java statement raises `JavaRefersToJmlException` rather than returning a broken type:

```java
int local = 0;
//@ ghost int jmlLocal = local;
local = jmlLocal;   // JavaRefersToJmlException: JML-only name in Java code
```

## Reference and tests

- Issue [#7](https://github.com/jmltoolkit/jmltk/issues/7) tracks the name-resolution work.
- The behaviour above is pinned by `PatternVariableResolutionTest`, `KeyCcatchResolutionTest`, `NameResolutionTest`, `QuantifiedVariableTypeInferenceTest` and the resolution fixtures in `jmlparser-jml-tests/src/test/resources/com/github/jml/resolution/`.
