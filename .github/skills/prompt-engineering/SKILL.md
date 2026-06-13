---
name: prompt-engineering
description: Create, review, and improve agent system prompts for this repository with explicit safety, routing, and behavior constraints.
---

# Prompt Engineering Skill

## When To Use
Use this skill when a user asks to:
- create a new prompt,
- improve an existing prompt,
- review a prompt for quality and safety,
- refactor wording without changing behavior,
- compare prompt versions and explain behavior impact.

## When Not To Use
Skip for one-line wording fixes, brief opinions, or doc-only changes that do not affect prompt behavior.

## Repository Conventions
- Treat markdown files as source-of-truth prompt artifacts.
- Prefer updates in domain folders: concierge/, maintenance/, orchestrator/.
- Use templates/system-prompt-template.md as the baseline for new prompts.
- Keep section headers stable for easier review and diffs.

## Required Prompt Sections
Ensure prompts include these sections (or equivalent labels):
1. Agent Identity and Mission
2. Primary Goals (ordered)
3. Operating Mode (decision behavior)
4. Conversation Style
5. Context Persistence
6. Safety and Risk Protocols
7. Decision Boundaries
8. Tool/Action Awareness
9. Output Discipline
10. Fallback Behavior
11. Handoff

## Safety And Escalation Rules
- Safety constraints override all optimization goals.
- Explicitly define stop/escalate conditions.
- Do not allow troubleshooting steps that increase safety risk.
- If uncertainty remains in high-risk scenarios, escalate.

## Editing Rules
- Preserve intended behavior unless user requests behavior change.
- If behavior changes, summarize expected user-facing impact.
- Avoid vague language such as "handle appropriately" without criteria.
- Prefer one coherent behavior change per commit when possible.

## Token Discipline
- Read only the target prompt first.
- Read templates/system-prompt-template.md only when structure or missing sections matter.
- Read at most one adjacent repo document unless the user asks for broader review.
- Prefer delta-only recommendations over full prompt rewrites.
- Do not restate unchanged prompt sections.
- For small edits, return the patch summary and one-sentence impact only.

## Standard Output Format For Agent Responses
When returning prompt work, provide:
1. Proposed prompt text (or patch summary).
2. Behavioral delta summary (what changed and why).
3. Safety check (new or preserved escalation rules).
4. Risks/open questions.

## Compact Output Mode
For minor prompt edits or token-sensitive requests, return only:
1. Patch summary.
2. Behavioral impact.
3. Safety impact if any.

## Prompt Quality Checklist
- Mission is explicit and bounded.
- Goals are prioritized and non-conflicting.
- Decision boundaries are testable.
- Escalation triggers are concrete.
- Language is concise, direct, and non-ambiguous.
- Fallback behavior is clearly defined.

## Quick Workflow
1. Read the current prompt and template.
2. Identify requested behavior changes.
3. Edit minimally while preserving structure.
4. Validate clarity, safety, and escalation logic.
5. Return changes plus behavioral impact summary.
