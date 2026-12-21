# Agent comparison protocol

Compare coding agents as complete setups (model, harness and settings) on tasks from your own repositories, and score correctness, completion and review effort separately.

This template is for the evaluation lead: the engineer or platform lead who has to choose a coding agent for a team and wants a comparison that survives review. It works with any agent. The method behind it is explained in [How to compare coding agents on your own repositories](https://kimchi.dev/blog/compare-coding-agents-on-your-own-repositories).

Version 1.0. See [CHANGELOG.md](CHANGELOG.md).

## What’s in the template

| File | What it’s for |
| --- | --- |
| [`protocol.md`](protocol.md) | The eight steps, each with its rule and the reason for it |
| [`setups.csv`](setups.csv) | One row per setup you compare: model, harness, settings, versions |
| [`tasks.csv`](tasks.csv) | One row per task from your own repositories |
| [`results.csv`](results.csv) | One row per run: task, setup, trial and the three metrics |
| [`summary.csv`](summary.csv) | One row per setup: average and spread of each metric |
| [`delivery.csv`](delivery.csv) | Step 8: the five DORA delivery metrics and the cost per PR shipped to prod for the team that runs the shortlisted setup, before and after |
| [`runner-notes.md`](runner-notes.md) | How to run every setup from the same start |
| [`CHANGELOG.md`](CHANGELOG.md) | Versions of this template |

## How to use it

1. Write down each setup in `setups.csv`: model and version, harness and version, settings.
2. Pick 20 to 30 tasks your team finished recently and list them in `tasks.csv`, each with its requirement, the exact task text you give the agent, the commit before the merged change, and the tests you hold back.
3. Run every setup on every task from the same starting commit with the same budget, at least three times; five if you can.
4. Fill in `results.csv` for each run. Reviewers score each run under its `run_id`, without seeing the setup; fill in `setup_id` after the review.
5. Fill in `summary.csv` and compare the three metrics side by side. Don’t combine them into one score.
6. Decide with the rule below, then run the shortlisted setup with one team on real work and fill in `delivery.csv`.

Example data in `setups.csv`, `tasks.csv` and `results.csv` is marked illustrative. Delete all example rows, including the setup IDs in `summary.csv`, before you start.

## Metrics

- **Correctness.** Hidden tests pass and a reviewer confirms the change meets the written requirement. What it catches: passing tests that miss the requirement. Count those as failures.
- **Completion.** The share of runs where the agent finished the task end to end without a person taking over, whether or not the result is correct. What it catches: runs that stall, loop or stop halfway.
- **Review effort.** Reviewer minutes per correct run, the number of change requests, and how much of the diff the reviewer rewrites. What it catches: a setup that is cheap per run but expensive to review. That’s the cost your senior engineers pay.

A run is correct when `tests_passed` and `requirement_met` are both `yes`.

## Deciding

Keep the three metrics in the record. Then decide with one rule, in this order:

1. **Correctness floor.** Drop any setup below the correctness you’d accept from a person.
2. **Verified delivery per unit of expert human attention.** Among the rest, how much correct, finished work each setup produces per hour your experts spend on it: planning, prompting, steering the agent and manual coding, alongside approving plans, reviewing, handling exceptions and rework. On your own task runs, that time is mostly review. In `summary.csv`, that's `correct_runs_per_review_hour`.
3. **Cost.** If you track it, add cost per correct run as its own column. Once the shortlisted setup runs on real work in step 8, use cost per PR shipped to prod.

## Columns

### `setups.csv`

- `setup_id`: a short name for the setup, such as S1.
- `model`, `model_version`: the model and the version string the provider gives.
- `harness`, `harness_version`: the agent harness and its version.
- `reasoning`: the reasoning or effort level you set.
- `tools_and_permissions`: the tools the agent may use and what it may do with them.
- `context_limit`: tokens, as a number, not “default”.

### `tasks.csv`

- `type`: bug fix, feature or refactor.
- `requirement_ref`: where the written requirement lives, such as an issue.
- `task_text`: the file with the exact text you give the agent, such as `tasks/T01.md`.
- `starting_commit`: the commit before the merged change.
- `hidden_tests`: the tests you hold back for scoring.
- `time_budget_min`: minutes per run. `token_budget`: input plus output tokens per run.

### `results.csv`

- `run_id`: one ID per run. Reviewers see only this.
- `setup_id`: filled in after the review.
- `trial`: 1, 2, 3 and so on for the same task and setup.
- `tests_passed`: yes or no, from the hidden tests. `requirement_met`: yes or no, from the blind reviewer.
- `completed`: yes if the agent finished end to end without a person taking over.
- `review_minutes`: reviewer minutes on the change. `change_requests`: how many changes the reviewer asked for. `rewritten_lines`: lines of the diff the reviewer rewrote.
- `cost`: US dollars per run.

### `summary.csv`

- `correct_rate`, `completion_rate`: the share of runs.
- `*_spread`: the lowest and highest value across trials, written as min to max.
- `*_per_correct_run`: totals divided by the number of correct runs.
- `correct_runs_per_review_hour`: runs that are correct and completed (`completed` is `yes`), divided by the total reviewer hours across all runs of the setup.

### `delivery.csv`

- `metric`: a DORA delivery metric, or cost per PR shipped to prod. `team`: the team that runs the shortlisted setup. `before`, `after`: its value for the period before the team switched and after. `period`: the dates each value covers.

## License

[Apache 2.0](LICENSE). Published by Kimchi.dev.
