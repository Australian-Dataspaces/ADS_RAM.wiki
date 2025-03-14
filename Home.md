Welcome to the ADS_RAM wiki!

Repo protocols

## ADS_RAM

### Branches
1. Main
    1. Releases - no commits, merge from branches.
    2. main branch - Production-ready code, stable and tested

1. Dev
   1. Active ADS RAM development - commit developments, merge releases back into main.
   2. Features being prepared for the next release

1. IDS_upstream 
   1. IDS RAM clone - no commits, fetch upstream updates, merge into main.

1. Project branches
   1. Create from main, commit developments, merge releases back into main.

##  Commit Guidelines

Use meaningful commit messages following this format:

`[type] Short description (Issue # if applicable)`

* [type] Short description (Issue # if applicable)Types:
* feat: New feature
* fix: Bug fix
* docs: Documentation update
* refactor: Code restructuring
* test: Adding/modifying tests
* chore: Maintenance tasks

`git commit -m "feat: Add authentication module (#42)"`