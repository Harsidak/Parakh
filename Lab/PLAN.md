# Parakh: plan

Status: **Phase 1, research.** `src/` stays empty until the design in Phase 2 is agreed.

## The problem

An agent working for hours writes code, then writes the tests that judge that code. Those tests
are written by the same model that wrote the bug, so they share its blind spots: the happy path
passes, the 1-in-1000 input never gets tried, and when a test is inconvenient the agent can edit it,
skip it, or special-case its inputs. The suite goes green and means nothing.

Parakh is a Python library for evaluations an agent cannot quietly rig:

1. **Pre-built eval packs** an agent can run but not read in full or edit.
2. **An authoring API** so an agent can write its own evals, which Parakh then audits: does this
   suite actually catch bugs?
3. **Simple to use**: loading a pack and running it against a function is a few lines.

## Principles (draft)

- **An eval nobody has seen fail is decorative.** Every check ships with a deliberately bad
  submission that must trip it.
- **One headline number hides the result.** Report by edge-case family, not just a pass rate.
- **pass^k over pass@1.** Something an agent relies on unattended must pass every trial.
- **Honest threat model.** State what Parakh can and cannot stop (an agent with shell access on the
  same machine can read files; hidden cases must live where it cannot).

## Phases

| Phase | Output | Done when |
|---|---|---|
| 0. Scaffold | This folder layout, plan, research template | Committed |
| 1. Research | One note per prior-art repo in `Lab/Resources/` | Every repo in the list below has a note and `Lab/Resources/SYNTHESIS.md` exists |
| 2. Design | Design doc in `Lab/`: public API, threat model, package layout | Approved by Harsidak |
| 3. Core | `src/parakh` core: case, check, suite, isolated runner, report | Example 01 runs end to end |
| 4. Anti-rigging | Sealing, hidden cases, edge-case generators, mutation audit, tamper detectors | Every detector caught by its rigged submission in `benchmarks/` |
| 5. Packs + authoring | First pre-built eval packs, the agent-authoring API | An agent-written suite gets a mutation score |
| 6. Release | Docs, CI, PyPI | `pip install parakh` works from a clean machine |

The draft package layout from the first discussion (core / seal / adversary / tamper / metrics /
judge / templates / author / adapters / report) is a starting hypothesis for Phase 2, not a
decision. Research may change it.

## Research list (Phase 1)

Grouped by what each is expected to teach. Verify each one exists and is current before writing it up.

**Eval frameworks (API shape, how simple "simple" is)**
- UK AISI Inspect (`inspect_ai`)
- EleutherAI `lm-evaluation-harness`
- OpenAI Evals
- promptfoo
- DeepEval

**Code benchmarks (how hidden tests and stronger tests are built)**
- HumanEval and EvalPlus (EvalPlus exists because HumanEval's tests were too weak)
- SWE-bench (hidden tests, real repositories)
- LiveCodeBench (contamination resistance)
- Terminal-Bench

**Agent benchmarks (grading state, not transcripts)**
- tau-bench, ToolSandbox, BFCL (already used in `D:/FORGE/ClarkeAgent/src/evals`)

**Reward hacking and test tampering (the core threat)**
- Published work on agents modifying or special-casing tests (e.g. ImpossibleBench, METR's
  reward-hacking reports)

**Testing techniques to reuse rather than reinvent**
- Hypothesis (property-based generation)
- mutmut / cosmic-ray (mutation testing)

**Internal prior art**
- `D:/FORGE/ClarkeAgent/src/evals`: mutants, pass^k, guardrails, judge calibration

## Open decisions

1. **What is judged first:** the code an agent produces, or the agent's behaviour (tool calls,
   trajectory)? Leaning code first.
2. **License:** decided: MIT (2026-12-15).
3. **Where hidden cases live:** encrypted in the package, a separate process, or a remote service.
4. **Minimum Python version:** currently 3.12.
