# Contributing to XPlus Technologies projects

Thanks for considering a contribution. This document covers how to file issues, propose changes and get pull requests merged.

## Before you start

- **Read the project's own README.** Each repository under [Xplus-Technologies-LLC](https://github.com/Xplus-Technologies-LLC) may have additional contribution requirements specific to its stack and license.
- **Check existing issues.** Your problem or idea may already be tracked.
- **For substantial changes, open an issue first.** A small comment thread saves both of us a 4-day code review.

## Reporting bugs

A good bug report has:

- A clear, specific title
- The version or commit you observed the issue on
- Reproduction steps — minimal, complete, runnable
- What you expected to happen and what actually happened
- Environment details (OS, runtime version, browser if relevant)
- Logs or screenshots when they help

Use the bug report template in the repository if one exists.

## Suggesting features

Open an issue describing:

- The use case — what problem does this solve, for whom
- Why existing functionality is not enough
- A rough sketch of the interface or behavior you have in mind
- Any tradeoffs or alternatives you have considered

Not every suggestion will be accepted. Projects have scope. We will explain our reasoning if we decline, and we welcome forks.

## Pull requests

1. **Fork the repository.**
2. **Create a topic branch** from the default branch: `feat/short-description` or `fix/short-description`.
3. **Make focused commits.** One logical change per commit. Sensible commit messages.
4. **Add or update tests.** If the project has a test suite and your change affects behavior, tests are expected.
5. **Run the project's lint and test commands** before pushing.
6. **Open the PR** with a clear description: what, why, how to verify.
7. **Be patient.** We review on weekdays. Severe issues are prioritized.

We use squash-merge by default for clean history.

## Commit message style

We do not require a strict format, but we appreciate:

- Imperative mood: "add", "fix", "remove" — not "added", "fixes"
- A short subject line (≤ 70 characters)
- A blank line, then a body if the change deserves explanation
- References to issues with `#123`

Conventional Commits (`feat:`, `fix:`, `docs:`) are welcome but not mandatory.

## Code style

- **Format with the project's tool** (Prettier, Black, gofmt, rustfmt, etc.) before committing
- **Lint clean.** Linters exist for a reason
- **Avoid sweeping reformats** in feature PRs — they make review harder. Open a separate PR for cleanup
- **Comments explain why, not what.** Well-named code documents itself

## Security

If you discover a vulnerability, **do not open a public issue or PR**. See [SECURITY.md](SECURITY.md).

## Licensing

By contributing, you agree that your contributions will be licensed under the project's existing license (typically MIT or Apache 2.0 — check each repository).

You retain copyright on your contributions, but you grant us and other users the right to use them under the project's license.

## Communication

- **Issues and PRs** for project-specific topics
- **Email contact@xplustechnologies.com** for partnership, hiring, or business questions
- **Email security@xplustechnologies.com** for vulnerability reports

We are bilingual EN/ES. Open issues in either language. Replies are usually in the language you wrote in.

## Recognition

Contributors are credited in:

- Project release notes
- A CONTRIBUTORS.md file in each repository
- The hall of fame in [SECURITY.md](SECURITY.md) for valid security reports

Thanks for helping make these projects better.
