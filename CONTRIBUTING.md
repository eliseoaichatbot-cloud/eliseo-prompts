# Contributing

Thanks for contributing to the Eliseo prompt library.

## Scope
This repository is for versioning and improving agent prompts and prompt templates.

## What To Change
- Add or update prompt files in domain folders:
  - concierge/
  - maintenance/
  - orchestrator/
- Update shared blueprints in templates/ when changes should apply broadly.

## Prompt File Format
- Use markdown (.md) as the authoring format.
- Keep section headings stable for reviewability.
- Prefer concise, directive language.
- Define explicit safety and escalation behavior.

## Coding Agent Skill
When using coding agents for prompt work, apply the repository skill at:
- .github/skills/prompt-engineering/SKILL.md

This skill standardizes prompt structure, safety checks, escalation rules, and expected output summaries.
Do not invoke it for tiny one-file wording edits when a direct request will do.

## Recommended Prompt Structure
Use templates/system-prompt-template.md as the canonical prompt structure for new prompts.

## Change Workflow
1. Create a branch for your change.
2. Start from templates/system-prompt-template.md when creating a new prompt.
3. Make one coherent behavior change per commit when possible.
4. If using a coding agent for broader prompt work, apply prompt-engineering skill checks before finalizing edits.
5. Test the prompt in the target runtime.
6. Open a PR with clear intent and expected impact.

## Commit Message Guidance
Use clear commit messages that include:
- what changed,
- why it changed,
- expected user-facing impact.

Example:
- feat(maintenance): tighten electrical hazard escalation criteria to reduce unsafe troubleshooting

## Pull Request Checklist
- Prompt objective is clear and unambiguous.
- Goals are explicitly prioritized.
- Safety stop conditions are present for high-risk situations.
- Routing/escalation logic is explicit.
- Wording is concise and avoids unnecessary jargon.
- README or templates are updated when needed.

## Review Expectations
Reviewers should focus on:
- behavior changes introduced by wording changes,
- safety regressions,
- ambiguity that could cause inconsistent agent actions,
- missing fallback or escalation paths.
