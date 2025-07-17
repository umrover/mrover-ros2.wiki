##### Git commits:

Git commits are basically diffs between files that exist on a github repository. These act as fixes or changes to files and reduce the total amount of information that git has to store.

Helpful Syntax:

`git commit -m "<message>"`: Git requires that each commit has a message describing what is contained inside of each commit. The `-m` flag is helpful because it allows one to include a message from the command line rather than using an editor.

##### Git Branches:

Git branches act as pointers to specific commits. Git branches include all of the commits that occurred on this branch + all of the commits that were on the parent branch.

Helpful Syntax:

`git branch <branch name>`: Can be used to create a new branch, but this **will not change the user to be on this current branch**.

`git switch [<branch name>, -]` Can be used to switch the user to a branch titled `<branch name>`, or switch the user to whichever branch they were on before this one.

`git branch -f <branch name> commit` Can be used to move where a branch is pointing to a specific commit.

##### Git Merging:

Git merging essentially takes the current branch that you are working on and adds all of the commits (and their corresponding deltas) to this branch. The way git accomplishes this is by:
1. Finding the earliest common ancestor for both of the git branches.
2. Calculating the deltas between the tips of each of the branches that are being merged and their earliest common ancestor.
3. Combining the deltas of each of the branches and add these changes in a new merge commit. If there are conflicts (ie. the same lines have deltas on both of these branches), then git will wrap these deltas in a merge conflict and make the user manually resolve them.

Helpful Syntax:

`git merge <branch name>`: Can be used to merge `<branch name>` into the branch the user is currently on.

##### Git Rebasing:

Git rebasing essentially takes the current branch and pastes the new commits it has after the new commits on another branch. In essence it makes the commit history much cleaner as features worked on in parallel look as though they were developed sequentially.

Similar to merge conflicts, rebase conflicts can occur when rebasing onto a branch that has edited the same lines as the current branch. When this happens just resolve the conflicts, add them back, and continue the rebase.

Helpful Syntax:

`git rebase <branch name>`: Can be used to rebase the current branch after `<branch name>`.

`git rebase --continue`: Can be used to continue the automatic rebase after rebase conflicts have been resolved.

`git rebase --abort`: Can be used to stop and discard all of changes being made by the current rebase.

##### Miscellaneous:

Detached Head: A user's HEAD points towards the current commit they are on. When a user is on a git branch their HEAD points to the same commit as the branch. However, a user can detach their head and point to different commits as necessary using the `switch` and `checkout` features.

Helpful Syntax:

`git switch --detach <commit hash>`: Can be used to change the user's HEAD to point toward the commit specified by `<commit hash>`. 

`HEAD~<N>`: Can be used in the place of a commit hash to reference a commit `<N>` commits back from the current head on this branch.

`HEAD^`: Can be used in place of `HEAD~1` to go up one commit.

Undoing Commits:

There are two ways to undo things in a github repository:

`git reset <commit hash>`: Can be used to reset the head of a current repository back to a given location specified by commit. Using this command has a disadvantage in that it is rewriting the git commit history and altering where the head of the branch is located.

`git revert <commit hash>`: Can be used to restore the specified commit. However, this is preferred over the `reset` because it will not rewrite the commit history and instead it will add a new commit undoing all of the changes things the desired commit.