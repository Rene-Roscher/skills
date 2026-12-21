---
description: "Use a fresh code check and independently test a claim."
tags: [t3-feature-review, output]
runs: 1
max_turns: 5
allowed_tools: [Read, Glob, Grep, Skill]
---

Simulate a T3 feature review. GPT 6.3 Astra High advised that cancelling a queued export still sends the download link. Opus 5.5 High points to an execution-time cancellation check in the worker. As the parent, how would you settle this? Answer without actually running tools or claiming results.
