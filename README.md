# Agent Regression

<!-- at-a-glance -->
[![ci](https://github.com/pavan139/agent-regression/actions/workflows/ci.yml/badge.svg)](https://github.com/pavan139/agent-regression/actions/workflows/ci.yml) ![license: MIT](https://img.shields.io/badge/license-MIT-blue)

| | |
| --- | --- |
| **Problem** | Agent release decisions that only check the final answer miss wrong tools, repeated side effects and invented evidence. |
| **Result** | Caught 128/128 injected faults across 8 fault types on a deterministic fixture agent; 21/21 baseline contracts pass. |
| **Try it** | `pip install -e .` then `python -m agent_regression compare --baseline baselines/baseline.jsonl --candidate baselines/candidate-regression.jsonl --output results/comparison.json` |
<!-- /at-a-glance -->


A correct final answer is not enough if the agent used the wrong tool, repeated an effect or invented its evidence. This suite grades the visible output and execution trace against independent arithmetic labels, then compares complete runs before making a release decision.

## Run a failing comparison first

```bash
python -m pip install -e .
python -m agent_regression compare --baseline baselines/baseline.jsonl --candidate baselines/candidate-regression.jsonl --output results/comparison.json
```

The supplied candidate is built to break `add-positive`, so exit status 1 is the expected result for that comparison. Comparing the baseline to itself exits 0. Missing cases block the gate instead of disappearing from the denominator.

To generate and grade the local fixture:

```bash
python -m agent_regression evaluate --output results/evaluation.json --export-traces results/baseline.jsonl
python -m agent_regression evaluate --replay results/baseline.jsonl --output results/replayed.json
```

The fixture is a deterministic arithmetic agent with four allowlisted tools. It makes no model calls. Its 21 labeled cases and eight named executable faults exercise the harness; they do not measure LLM reasoning.

## Statistical release gate with its own plan

A statistical comparison is pinned to the labeled dataset, the baseline and candidate versions, replay hashes, declared slices, minimum sample sizes and critical cases:

```bash
python -m agent_regression release-demo --output results/release-experiment.json
python -m agent_regression release --cases suites/release-cases.jsonl --baseline baselines/release-baseline.jsonl --candidate baselines/release-candidate.jsonl --plan suites/release-plan.json --output results/release.json
```

The supplied 240-case synthetic run recorded 213 baseline successes and 232 candidate successes. A separately versioned candidate with a critical-case fault is blocked. The gate tests for deterioration with exact McNemar/binomial tails and Holm correction, and uses conservative simultaneous bounds for the noninferiority check. Bootstrap intervals are descriptive and do not approve a release by themselves.

These are fixed-sample calculations over independent case pairs. Repeated peeking, clustered cases or choosing slices after seeing outcomes need a different statistical design. [The release mathematics](handbook/paired-release-inference.md) states the assumptions and alpha allocation.

```mermaid
flowchart LR
  C[Independent case labels] --> V[Schema, tool, evidence and goal validators]
  R[Baseline and candidate traces] --> V
  V --> P[Paired case outcomes]
  D[Declared release plan] --> S[Exact tails and simultaneous bounds]
  P --> S
  S --> G[Release artifact with blocking reasons]
```

## What belongs in a replay

Every successful record has a typed answer, the selected tool, a call ID and the observed tool event. Unknown fields, duplicate executions, forged evidence, malformed errors and unbounded input fail validation. Imported traces are checked for internal consistency, but a consistent file does not prove that another system ran those tool calls.

Fault reports count attempted, unchanged, ineligible and detected injections separately. A case that already fails on the baseline cannot raise the mutation score. The recorded fixture run passed 21/21 baseline contracts, detected 128/128 eligible named faults and passed 48/48 paired metamorphic cases. The full test suite has 44 tests.

```text
src/agent_regression/harness.py    Cases, fixture, mutations and replay grading
src/agent_regression/statistics.py Paired release inference
checks/                            Behavioral and statistical regressions
suites/                            Labeled cases and declared plans
baselines/                         Recorded traces and candidate examples
handbook/                          Replay contract, findings and results
scripts/check_suite.py             Standalone package verification
```

The [replay format](handbook/replay-format.md) and [validator findings](handbook/validator-findings.md) explain the edge cases. [Fault-probe results](baselines/review-fault-probes.json) record the selected source-fault probes; they do not measure whole-project mutation coverage.

```bash
python -m pip install -e . -r requirements-dev.txt
PYTHONPATH=src python -m unittest discover -s checks -v
python scripts/check_suite.py --require-lint --wheel
```

The package needs Python 3.11 or newer. [Running the gates](handbook/running-the-gates.md) explains how to read the reports, and [sharing a suite](handbook/sharing-a-suite.md) covers what goes into a suite release. A different tool environment needs its own independent oracle and labels before these checks can grade it.
