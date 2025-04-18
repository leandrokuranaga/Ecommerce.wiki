# 📘 Contribution Guide – Pull Request and Commit Process

This document describes the process for **Pull Requests**, **branches**, **commits**, and **contribution standards** in the **ECommecer** project. It's essential to follow these guidelines to maintain code organization and quality.

---

## Index

1. [Overview](#overview)  
2. [Main Branches](#main-branches)  
3. [Branch Workflow](#branch-workflow)  
4. [Commit Convention](#commit-convention)  
5. [How to Open a Pull Request (PR)](#how-to-open-a-pull-request-pr)

---

## Overview

This page outlines the Pull Request process based on the `.github/PULL_REQUESTS_TEMPLATE.md` file and explains the GitFlow and commit conventions used in the project.

---

## Main Branches

### `main`
- The **most stable** branch of the project.
- **No direct commits**.
- Used only for **production deployments**.
- All changes must come through a **Pull Request**.

### `develop`
- Used for **ongoing development** and feature integration.
- Receives PRs from `feature/*`, `hotfix/*`, and `release/*` branches.

---

## Branch Workflow

### 🔧 `feature/*`
- Created from `develop`.
- Represents **specific features**.
- Example:  
  - Issue: "Create POST endpoint in USERS controller"  
  - Branch: `feature/add-users`
- Once done, open a PR to `develop`.

### 🚀 `release/*`
- Created from `develop` when the project is ready for a new version.
- Used for **final testing**, version adjustments, reviewing documentation and changelog.
- After review:
  - PR to `main` (official release with tag)
  - PR to `develop` (to sync changes)

### 🔥 `hotfix/*`
- Created from `main` when there's an urgent production fix.
- After fixing:
  - PR to `main` (to fix production)
  - PR to `develop` (to keep everything in sync)

---

### 🖼️ Simplified Git Flow Diagram:

```plaintext
feature/login
        |
        v
     develop
        |
        v
  release/1.0.0 ----> main  (merge + tag v1.0.0)
        |
        v
     develop  (merge back to maintain history)

hotfix/1.0.1 ----> main (tag v1.0.1)
        |
        v
     develop
```

# Gitflow

## 🔧 Feature

- Create a branch from `develop`.
- Make necessary changes.
- Open a Pull Request (PR) to `develop`.

![Gitflow Feature](https://github.com/user-attachments/assets/85e58751-db02-4935-99a2-81defc57570d)

---

## 🚀 Release

- Create a `release/x.y.z` branch from `develop`.
- Test and stabilize changes.
- Open two PRs:
  - One to `main`
  - One to `develop` (to sync branches)

📌 Example: `release/1.0.0`

![Gitflow Release](https://github.com/user-attachments/assets/e44cf226-252e-4ec2-a207-1b9ad82fd563)

---

## 🛠️ Hotfix

- Create a `hotfix/x.y.z` branch from `main`.
- Fix the issue.
- Open two PRs:
  - One to `main`
  - One to `develop` (to reflect the fix in development)

📌 Example: `hotfix/1.0.1`

![Gitflow Hotfix](https://github.com/user-attachments/assets/f36c4423-51a5-4d25-b2cc-8660b1cd71b3)

---

## Commit Convention

### Structure:
```
type(scope): short message
```

### Meaning:
- `type`: what is being done (e.g., new feature, bug fix, refactor...)
- `scope` (optional): where the change is made (e.g., user, api, login...)
- `message`: summary of the change

### Commit Types:

| Type       | Description                                 |
|------------|---------------------------------------------|
| `feat`     | New feature                                 |
| `fix`      | Bug fix                                     |
| `docs`     | Documentation changes                       |
| `style`    | Formatting, spacing, semicolons             |
| `refactor` | Refactoring without behavior changes        |
| `test`     | Adding/editing tests                        |
| `chore`    | Maintenance tasks like .gitignore           |
| `build`    | Build tools or dependency changes           |
| `ci`       | CI pipeline/configuration changes           |
| `revert`   | Reverting a previous commit                 |

![image](https://github.com/user-attachments/assets/aeeb6b7a-1b05-4a9e-85b1-734d8da884e8)

### Real Examples:
```bash
feat(login): add Google authentication
fix(api): fix null reference in registration
docs: update README documentation
style(user): remove unnecessary spacing
refactor(order): separate payment logic
test(auth): add JWT token test
chore: update .gitignore
build: update .NET SDK version
ci: add test pipeline in GitHub Actions
```

---

## How to Open a Pull Request (PR)

1. Pick an open Issue and assign it to yourself.
2. If the Issue has no label, add one matching the activity.

![image](https://github.com/user-attachments/assets/fb7f0841-0044-4e24-8eaa-6406e1e43e96)

3. Create a branch from `dev`:
```bash
git checkout -b feature/add-user-controller dev
```

4. Implement your changes and use the commit pattern:
```bash
feat(user): add user controller
```

5. Open the Pull Request:

![image](https://github.com/user-attachments/assets/de9bbf9a-5439-4270-ba54-b592ad6e1320)

📝 **Note:**  
- Follow the template to simplify PR review.  
- Add **Copilot as a reviewer** to get best practice feedback.

![image](https://github.com/user-attachments/assets/532cc6a1-c636-4d7e-9ae8-3d1e30f6fcd4)

6. If there are requested changes:
   - Make the adjustments
   - Test and push again
   - Ask for re-review

7. After approval and all issues resolved:
   - Do **Squash and Merge** into the `dev` branch

---

> Any questions, talk to @leandrokuranaga or refer to this guide. ✉️