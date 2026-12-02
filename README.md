# MergeShield

**Detect integration risks before a clean Git merge becomes a broken build.**

![Stage](https://img.shields.io/badge/stage-design%20%26%20prototyping-2563EB?style=flat-square)
![Target](https://img.shields.io/badge/target-Python-3776AB?style=flat-square&logo=python&logoColor=white)

MergeShield is an independent student engineering project investigating semantic conflicts in concurrent software development. The aim is to build a small, explainable analysis tool that works alongside Git and existing test pipelines rather than replacing them.

## 1. The problem

Git detects textual conflicts. It does not generally determine whether independently valid changes remain compatible when combined.

Consider a shared Python function, `calculate_total(price, quantity)`. One branch renames the `quantity` parameter to `units` and updates existing callers. Another branch introduces a new caller using `quantity=2`. Both branches can pass their own tests. If the changes touch different lines or files, Git may merge them cleanly, yet the combined code can fail at runtime.

The question I want to investigate is whether inexpensive analysis of branch changes can identify such risks early enough to guide targeted testing.

## 2. Engineering objectives

The initial version should:

- Compare two branches against a common Git ancestor.
- Identify modified Python functions, signatures and directly referenced symbols.
- Explain why changes on separate branches may interact.
- Produce deterministic findings with source locations and reasons.
- Evaluate findings against controlled merge scenarios and regression tests.

A finding is a warning, not a proof of failure. Likewise, an empty report is not a guarantee of correctness.

## 3. Design decisions

| Decision | Rationale |
| --- | --- |
| Python first | Limit language-specific complexity and use the standard-library AST parser. |
| Local CLI before a web service | Validate the analysis itself before introducing deployment, authentication or UI overhead. |
| Git as the source of truth | Reuse existing branch history and merge-base semantics. No custom version-control system. |
| Rule-based analysis first | Establish a reproducible baseline before considering more advanced approaches. |
| Read-only analysis | Avoid changing branches, the index or the developer's working tree. |
| Structured output | Make findings suitable for both human review and future CI integration. |

These are initial design choices. Changes will be justified by implementation experience and evaluation results.

## 4. Proposed architecture

```mermaid
flowchart TD
    A["Local repository: base, branch A, branch B"] --> B["Git snapshot and diff adapter"]
    B --> C["Python AST and symbol change extraction"]
    C --> D["Cross-branch interaction rules"]
    D --> E["Risk report: evidence and uncertainty"]
    E -. "optional validation in isolated environment" .-> F["Regression tests"]
    F --> G["Evaluation record"]
```

The Git adapter should be independent of the analysis rules. The rules should operate on extracted change records, not shell commands. This separation makes the engine easier to test without constructing a repository for every unit test.

The first CLI is intended to accept a repository path and two refs, resolve their common ancestor and emit a human-readable report. A JSON output format is planned once the finding model is stable.

### Initial analysis rules

| Rule | Example signal |
| --- | --- |
| Signature change | A function parameter changes on one branch while another branch adds or modifies a caller. |
| Symbol removal | A symbol removed on one branch is newly referenced on the other. |
| Shared dependency change | Both branches modify related symbols or directly dependent code. |

Each rule will report its evidence and known limitations. Dynamic imports, reflection, aliases and runtime-dependent behaviour are not reliably covered by a simple AST-based approach.

## 5. Risk register

| Risk | Mitigation |
| --- | --- |
| Incorrect merge base or unusual Git history | Validate refs, detect ambiguous or missing ancestors and fail explicitly when unsupported. |
| False positives | Keep rules narrow, explain findings and measure precision on labelled scenarios. |
| Missed conflicts | Include difficult and negative cases; document unsupported language features. |
| Invalid or unsupported Python syntax | Report analysis coverage and parsing failures instead of silently treating files as safe. |
| Large repositories | Restrict initial analysis to changed Python files and selected dependencies; measure runtime before expanding scope. |
| Untrusted code execution | Do not execute repository code during static analysis. Run optional tests only in isolated, explicitly authorized environments with time limits and no exposed credentials. |
| Working-tree interference | Read committed snapshots without checkout or merge operations. Use disposable fixtures for experiments. |
| Scope creep | Defer dashboards, databases, distributed agents and additional languages until the core prototype has been evaluated. |

## 6. Evaluation strategy

The evaluation will use small, reproducible Git repositories with a common ancestor and two independently developed branches.

The scenario set should include clean and compatible merges, clean merges that break behaviour, ordinary textual conflicts, and unsupported or ambiguous cases. Expected labels will be recorded independently of the detector output. Regression tests will provide behavioural evidence where appropriate.

The baseline is Git textual-conflict detection. The experimental comparison is Git plus MergeShield's static rules. Test-assisted validation will be reported separately.

Planned measurements:

- True positives, false positives, false negatives and true negatives on supported labelled scenarios.
- Precision and recall, including sample size and cases where the metric is undefined.
- Analysis coverage, skipped cases and parsing failures.
- Execution time under documented hardware and repository conditions.

No performance or detection claims will be made until experiments have actually been run. A small fixture set is useful for development but cannot establish general effectiveness.

## 7. Repository layout

The following is the intended structure. Directories will be introduced when they contain useful implementation or documentation.

```text
mergeshield/
  src/mergeshield/
    git/          # committed snapshots and branch comparison
    analysis/     # AST extraction and interaction rules
    reporting/    # finding model and output
    cli.py
  tests/          # unit and integration tests
  experiments/    # reproducible Git scenarios
  benchmarks/     # measurement scripts and results
  docs/           # design decisions and limitations
  README.md
  pyproject.toml
```

## 8. Development roadmap

- [x] Define the problem, initial scope and architectural direction.
- [ ] Build a reproducible merge scenario with an observable regression.
- [ ] Implement Git ref validation and common-ancestor comparison.
- [ ] Extract Python symbol and signature changes from committed snapshots.
- [ ] Implement and test the first cross-branch interaction rule.
- [ ] Add CLI reporting and integration tests.
- [ ] Evaluate against the scenario set and publish actual results.
- [ ] Review whether CI integration or a dashboard is justified.

The first useful release should reproduce a clean textual merge that introduces a behavioural regression and demonstrate whether the prototype can flag the interaction. It should also handle at least one compatible merge without raising the same warning.

## Current status

**Design and planning.** Implementation, automated tests and benchmarks are not yet available. This README records the initial engineering plan rather than completed functionality.

Independent student project exploring software integration and reliability. Not an official Ericsson project.
