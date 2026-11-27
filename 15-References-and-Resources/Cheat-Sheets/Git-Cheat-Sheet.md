---
title: Git Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, git, version-control, collaboration, security]
url: https://git-scm.com/doc
related_modules: ["14-Practical-Labs-and-CTFs", "05-Linux-and-Ethical-Hacking-Tools"]
---

# Git Cheat Sheet

> [!info]+ Key idea
>
> Git records changes to files as commits in a repository. Use branches for work in progress and review changes before they are shared. Never commit secrets.

## 1. Topic and purpose

Git is a distributed version control system. Each clone contains the full history. A commit is a snapshot with a message and an identifier. A branch is a movable pointer to a commit.

Git helps you track lab scripts, notes, and configuration. It also supports review and recovery. This cheat sheet covers the daily workflow and common recovery commands.

## 2. Prerequisites

- Git installed.
- A local repository for practice.
- Basic command-line knowledge.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| Configure identity | `git config --global user.name "Lab User"` | Set author name |
| Initialise | `git init` | Create a repository |
| Clone | `git clone URL` | Copy a repository |
| Status | `git status` | Show working tree state |
| Stage | `git add FILE` | Prepare changes |
| Commit | `git commit -m "message"` | Record a snapshot |
| Log | `git log --oneline` | Show history |
| Diff | `git diff` | Show unstaged changes |
| Branch | `git branch NAME` | Create a branch |
| Switch | `git switch NAME` | Change branch |
| Merge | `git merge NAME` | Combine branches |
| Fetch | `git fetch` | Download remote changes |
| Pull | `git pull` | Fetch and integrate |
| Push | `git push` | Upload commits |
| Stash | `git stash` | Save work temporarily |
| Restore | `git restore FILE` | Discard local changes |

Check `git help COMMAND` for your version. Treat unchecked flags as `UNVERIFIED`.

## 4. Syntax and workflow

```bash
# Start a lab repository.
mkdir -p /labs/git-lab
cd /labs/git-lab
git init
git config user.name "Lab User"
git config user.email "labuser@lab.local"

# Create and commit a synthetic file.
printf 'synthetic lab note\n' > note.txt
git status
git add note.txt
git commit -m "Add synthetic lab note"
git log --oneline
```

```bash
# Work on a branch.
git switch -c lab-feature
printf 'another synthetic line\n' >> note.txt
git add note.txt
git commit -m "Add second line"

# Return and merge.
git switch main
git merge lab-feature
```

## 5. Parameters explained

Staging separates what will be committed from other changes. `git add` moves changes to the index. `git commit` records the index. `git status` shows which files are staged, modified, or untracked.

A commit message should say why the change was made. Short messages are easier to scan. `git log --oneline` shows one line per commit.

`git fetch` downloads remote commits without changing your branch. `git pull` fetches and merges. `git push` uploads your commits. Use fetch first when you want to review.

A merge creates a new commit combining two histories. A rebase replays commits on a new base. Rebase changes commit identifiers. Do not rebase commits that others already use.

## 6. Practical examples in an authorized lab

### Example A: inspect a change

1. Modify a synthetic file.
2. Run `git diff` and read the lines.
3. Stage the file with `git add`.
4. Run `git diff --staged` and compare.

### Example B: undo safely

```bash
# Restore a modified file to the last committed version.
git restore note.txt

# Create a new commit that reverses an earlier one.
git revert HEAD
```

`restore` discards local changes. `revert` adds a new commit. Prefer `revert` for shared history.

### Example C: use a remote in the lab

```bash
# Add a local bare repository as a lab remote.
git init --bare /labs/lab-remote.git
git remote add origin /labs/lab-remote.git
git push -u origin main
```

This remote is a local directory. No network or external service is needed.

## 7. Output format and interpretation

`git status` prints the branch name, staged changes, unstaged changes, and untracked files. `git log --oneline` prints short identifiers and messages. `git diff` uses unified format with `+` for additions and `-` for removals.

A commit identifier is a hexadecimal string. Short identifiers are usually enough. Read the message with `git show` when you need details.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Nothing to commit | No staged changes | Use `git add` first |
| Merge conflict | Both branches changed the same lines | Edit and stage the result |
| Rejected push | Remote has new commits | Fetch and integrate first |
| Detached HEAD | Checked out a commit directly | Switch back to a branch |
| Permission denied on remote | Wrong credentials or path | Check remote settings |

## 9. Troubleshooting

Run `git status` first. It tells you the current state. For conflicts, open the affected files and find the markers. Resolve them, then `git add` and `git commit`.

For a rejected push, run `git fetch`. Compare branches with `git log --oneline --graph`. Integrate remote work before pushing.

Use `.gitignore` to exclude secrets, logs, and build files. Add it before the first commit.

## 10. Security considerations

- Never commit passwords, keys, or tokens.
- Add secret files to `.gitignore` before work begins.
- Scan history before publishing a repository.
- Use signed commits where the workflow requires them.
- Review changes before merging.
- Protect main branches with review rules.

## 11. Limitations

Git tracks content, not intent. It does not test code. Large binary files make repositories heavy. History can leak secrets even after a later deletion. Cleaning history requires extra tools and coordination.

## 12. A repeatable learning workflow

1. Create a lab repository.
2. Commit a synthetic file.
3. Create a branch and commit a change.
4. Merge the branch into main.
5. Create a conflict and resolve it.
6. Use `revert` to undo one commit.
7. Push to a local bare remote.

## 13. Key terms

A repository holds history. A commit is a snapshot. A branch is a pointer to a commit. The index stages changes. A remote is another copy of the repository.

A merge combines histories. A rebase replays commits. A conflict is competing changes. Use these terms in a development note.

## 14. Study questions

Question: What does `git add` do? Answer: It stages changes for the next commit.

Question: What is the difference between fetch and pull? Answer: Fetch downloads only. Pull also integrates.

Question: Why prefer revert over reset on shared history? Answer: Revert adds a commit and does not rewrite others' history.

Question: What causes a merge conflict? Answer: Competing changes to the same lines.

Question: Why use `.gitignore`? Answer: It keeps unwanted files out of commits.

## 15. Summary

Git records file history through commits and branches. Use status, diff, add, and commit as a daily loop. Work on branches and review before merging. Keep secrets out of history and use revert for shared changes. Practise with a local repository and synthetic files.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Git topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Git and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Git. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Git material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## 23. Final practice notes

Keep a short record of each Git exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## References

- [Git Documentation](https://git-scm.com/doc) — Git project. Accessed 2026-11-27.

Related vault paths: `14-Practical-Labs-and-CTFs/`, `15-References-and-Resources/Cheat-Sheets/Python-Cheat-Sheet.md`.
