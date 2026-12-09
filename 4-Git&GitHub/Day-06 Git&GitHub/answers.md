# Git Interview Questions & Answers
## Advanced Git Recovery & Production Hotfix Workflow

### 1. What is Git Stash?

Git Stash is a Git feature that temporarily saves uncommitted changes without creating a commit.

It allows developers to save unfinished work, switch to another branch, perform urgent tasks, and restore their previous work later.

**Example:**
```bash
git stash
```

### 2. Why is Git Stash useful in production support?

Git Stash is useful when a developer is working on an unfinished feature and suddenly needs to handle a production issue.

Instead of committing incomplete code or losing changes, the developer can temporarily store the work using Git Stash.

**Benefits:**
- Protects unfinished work.
- Allows safe branch switching.
- Keeps the working directory clean.
- Helps developers respond quickly to production emergencies.

### 3. Difference between `git stash apply` and `git stash pop`?

Both commands restore previously stashed changes, but they behave differently.

| Command | Behaviour |
|---|---|
| `git stash apply` | Restores changes but keeps the stash entry. |
| `git stash pop` | Restores changes and removes the stash entry if successful. |

**Example:**
```bash
git stash apply
git stash pop
```

Use `apply` when you want to keep the saved stash for later use. Use `pop` when you want to restore and remove it.

### 4. What is Git Cherry-Pick?

Git Cherry-Pick is a command that applies the changes introduced by a specific commit from another branch to the current branch.

It allows developers to transfer selected changes without merging the entire branch.

**Example:**
```bash
git switch main
git cherry-pick <commit-id>
```

This applies the selected commit's changes to `main` and creates a new commit.

### 5. When should Cherry-Pick be preferred over Merge?

Cherry-Pick should be preferred when only a specific commit is required from another branch, rather than all the changes in that branch.

**Examples:**
- Deploying an urgent production hotfix.
- Applying a bug fix to multiple release branches.
- Selecting a specific feature or correction for a release.
- Avoiding the integration of unfinished features.

Merge is generally preferred when the intention is to integrate the complete branch and its history.

### 6. What is Git Reflog?

Git Reflog is a Git feature that records updates to references, especially changes to the HEAD position.

It helps developers identify previous commit positions and recover commits that are no longer referenced by the current branch.

**Example:**
```bash
git reflog
```

It can help recover commits after accidental resets, rebases, or branch deletions, provided the objects are still available.

### 7. Can Reflog recover deleted branches?

Yes. Git Reflog can help recover deleted branches because it records previous HEAD positions.

Even after deleting a branch, its commit may still exist in the repository.

**Recovery example:**
```bash
git reflog
git checkout -b feature-payment <commit-id>
```

This creates a new branch pointing to the recovered commit.

### 8. What happens after `git reset --hard`?

The `git reset --hard` command moves the current branch pointer to the specified commit and resets both the staging area and tracked working directory to match that commit.

**Example:**
```bash
git reset --hard HEAD~1
```

This moves the current branch back by one commit.

**Consequences:**
- The latest commit is removed from the current branch history.
- Staged changes are discarded.
- Uncommitted changes to tracked files are discarded.
- Untracked files are generally not deleted by this command.

The previous commit may still be recoverable using Git Reflog.

### 9. How do you recover a lost commit?

A lost commit can often be recovered using Git Reflog.

**Steps:**

1. Open the reflog.
2. Identify the lost commit.
3. Copy its commit ID.
4. Reset the branch to that commit.
5. Verify the recovered commit and files.

**Commands:**
```bash
git reflog
git reset --hard <commit-id>
git log --oneline
```

The commit must still exist in the repository and must not have been pruned by garbage collection.

### 10. What causes merge conflicts?

Merge conflicts occur when Git cannot automatically combine changes from different branches.

**Common causes:**
- Two branches modify the same line differently.
- Developers modify overlapping sections of the same file.
- One branch deletes a file while another modifies it.
- Both branches add files with the same path.

Git requires a developer to decide how the conflicting changes should be combined.

### 11. How do you resolve merge conflicts?

Merge conflicts are resolved by inspecting the conflicting files, deciding which changes should remain, editing the files, and completing the merge.

**Steps:**

1. Identify conflicting files.
2. Open the files and inspect conflict markers.
3. Decide which changes to keep or combine.
4. Remove conflict markers.
5. Stage the resolved files.
6. Complete the merge commit.

**Commands:**
```bash
git status
git diff --name-only --diff-filter=U
```

After manually resolving the conflicts:

```bash
git add <file-name>
git commit -m "Resolved merge conflict"
```

### 12. Why is Reflog considered a lifesaver in DevOps?

Reflog is considered a lifesaver because it helps recover previous Git states after accidental operations.

In DevOps, developers frequently work with branches, deployments, hotfixes, rebases, and resets.

If someone accidentally deletes a branch or moves the HEAD pointer to the wrong commit, Reflog can help locate the previous commit.

**Benefits:**
- Recovers lost commits.
- Helps recover deleted branches.
- Provides a history of HEAD movements.
- Helps troubleshoot accidental Git operations.
- Reduces the risk of permanently losing development work.

### 13. How would you deploy a hotfix without merging unfinished features?

I would create a separate hotfix branch from the production branch, implement and test the fix, and commit it.

Then I would switch back to the production branch and use Cherry-Pick to apply only the hotfix commit.

**Workflow:**
```bash
git switch main
git switch -c hotfix-login

# Fix the production bug

git add login.html
git commit -m "Fixed login validation bug"

git log --oneline

git switch main
git cherry-pick <commit-id>
```

This deploys the selected hotfix without merging unfinished feature branches.

In a real production environment, I would also run tests, obtain the required approval, and use the team's deployment pipeline.

### 14. How can Cherry-Pick help during release management?

Cherry-Pick helps release management by allowing teams to select specific commits for particular release branches.

For example, suppose a team maintains:
- `main` for ongoing development.
- `release-v1` for the current production release.
- `release-v2` for the next release.

If a critical bug is fixed in `main`, the team can Cherry-Pick that fix into `release-v1` without merging all ongoing development changes.

**Example:**
```bash
git switch release-v1
git cherry-pick <commit-id>
```

This provides controlled integration of selected bug fixes across release branches.

### 15. Explain a real production incident where Reflog can save a deployment.

Imagine a DevOps engineer is preparing a production deployment.

The latest production-ready commit contains an important security fix. However, the engineer accidentally executes:

```bash
git reset --hard HEAD~1
```

As a result, the branch moves backwards, and the security fix disappears from the current branch history.

The engineer can use Git Reflog to locate the previous commit.

**Recovery process:**

1. Inspect previous HEAD positions:
```bash
git reflog
```

2. Identify the production-ready commit containing the security fix.

3. Verify the commit:
```bash
git show <commit-id>
```

4. Recover the branch:
```bash
git reset --hard <commit-id>
```

5. Verify the code and history:
```bash
git log --oneline
git status
```

6. Run the required tests and deployment checks before deploying again.

**Conclusion:** Git Reflog helps recover a previous repository state after an accidental operation, potentially preventing lost production fixes and unnecessary recovery work.

---