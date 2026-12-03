# claude-skills

My favourite and custom Claude Code skills. Each entry links to the source and says what the skill does.

| Skill | What it does | Source |
| --- | --- | --- |
| [pareto-principle](skills/pareto-principle/SKILL.md) | A response format: leads with the 20% that carries 80% of the message, then the rest compactly. Rewrites an existing Claude output or answers a new request in that format. Subskills: create_doc, create_readme, create_slack_message, last_message. | Custom, this repo |
| [handoff](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) | Compacts the current conversation into a handoff doc so a fresh agent can continue the work. Saves it to the OS temp dir, lists suggested skills for the next agent, links to specs/plans/commits instead of repeating them, and redacts secrets and PII. Takes an optional argument describing what the next session is for. | [mattpocock/skills](https://github.com/mattpocock/skills) |
