---
name: pareto-principle
description: Format a response so the vital 20% that carries 80% of the message comes first, then the rest compactly. Use to rewrite an output Claude already gave ("rewrite that", "shorten this", "use the pareto format", "lead with the key points") or to answer a new request in that format. Includes subskills create_doc, create_readme, create_slack_message and last_message. Also triggers on "80/20" and "pareto".
---

# Pareto principle (response format)

About 20% of a response carries 80% of its value. This skill is a **format**, not a way of deciding anything: put that 20% first, keep the rest short, cut the filler.

## Two modes

- **Rewrite:** reshape output that already exists. Default is your last reply; otherwise the text the user pasted or points at. Keep the meaning and facts. Add nothing new.
- **Write:** answer a new request directly in this format.

## The format

1. **Lead:** the answer or point, in 1-2 sentences.
2. **Key points:** up to 3 bullets that carry the rest of the message.
3. **Details:** only what the reader still needs, compact. Omit the section if there is nothing.

## Cut

Preamble, restating the question, filler, repeated points, closing summaries that repeat the lead, and hedges that don't change what the reader does.

## Keep

Facts, numbers, names, commands, code, links, and warnings the reader must act on, exactly as they were. In rewrite mode, never change the meaning or drop a caveat that changes what the reader should do.

## Subskills

Each applies the format to one kind of output. When the request matches one, read its file and follow it.

| Subskill | Use when | File |
| --- | --- | --- |
| create_doc | Writing a doc, memo, plan or proposal | [subskills/create_doc.md](subskills/create_doc.md) |
| create_readme | Writing or fixing a README | [subskills/create_readme.md](subskills/create_readme.md) |
| create_slack_message | Drafting a Slack message | [subskills/create_slack_message.md](subskills/create_slack_message.md) |
| last_message | Rewriting the last response in this format | [subskills/last_message.md](subskills/last_message.md) |
