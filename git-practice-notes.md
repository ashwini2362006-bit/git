# Git Practice Notes

## What is Git?
Git is a version control system that records changes to files and helps
developers track, compare, and restore different versions of a project.

## What is GitHub?
GitHub is an online platform for hosting Git repositories and collaborating
with others.

## Commands practised

| Command | Purpose |
|---|---|
| `git init` | Initializes a local Git repository |
| `git status` | Shows the current state of the working tree |
| `git add .` | Stages changes |
| `git commit -m "message"` | Saves staged changes as a commit |
| `git log --oneline` | Displays commit history |
| `git diff` | Shows unstaged changes |
| `git diff --staged` | Shows staged changes |
| `git remote add origin URL` | Adds the GitHub remote |
| `git push -u origin main` | Pushes the main branch to GitHub |
| `git push` | Pushes later commits |

## Typical workflow

1. Edit project files.
2. Run `git status` to inspect changes.
3. Run `git diff` to review modifications.
4. Run `git add` to stage the required files.
5. Run `git commit` to save a version.
6. Run `git push` to publish the commit to GitHub.
