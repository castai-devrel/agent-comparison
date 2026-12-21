# Protocol

Eight steps. Each one removes a reason the comparison could mislead you.

| Step | Rule | Why |
| --- | --- | --- |
| 1. Write down each setup | Model and version, harness and version, reasoning level, tools and permissions, context limits. | If you don’t fix the setup, a rerun next month measures something else. |
| 2. Pick tasks from your own repositories | 20 to 30 tasks your team finished in the last few months, each with a written requirement and tests, in the mix of work you do. | A public benchmark doesn’t hold your tasks, and your team knows what done means for them. |
| 3. Hide the solution and the tests | Start from the commit before the merged change. Hold back the tests that came with it for scoring. | Otherwise the agent can pass by finding the answer, not by solving the task. |
| 4. Give every setup the same start | Same commit, same task text, same permissions, same time and token budget, a fresh environment for every run. | Any difference in the start can become a difference in the score. |
| 5. Run each task several times | At least three runs per task, five if you can. Report the average and the spread. | Runs vary, and three runs already show the spread. [Terminal-Bench 2.1 requires at least five trials per task for leaderboard submissions](https://github.com/harbor-framework/terminal-bench-2-1#submitting-to-the-leaderboard). |
| 6. Score three metrics separately | Correctness, completion and review effort, as defined in the README. | They can move in different directions. The trade-off is the decision. |
| 7. Review blind | Reviewers see the diff and the task, not which setup produced it. | A reviewer who knows the setup can end up scoring the tool, not the diff. |
| 8. Confirm with one team on real work | Run the shortlisted setup with one team and watch your delivery metrics and its cost per PR shipped to prod. | Your tasks give you a shortlist. Delivery gives you the answer. |

For step 8, record in `delivery.csv` the five software delivery metrics [DORA tracks](https://dora.dev/guides/dora-metrics/) (change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate) and the cost per PR shipped to prod: the PR passed your CI/CD, acceptance and quality checks and reached production, not just merged.

Compare the delivery metrics for the same application or service before and after the team switches, rather than comparing disparate applications or teams.
