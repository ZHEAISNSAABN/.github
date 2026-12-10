# Contributing to ZhEaIsNsAaBn

ZhEaIsNsAaBn is a small .NET product house run by one maintainer,
[Hassan Mohamed Ragai](https://github.com/HASSANRAGAI). Contributions are
welcome; reviews are best-effort and may take a few days.

## How work flows here

- Every change goes in as a **feature branch with a pull request**.
  No direct pushes to a release branch.
- Branches promote **Dev → UAT → Prod**. Open your pull request against
  `Dev` unless the repository says otherwise.
- Keep pull requests small and focused: one change, one reason.

## Before you open a pull request

- Build and test locally; CI must be green (build, tests, quality gates).
- Match the style already in the repository. The house rules that matter
  most: honest numbers only (a design capacity is not a shipped result),
  measure instead of guessing, and never silently swallow an error on a
  live path — drop it, count it, log it, notify.
- Add or update tests for behavior you change.
- Update the README or docs when behavior or public API changes.

## Reporting bugs and requesting features

Use the issue templates. A good bug report names the version, the
environment, what you expected, what happened, and the smallest
reproduction you can manage.

## Security issues

Do not open a public issue for a vulnerability. See
[SECURITY.md](SECURITY.md).

## Licensing

By contributing, you agree that your contribution is licensed under the
license of the repository you contribute to.
