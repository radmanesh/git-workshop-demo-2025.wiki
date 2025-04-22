# Git Workshop Wiki

Welcome to the Git Workshop Wiki! This centralized resource contains all the materials, guides, and references for mastering Git version control.

## About This Workshop

This Git Introduction Workshop covers essential version control concepts and practices using Git. Whether you're new to version control or looking to strengthen your skills, you'll find comprehensive resources to help you collaborate effectively on software projects.

## Quick Navigation

- [Installation Guide](#installation-guide)
- [Basic Commands](#basic-commands)
- [Branching Workflow](#branching-workflow)
- [Working with Remotes](#working-with-remotes)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Additional Resources](#additional-resources)

## Installation Guide

### Setting Up Git

```bash
# Check if Git is installed
git --version

# Configure your identity
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# Set default branch name
git config --global init.defaultBranch main
```

### Creating Your First Repository

```bash
# Initialize a new repository
git init

# OR clone an existing repository
git clone <repository-url>
```

## Basic Commands

| Command | Description |
|---------|-------------|
| `git status` | Check the status of your working directory |
| `git add <file>` | Stage changes for commit |
| `git commit -m "message"` | Create a snapshot with a descriptive message |
| `git log --oneline` | View commit history |
| `git diff` | Show unstaged changes |

See the 2-Page Cheat Sheet for a complete command reference.

## Branching Workflow

Branches allow you to work on features or fixes without affecting the main codebase.

```bash
# Create and switch to a new branch
git switch -c feature-name

# Make changes, add, and commit
git add .
git commit -m "Implement new feature"

# Switch back to main branch
git switch main

# Merge your changes
git merge feature-name
```

## Working with Remotes

Collaborate with others by pushing to and pulling from remote repositories.

```bash
# Add a remote repository
git remote add origin <repository-url>

# Push your changes
git push -u origin main

# Get latest changes
git pull origin main
```

## Troubleshooting

### Common Issues

- **Merge Conflicts**: Occur when Git can't automatically merge changes
- **Detached HEAD**: Happens when you check out a commit directly
- **Accidental Commits**: Use `git revert` to safely undo commits

See our Troubleshooting Guide for detailed solutions.

## Best Practices

- Commit early and often with clear messages
- Use branches for features and bug fixes
- Write meaningful commit messages: `type: brief description`
- Keep the main branch stable and deployable
- Pull before pushing when working with others

## Additional Resources

- Workshop Materials
- [Git Cheat Sheet](https://github.com/radmanesh/git-workshop-demo-2025/blob/main/CheatSheet.md)
- [Pro Git Book](https://git-scm.com/book)
- [GitHub Skills](https://skills.github.com/quickstart)

## Get Help

If you have questions or need assistance, please:

- Open an issue in this repository
- Reach out to the workshop facilitator
- Check the FAQ section

---

*Last updated: April 21, 2025*
