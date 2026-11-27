# Contributing

Thank you for your interest in contributing. This guide applies to every
repository of this account that does not ship its own `CONTRIBUTING.md`.

## Workflow

1. Fork the repository.
2. Create a branch from the default branch.
3. Keep the pull request focused on one concern.
4. Make sure the tests pass and the formatting and lint checks are clean.
5. Open a pull request that describes the change and why it is needed, and
   link the related issue (for example `Closes #123`).

For larger or design changes, open an issue first so the approach can be
discussed before you write the code.

## Dependencies

Pull requests must not add dependencies (crates, packages, libraries, actions)
that are owned, maintained or published by the pull request's author. If you
need functionality from a library you maintain, implement the needed logic
directly in this repository instead. PRs that add such a dependency will be
asked to remove it before review continues.

Any new third party dependency must be justified in the PR description (why
it is needed, license, maintenance status).
