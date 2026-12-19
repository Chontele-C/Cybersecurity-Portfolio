# **Git and GitHub Repository Migration & Recovery**

## **Project Overview**

# This project documents the migration and restoration of my existing cybersecurity portfolio repository on a new Windows 11 Pro laptop. Rather than creating a new repository, I recovered the existing Git environment, diagnosed stale rebase metadata, preserved project files, and restored synchronization with GitHub.

# Project type: Real-world IT systems administration Date: December 2026 Environment: Windows 11 Pro, Dell 14 DC14255

## **Objectives**

* # Install and configure Git on a new Windows endpoint.

* # Preserve 21 existing portfolio project directories and their Git history.

* # Create a local recovery backup before modifying repository state.

* # Diagnose and resolve stale rebase metadata.

* # Establish secure GitHub authentication.

* # Resolve a non-fast-forward rejection without rewriting remote history.

## **Tools and Technologies**

* # Git for Windows / Git Bash

* # GitHub

* # Git Credential Manager

* # Windows 11 Pro

* # OneDrive

* # Bash command-line utilities

## **Implementation**

### 1\. Git Installation and Repository Discovery

# Installed Git for Windows, configured my Git identity, and verified that the existing OneDrive-synchronized portfolio contained its original `.git` directory and GitHub remote.

```
git --version
git config --global --list
cd ~/OneDrive/Desktop/CybersecurityProjects
ls -la
git remote -v
```

# 

### **2\. Repository State Diagnosis**

# Git reported an active rebase even though the local branch was on `main` and no conflicts remained. Read-only diagnostics revealed an existing `.git/rebase-merge/` directory but no resolvable `REBASE_HEAD`.

```
git status
git rev-parse --verify REBASE_HEAD
ls -d .git/rebase-* 2>/dev/null
git log -5 --oneline --decorate
```

# These findings suggested stale rebase metadata. The underlying cause was not established.

### 

### **3\. Backup and Recovery**

# Created a separate local backup containing the project folders, README and hidden Git directory.

```
mkdir -p ~/Backups
cp -a ~/OneDrive/Desktop/CybersecurityProjects ~/Backups/CybersecurityProjects-Backup
ls -la ~/Backups/CybersecurityProjects-Backup
```

# After confirming the backup structure, cleared the stale rebase state without resetting the current branch:

```
git rebase --quit
git status
```

# The Git Bash prompt returned to `(main)`. An unrelated untracked PDF was preserved.

### **4\. GitHub Authentication and Synchronization**

# Authenticated through the browser. An initial dry-run push returned a non-fast-forward rejection. Fetching the latest remote state identified one missing README update.

```
git fetch origin
git status
git log main..origin/main --oneline
git pull --ff-only origin main
```

# The fast-forward-only pull synchronized the local branch without creating a merge commit or rewriting remote history.

### 

### 5\. Final Validation

```
git status
git push --dry-run origin main
```

# Observed result:

```
On branch main
Your branch is up to date with 'origin/main'.
```

# 

```
Everything up-to-date
```

# The dry-run push completed without rejection. No actual test commit was uploaded.

| Validation | Outcome |
| :---- | ----- |
| Git installation and configuration | Completed |
| Existing project directories | 21 preserved |
| Local recovery backup | Created; directory structure verified |
| Stale rebase metadata | Resolved |
| GitHub authentication | Completed |
| Remote synchronization | Fast-forwarded by one commit |
| Final dry-run push | Everything up-to-date |
| Remote history rewrite | None |

## Security and Risk Management

* # Used browser-based authentication instead of storing credentials in commands.

* # Preserved existing commit history and untracked work.

* # Created a recovery copy before changing repository state.

* # Avoided force pushes, hard resets and manual deletion of Git metadata.

* # Recognized the limits of cloud synchronization and the need for independent, tested backups.

## **Skills Demonstrated**

* # Windows endpoint configuration

* # Git and GitHub administration

* # Repository migration and recovery

* # Systematic troubleshooting

* # Backup and recovery planning

* # Secure authentication

* # Change management and non-destructive validation

* # Technical documentation

## **Key Takeaway**

# A successful migration involves more than installing software. By validating the original repository, investigating its state, backing up local data and using a targeted recovery procedure, I restored my development environment while preserving the existing portfolio and commit history.

# 

