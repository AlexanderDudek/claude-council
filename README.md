# Claude Council

A generalized multi-expert design council for any project. Provide a brief — Claude Council assembles a domain-appropriate expert panel, runs a structured moderated debate with your participation, and produces a synthesis report.

Works for game design, product strategy, architecture decisions, research, business planning, creative projects, or anything with open questions that benefit from multiple expert perspectives.

---

## Installation

```bash
# Install from local directory
claude plugin add ./claude-council

# Or once published
claude plugin install claude-council
```

---

## Commands

### `/council:council [brief file]`
Full session: brief ingestion → panel assembly → parallel expert analysis → moderated debate → synthesis report.

The moderator reads your brief, proposes a domain-appropriate expert panel, derives debate topics from your open questions, runs the full debate with you as a participant, and writes `COUNCIL_SYNTHESIS.md`.

```bash
/council:council ./my-project-brief.md
/council:council                          # Moderator will ask for brief
```

### `/council:analyze [brief file]`
Phase 1 only — parallel expert analyses without the full debate. Good for a quick design health check or when you want to read expert opinions before committing to a full session.

```bash
/council:analyze ./brief.md
```

### `/council:debate [topic]`
Debate a single specific topic with the expert panel. The moderator derives topics from your brief, or you can specify one directly.

```bash
/council:debate "should we use microservices or a monolith"
/council:debate "campaign structure options"
/council:debate                          # Shows derived topic list
```

### `/council:panel [brief file]`
Preview and customize the expert panel before running analysis or debate. Shows each expert's domain, key question, and blind spot. Saves approved panel to `COUNCIL_PANEL.md`.

```bash
/council:panel ./brief.md
```

### `/council:synthesize [transcript file]`
Generate or regenerate `COUNCIL_SYNTHESIS.md` from current session history or a provided transcript.

```bash
/council:synthesize
/council:synthesize ./previous-session.md
```

---

## How It Works

### The Brief
Claude Council works from a **project brief** — any document describing your project, its current state, and its open questions. This can be:
- A markdown file
- A design document
- A product spec
- A research summary
- Anything with enough context for experts to have informed opinions

The richer the brief, the better the council.

### The Panel
The moderator reads your brief and **derives an appropriate expert panel** — 5–8 domain experts whose perspectives are most relevant to your specific project. You review and approve the panel before analysis begins. For a game design project, you might get a systems designer, narrative designer, and technical architect. For a SaaS product, you might get a UX researcher, backend engineer, and growth strategist.

### The Debate
Debate is **serial and moderated** — one expert speaks at a time. After each contribution, you're offered a chance to respond before the next expert speaks. You are a full participant, not an observer. The moderator manages turn order, ends topics when they're exhausted, and calls out circular reasoning.

Experts may pass with "No further comment." The moderator decides when a topic is done.

### The Synthesis
After debate, the moderator produces `COUNCIL_SYNTHESIS.md` — a structured report covering every topic debated, with expert positions, your contributions, a recommendation or clear unresolved tension statement, flags, and priority next steps.

---

## The Expert Model

Claude Council doesn't use a fixed set of experts. For each project, the moderator constructs expert personas based on the brief's domain. Each expert has:

- **A specific domain** they cover
- **A distinctive analytical lens** — the questions only they ask
- **A personality** — how they engage, what they challenge, what excites them
- **A blind spot** — what they might over-weight

Experts are instructed to be concrete, opinionated, and willing to disagree. They don't pad responses, don't manufacture agreement, and say "No further comment" when they've said what they have to say.

---

## Output Files

| File | Contents |
|------|----------|
| `COUNCIL_SYNTHESIS.md` | Full synthesis report — topics, positions, recommendations, novel ideas, priorities |
| `COUNCIL_PANEL.md` | Approved expert panel configuration (saved by `/council:panel`) |

---

## Example Use Cases

**Game design:** Brief describing mechanics, open questions about scope and systems → game design, narrative, technical, and market experts debate faction count, campaign structure, multiplayer timing.

**Product strategy:** Brief describing a new feature or pivot → product, engineering, design, and business experts debate build vs. buy, rollout strategy, technical risk.

**Architecture decision:** Brief describing a system design choice → backend, frontend, DevOps, and security experts debate tradeoffs.

**Creative project:** Brief describing a film, novel, or album concept → relevant domain experts (cinematography, narrative, production) analyze and debate.

**Research proposal:** Brief describing a research question → domain experts + methodologist + critic debate approach, scope, and validity.
