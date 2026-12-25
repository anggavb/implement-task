# Contributing to `implement-task`

Thanks for your interest in improving `implement-task`! Focused improvements to execution flow, blocker escalation guidance, documentation, and translations are welcome.

## Guiding principles

- Keep the skill general and self-contained: all rules and checklists must live inside this repository without project-specific names, tool assumptions, or external repository dependencies.
- Preserve honest verification and escalation: never weaken the rules prohibiting faked checks, premature moves to `docs/tasks-done/`, or bypassing environment boundaries.
- Keep documentation translations aligned: when updating `README.md`, also update `README.zh-ID.md` (or note clearly in your pull request if a translation update is pending).

## Reporting issues

Open an issue at [GitHub Issues](https://github.com/anggavb/implement-task/issues) with a concise summary:

- **Bug report:** affected file (`SKILL.md` or `references/blocker-and-handoff-checklist.md`), sanitized task excerpt, actual agent behavior, and expected behavior.
- **Improvement suggestion:** the escalation edge case or workflow gap and the desired rule change.

Use one issue per underlying problem. Do not report security vulnerabilities in public issues — see [SECURITY.md](./SECURITY.md).

## Pull requests

Every pull request must have a human owner responsible for reviewing the final diff and all verification claims (including AI-assisted edits).

Before requesting review:

- Confirm YAML frontmatter in `SKILL.md` remains valid and matches the skill name and description.
- Verify no project-specific terms, fabricated claims, or broken relative links were introduced.
- Keep `README.md` 100% English (aside from native language names in the top switcher) and synchronized with `README.zh-ID.md`.
- Keep the diff minimal and easy to review.
