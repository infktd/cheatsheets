# Git Cheat Sheet

## Basic Commands

```bash
git init                   # Initialize a new Git repository
git clone <url>            # Clone a repository
git status                 # Show status of changes
git add <file>             # Add file(s) to staging
git commit -m "message"    # Commit staged changes
git push                   # Push commits to remote
git pull                   # Fetch and merge from remote
```

## Branching

```bash
git branch                 # List branches
git branch <name>          # Create new branch
git checkout <name>        # Switch branches
git merge <name>           # Merge branch into current
```

## Undoing Changes

```bash
git checkout -- <file>         # Discard changes in working directory
git reset HEAD <file>          # Unstage file
git revert <commit>            # Create new commit to undo changes
git reset --hard <commit>      # Reset all changes (dangerous!)
```

## Stashing

```bash
git stash                  # Stash current changes
git stash pop              # Reapply stashed changes
git stash list             # List stashes
```

## Log & History

```bash
git log                    # Show commit history
git log --oneline          # Condensed log
git diff                   # Show changes between commits
```

---

> **Tip:** Use `git help <command>` for more details on any command!