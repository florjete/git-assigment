# Workflow and history management assigment

## Overview
This project demonstrates several important Git skills, including rewriting commit history, recovering lost commits, creating branches, defining aliases, and tagging versions. The purpose is to practice working with Git tools that help maintain a clean and understandable repository history.

## Steps Completed

### 1. Initialize Repository
A new Git repository was created using:

```git init```

### 2. Create File and Messy Commits
A file named `project.txt` was added and several commits were made with unclear messages such as:

<img width="519" height="144" alt="image" src="https://github.com/user-attachments/assets/d45c5e59-884c-43df-ab74-6794f5d19aae" />

### 3. Clean Up Commit History
Interactive rebase was used to rewrite commit messages and squash commits into a cleaner history with meaningful messages.

Example command used:

```git rebase -i --root```

<img width="987" height="120" alt="image" src="https://github.com/user-attachments/assets/d2bda549-27e9-4a46-8697-4869ac945f06" />

### 4. Simulate a Lost Commit
A new commit was created and then removed using a reset command so that it appeared to be lost from the history.

Example:

```git reset --hard HEAD~1```

### 5. Recover Lost Commit
The lost commit was recovered using the Git reflog.

Command used:

```git reflog```

### 6. Create Branch from Recovered Commit
A new branch was created from the recovered commit to preserve the recovered work.

Example:

```git switch -c updates```

### 7. Create Custom Git Alias
A custom alias was created to view the commit history in a visual and readable format.

Example alias:

```git config --global alias.last "log --oneline --all"```

Usage:

<img width="1056" height="174" alt="image" src="https://github.com/user-attachments/assets/1fe282b1-6474-432a-a590-5e66e9fb0e2d" />

### 8. Tag Version 1.0
After cleaning the commit history, the repository was tagged as version 1.0.

Command used:

```git tag -a v1.0 -m "Version 1.0"```

<img width="168" height="72" alt="image" src="https://github.com/user-attachments/assets/62c1c20f-5481-4c30-9356-f6d8713fb6c6" />
