# Branch Naming Conventions

Clear branch names help everyone understand work in progress.

## Feature Branches

`feature/<short-description>`

Example: `feature/user-authentication`

## Bugfix Branches

`bugfix/<issue-number>-<short-description>`

Example: `bugfix/142-login-crash`

## Chores / Maintenance

`chore/<short-description>`

Example: `chore/update-dependencies`

## Documentation Branches

`docs/<short-description>`

Example: `docs/update-readme`

- Used for updating documentation, adding guides, or fixing typos.
- Helps distinguish documentation work from code changes.

## Miscellaneous / Experiments

`exp/<short-description>` or `test/<short-description>`

Example: `exp/new-login-ui` or `test/algorithm-speedup`

- Used for experiments, prototypes, or temporary branches.
- Should not be merged into main unless fully validated.

## Guidelines
- Use lowercase letters and hyphens.
- Keep branch names concise but descriptive.
- Each branch should **represent a single task or feature**.
- Delete branches after merge to keep the repo clean.
