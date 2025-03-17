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
