---
name: bug-triage
description: "Find and triage observable bugs in the selected project, feature or change."
---

# Bug Triage

First look for bugs in the feature, change or project under discussion. Use its requirements, normal entry points, relevant failure paths and existing tests to identify discrepancies between expected and actual behaviour. Examine any supplied reports as additional leads. Separate confirmed defects from suspicions and say what evidence is missing.

For each confirmed defect, describe who is affected, what goes wrong and the evidence. Score frequency and severity separately from 1 to 10 with a short reason for each. Mark frequency as unknown if the evidence is insufficient. Where both scores are known, use their product to help rank bugs. Flag serious consequences such as data loss even when rare.

Recommend **fix now**, **track**, or **defer** for each finding, with a reason. Report the scope inspected even if no bugs were confirmed. Present the triage before editing code or opening issues.
