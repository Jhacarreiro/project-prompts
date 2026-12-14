---
name: ship
description: Take agreed changes through focused PRs, CI and review, merge and deployment, with ongoing blocker updates.
---

# Ship

Take the agreed changes through focused pull requests, review, merge and deployment.

1. Split unrelated themes into separate, independently reviewable PRs. Keep changes that must ship together in the same PR. Identify dependencies and process them in the right order.

2. Open the PRs with clear descriptions and relevant validation. Monitor CI and reviews until they finish. Investigate failures, address valid findings within scope, push fixes and wait for the updated results. Do not stop merely because checks or reviews are still running.

3. Before merging each PR, verify that required checks have passed, required reviews are approved, and no blocking findings remain. Confirm that these results apply to the current PR head; green CI alone is not review approval.

4. When those conditions are met, merge and deploy using the project's established workflow. Monitor any automatic deployment instead of triggering a duplicate. Verify the deployed version and the affected behaviour through the normal user entry point.

5. Identify blockers as they appear and keep me informed through brief progress updates. For each material blocker, explain what it prevents, what you know about the cause, how you plan to resolve it and what you are doing now. Update me when an attempted fix changes the situation, and only mark the blocker resolved after verifying the result. Distinguish what you can resolve yourself from what needs my action.

6. If progress requires human approval, maintainer action, missing access or a decision only I can make, notify me with the PR or run link, what is blocked and the exact action needed. Never bypass that requirement. Continue other independent PRs where possible. Report persistent failures you cannot resolve instead of retrying indefinitely.

A request to run this full workflow authorizes merge and deployment for the agreed changes and established target. Do not extend that authorization to unrelated PRs or environments. Automatic selection of this skill alone does not grant authorization.

Finish with a short status table linking each PR and showing review, merge, deployment and any remaining blocker. Distinguish merged, deployed and verified.
