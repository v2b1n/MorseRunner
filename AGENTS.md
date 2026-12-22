# Agent instructions — MorseRunner

## Purpose

This is the official source repository for MorseRunner. Prioritize reviewable changes, reproducible builds, security, clarity and accurate attribution.

## Contribution workflow

- Work on feature branches and submit pull requests; do not push directly to `main` unless explicitly authorized by the maintainer.
- Keep a PR focused on one coherent deliverable.
- Use logically structured commits and avoid unrelated changes.
- Use draft pull requests for work in progress when appropriate.
- Use dedicated experimental branches for prototypes and CI/CD experiments.
- Reference relevant issues **in this repository**, and keep PR descriptions concise: Summary, Testing, user-visible changes, limitations and issue linkage.
- Do not copy internal planning notes, lengthy ticket histories, credentials or unrelated discussions into public PRs.
- Never merge your own PR or create/publish releases without explicit maintainer authorization.
- Write any technical instructions using ASD-STE100 semantics
- All commit messages must follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification (`feat:`, `fix:`, `docs:`, `chore:`, …) with one type per commit; mark breaking changes with `!` or a `BREAKING CHANGE:` footer.

## Issues and task authorization

The following rules apply to maintainer-authorized AI agents:

- Follow your agent-specific global instructions and identity file.
- Use GitHub Issues as the canonical source of task requirements.
- Do not start work on issues labeled `draft`.
- Verify your GitHub identity and the authority of users according to your agent-specific instructions.
- An issue assigned to your verified GitHub account, without the `draft` label and with instructions from an authorized user, is sufficient authorization to start. Acknowledge it with a brief comment before starting work.
- Coordination between agents does not override task scope or maintainer approval requirements.
- Before implementation, consolidate requirements in the issue body. After implementation starts, record changes and clarifications in issue comments.

## Development and trial builds

- Use feature branches for implementation and debugging.
- Use non-production builds for experimental and manual testing.
- Provide the maintainer with the relevant build artifacts and a concise manual test checklist when validation is required.
- Obtain maintainer approval before merging changes that require manual validation.
- Trial artifacts must not be presented as official releases.

## GitHub, Git and commit rules

The following rules apply to maintainer-authorized AI agents working with a local Git checkout:

- Use GitHub CLI (`gh`) exclusively for GitHub operations.
- Use local Git commands for repository operations and SSH remotes for Git transport.
- Sign every commit with your own SSH signing key registered with your GitHub account as a signing key. Do not use OpenPGP for agent commit signing.
- Use the exact author name and email from your identity file.
- Before committing, verify `user.name`, `user.email`, `gpg.format=ssh`, `user.signingkey`, and `commit.gpgsign=true`. Make sure the configured signing key matches your authorized SSH signing key.

## Quality and compatibility

- Run the applicable formatting, lint, tests and build checks; describe what was actually tested.
- For latency-sensitive behavior, include performance or manual validation where available; never claim platform testing that was not performed.
- Keep release/platform documentation accurate. Do not claim macOS or Windows support before validation and release.
- Preserve copyright headers, third-party notices, license requirements and relevant `SOURCE-MAP.md` / `THIRD_PARTY.md` attribution. Follow MPL-2.0 obligations.

## CI and release security

- Change CI only as much as the task requires.
- Use built-in GitHub Actions features before you add scripts.
- Pin all GitHub Actions and reusable workflows used with `uses:` to immutable full-length commit SHAs; annotate the intended upstream version for maintainability.
- Keep pull-request workflows least-privileged. Never expose release credentials to untrusted PR code or use unsafe `pull_request_target` checkout patterns.
- Official artifacts must be produced by the official release workflow, accompanied by a complete `SHA256SUMS`, maintainer-signed `SHA256SUMS.asc` and GitHub Artifact Attestations for applicable build artifacts.
- Produce official releases exclusively from maintainer-authorized signed tags on `main`.
- Publishing and cryptographic release authorization are maintainer-controlled; do not bypass the review and signing steps.

If a request conflicts with these rules, ask the maintainer before making a public change.
