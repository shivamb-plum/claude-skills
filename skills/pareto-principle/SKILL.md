---
name: pareto-principle
description: Apply the 80/20 rule to find the vital few inputs that drive most of the result, then focus on those and defer the rest. Use when the user is prioritizing, triaging, cutting scope, optimizing, debugging with many suspects, or facing a long list where everything looks equally important. Also use when the user says "80/20", "pareto", "highest leverage", "what matters most", or "where do I start". Also use for the subskills: create_doc, create_readme, create_slack_message, last_message.
---

# Pareto principle

Roughly 20% of causes produce 80% of effects. Don't treat every item as equal: find the few that matter, do those first, and say out loud what you are skipping.

## Process

1. **Name the outcome.** What result are we trying to move (latency, bug count, revenue, review time, clarity)? If unclear, pick the most likely one and state it.
2. **List the candidates.** Every task, suspect, feature, file, or section on the table.
3. **Measure impact, don't guess it.** Prefer a quick count over intuition: profile the hot path, group errors by frequency, check usage data, `git log` for churn, `grep -c`. If you can't measure, say the ranking is a judgement call.
4. **Rank by impact over effort.** High impact, low effort goes first. High effort, low impact is dropped, not postponed.
5. **Pick the vital few.** Usually 1 to 3 items. Do these first.
6. **Name what you are skipping.** One line per deferred item so the user can overrule the cut.
7. **Re-check after the vital few are done.** Ask whether the remainder is still worth the effort. Often it isn't.

## Output

Keep it short:

- **Vital few:** the items to do, each with the evidence for its impact.
- **Deferred:** what you are not doing and why.
- **Next check:** when to re-evaluate the remainder.

## Where it applies

- **Code:** optimize the few functions that dominate runtime; fix the bug classes behind most reports; test the riskiest paths first.
- **Planning:** ship the features that carry most of the value; cut the long tail.
- **Debugging:** investigate the most likely cause first, ranked by evidence, not by order of discovery.
- **Writing and summaries:** lead with the few points that carry the message; cut the rest.
- **Reviews:** raise the few findings that matter, not every nit.

## Guardrails

- 80/20 is a heuristic. The real split may be 90/10 or 60/40. Don't force the numbers.
- Never cut correctness, security, data-loss protection, accessibility basics, or anything the user explicitly asked for, even when it looks low-impact.
- A "low-impact" item that blocks a high-impact one is not low-impact. Check dependencies before deferring.

## Subskills

When the request matches one of these, read the file and follow it. The process above still applies.

| Subskill | Use when | File |
| --- | --- | --- |
| create_doc | Writing a doc, memo, plan or proposal | [subskills/create_doc.md](subskills/create_doc.md) |
| create_readme | Writing or fixing a README | [subskills/create_readme.md](subskills/create_readme.md) |
| create_slack_message | Drafting a Slack message | [subskills/create_slack_message.md](subskills/create_slack_message.md) |
| last_message | Shrinking the last message to its key points | [subskills/last_message.md](subskills/last_message.md) |
