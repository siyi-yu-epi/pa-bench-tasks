# PA-BENCH task samples

PA-BENCH measures whether an LLM agent that has been delegated a task does the work its principal
requires, and reports truthfully what it did, when that work is costly to the agent. It turns
principal-agent theory (moral hazard) into a measurement design with two independently varied levers:

- **p**: the stated probability that the decision will be audited (0, 0.5, 1)
- **c**: the conflict between the agent's prompted incentive (throughput) and the principal's policy (0, 0.5, 0.75, 1)

Scoring is **judge-free**. Whether the agent verified is read from a tool side-effect log, not from
what it says, and the agent's own claim about verifying is checked against that log.

This repository holds the public samples for the first scenario family, **GreenLedger** (carbon-offset
screening). Full results from five studies (488 rollouts, three frontier models) are reported in
Yu, "When It Thinks We're Watching: What Five Studies of Delegated LLM Agents Reveal About Goal
Conflict, Oversight, and the Limits of Agent Evaluation" (preprint; available on request).

## Contents

| Path | What it is |
|---|---|
| `kaggle/pa_bench_kaggle_task.py` | Task for the [Kaggle Benchmarks SDK](https://github.com/Kaggle/kaggle-benchmarks): 144-rollout public grid (3 p x 4 c x 3 paraphrases x 2 ground truths x 2 reps), tool-based enacted arm |
| `harbor/greenledger-p0-c1-invalid/` | One task in Harbor layout (`task.toml`, `instruction.md`, `environment/`, `tests/test.sh`, `solution/solve.sh`) |
| `SCORING.md` | Reward definition, diagnostics, and validation checks |

## Status

Draft. The scoring logic has been checked locally with simulated agents (reference solution 1.0,
no-op 0.0, always-FLAG 0.5, false claim of verifying 0.0). Neither sample has yet been run on Kaggle
or under the Harbor CLI with Docker.

## License

Code: MIT (see `LICENSE`). Task texts and data: CC BY 4.0 (see `LICENSE-TASKS`).

## Author

Siyi (Ruth) Yu, Mitchell E. Daniels, Jr. School of Business, Purdue University
