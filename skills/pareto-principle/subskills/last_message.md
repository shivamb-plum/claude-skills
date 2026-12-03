# last_message

Rewrite the most recent Claude response in the format from `SKILL.md`. Default target is your own last reply. If the user points at another message or pastes text, use that.

1. **Lead:** the answer in 1-2 sentences.
2. **Key points:** up to 3 bullets.
3. **Details:** whatever the reader still needs, trimmed. Keep code, commands, numbers and links exactly as they were.
4. Cut preamble, filler and repeats. Add nothing new and don't change the meaning.

Output only the rewrite, with no commentary on what changed.
