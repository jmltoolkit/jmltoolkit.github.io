---
title: Parse benchmark
type: docs
weight: 100
---

The `:support:bench` module measures `JavaParser` throughput and separates the cost of lexing and grammar from the cost of the processors and validators that run after a successful parse. It is the harness behind the grammar performance work described in `doc/design/grammar-parsing-performance.md` in the repository.

```text
./gradlew :support:bench:run --args="--corpus plain --mode grammar --rounds 5"
./gradlew :support:bench:run --args="--corpus jml --mode full --rounds 5 --json /tmp/jml-full.json"
```

## Corpora and options

| Option | Values | Meaning |
| ------ | ------ | ------- |
| `--corpus` | `plain`, `jml`, `path:<dir>` | `plain` parses the two core libraries, `jml` parses the JML test corpus with JML processing enabled, `path:<dir>` parses every `.java` file under a directory |
| `--mode` | `grammar`, `full` | `grammar` clears the processors and measures tokenizing, grammar and AST construction; `full` (default) runs the default processors and validators at language level `JAVA_21` |
| `--warmup N` | default `3` | warm-up passes before timing |
| `--rounds N` | default `5` | timed rounds |
| `--json FILE` | | write the result JSON after a successful run |
| `--baseline FILE` | | compare against an earlier result |
| `--verify` | | require parse-result parity with `--baseline` |

## Reading the output

For each round the benchmark prints the wall time and MiB/s, then the median and best-of-N summary. With `--baseline` it adds the delta of the best and median times; a negative percentage is a speedup.

## Verify parse parity

`--verify` turns the benchmark into a correctness gate for performance work: files, bytes, ok/fail counts, the sets of successfully parsed and failing files, and a per-file structural fingerprint (a SHA-256 prefix of the pretty-printed AST) must match the baseline. A run that changes acceptance or the produced tree exits with status 1 before `--json` is written.

```text
./gradlew :support:bench:run --args="--corpus plain --mode grammar --baseline support/bench/baseline/plain-grammar.json --verify"
```

Four baselines are committed under `support/bench/baseline/` (`plain`/`jml` × `grammar`/`full`). Regenerate one only when a parser change intentionally changes acceptance or the AST, and review the fingerprint diff.

## Reproducing environment comparisons

For JDK or distribution comparisons, install the launcher once and run it with the target JDK; this keeps the Gradle daemon's JVM out of the measurement:

```text
./gradlew :support:bench:installDist
JAVA_HOME=/path/to/jdk-27 support/bench/build/install/bench/bin/bench --corpus jml --mode full --warmup 3 --rounds 5
```

Timings are host- and load-dependent; the benchmark is deliberately not wired into the CI gates because shared runners are too noisy. Compare numbers measured on the same machine and under the same load.
