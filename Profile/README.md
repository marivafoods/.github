# MarivaFoods

Welcome to **MarivaFoods**!

This repository contains the source code and development workflow of the MarivaFoods project. This document outlines the Git conventions and collaboration guidelines that all team members should follow to maintain a clean, organized, and consistent codebase.

## Why Do Good Git Practices Matter?

Writing code is one thing, but keeping track of how that code evolves is another.

When working individually, you might get away with commit messages like `Updated some files` or `Fixed a few things`. However, when working in a team, these messages become confusing for anyone trying to understand the project's history.

Good Git practices help us:

- Understand what changed and why it changed.
- Track the project's development history.
- Identify and fix issues more easily.
- Revert specific changes when necessary.
- Maintain consistency across the team.
- Make collaboration and code reviews easier.

Our goal is to make every contribution understandable, traceable, and easy to maintain.

---

## 1. Git Workflow

Every team member should follow this workflow when contributing to MarivaFoods:

1. **Pick or Create an Issue:** Identify the task you are working on and assign it to yourself.
2. **Create a Branch:** Create a new branch from `dev` based on the task type.
3. **Implement Your Changes:** Work on your assigned task without modifying unrelated parts of the codebase.
4. **Commit Your Changes:** Use Conventional Commits to write clear and meaningful commit messages.
5. **Open a Pull Request:** Create a PR targeting `dev`, link the related issue, and request a review.
6. **Code Review:** At least one approval and passing checks are required before merging.
7. **Merge:** Once approved, merge the PR into `dev`.

The `dev` branch is merged into `main` when preparing a new release.

---

## 2. Branching Strategy

We follow a branch-based workflow to keep development organized and separate ongoing work from stable code.

| Branch | Purpose | Created From | Merges Into |
|---|---|---|---|
| `main` | Stable, production-ready code | - | - |
| `dev` | Integration branch for upcoming releases | `main` | `main` |
| `feature/*` | Developing new features | `dev` | `dev` |
| `fix/*` | Fixing bugs | `dev` | `dev` |
| `hotfix/*` | Urgent production fixes | `main` | `main` and `dev` |
| `release/*` | Preparing a release (optional) | `dev` | `main` and `dev` |

### Branch Naming Convention

Branch names should be:

- Lowercase.
- Short and descriptive.
- Words separated using hyphens (`-`).

Examples:

```bash
feature/user-authentication
feature/product-management
fix/order-validation
fix/invalid-user-input
hotfix/payment-processing
release/v1.0.0
```

---

## 3. Writing Meaningful Git Commit Messages

One of the most important habits in collaborative development is writing meaningful commit messages.

Think about opening your repository six months from now and running:

```bash
git log
```

Would you understand what changed just by reading your commit history?

Messages such as:

- `Updated files`
- `Fixed some bugs`
- `Tweaked a few things`
- `Final changes`

Don't provide enough information about the actual changes.

A good commit message should explain what was changed and, when necessary, why it was changed.

### Why Does It Matter?

- **Future Developers:** Help anyone understand the project's history without investigating every code change.
- **Debugging:** Make it easier to identify when and why a bug was introduced.
- **Reverting Changes:** Help identify the exact commit that needs to be undone.
- **Code Reviews:** Give reviewers a quick understanding of the purpose of each change.
- **Release Notes:** Make it easier to identify new features, fixes, and improvements.

### Basic Commit Structure

A simple commit can be created using:

```bash
git commit -m "Add user authentication"
```

For more detailed changes, you can include a title and a body:

```bash
git commit -m "Add user authentication" -m "Implement JWT-based authentication and
configure token validation for protected endpoints."
```

The first line summarizes the change, while the body provides additional context when needed.

---

## 4. Conventional Commits

To maintain consistency across MarivaFoods, we follow the **Conventional Commits** specification.

It provides a standardized format that makes commit history easier to read and understand.

### Commit Message Format

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit Types

| Type | Description | Example |
|---|---|---|
| `feat` | Introduces a new feature | `feat(auth): Add JWT authentication` |
| `fix` | Fixes a bug | `fix(cart): Handle empty cart items` |
| `refactor` | Restructures code without changing behavior | `refactor(users): Simplify user service` |
| `perf` | Improves application performance | `perf(products): Optimize product queries` |
| `docs` | Documentation changes | `docs: Update installation guide` |
| `style` | Formatting changes without affecting functionality | `style: Format controller files` |
| `test` | Adds or updates tests | `test(auth): Add login validation tests` |
| `build` | Changes build system or dependencies | `build: Update project dependencies` |
| `ci` | Changes CI/CD configuration | `ci: Add automated test workflow` |
| `chore` | General maintenance tasks | `chore: Update gitignore` |
| `ops` | Operational and infrastructure changes | `ops: Update deployment configuration` |
| `revert` | Reverts a previous commit | `revert: Remove product filtering` |

### Examples for MarivaFoods

```bash
feat(auth): Add user registration endpoint

feat(products): Implement product search functionality

fix(orders): Prevent duplicate order submissions

refactor(users): Extract validation logic into service

docs: Add API documentation

test(orders): Add order creation unit tests
```

Using a scope such as `auth`, `products`, `orders`, or `users` is optional, but recommended when it makes the commit clearer.

---

## 5. Rules for Writing Great Commit Messages

To keep our commit history clean and consistent, follow these guidelines:

1. **Keep the subject concise:** Aim for around 50 characters whenever possible.
2. **Capitalize the description:** Start the description with an uppercase letter.
3. **Avoid periods:** Do not end the subject line with a period.
4. **Use the imperative mood:** Describe what the commit does as a command.

   - Good: `feat: Add product filtering`
   - Bad: `feat: Added product filtering`

5. **Separate the body:** Leave a blank line between the subject and the body.
6. **Explain the why:** Use the body to describe the motivation behind complex changes, not just repeat the title.
7. **Wrap long body lines:** Aim for approximately 72 characters per line.
8. **Keep commits focused:** Avoid combining unrelated changes into a single commit.

---

## 6. Amending the Last Commit

Sometimes you may forget to include a file or make a mistake in your most recent commit message.

Git provides the `--amend` option to modify the latest commit.

```bash
git commit --amend
```

To change the commit message:

```bash
git commit --amend -m "feat(auth): Add refresh token support"
```

To include staged changes in the previous commit:

```bash
git add .
git commit --amend --no-edit
```

**Important:** Use `git commit --amend` to clean up your local commits before sharing them. Avoid amending commits that have already been pushed to a shared branch, as rewriting shared history can cause conflicts for other team members.

---

## 7. Pull Request Guidelines

Before merging your work into `dev`, make sure your Pull Request follows these guidelines:

- Use a clear and descriptive PR title.
- Explain what was implemented and why.
- Link the related GitHub Issue.
- Make sure your branch is up to date with `dev`.
- Ensure that the application builds successfully.
- Ensure all required checks pass.
- Request at least one team member to review your changes.
- Address review comments before merging.

Keep Pull Requests focused on a single task whenever possible.

---

## Final Note

Git commits are more than just a way to save changes. They are a record of the decisions, improvements, and evolution of a project.

A well-written commit message today can save another developer hours of investigation tomorrow.

At MarivaFoods, we believe that writing clean code is important, but maintaining a clean and understandable development history is equally important.

**Write meaningful commits. Keep branches organized. Build together.**
