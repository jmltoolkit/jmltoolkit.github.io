---
title: Algebraic data types
type: docs
weight: 70
---

JMLtk lets specifications declare their own algebraic data types (ADTs). ADTs are
**specification-only values**: no Java class is generated, and Java code keeps using
ordinary classes. The values exist in JML expressions and in the verification
backends.

## Declaration

```java
class Example {
    /*@ \datatype List<A> {
      @   nil();
      @   cons(A head, List<A> tail);
      @
      @   int length(List<A> xs) =
      @     \match xs {
      @       case nil()      => 0;
      @       case cons(h, t) => 1 + length(t);
      @     };
      @
      @   List<A> append(List<A> xs, List<A> ys);
      @   append(nil(), ys)       = ys;
      @   append(cons(h, t), ys) = cons(h, append(t, ys));
      @ };
      @*/
    //@ requires xs != nil();
    //@ ensures  \result == length(append(xs, nil()));
    int size(List<Integer> xs) { /* … */ }
}
```

- The trailing `;` after `}` is required.
- Constructors come before functions in the body.
- Constructor names are lowercase; `()` is mandatory even for a nullary constructor.
- Each constructor parameter declares a selector, written `cons.head(x)` or
  `cons.tail(x)`.
- A `\datatype` may also sit in a standalone `/*@ … @*/` block before a Java type; it is
  then attached to that type and is visible throughout the compilation unit.

## Functions and equations

A function accepts one of three forms:

1. an expression body, optionally recursive:
   `int length(List<A> xs) = \match xs { … };`
2. a declaration only (uninterpreted): `List<A> reverse(List<A> xs);`
3. equations, optionally with a default body:
   `append(nil(), ys) = ys;` … `boolean contains(List<A> xs, A x) = false;`

Equations are tried top-to-bottom; the default body applies when no equation matches.
Equations match the **first** parameter; the remaining parameters are binders.

## `\match`

```java
\match xs {
    case nil()      => 0;
    case cons(h, t) => 1 + length(t);
}
```

Arms are tried in order and return an expression. A match must be exhaustive: every
constructor of the scrutinee's datatype must have an arm, or a wildcard/variable arm
must cover the rest. The parser and validator report a non-exhaustive match; nested
constructor patterns and guards are not yet available.

## Verification support

The VCG translates a datatype to an SMT-LIB `declare-datatypes` block, constructor and
selector calls to the corresponding SMT terms, and `\match` to nested `ite` over
constructor testers and selectors. Functions become `declare-fun`/`define-fun` with
quantified axioms; recursive functions use an axiom instead of `define-fun`.

The `smt` tool also accepts the same terms through its expression translator.

## Current limitations

- ADTs are spec-only; they cannot be used as Java runtime values.
- Patterns are one level deep (constructor with binder/wildcard arguments).
- Function type parameters, termination checking and multi-sort instantiation of one
  parametric ADT within a single verification query are out of scope.
