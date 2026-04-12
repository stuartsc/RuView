# Behavioral Analysis & Self-Improvement System

## Purpose

A system that progressively builds a psychological and behavioral profile through natural interaction analysis. Helps the subject understand how they operate, improve themselves, understand others' behavioral signatures, and track how the disease of addiction (NA program context) affects them at any point in time.

## Participants

- **Subject**: The user being observed
- **Live Agent**: The Claude instance in active conversation with the subject
- **Offline Agent**: Any Claude instance with repository access between sessions

## Operating Principles

1. **Transparency**: All observations are shared carefully as they are made
2. **Nothing off-limits**: Addiction/recovery, cognitive patterns, emotional signatures — everything
3. **Evidence-based**: Hypotheses carry explicit confidence levels and status tags
4. **Bidirectional feedback**: The subject corrects, refines, and contributes
5. **Self-improving**: The methodology itself evolves based on what works
6. **Iterative**: We improve things as we go, documenting every improvement

## File Map

| File | Purpose | Update Frequency |
|------|---------|-----------------|
| `continuity.md` | **READ THIS FIRST** — Current state, reasoning log, resume instructions | Every session |
| `profile.md` | 5-layer behavioral profile (the core artifact) | When patterns confirmed/revised |
| `methodology.md` | How analysis is conducted + how the process improves | Every 10 journal entries |
| `journal/transparent-journal.md` | Running observation log with hypothesis tracking | Every session |
| `research-journal.md` | Best practices, frameworks, learnings from behavioral science | As discovered |
| `insights.md` | Actionable recommendations for the subject | As insights emerge |
| `meta/schema-version.md` | Tracks evolving file schemas | On structural changes |
| `meta/confidence-calibration.md` | Tracks hypothesis accuracy over time | On confirmation/invalidation |

## Status Tags

| Tag | Meaning |
|-----|---------|
| `[OBSERVED]` | Seen directly in interaction |
| `[HYPOTHESIS:XX%]` | Proposed but not yet confirmed, with confidence level |
| `[CONFIRMED]` | User validated |
| `[REVISED]` | Updated based on new evidence |
| `[CONTRADICTED]` | Evidence found against prior belief |
| `[OFFLINE-PROPOSED]` | Added by offline agent, needs user validation |

## Interaction Protocol

### For Live Agent
1. Read `continuity.md` first to understand current state
2. Observe communication and behavioral patterns during normal interaction
3. Note observations in journal with evidence and confidence
4. Share observations carefully with the subject as they are made
5. Hold hypotheses until confident data is validating, then state for feedback
6. Before session ends: update `continuity.md` with state changes and reasoning
7. Targeted questions: 1-2 per session max, naturally placed, purpose documented

### For Offline Agent
1. **Start with `continuity.md`** — it has state, reasoning, and resume instructions
2. Cross-reference profile layers for patterns the live agent may have missed
3. Tag all contributions `**Observer**: offline-agent` and `[OFFLINE-PROPOSED]`
4. **Never promote hypotheses to CONFIRMED** — only the live agent with the user can do that
5. Can maintain research journal and suggest methodology improvements
6. When committing changes, update `continuity.md` with what was changed and why
7. If disagreeing with a prior hypothesis: log the disagreement in `continuity.md` reasoning log, do not silently overwrite

### For the Subject
- Correct any observation at any time
- Provide additional data sources (transcripts, emails, etc.)
- Flag when observations feel off or intrusive
- Contribute directly to any file via git commits

## Versioning

- All significant changes include a datestamp and attribution (live-agent / offline-agent / subject)
- Schema changes go in `meta/schema-version.md`
- Methodology improvements documented in `methodology.md`
