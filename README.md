# eliseo-prompts

Version-controlled prompt library for Eliseo agents.

## Purpose
This repository stores system prompts and prompt templates used by agent workflows.

## Contributing
See CONTRIBUTING.md for branch, commit, and pull request guidance.

## Agent Skill
This repo includes a prompt-focused skill for coding agents:
- .github/skills/prompt-engineering/SKILL.md

Use it for prompt creation, larger reviews, or behavior changes that need consistent structure, safety rules, and escalation logic.
For tiny one-file wording edits, use direct instructions instead of invoking the skill.

## Repository Structure
- concierge/
  - Prompts and assets for concierge-related flows.
- maintenance/
  - Active maintenance prompts used in production or staging workflows.
  - Current file: maintenance/system-prompt.md
- orchestrator/
  - Prompts and routing logic for orchestration-level behavior.
- templates/
  - Reusable prompt blueprints and starter formats.
  - Current file: templates/system-prompt-template.md

## Prompt Authoring Standard
- Use .md as the source format for prompts.
- Keep sections explicit (identity, goals, operating mode, safety, boundaries, fallback behavior).
- Prefer short, actionable language suitable for voice and chat.
- Include clear escalation rules for safety-critical scenarios.

## Suggested Workflow
1. Start from templates/system-prompt-template.md.
2. Copy into the target domain folder (for example, maintenance/).
3. Customize for role, tone, tools, and escalation criteria.
4. Test in your runtime.
5. For broader prompt work, run prompt-engineering skill checks from .github/skills/prompt-engineering/SKILL.md.
6. Commit with a clear message explaining behavior changes.

The template in templates/system-prompt-template.md is the canonical section contract for new prompts.

## Versioning Guidelines
- One behavior change per commit when possible.
- In commit messages, state:
  - what changed,
  - why it changed,
  - expected user-facing impact.
- Keep prompt sections stable to make diffs easy to review.

## Minimal Prompt Review Checklist
- Is the role and mission explicit?
- Are goals ordered by priority?
- Are safety stop conditions explicit?
- Are decision boundaries clear?
- Is fallback behavior defined?
- Is wording concise and unambiguous?

## Status
Initial README created for prompt repo bootstrapping.
