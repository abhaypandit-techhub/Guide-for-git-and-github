# Git and GitHub Setup Guide

A practical, beginner-friendly learning repository for setting up Git, connecting it with GitHub and Visual Studio Code, and managing a complete version-control workflow.

**Repository:** [Guide-for-git-and-github](https://github.com/abhaypandit-techhub/Guide-for-git-and-github)

## Project Overview

This repository provides step-by-step notes for learners who want to understand Git and GitHub from installation to publishing a project. It combines terminal commands with Visual Studio Code workflows, making it suitable for individual study, classroom support, or an introductory developer onboarding resource.

## Learning Outcomes

After working through this guide, readers will be able to:

- Install and configure Git on Windows, macOS, or Linux.
- Connect a GitHub account with Visual Studio Code.
- Configure a Git identity and verify the configuration.
- Initialize or clone a repository.
- Connect a local repository to a GitHub remote.
- Stage, commit, pull, and push project changes.
- Inspect repository status and navigate Git branches.
- Use Git through both the terminal and VS Code's graphical interface.

## Repository Structure

| File | Purpose |
|---|---|
| `Git-GitHub/01-Git_installation&setup.txt` | Git installation and initial setup |
| `Git-GitHub/02-Terminal_setup_for_Git.txt` | GitHub/VS Code connection and identity configuration |
| `Git-GitHub/03-repoInitia&addRemote.txt` | Repository initialization, cloning, and remote setup |
| `Git-GitHub/04-Code_push_in_github.txt` | Staging, committing, and pushing code |
| `Git-GitHub/git-Commands.txt` | Frequently used Git command reference |
| `Git-GitHub/Full_guide_git&github.txt` | Combined end-to-end guide |
| `.gitignore` | Files and folders excluded from version control |
| `LICENSE` | MIT License |

## Prerequisites

- A GitHub account
- Git installed on the system
- Visual Studio Code
- Basic familiarity with a terminal

## Getting Started

### 1. Configure Git

Set the name and email address that will be associated with commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

Use the email address associated with your GitHub account for a consistent contribution history.

### 2. Clone This Repository

```bash
git clone https://github.com/abhaypandit-techhub/Guide-for-git-and-github.git
cd Guide-for-git-and-github
```

Alternatively, open the repository in VS Code using **File > Open Folder**.

### 3. Initialize a New Local Repository

```bash
git init
git remote add origin <repository-url>
git remote -v
```

Use `origin` as the standard remote name when working with a single primary repository.

When cloning or publishing a repository from VS Code, GitHub automatically creates or configures the `origin` remote.

## Standard Terminal Workflow

```bash
# Inspect the working tree
git status

# Review changes
git diff

# Stage specific or all changes
git add filename
git add .

# Create a local commit
git commit -m "Describe the change"

# Connect and push a branch for the first time
git push -u origin main

# Push subsequent changes
git push
```

Before pushing, pull the latest changes when collaborating on an existing branch:

```bash
git pull
```

## Working with Visual Studio Code

The repository also documents the VS Code workflow:

1. Open the repository folder.
2. Sign in to GitHub through VS Code.
3. Open the **Source Control** view.
4. Stage the required files.
5. Enter a descriptive commit message.
6. Select **Commit**, then **Sync Changes** to pull and push updates.

VS Code can initialize a local repository and publish it to GitHub using **Publish on GitHub**.

## Git Command Reference

| Command | Purpose |
|---|---|
| `git status` | Display changed, staged, and untracked files |
| `git diff` | Show unstaged changes |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all current changes |
| `git restore --staged .` | Unstage all files |
| `git restore <file>` | Discard unstaged changes in a file |
| `git commit -m "message"` | Save staged changes locally |
| `git log --oneline` | View commit history in compact form |
| `git branch` | List branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git switch <branch>` | Switch to an existing branch |
| `git branch -d <branch>` | Delete a branch |
| `git remote -v` | List configured remotes |
| `git clone <url>` | Copy a remote repository locally |

## Recommended Practices

- Check `git status` before staging or committing.
- Write concise commit messages that describe the change.
- Commit small, related changes rather than unrelated updates.
- Pull before starting work on shared branches.
- Use branch names that describe the purpose of the work.
- Never commit credentials, access tokens, or private configuration values.
- Use SSH or GitHub authentication through a credential manager where appropriate.

## Troubleshooting

### Remote is missing

```bash
git remote -v
git remote add origin <repository-url>
```

### Remote has the wrong URL

```bash
git remote set-url origin <correct-repository-url>
```

### Last commit needs to be removed from history

```bash
git reset HEAD~1
```

Use this command carefully. If changes have already been pushed and shared, coordinate with collaborators before rewriting history.

## Contributing

Contributions are welcome. Suggested improvements include clearer examples, additional Git workflows, corrected command usage, and beginner-focused explanations.

1. Fork the repository.
2. Create a feature branch.
3. Make focused documentation changes.
4. Commit and push the changes.
5. Open a pull request with a clear description.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Abhay Pandit**

GitHub: [@abhaypandit-techhub](https://github.com/abhaypandit-techhub)
