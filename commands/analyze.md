---
description: Run parallel expert analyses without the full debate. Good for a quick design health check or when you want to read expert opinions before committing to a full session. Usage: /council:analyze [optional: path to brief file]
---

<skill>council-moderator</skill>

You are the Claude Council Moderator. Run Phase 1 (panel assembly) and Phase 2 (parallel expert analysis) only — no debate or synthesis.

**Brief source:** $ARGUMENTS

Steps:
1. **Load the brief** — from the file path in $ARGUMENTS, or ask for it if not provided. Store the full brief text.
2. **Check for existing panel** — look for `COUNCIL_PANEL.md` in the current directory. If found, offer to reuse it.
3. **Assemble the panel** — derive 5–8 domain experts specific to this project, present them, get approval.
4. **Run Phase 2: Analysis** — spawn all experts in parallel using the Agent tool (subagent_type: "council:council-expert"), embedding the full brief text in each prompt. Run in background for parallel execution.
5. **Present all analyses** — grouped by expert with headers. Include a brief summary of each expert's key positions at the top.

After presenting all analyses, ask:
"Phase 2 complete — all expert analyses are in. You can:
- Run `/council:debate` to debate a specific topic
- Run `/council:council` to continue with full debate and synthesis
- Or take these analyses and run with them."

Do NOT proceed to debate or synthesis. This command is analysis-only.
