# Contributing to StarLegends Contracts

Thank you for contributing to the `starlegends-contracts` repository. This guide explains how to create branches, keep code formatted, lint Solidity files, and collaborate effectively.

## Table of Contents

- [Getting Started](#getting-started)
- [Branching Workflow](#branching-workflow)
- [Development Workflow](#development-workflow)
- [Linting and Formatting](#linting-and-formatting)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [What to Include in a Contribution](#what-to-include-in-a-contribution)
- [Code Review Expectations](#code-review-expectations)
- [Common Scripts](#common-scripts)

## Getting Started

1. Fork the repository if you do not have write access.
2. Clone the repository locally:

```bash
git clone https://github.com/immortallegends/contracts.git
cd contracts
```

3. Install dependencies:

```bash
pnpm install
```

4. Keep your local `main` branch up to date with the upstream repository:

```bash
git checkout main
git pull origin main
```

## Branching Workflow

Create a new branch for every change. Do not work directly on `main`.

- Use descriptive branch names.
- Keep branch names short but meaningful.
- Prefer branch prefixes to describe the type of change.
- Branch names are enforced by `validate-branch-name`.

Allowed branch forms:

- `main`
- `develop`
- `feature/<topic>`
- `fix/<topic>`
- `chore/<topic>`
- `docs/<topic>`
- `refactor/<topic>`
- `hotfix/<topic>`

Example branch names:

- `feature/planet-nft-upgrade`
- `fix/player-registration-validation`
- `chore/add-solhint-config`

If the change is associated with an issue or ticket, append the issue number if available:

- `feature/1234/add-marketplace-listing`

### Branch Creation Example

```bash
git checkout main
git pull origin main
git checkout -b feature/<short-description>
```

## Development Workflow

1. Start from `main` and create a branch.
2. Make incremental changes and commit logically.
3. Keep commits focused and small when possible.
4. Run formatting and lint checks before pushing.
5. Push your branch to the remote repository:

```bash
git push -u origin <your-branch-name>
```

## Linting and Formatting

Keeping the repository formatted and linted is required before committing or opening a pull request.

### Prettier Formatting

This repository uses Prettier for repository files.

Run:

```bash
pnpm run format
```

This command writes formatting fixes to supported files across the repository.

If you add new files, run the same command to format them as well.

### Solidity Linting

This repository includes a Solidity linter configuration using Solhint.

Run the full lint workflow before committing:

```bash
pnpm run lint
```

This performs a Prettier formatting check across the repository and runs Solhint on Solidity files. If you only want to run the Solidity linter, use:

```bash
pnpm run lint:solidity
```

If you add or modify `.sol` files, make sure they pass the linter.

### Manual Check Before Commit

Before committing, run formatting and linting checks:

```bash
pnpm run format
pnpm run lint
```

If you have added or updated any tests, run them as well.

### Push Validation

A Husky pre-push hook is enabled and will run:

- `pnpm run lint:solidity`

This ensures Solidity files are validated before a push.

## Commit Guidelines

Write clear, concise commit messages. Use the imperative mood and include what changed.

Example commit message format:

```text
feat: add planet NFT upgrade route
```

Common prefixes:

- `feat:` — new feature
- `fix:` — bug fix
- `chore:` — repository maintenance
- `docs:` — documentation only changes
- `refactor:` — internal code restructure
- `test:` — adding or updating tests

## Pull Request Process

1. Push your feature branch to the remote repository.
2. Open a pull request against `main`.
3. Use a descriptive title and provide a clear summary.
4. Include the purpose of the change and any implementation notes.
5. Reference any related issues or tasks.
6. Add screenshots or examples if relevant.
7. Confirm that formatting and linting have been run.

## What to Include in a Contribution

- A clear description of the change.
- The problem being solved.
- Any schema, config, or contract changes.
- Updated docs if new behavior or new files were added.
- Added or updated tests if applicable.
- Instructions to reproduce the change if manual steps are needed.

## Code Review Expectations

When submitting a pull request:

- Keep the scope narrow and focused.
- Avoid unrelated changes in the same branch.
- Ensure contracts and docs stay aligned.
- Address review comments with follow-up commits.

### After Review

- Rebase or merge `main` if there are conflicts.
- Push the updated branch.
- Do not delete your branch until the PR is merged.

## Common Scripts

| Script                  | Command                  | Purpose                                               |
| ----------------------- | ------------------------ | ----------------------------------------------------- |
| Format files            | `pnpm run format`        | Format repository Markdown/config files with Prettier |
| Fix (format + solidity) | `pnpm run fix`           | Run Prettier and `solhint --fix` to auto-fix files    |
| Solidity lint           | `pnpm run lint:solidity` | Run Solhint over Solidity files                       |

## Notes

- This repository may add additional scripts over time. If you add new developer tooling, update this file.
- If you are unsure how to contribute, ask a maintainer before creating a large change.
- Contributions are welcome from everyone who follows this guide.
