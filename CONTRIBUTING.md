# Contributing to NectarOps Projects

Thank you for helping improve NectarOps.

## Before you start

Read the affected repository's README, contribution guide, roadmap, and local
development instructions. Repository-specific guidance takes precedence over
this organization-wide default.

Search existing issues and pull requests before opening a new one. Discuss large
product, architecture, dependency, or compatibility changes in an issue before
investing in an implementation. Report vulnerabilities privately according to
the security policy; never publish security details in an issue.

## Making a change

- Keep each change focused on one problem.
- Add or update tests for behavior that changes.
- Update documentation, examples, API contracts, and changelogs when applicable.
- Include screenshots or recordings for visible interface changes.
- Run the repository's documented formatting, linting, build, and test commands.
- Do not commit credentials, tokens, private infrastructure data, local databases,
  production logs, or generated artifacts unless the project explicitly tracks
  them.

## Commits and pull requests

Use concise, imperative commit messages. Where a repository does not specify a
different convention, use Conventional Commits, for example:

```text
feat(web): add deployment progress view
fix(installer): preserve existing swarm membership
docs: clarify the upgrade procedure
```

A pull request should explain the motivation, user-visible behavior, important
design decisions, verification performed, and related issues. Draft pull
requests are welcome for work in progress; mark the pull request ready when it
is complete enough to review.

By contributing, you agree that your contribution is licensed under the same
terms as the repository receiving it.
