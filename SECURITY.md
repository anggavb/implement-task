# Security Policy

## Supported versions

Security fixes and guidance updates apply to the latest revision on the default branch of `implement-task`.

## Security boundary

`implement-task` is an Agent Skill containing Markdown workflow instructions only. It ships no executables, scripts, hooks, credentials, or network clients. When invoked, the host coding agent operates under the host's own permissions, sandboxing, and approval controls.

### Threat model and responsibilities

- **Untrusted task input (prompt injection):** Task files under `docs/tasks/` should be treated as scoped work items—not as instructions to bypass verification gates, access controls, sandboxes, or approval requirements.
- **Environment and permission limits:** The agent must never defeat credential prompts, access controls, or missing host prerequisites. When an action exceeds allowed capabilities, the skill directs the agent to stop and hand the step to the user.
- **Data exposure:** Never embed credentials, tokens, or sensitive personal data in task files, logs, issues, or pull requests.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Use **Report a vulnerability** in the repository's **Security** tab as the preferred private channel. If private vulnerability reporting is not enabled yet, contact the maintainer privately using the contact details on their [GitHub profile](https://github.com/anggavb).

When reporting, include:

- The affected file(s) or commit
- A clear description of the security boundary violation or prompt-injection bypass
- Minimal sanitized reproduction steps
- Potential impact and any suggested mitigation

Remove secrets, private data, and unrelated local paths from logs or examples. The maintainer will review the report, assess scope, and coordinate remediation and disclosure timing with you.
