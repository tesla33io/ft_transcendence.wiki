This document outlines the workflow conventions for this project. All team members should follow these rules to ensure consistency and maintainability.

---

## Branching Convention

* Branch names must follow the format:

  ```
  alias_feature-name
  ```

  * **alias** --> short identifier of the team member responsible.
  * **feature-name** --> short, [kebab-case](https://developer.mozilla.org/en-US/docs/Glossary/Kebab_case) description of the feature.

**Example:**

```
artem_auth-api
```

---

## Pull Requests (PRs) into `main`

* All new work must go through a PR before merging into `main`.
* **Merge strategies:**

  * **Merge** --> when commits are clean and history should remain intact.
  * **Squash** --> when feature branch has multiple WIP commits; use this for most cases.
  * **Rebase** --> when aligning branch with `main` before PR (do not use on already shared branches).

---

## Commit Convention

We follow a simplified version of [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Each commit message should be structured as:

```
<type>(scope?): <description>
```

**Types:**

* `feat` --> new feature
* `fix` --> bug fix
* `docs` --> documentation changes
* `style` --> code style changes (no logic impact)
* `refactor` --> code refactoring (no new feature/bug fix)
* `test` --> adding or updating tests
* `chore` --> maintenance tasks

**Examples:**

```
feat(auth): add JWT token validation
fix(api): correct null pointer in user controller
```

When merging into `main`, squash commits into one meaningful message if the branch contains multiple small commits.

---

## GitHub Projects Usage

* We use **GitHub Projects** to track features, bugs, and progress.
* Every task/feature should have a linked issue assigned to the responsible team member.
* Project board columns:

  * **To Do** --> tasks not yet started
  * **In Progress** --> tasks actively being worked on
  * **Review** --> PR open, awaiting review
  * **Done** --> merged into `main`

This ensures visibility of who is working on what and the current state of the project.

