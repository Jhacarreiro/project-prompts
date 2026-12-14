---
name: state-machine-improv
description: "Inspect a product workflow for implicit states and transitions that cause observable problems."
---

# State Machine Improv

Review the workflows in scope for implicit states and transitions. Look for reachable combinations of flags, persisted values or asynchronous events that make users, developers or agents misread the state, act twice, lose progress or struggle to recover.

For each distinct finding, trace one concrete sequence from a normal entry point. Show the starting state, triggering event, expected and actual outcomes, who is affected and the code or other evidence. Recommend the smallest improvement that preserves valid behaviour and say how to verify it.

Lead with the highest-impact findings, normally up to three in the summary. Continue the review across the agreed scope and list every additional substantiated finding concisely. Three is a presentation limit, not a search quota. Report only; leave the code unchanged.
