Part B – Troubleshooting Scenarios
1. You accidentally created a branch named featurelogn instead of feature-login. Rename it correctly.
git branch -m featurelogn feature-login


Explanation:
- git branch -m renames a branch.
- featurelogn is the old name.
- feature-login is the new name.
If you are currently working on the incorrectly named branch:
git branch -m feature-login


2. A branch has already been merged into master/main. Which command should be used to safely delete it?
git branch -d branch-name


Explanation: -d safely deletes a local branch only if Git considers it fully merged.
3. How can you verify the branch you are currently working on?
git branch


The * symbol identifies your current branch.

Alternatively:
git branch --show-current


4. How can you display both local and remote branches?
git branch -a


Explanation:
- git branch – Displays local branches.
- git branch -r – Displays remote-tracking branches.
- git branch -a – Displays both local and remote-tracking branches.

Part C – Interview Questions
1. What is a Git Branch?
A Git branch is a lightweight, movable pointer to a commit. It allows developers to work on different features, bug fixes, or experiments independently without affecting the main codebase.
2. Why are branches important in software development?
Branches are important because they:
- Allow developers to work on features independently.
- Prevent unfinished code from directly affecting the main branch.
- Make collaboration easier.
- Support code reviews through Pull Requests.
- Help manage bug fixes and new features.
3. What is the difference between git branch and git switch?
git branch	git switch
Used to create, list, rename, and delete branches.	Used to switch between branches.
Does not switch branches when listing or creating with git branch branch-name.	Changes the currently active branch.

Examples:

Create a branch:
git branch feature-login


Switch to a branch:
git switch feature-login


4. What is a Feature Branch Workflow?
Feature Branch Workflow is a development approach where developers create separate branches for individual features or bug fixes.

After completing the work, they commit the changes, push the branch, create a Pull Request, and merge it into the main development branch after review.
5. Why are branch naming standards important?
Branch naming standards help maintain consistency and make branches easier to identify and manage.

Examples:
feature-login
feature-dashboard
bugfix-payment
hotfix-security


They improve collaboration, readability, and project organisation.
6. What is Git Flow?
Git Flow is a branching strategy that uses dedicated branches for different development purposes.

Its main branches are:
- main – Production-ready code.
- develop – Integration branch for ongoing development.
- feature/* – New features.
- release/* – Preparing a release.
- hotfix/* – Urgent production fixes.
7. What is Trunk-Based Development?
Trunk-Based Development is a software development strategy where developers frequently integrate small code changes into a shared main branch, commonly called main or trunk.

Developers use short-lived feature branches or commit directly to the trunk, depending on the team's workflow.
8. What is the difference between Git Flow and Trunk-Based Development?
Git Flow	Trunk-Based Development
Uses multiple long-lived branches.	Focuses on one shared main branch.
Has separate develop, main, feature, release, and hotfix branches.	Developers frequently integrate changes into main.
Often uses longer development and release cycles.	Encourages frequent, small integrations.
Has a more complex branching structure.	Has a simpler branching structure.

9. Which branching strategy is commonly used in modern DevOps environments?
Trunk-Based Development is widely used in modern DevOps environments because it supports Continuous Integration (CI), frequent code integration, faster feedback, and Continuous Delivery (CD).
10. What is the purpose of a Feature Branch?
A feature branch allows developers to develop a new feature independently without directly modifying the main branch.

After completing and testing the feature, it can be reviewed and merged into the main branch.
11. Which command creates and switches to a new branch in a single step?
git switch -c branch-name


Example:
git switch -c feature-login


12. Why do DevOps teams prefer Trunk-Based Development?
DevOps teams often prefer Trunk-Based Development because it:
- Supports Continuous Integration and Continuous Delivery.
- Reduces long-running branch conflicts.
- Encourages frequent code integration.
- Provides faster feedback.
- Helps deliver software more frequently.
13. What is the difference between git branch -d and git branch -D?
git branch -d	git branch -D
Safely deletes a merged branch.	Forcefully deletes a branch.
Checks whether the branch is merged.	Does not require the branch to be merged.
Protects against accidentally deleting unmerged work.	Can discard access to unmerged commits through that branch reference.

Safe deletion:
git branch -d feature-login


Force deletion:
git branch -D feature-login