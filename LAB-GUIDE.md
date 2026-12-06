# 1BCSL307A — Git Practical Workshop

A hands-on companion for the VTU Project Management (with Git) practicals. Use **VS Code → Terminal → Git Bash** for every command in this guide.

## Start here

1. Install [Git for Windows](https://git-scm.com/download/win) and [Visual Studio Code](https://code.visualstudio.com/).
2. Open VS Code, choose **Terminal → New Terminal**, then select **Git Bash** from the terminal profile menu.
3. Verify: `git --version`
4. Configure your own identity once:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list
```

Use your own name and email. Do not copy the instructor's identity.

## Workshop repository

This repository is the shared remote used for clone, fetch, rebase and merge demonstrations.

- Repository: [https://github.com/manuraj04/git_batch2]
- Default branch: `main`
- Project file: `project.txt`

Clone it from a folder where you keep lab work:

```bash
mkdir GitLab
cd GitLab
git clone https://github.com/manuraj04/git_batch2.git
cd git_batch2
git status
git remote -v
```

Replace `git_batch2` with the repository name assigned to your batch.

## 12 VTU experiments

### 1. Set up a repository and make the first commit
```bash
mkdir GitBasicDemo
cd GitBasicDemo
git init -b master
touch project.txt
code project.txt
# Type: Student Management System; save and close.
git status
git add project.txt
git status
git commit -m "Initial commit"
git log
```

### 2. Create a branch and merge it
```bash
git branch
git branch feature-branch
git switch feature-branch
code project.txt
# Add: Login Module Added; save.
git add project.txt
git commit -m "Added login module"
git switch master
git merge feature-branch
git log --oneline --graph --all
```

### 3. Stash unfinished changes
```bash
git switch feature-branch
code project.txt
# Add: Payment Module Started; save, but do not commit.
git status
git stash
git status
git switch master
git switch feature-branch
git stash list
git stash apply
```

### 4. Clone a remote repository
```bash
mkdir GitLab
cd GitLab
git clone https://github.com/manuraj04/git_batch2.git
cd git_batch2
git status
git remote -v
```

### 5. Fetch and rebase
Run inside the clone. Create a local feature branch if needed. The instructor should first add a new commit to the remote `main` branch so fetch has an update to discover.
```bash
git switch -c feature-branch
# Make and commit one local change before the instructor updates origin.
git add .
git commit -m "Work on feature"
git fetch origin
git rebase origin/main
git status
git log --oneline --graph --all
```
If a conflict occurs: open the conflicted file, remove conflict markers, save, then:
```bash
git add <file>
git rebase --continue
# To cancel instead: git rebase --abort
```

### 6. Merge with a custom message
After the feature branch has work not yet on main:
```bash
git switch main
git pull origin main
git merge --no-ff feature-branch -m "Merge feature branch into main"
git status
git log --oneline --graph --all
git push origin main
```
If you do not have permission to push to the shared class repository, practise this on your own fork or local copy.

### 7. Create a lightweight tag
```bash
git log --oneline
git tag v1.0
git tag
git show v1.0
```

### 8. Cherry-pick a range of commits
Create at least three commits on `source-branch`, then copy a selected range onto the current branch:
```bash
git log --oneline source-branch
git switch main
git cherry-pick <start-commit>^..<end-commit>
git log --oneline
```
Replace both placeholders with real IDs. The start ID is the oldest commit in the range.

### 9. Analyse a specific commit
```bash
git log --oneline
git show <commit-id>
git log -n 1 <commit-id>
```

### 10. Filter commits by author and date
```bash
git log --author="Your Name" --since="2025-01-01" --until="2025-12-31"
```
Use an author name and dates that match commits in your repository.

### 11. Display the last five commits
```bash
git log
git log -n 5
git log --oneline -5
```

### 12. Revert a commit safely
```bash
git log --oneline
git revert <commit-id>
git log --oneline
git status
```
Use a real commit ID. Revert creates a new commit that undoes the selected change; it does not erase history.

## Quick troubleshooting

| Problem | Try this |
|---|---|
| `git: command not found` | Install Git, restart VS Code, reopen Git Bash. |
| Git asks who you are | Run the two `git config --global` identity commands. |
| Nothing to commit | Save the file, then run `git status` and `git add`. |
| Branch not found | Run `git branch -a`; check spelling and fetch. |
| Merge/rebase conflict | Edit the file, remove conflict markers, save, stage, continue. |
| Authentication failed | Use GitHub sign-in/browser flow or a valid token; never share your token. |

## Ground rules

- Run commands one at a time and read the output.
- Save and close the editor before the next Git command.
- Replace placeholders such as `<commit-id>` and `<file>` with real values.
- Do not paste passwords or personal access tokens into screenshots or public files.
- Ask before pushing to a shared branch.
