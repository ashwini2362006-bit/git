# Git and GitHub Practice Project

This beginner-friendly project demonstrates the basic Git and GitHub workflow:
installation, local repository creation, staging, commits, history, differences,
remote connection, pushing, and updating files.

## Project contents

- `index.html` — a small sample webpage.
- `style.css` — styling for the webpage.
- `git-practice-notes.md` — commands and explanations used in this assignment.
- `.gitignore` — common files Git should ignore.

## 1. Install and configure Git

Install Git from https://git-scm.com/downloads.

Open Git Bash or the VS Code terminal and configure your identity
(use the name and email associated with your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global --list
```

## 2. Create a local repository

Extract this folder, open a terminal inside `Git_GitHub_Practice`, and run:

```bash
git init
git status
```

## 3. Stage and commit the first version

```bash
git add .
git status
git diff --staged
git commit -m "Add initial Git and GitHub practice project"
git log --oneline
```

## 4. Create a GitHub repository

1. Sign in at https://github.com/.
2. Select **New repository**.
3. Enter the repository name `git-github-practice`.
4. Select **Public**.
5. Do not add a README, `.gitignore`, or license on GitHub because this
   project already contains its own README.
6. Create the repository.

## 5. Connect the local repository and push

Replace `YOUR-USERNAME` with your actual GitHub username:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/git-github-practice.git
git remote -v
git push -u origin main
```

GitHub may ask you to authenticate in your browser. Follow its prompts.
Do not share your password or access token with anyone.

## 6. Make a change and push an update

Open `index.html` and change the text, then run:

```bash
git status
git diff
git add index.html
git diff --staged
git commit -m "Update project webpage"
git log --oneline
git push
```

Refresh your GitHub repository page. You should see the updated file and
both commits in the commit history.

## 7. Submission

Submit your public repository URL in this format:

`https://github.com/YOUR-USERNAME/git-github-practice`

Before submitting, check that:
- The repository visibility is **Public**.
- The project files are visible.
- The **Commits** page shows your commit history.
- Your latest changes have been pushed.

## Important

This is a ready-to-use practice project, not a repository already published
under your GitHub account. You must create the GitHub repository and run the
commands above while signed in to your own account so the final link belongs
to you and your work is recorded in your GitHub history.
