# Answers

### 1. Did the merge fast-forward? What condition in the commit history made that possible?

**Yes, Git performed a fast-forward merge. Initially, I created an initial commit on the `main` branch. After that, I created a new branch called `feature-stock-search` and added the stock search section to `index.html`, followed by a commit. Since no new commits were made on the `main` branch after creating the feature branch, `main` was still pointing to the common ancestor commit. Therefore, Git simply moved the `main` branch pointer forward to the latest commit of `feature-stock-search` without creating a separate merge commit.**

### 2. Tasks: Identify the common ancestor, explain why a fast-forward is not possible, and show whether Git created a merge commit.

**Common ancestor is main branch and the is stock search. Here, fast-forward is not possible because after creating feature supply details branch, the main branch done a commit so both branch get diverge. So it can't fast-forward, so it done three way merge.**