# Runner notes

Run every setup from the same start, so the only difference between runs is the setup.

- **One environment per run.** Start each run in a fresh container built from the same image, checked out at `starting_commit` from `tasks.csv`. Nothing from a previous run carries over.
- **Same task text.** Give every setup the file named in `task_text`, unchanged.
- **Same budget.** Apply `time_budget_min` and `token_budget` to every setup the same way, and record a run that hits a limit as not completed.
- **Hold the tests back.** Copy the tests listed in `hidden_tests` into the environment only after the agent has finished, then run them.
- **Trace every run.** Keep a private map of `run_id` to `setup_id`, and copy `setup_id` into `results.csv` after the review; versions live in `setups.csv`, so a run can be traced and repeated.
- **Keep reviewers blind.** Give reviewers the task and the diff under its `run_id`. Fill in `setup_id` only after the review.

If you already use an evaluation framework that runs agents in containers, such as [Harbor](https://github.com/harbor-framework/harbor), map each of its trials to a row in `results.csv`.
