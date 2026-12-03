# claude-skills

My favourite and custom Claude Code skills. Each entry links to the source and says what the skill does.

| Skill | What it does | Source |
| --- | --- | --- |
| [pareto-principle](skills/pareto-principle/SKILL.md) | A response format: leads with the 20% that carries 80% of the message, then the rest compactly. Rewrites an existing Claude output or answers a new request in that format. Subskills: create_doc, create_readme, create_slack_message, last_message. | Custom, this repo |
| [handoff](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) | Compacts the current conversation into a handoff doc so a fresh agent can continue the work. Saves it to the OS temp dir, lists suggested skills for the next agent, links to specs/plans/commits instead of repeating them, and redacts secrets and PII. Takes an optional argument describing what the next session is for. | [mattpocock/skills](https://github.com/mattpocock/skills) |
| [superpowers](https://github.com/obra/superpowers) | A full software-development methodology packaged as a plugin of composable skills that trigger automatically. Flow: brainstorming (draws out the spec before any code) → git worktree → bite-sized implementation plan → subagent-driven or inline execution with TDD (red/green/refactor) → code review between tasks → finish the branch (merge/PR/discard). Also covers systematic debugging, verification before completion, parallel agents, writing new skills, and diagnosing a session that went wrong. Install in Claude Code with `/plugin install superpowers@claude-plugins-official`. | [obra/superpowers](https://github.com/obra/superpowers) |
