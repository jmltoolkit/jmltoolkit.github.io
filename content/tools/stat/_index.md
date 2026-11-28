---
title: "Stat"
weight: 80
---

# Stat

The `:tools:stat` module measures **how much and what kind of specification** a
project has. It walks every declaration and contract, counts the JML constructs
(clauses, modifiers, behaviors, binders, class expressions) and estimates the
cost of specification terms — the numbers VCG users care about when scaling
verification effort.

## Specification metrics

Beyond clause/modifier counts, the reporter now computes:

* `SPEC_LINES` — source lines covered by top-level JML regions (contracts,
  class-level declarations, JML statements, JML docs), attributed to the
  nearest method/constructor/type and aggregated upwards.
* `REQUIRES_DISJUNCTS`, `ENSURES_DISJUNCTS` and their `MAX_*` variants — number
  of top-level disjuncts (`a || b || c` is 3; `a && (b || c)` is 1).
* `SPEC_NODES`, `QUANTIFIER_MAX_DEPTH`, `QUANTIFIER_ALTERNATIONS`,
  `QUANTIFIER_REBINDINGS`, `POLARITY_FLIPS` and `SPEC_COMPLEXITY` — quantifier
  structure and a weighted complexity score:
  `quantifiers*3 + maxDepth*2 + alternations*5 + rebindings*3 + polarityFlips*2 + ceil(size/10)`.
  Alternations count nested `\forall`/`\exists` binder changes, rebindings count
  quantified names already bound outside, and polarity flips are a heuristic
  count of `!` and `==>` antecedent boundaries.
* `MODEL_METHOD_USAGES` and `UNUSED_MODEL_METHODS` — simple-name calls to model
  methods inside JML specifications and model methods with no such call. Calls
  in Java bodies (including model-method bodies) are ignored. The table also
  derives `MODEL_METHOD_USED_SHARE` as a percentage per row. Model methods are
  not emitted as their own rows; usages appear on the caller type and unused
  methods on the declaring type.

`SPEC_LINES` uses the JML doc model, so library users must set
`ParserConfiguration#setKeepJmlDocs(true)` (the CLI does) to count doc-only
regions and the closing `@*/` line.

## Counters

The core is a keyed, hierarchical `Statistics` accumulator:

```kotlin
data class Statistics(
    val data: MutableMap<StatisticKey<*>, Any>,   // keyed counts
    val children: MutableList<Statistics>,         // per-node subtrees
) {
    operator fun get(key: JmlClauseKind)   // e.g. Statistics()[JmlClauseKind.REQUIRES]
    operator fun get(key: String)          // e.g. "requires"
    fun inc(key: StatisticKey<*>)          // increment-many helper
    fun subStat(n: Node)                   // attach a subtree to an AST node
    fun summary(): Statistics              // aggregate children into a total
    operator fun plus(x: Statistics)       // fold two trees
}
```

Keys are registered per name in `StatisticKeys` (clauses become
`CLAUSE_<KIND>`, modifiers `MODIFIER_<KEYWORD>`, plus `BEHAVIOR_`, `BINDER_`
and `CLASS_` keys); string lookups are normalized (`\result` → `RESULT`).
`JmlStatisticsReporter` visits a `CompilationUnit` and increments the right
counters; `ExpressionCosts` assigns a cost to each expression node.

## CLI

```text
jmltk stat [-t TEXT|JSON|CSV|XML] [-c COLUMN ...] [--jml-key KEY] FILE|DIR ...
```

* `-t/--target` — output format; `TEXT` prints an indented per-unit table
  (`TOTAL` first, then one `C` block per compilation unit, `T` per type, `c`
  per constructor/method), `JSON` emits an array of row objects, `CSV` emits a
  header plus quoted rows, and `XML` emits the legacy `statistics-model`
  document built by `StatVisitor`.
* `-c/--column` — restrict output to the named statistic keys (repeatable or
  comma-separated, case-insensitive). `TYPE` and `NAME` are always emitted.
* files and directories are accepted; directories are scanned recursively for
  `*.java`. JML parsing uses the `KEY` key set when `--jml-key` is absent.

```bash
jmltk stat -t json --column SPEC_LINES,SPEC_COMPLEXITY src/
jmltk stat -t csv --column REQUIRES_DISJUNCTS,UNUSED_MODEL_METHODS src/
```

## Library usage

```kotlin
val statistics = Statistics()
val reporter = JmlStatisticsReporter()
for (node: CompilationUnit in units) reporter.visit(node, statistics)

val requiresCount: Int = statistics[JmlClauseKind.REQUIRES]
val totalClauses: Int = statistics[JmlClauseKind.REQUIRES] // per-kind view
val txt = StatisticsTxtOutput(PrintWriter(System.out), selectedColumns).also {
    it.start(); it.run(statistics, units); it.end()
}
```
