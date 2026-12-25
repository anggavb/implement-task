<div align="center">

<h1>implement-task</h1>

<p><strong>Execute <code>docs/tasks/</code> one task at a time with strict verification and blocker escalation.</strong></p>

<p>An Agent Skill that checks dependencies, verifies every acceptance criterion, moves only fully completed tasks to <code>docs/tasks-done/</code>, and asks the user when blocked or needing manual action.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="MIT license" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#prerequisites"><img src="https://img.shields.io/badge/requires-docs%2Ftasks%2F-f59e0b?style=flat-square" alt="Requires docs/tasks/" /></a>
  <a href="#how-it-works"><img src="https://img.shields.io/badge/closes%20to-docs%2Ftasks--done%2F-0f766e?style=flat-square" alt="Moves finished tasks to docs/tasks-done/" /></a>
</p>

<p>
  <sub><strong>English</strong> · <a href="./README.zh-ID.md">Bahasa Indonesia</a></sub>
</p>

</div>

---

`implement-task` drives disciplined, sequential implementation of Markdown task files stored under `docs/tasks/`. It prevents agents from batching too much work, silently skipping failing checks, or claiming completion when an environment prerequisite or user action is missing. All rules and escalation checklists are bundled inside the skill with no external dependencies.

## Prerequisites

> [!IMPORTANT]
> **Task files must already exist under `docs/tasks/` with explicit scope and completion criteria.**

- Place sequential task files in `docs/tasks/` (for example, `001-prepare-workspace.md`, `002-setup-ci-pipeline.md`).
- If a task declares dependencies on earlier tasks, those dependencies are expected to be located in `docs/tasks-done/` first.

## Key capabilities

| Capability | Behavior |
| --- | --- |
| **One-by-one execution** | Implements one specified task (or the lowest-numbered unblocked task in `docs/tasks/`) per turn |
| **Dependency check** | Stops and confirms with you if any listed dependency is still sitting in `docs/tasks/` |
| **Strict verification** | Runs all relevant build, lint, format, test, or inspection checks before closing a task |
| **Clean completion move** | Checks off `[x]` completed items and moves the file from `docs/tasks/` to `docs/tasks-done/` only when 100% done |
| **Approval escalation** | Keeps the task in `docs/tasks/` and asks for confirmation when blocked, partial, or ambiguous |
| **Manual handoff** | When a step exceeds model/environment capability (missing SDK/linker, credentials, hardware, admin prompt), gives concrete user steps and asks you to confirm once done before re-verifying |

## Get started

### Option 1 — Project / workspace install

```bash
npx skills add anggavb/implement-task
```

### Option 2 — Global install

```bash
npx skills add anggavb/implement-task -g
```

Restart or refresh your agent session if required so the newly installed skill is discovered.

## Usage

```text
Use implement-task to execute @docs/tasks/001-prepare-workspace.md and move it to docs/tasks-done/ if every criterion passes.
```

```text
Re-check @docs/tasks/001-prepare-workspace.md now that I finished installing the missing tool, and close it if everything passes.
```

## How it works

1. **Select and read the active task** — Reads the entire task file and checks whether all dependencies already exist in `docs/tasks-done/`.
2. **Inspect workspace prerequisites** — Reads only the relevant project files and checks required tools/toolchains before making broad edits.
3. **Implement within scope** — Applies minimal, clean changes matching the task's `Scope` and `Technical Notes` while honoring `Out of Scope`.
4. **Verify completion criteria** — Runs real build/lint/test/audit checks and fixes recoverable implementation errors within scope.
5. **Follow exactly one closing path**:
   - **Path A — Fully complete:** marks `[x]` items, moves the file to `docs/tasks-done/<file>.md`, verifies the move, and reports results plus the next task (without starting it).
   - **Path B — Blocked / partial / needs approval:** keeps the file in `docs/tasks/`, reports exact status honestly, and asks for user confirmation.
   - **Path C — Outside model/environment capability:** keeps the file in `docs/tasks/`, cites the exact blocker, gives concrete commands/steps for the user, and asks the user to confirm once completed so the agent can re-verify and close it.
6. **Re-verify on user confirmation** — Always re-runs the previously blocked checks before moving the file to `docs/tasks-done/`.

## Scope and boundaries

| Allowed | Not allowed |
| --- | --- |
| Implement one active task file from `docs/tasks/` | Bundle multiple tasks unprompted or touch `Out of Scope` work |
| Fix recoverable code/config bugs inside the active task | Mark `[x]` or move a task to `docs/tasks-done/` with failing or skipped checks |
| Ask the user to complete missing host tools, credentials, or manual steps | Bypass permissions, security checks, or environment boundaries |
| Re-verify and report warnings honestly before closing | Delete task files instead of moving them to `docs/tasks-done/` |

## Repository structure

```text
implement-task/
├── SKILL.md                                  # Skill manifest, execution flow, and 3 closing paths
├── references/
│   └── blocker-and-handoff-checklist.md      # Escalation format, problem triage, and closing rules
├── README.md                                 # English documentation (primary)
├── README.zh-ID.md                           # Indonesian documentation
├── CODE_OF_CONDUCT.md                        # Community standards
├── CONTRIBUTING.md                           # Contribution guidelines
├── SECURITY.md                               # Security policy and reporting guidance
└── LICENSE                                   # MIT license
```

## Validation checklist

- Every checked `[x]` item corresponds to implemented and verified work.
- Closed tasks exist in `docs/tasks-done/` with identical filenames and are no longer in `docs/tasks/`.
- Unresolved blockers, partial work, and manual prerequisites remain in `docs/tasks/` with clear escalation instructions.
- Warnings and remaining task counts are reported accurately.

## Support and contributing

[Report a bug or suggest an improvement](https://github.com/anggavb/implement-task/issues) · [Contributing guide](./CONTRIBUTING.md) · [Code of conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md)

## License

`implement-task` is [MIT licensed](./LICENSE).
