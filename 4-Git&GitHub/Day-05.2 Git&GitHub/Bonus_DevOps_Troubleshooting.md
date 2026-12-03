### Bonus DevOps Troubleshooting: Rebase & Force-Push on a Shared Branch

#### 1. What Likely Happened to the History
When the first developer rebased the shared feature branch, Git replayed their commits onto a new base commit and assigned them **brand-new commit hashes (SHA-1 IDs)**. When they force-pushed (`git push --force`), the remote branch pointer was overwritten to point to the rewritten commit chain, abandoning the original commits. 

When the teammate subsequently tried to push, Git rejected it (`non-fast-forward` error) because the teammate's local branch still referenced the **old commit hashes**, causing their local history and the updated remote history to diverge.

---

#### 2. Risks of Force-Pushing Shared Work
* **Overwriting Teammates' Commits:** A plain `git push --force` blindly overwrites the remote branch. If a teammate pushed new commits right before the force-push, those commits are wiped from the remote branch.
* **Diverged Histories & Duplicate Commits:** If teammates try to fix push rejections by running a standard `git pull`, Git merges the old commits with the rebased commits—creating duplicate commits and complex merge conflicts.
* **Broken Pull Requests & CI References:** Rewriting pushed commits invalidates existing commit links, inline code-review comments, and CI/CD build logs tied to the original SHAs.

---

#### 3. Checks & Commands Before Changing Remote History
Before ever rewriting or force-pushing a branch, run the following checks:

1. **Fetch the latest remote state without modifying local branches:**
   ```bash
   git fetch origin
   ```
2. **Inspect who has committed to the remote branch and compare histories:**
   ```bash
   git log --oneline --graph --decorate --all
   git log origin/<branch-name> --format="%h %an %ad %s"
   ```
   *(If commits by other authors exist on `origin/<branch-name>`, coordinate with the team instead of rebasing.)*
3. **Never use plain `--force`; use `--force-with-lease`:**
   ```bash
   git push --force-with-lease origin <branch-name>
   ```
   *`--force-with-lease` checks that the remote branch still points to the exact commit your local repo last saw—automatically aborting the push if a teammate pushed new work in the meantime.*

---

#### 4. Safe Recovery Approach for the Blocked Teammate
To recover cleanly without duplicating commits or losing local work, the teammate should rebase their local commits onto the updated remote branch:

1. **Fetch the updated remote history:**
   ```bash
   git fetch origin
   ```
2. **Back up their local branch as a safety net (in case recovery goes wrong):**
   ```bash
   git branch backup-feature-branch
   ```
3. **Rebase only their new local commits onto the updated remote branch using `--onto`:**
   ```bash
   git rebase --onto origin/<branch-name> <old-remote-commit-hash> <branch-name>
   ```
   *(Alternatively, if the teammate had no unpushed commits, they can simply reset their local branch to match the remote: `git reset --hard origin/<branch-name>`.)*
4. **Verify the commit graph and push normally:**
   ```bash
   git log --oneline --graph -n 10
   git push origin <branch-name>
   ```
5. **Delete the temporary backup branch once verified:**
   ```bash
   git branch -d backup-feature-branch
   ```
