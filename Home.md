Repo processes and protocols

A detailed guide on how to manage branches, commits, changes, updates, pull requests, and other processes when multiple projects share the same repository.

## Table of Contents
1. Repository Organization
1. Branching Strategy
1. Commit Guidelines
1. Pull Request Process
1. Project Isolation
1. Versioning and Tagging
1. Issue Tracking


## Branch Strategy

* **Main branch**: Keep `main` (or master) as your stable production code
* **Development branch**: Use `develop` as the integration branch for all projects
* **Project branches**: Create a branch for each project (e.g., `project-A, project-B, project-C`)
* **Feature branches**: Branch off from project branches for specific features (e.g., `project-A/feature-1`)
* **IDS_upstream**: IDS RAM clone - no commits, fetch upstream updates, merge into main.

**RULE:** Never commit directly to `main.`  // 🟢 _**[Reviewer Name]: "This section could use more examples."**_

**Contributors:** Commit to their own dev or feature branches. 

Always Pull -> Commit -> Push -> Pull request -> Repeat

##  Commit Guidelines

For commit messages, follow this format:

`[type] Short description (Issue # if applicable)`

### Types:
* `feat`: New feature
* `fix`: Bug fix
* `docs`: Documentation update
* `refactor`: Code restructuring
* `test`: Adding/modifying tests
* `chore`: Maintenance tasks

`git commit -m "feat: add user registration functionality (#42)"`


## 4. Pull Requests

* Before pushing new work, always pull the latest changes. For instance, `git pull origin dev-project-B`
* Add reviewers for code review.
* Merge only after approval.

##  Updates and syncing

If your branch is outdated, rebase:

`git rebase dev`

## 6. Pushing Changes

Push commits regularly to the remote branch:

`git push origin <branch-name>`


## Reverting to a previous version
In the commit log, click on the "<>" button next to any commit to view the repository at that point.
![image](https://github.com/user-attachments/assets/0ec92335-174e-4de6-ad08-12880f85467c)



## Issue tracking template:
Use GitHub Issues to track bugs, features, and tasks.
* Title: Clear title of the issue.
* Description: Include a clear description of the issue
* Labels: Use labels like bug, enhancement, documentation, etc.
* Assignees: Assign to relevant team members.

Example Issue Titles:
* ``[Project A] Add user registration feature``
* ``[Project B] Fix infinite loading issue``
* ``[Project C] Update documentation for API endpoints``


