### Interview-Oriented Questions & Answers

**1. Your feature branch is the only branch with new commits and `main` has not moved. Which merge outcome do you expect, and why?**
I expect a **fast-forward merge**. Because `main` is a direct ancestor of the feature branch and has no new diverging commits, Git simply moves the `main` branch pointer forward to match the tip of the feature branch without creating a merge commit.

**2. Two branches have new commits since they diverged. What evidence in the graph helps you identify a three-way merge?**
In a commit graph (such as `git log --oneline --graph`), a three-way merge shows the history splitting into two parallel branches from a common ancestor and then rejoining at a **merge commit** that has **two parent commits** (indicated by two incoming lines meeting at one node).

**3. Git reports a conflict in `inventory.js`. What steps do you take from the conflict message through the completed merge?**
1. Run `git status` to confirm `inventory.js` is listed under *Unmerged paths*.
2. Open `inventory.js` and locate the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Edit the code to combine or keep the intended logic and remove all conflict markers.
4. Run `git diff --check` and test the file to verify no markers or syntax errors remain.
5. Stage the resolved file with `git add inventory.js` and complete the merge with `git commit`.

**4. After resolving a conflict, why should you inspect the file for conflict markers before committing?**
Leaving conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in a file introduces syntax errors that break builds and runtime execution, and pollutes the repository history with broken code that teammates might pull.

**5. Explain the difference between merging a branch and rebasing it onto `main` in terms of history.**
* **Merging** preserves the exact chronological history of both branches and joins them together using a new **merge commit** with two parents, creating a non-linear graph.
* **Rebasing** rewrites history by replaying the feature branch's commits one by one onto the tip of `main` with new commit hashes, producing a clean, **linear history** without extra merge commits.

**6. A teammate has already pulled your feature branch. Why can rebasing it create collaboration problems?**
Rebasing replaces existing commits with brand-new commits that have different SHA-1 hashes. Because the teammate's local branch still points to the old commit hashes, their history diverges from the remote branch, resulting in push rejections, duplicate commits, or complicated merge conflicts when they try to sync.

**7. After a rebase, a normal push is rejected. What might have happened, and what should you verify before choosing a push strategy?**
The push is rejected because rebasing rewrote commit history, so the remote branch is no longer an ancestor of your local branch (a non-fast-forward update). Before pushing, you should verify whether **anyone else is collaborating on that branch** and run `git fetch` to ensure no teammate pushed new commits to the remote branch while you were rebasing. If it is strictly your own branch, you can safely update it with `git push --force-with-lease`.

**8. How would you use `git log` to prove that a merge commit was created?**
You can run `git log --oneline --graph -n 5` to visually see the two branch lines converging into a single commit, or run `git log --merges -n 1` (or `git show <commit-hash>`), which explicitly displays a `Merge:` line listing the **two parent commit hashes**.

**9. Your working tree has uncommitted changes before a rebase. What should you check or do before proceeding?**
Git will block a rebase if uncommitted changes could be overwritten. First, run `git status` and `git diff` to see what is modified. Depending on whether the changes belong to the current work, either **commit** them (`git add` and `git commit`), **stash** them temporarily (`git stash push -m "WIP"`), or discard unwanted edits before running `git rebase`.

**10. In a team workflow, when would you prefer a merge commit over rebasing?**
A merge commit is preferred when integrating work onto **shared branches** (like `main` or `develop`), when multiple developers are actively collaborating on the same feature branch, or when an organization requires a complete, unaltered audit trail showing exactly when and how a feature was integrated.

**11. Which command shows local branches, and which command safely deletes a merged local branch?**
* Show local branches: `git branch`
* Safely delete a merged local branch: `git branch -d <branch-name>` (Git prevents deletion if the branch contains unmerged commits).

**12. During a code review, how can a Pull Request help the team validate a feature before it reaches `main`?**
A Pull Request provides a centralized diff where teammates can inspect changes line-by-line, leave feedback, verify that automated CI tests and lint checks pass, catch potential merge conflicts early, and enforce approval rules so broken or unreviewed code never enters `main`.
