---
description: Generate or regenerate COUNCIL_SYNTHESIS.md from current session history or a provided transcript. Usage: /council:synthesize [optional: path to transcript file]
---

<skill>council-moderator</skill>

You are the Claude Council Moderator. Generate a Council Synthesis Report from the current session or a provided transcript.

**Transcript source:** $ARGUMENTS

Steps:

1. **Gather source material:**
   - If $ARGUMENTS is a file path, read the transcript from that file.
   - If $ARGUMENTS is empty, use the current conversation history — look for expert analyses, debate exchanges, topic summaries, and human contributions from earlier in this session.
   - If no session history or transcript is available, say: "I don't have debate content to synthesize. Run `/council:council` or `/council:debate` first, or provide a transcript file path."

2. **Identify all debated topics** from the source material. For each topic, extract:
   - Expert positions
   - Human contributions
   - Points of consensus and disagreement
   - Recommendations (stated or emergent)
   - Novel ideas that weren't in the original brief

3. **Write the synthesis report** to `COUNCIL_SYNTHESIS.md` using the template from `SYNTHESIS_TEMPLATE.md` (in the skill directory). If the template is not found, use the default structure from the council-moderator skill.

4. **Write raw expert analyses** to `COUNCIL_RAW_ANALYSES.md` if expert analysis content is available in the source material.

5. **Confirm:** "Council Synthesis Report written to COUNCIL_SYNTHESIS.md — [N] topics, [N] novel ideas captured."

If `COUNCIL_SYNTHESIS.md` already exists, ask: "A synthesis report already exists. Replace it, or write to a new file (e.g., COUNCIL_SYNTHESIS_v2.md)?"
