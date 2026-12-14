---
name: ci-auditor
description: "Audit GitHub Actions job timings using the last 150 CI runs."
---

# CI Auditor

Use `gh` to inspect the last 150 CI runs for this repository, or all available runs if fewer exist. Identify the included workflows, time window and sample size. Collect job and step timestamps, grouping comparable jobs by workflow and job name, keeping materially different matrix variants separate. State how reruns, cancelled jobs and missing timings are handled.

For each group, break down time into runner queue, setup (checkout, cache and dependency installation) and task execution. Separate dependency waits from runner waits where the data permits. Show unknown or unattributed time explicitly. Use the job's execution interval for runner time; queue and dependency waits do not consume runner minutes.

Show two top-five tables: slowest jobs by median elapsed time, and jobs consuming the most total runner minutes across the sample. Include job counts and per-job timing breakdowns in seconds. Identify the first bottleneck worth investigating and explain why. Report only; leave workflows and runs unchanged.
