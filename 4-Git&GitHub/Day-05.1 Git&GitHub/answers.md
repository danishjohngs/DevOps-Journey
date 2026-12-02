
# Git Merge, Rebase & Branch Workflow – Interview Questions and Answers

## 1. What is Git Merge?

Git Merge is a command used to combine changes from one branch into another branch.

For example, we can merge a feature branch into the main branch:

```bash
git switch main
git merge feature-login
```

This integrates the login feature into the main branch.

## 2. What is Fast Forward Merge?

A Fast Forward Merge happens when the main branch has no new commits since the feature branch was created.

Git simply moves the main branch pointer forward to the latest feature commit.

**Example:**

Before:

```text
A ─── B ─── C  feature-login
↑
main
```

After:

```text
A ─── B ─── C
             ↑
       main, feature-login
```

No new merge commit is created.

## 3. What is a Three-Way Merge?

A Three-Way Merge happens when two branches have different commits after they diverge from a common ancestor.

Git compares three versions:

1. Common ancestor.
2. Current branch.
3. Branch being merged.

Git combines their changes and normally creates a merge commit.

## 4. What is a Merge Commit?

A Merge Commit is a special commit created when Git combines two diverged branches.

It records the integration of both branches and has two parent commits.

## 5. What causes Merge Conflicts?

Merge Conflicts happen when Git cannot automatically combine changes from different branches.

For example, two developers modify the same line of the same file differently.

Git needs a developer to decide which changes to keep.

## 6. How do you resolve Merge Conflicts?

We resolve merge conflicts manually by editing the conflicting files.

**Steps:**

1. Run `git status` to identify conflicting files.
2. Open the conflicting files.
3. Decide which changes to keep.
4. Remove Git conflict markers.
5. Save the files.
6. Stage the resolved files.
7. Complete the merge with a commit.

**Commands:**

```bash
git status
git add .
git commit -m "Resolved merge conflict"
```

## 7. What is Git Rebase?

Git Rebase is a command used to replay commits from the current branch on top of another branch's latest commit.

It updates the feature branch with the latest changes from the target branch and creates a cleaner, linear commit history.

**Command:**

```bash
git switch feature-login
git rebase main
```

## 8. Difference between Merge and Rebase?

| Git Merge | Git Rebase |
|---|---|
| Combines branch histories. | Replays commits onto a new base. |
| Preserves existing commit history. | Creates new commit hashes for replayed commits. |
| Can create a merge commit. | Does not create a merge commit for the rebase itself. |
| Can produce a non-linear history. | Usually creates a linear history. |
| Useful for integrating feature branches. | Useful for updating feature branches. |

## 9. Why should Rebase not be used on shared branches?

Rebase changes commit history and creates new commit hashes.

If a developer rebases a shared branch, other developers may still have the old commit history.

This can cause push problems, confusion and collaboration issues.

Therefore, we should avoid rebasing branches that other developers are already using.

## 10. What is a Linear Git History?

A Linear Git History is a commit history where commits appear in a straight line without separate branching and merge paths.

It makes the project history easier to read and understand.

Rebase is commonly used to maintain linear history.

## 11. How do Pull Requests help teams?

Pull Requests allow developers to propose changes to the main branch without directly modifying production code.

They help teams with:

1. Code reviews.
2. Discussion and feedback.
3. Automated testing.
4. Finding bugs before merging.
5. Maintaining code quality.

## 12. Why is Merge safer for team collaboration?

Merge preserves existing commit history and does not rewrite the commits already shared with other developers.

Therefore, it is generally safer for integrating changes in shared branches.

## 13. What command displays all branches graphically?

```bash
git log --oneline --graph --all
```

It displays commit history from all local branches in a graphical format.

## 14. What command deletes a local branch?

```bash
git branch -d branch-name
```

This safely deletes a branch that has already been merged.

To force-delete an unmerged branch:

```bash
git branch -D branch-name
```

## 15. In a DevOps CI/CD workflow, when would you prefer Rebase over Merge?

I would prefer Rebase when updating my own feature branch with the latest changes from the main branch before creating or updating a Pull Request.

It helps maintain a clean, linear commit history and makes code reviews easier.

I would avoid rebasing shared branches because it rewrites commit history.

---

## Bonus DevOps Question

**A developer rebased a shared branch and pushed the changes. Team members now cannot push their code. What happened, and how would you fix it?**

### Answer:

The developer rewrote the shared branch's commit history using rebase. This created new commit hashes, while other team members still had the old commit history.

When they try to push, Git may reject their push because their local history does not match the updated remote history.

### How to fix it:

1. Team members should fetch the latest remote changes.

```bash
git fetch origin
```

2. Inspect the branch history and identify their own unpushed commits.

3. Rebase their local work onto the updated remote branch:

```bash
git rebase origin/branch-name
```

4. Resolve any conflicts and continue the rebase.

5. Push their changes:

```bash
git push origin branch-name
```

The developer who rewrote the shared branch should coordinate with the team. If a force push is genuinely necessary, use `--force-with-lease` rather than blindly using `--force`.
