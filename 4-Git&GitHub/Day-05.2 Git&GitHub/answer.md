# Answers

### 1. Did the merge fast-forward? What condition in the commit history made that possible?

**Yes, Git performed a fast-forward merge. Initially, I created an initial commit on the `main` branch. After that, I created a new branch called `feature-stock-search` and added the stock search section to `index.html`, followed by a commit. Since no new commits were made on the `main` branch after creating the feature branch, `main` was still pointing to the common ancestor commit. Therefore, Git simply moved the `main` branch pointer forward to the latest commit of `feature-stock-search` without creating a separate merge commit.**

### 2. Tasks: Identify the common ancestor, explain why a fast-forward is not possible, and show whether Git created a merge commit.

**Common ancestor is main branch and the is stock search. Here, fast-forward is not possible because after creating feature supply details branch, the main branch done a commit so both branch get diverge. So it can't fast-forward, so it done three way merge.**

### 3. Why did Git stop the merge? Which file was conflicted? How did you verify that no conflict markers remained?

**Git stopped the merge because both main and feature-stock-status modified the exact same line in inventory.js with different values ("Available" and "In Stock"), making it impossible for Git to decide which change to keep without risking data loss. The conflicted file was inventory.js. To verify that no conflict markers remained, I inspected the file directly to make sure all <<<<<<<, =======, and >>>>>>> lines were removed, ran git diff --check to ensure no stray markers or formatting issues were left behind, and checked git status after staging the file to confirm it was ready to commit.**

### 4. What changed about the feature commit's position/identity? Why does the rebased history appear linear? Would you rebase this branch if teammates were already using it?

**After the rebase, the feature commit’s position changed so that its parent is now the latest commit on main (Add stock export), and its identity changed because Git generated a brand-new commit hash (SHA) for it rather than reusing the original commit. The rebased history appears linear because Git replayed the feature commit directly on top of main in a single straight sequence instead of creating a two-parent merge commit to join diverging branches. I would not rebase this branch if teammates were already using it because rewriting commit history and changing commit hashes causes diverged histories, leading to duplicate commits and difficult conflicts for anyone who already pulled the original branch.**

