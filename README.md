# MergeShield

**An experimental tool for detecting semantic integration risks in concurrent software development.**

![Status](https://img.shields.io/badge/status-early%20development-blue?style=flat-square) ![Language](https://img.shields.io/badge/planned%20language-Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Motivation

Git can merge changes without textual conflicts even when their combined behaviour breaks an application. MergeShield explores how static analysis and regression testing can help identify these integration risks before changes are merged.

## Scope

The first milestone is a local Python prototype that compares changes from two branches against a common ancestor, identifies potentially interacting code changes, and produces an explainable risk report. A risk flag is not proof of a defect; tests provide additional evidence.

## Proposed architecture

```mermaid
flowchart LR
    A[Git branches] --> B[Change extraction]
    B --> C[Risk analysis]
    C --> D[Targeted validation]
    D --> E[Evidence report]
```

## Development roadmap

- [x] Define problem statement and initial scope.
- [ ] Create reproducible Git merge scenarios.
- [ ] Implement branch comparison and change extraction.
- [ ] Prototype Python AST-based risk analysis.
- [ ] Add regression and integration tests using pytest.
- [ ] Benchmark detection accuracy and execution time against a baseline.
- [ ] Evaluate whether a dashboard is useful.

## Planned repository structure

```text
src/mergeshield/   # analysis engine
tests/             # automated tests
experiments/       # reproducible merge scenarios
benchmarks/        # evaluation scripts and results
docs/              # architecture and engineering decisions
```

## Evaluation plan

Use controlled scenarios with known expected outcomes. Compare risk flags against observed test failures and scenario labels; report false positives, false negatives, and runtime. Record limitations and avoid claiming that static analysis guarantees correctness.

## Project status

Early development. This repository currently documents the design; the implementation and evaluation results are not yet available.

Independent student engineering project. Not affiliated with or endorsed by Ericsson.
