# Branches

Check out, create, merge, rebase, compare and clean up branches, from the sidebar or the branch menu in the header.

The sidebar's list has **Checked out** (the current branch, with `HEAD`, its ahead/behind counts and when it was last committed to), **Stacks** when there are any, **Local branches** with a count, and **Remote branches** with a count, closed until you open it. A filter box above them narrows both lists. A branch that would conflict with the current one carries a warning badge (hover it for the files); when a remote branch would, the Remote header says how many.

## Basics

- **Double-click** a branch, or press **Enter** on it, to check it out.
- **Right-click**, or use the row's **More actions** button, for every action: **Check out**, **Merge into current**, **Merge into current (no fast-forward)**, **Squash into current**, **Merge *main* into current** and [**Tidy up history…**](History-and-the-Commit-Graph#tidy-up-history) (on the current branch), **Rebase current onto…**, **Read through**, **Compare with current**, **New stacked branch…**, **Stack current on this**, **Remove from stack**, **Add note…**, **Rename…**, **Set upstream…**, **Unset upstream**, [**Keep local**](#keeping-a-branch-local) and **Delete**. When the repository has a host there is **Open on host** too, and **Create pull request…** for a pushed branch with none yet, and a branch with an upstream has **Delete *upstream* on remote…**
- Each branch shows ahead/behind counts against its upstream; hover a row for when it was last committed to.
- A branch named after an issue, such as `123-fix-login`, shows its number as a link to that issue on your Git host, built from the remote's URL (see [History](History-and-the-Commit-Graph#links-to-issues-and-pull-requests)). Clicking the number opens the issue without checking out the branch.
- A branch checked out in another worktree is marked as such. See [Worktrees & Submodules](Worktrees-and-Submodules).
- If switching would overwrite uncommitted changes, Git refuses and the app says **Uncommitted changes would be overwritten. Commit or stash them first.** [Stashes & Tags](Stashes-and-Tags) covers stashing.

## Remote branches

Checking out a remote branch from the Remote group or the branch dropdown (for example `origin/fix/login`) creates or reuses a local branch that tracks it (`fix/login`), rather than leaving you on a detached commit. This works for remotes whose names contain a `/`, such as `team/origin`.

## Creating a branch

The new-branch form is also a **GitFlow** helper: choose **Start feature**, **Start release** or **Start hotfix** instead of a plain branch, and it prefixes the name (`feature/`, `release/`, `hotfix/`) and checks it out. Features and releases start from `develop` when there is one, otherwise the default branch; hotfixes start from the default branch.

With [host integration](Host-Integration) or an [issue tracker](Issues-and-Trackers#issue-trackers) on, a plain branch can be named after an issue assigned to you. Choose **From an issue** under the name field to list your open issues, then pick one: the name becomes `123-short-title`, `PROJ-123-short-title` or `OP#123-short-title`, so the branch links to the issue and its hover card shows the title. The list is asked of the host the first time you open it and kept until the next refresh.

## Merging and rebasing

- **Merge into current** merges the selected branch into the branch you're on. When it can, Git moves your branch forward (a fast-forward) rather than making a merge commit.
- **Merge into current (no fast-forward)** always makes a merge commit, so the history shows where the branch was merged even when a fast-forward was possible.
- **Squash into current** stages all of the branch's changes as one change, without committing. Commit them yourself; the commit message starts out listing the squashed commits.
- If the branch is already merged, the app says **Already up to date. Nothing to merge.**
- A shortcut merges the default branch, such as `main`, into the current branch.
- When the default branch is behind its upstream, **Merge *main* into current** warns first: pull it to include the latest work, or choose **Merge anyway**.
- Rebase moves the current branch onto another branch's tip.

## Upstreams

**Set upstream…** picks the remote branch a branch tracks, and **Unset upstream** removes it, both without pushing. A branch's upstream is what pull, push, and the ahead/behind counts use.

## Keeping a branch local

Right-click a branch and choose **Keep local** to stop it being pushed by accident: an experiment, or work that isn't ready to be seen. A small disk marks it in the sidebar and the header.

While it's on, Current Client holds back anything that would send the branch: **Push**, **Push and set upstream**, **Force-push**, **Push all** for a stack it's in, creating a pull request or merge request from it, and pushing a tag whose commits only it has. Each says why and offers **Allow pushing**, which is on the branch's menu too. If the push then fails or is cancelled, the branch is kept local again. Opening the host's own page for a new request pushes nothing, so there it only says why.

- It holds back this app only. `git push` in a terminal still works.
- What was already pushed stays on the remote.
- Merge the branch into another, or start one from it, and pushing that one sends its commits. The push preview says how many.
- In a repository with submodules that Git pushes along, a push that would take along new commits in a submodule with a branch kept local is stopped. Push those from the submodule first.
- The mark is kept in this repository's own Git configuration on this computer. It follows a rename and goes when the branch is deleted. **Undo** after a deletion brings it back, and a branch created from [Recover](Undo-and-Recovering-Work) later needs marking again.

## Deleting a branch

Deleting a branch with unmerged commits asks you to confirm a force delete. Either way, **Undo** appears right after, and recreates the branch at its old tip. It lasts until another branch is deleted. To recover a branch later, see [Undo & Recovering Work](Undo-and-Recovering-Work).

To remove a branch from its remote, right-click it and choose **Delete *upstream* on remote…** (for example **Delete origin/feature/login on remote…**), or right-click a remote branch in the branch dropdown and choose **Delete on remote…**. It always asks first.

## Cleaning up merged branches

Branches merged on a host with a squash or a rebase don't look merged to Git, so they pile up locally. The broom icon in the Branches header, **Clean up merged branches**, lists the local branches whose work is already on the default branch, squash and rebase merges included.

- **Why each is listed:** **Merged into origin/main**, or, with host integration on, the pull request or merge request it was merged as.
- **Which branches are checked:** those with an upstream. A branch with commits newer than what was merged is marked **Newer commits** and starts unselected, as do long-lived names such as `develop`, `staging` and `production`. A branch checked out in another worktree isn't listed.
- **Deleting:** pick the ones to delete and choose **Delete N branches**. If the checked-out branch is among them, the default branch is checked out and pulled first.
- **Undo:** the same **Undo** as for a single deletion recreates all of them at their old tips.
- **In a partial clone,** squash and rebase merges aren't found, since that takes files the clone leaves out. Only a branch whose commits are all in the default branch is listed.

Building the list never contacts the host. What it knows about merged changes comes from the last refresh.

## Comparing branches

**Compare with current** opens a comparison of two branches: pick any two refs to see the changed files and each one's diff, without checking anything out.

## Conflict warnings

A warning badge appears on any local branch that would conflict with your current branch if merged. Hover it to see which files would conflict. When remote branches would, the **Remote branches** header says how many. A remote branch last committed to more than 90 days before the repository's newest branch isn't checked; every local branch is. A branch that touches the same files but would still merge cleanly isn't flagged. In a partial clone no branch is checked, since merging would fetch the files the clone leaves out.

> This prediction needs Git 2.38 or later. On older Git versions it's hidden, and the rest of the app works as usual (its own minimum is Git 2.23).

## Switching back puts you where you were

Each branch keeps its own place in Changes: the selected file, how far its diff was scrolled, and your draft commit message. Switch away for a moment and come back, even from a terminal, and they return. A branch you haven't been on yet starts with what you had, so a draft follows you to a new branch made to commit it on, and stays on the branch you wrote it on too. This lasts until the app closes or the branch is deleted, and nothing is written to the repository.

## Branch review

**Branch review**, from the table button in the Branches sidebar or Go to anything, lists every local branch in one grid: how far it's ahead and behind its upstream and the default branch, whether it's merged (including squash merges), its last commit and author, and its pull request when a host is on. Click a column to sort by it, and filter to **Merged**, **Stale** (no commit in 30 days) or **Unpushed**.

Tick branches and **Delete** them together. The current branch, the default branch and a branch in a worktree can't be ticked. An unmerged branch asks first, and **Undo** in the sidebar puts them all back.

## Rebasing onto another branch

Right-click a branch and choose **Rebase current onto…** to see what will happen before anything moves:

- The commits that will move, oldest first.
- Any commit predicted to stop on a conflict, with its files. This needs Git 2.40 or newer.
- Commits that will drop because they're already applied there, and merge commits that won't be kept.
- Whether pushing afterward needs a force push, which always uses `--force-with-lease`.
- The equivalent Git command.

**Rebase** runs it, or **Cancel** changes nothing. A rebase that stops on a conflict shows the conflict banner with **Continue** and **Abort**, and **Undo** takes a finished rebase back.

## Stacked branches

Work as a chain of branches, each built on the one below. In a branch's menu, **New stacked branch…** starts one on top of it, and **Stack current on this** adds the checked-out branch. The **Stacks** section lists each chain, and marks a layer **Behind** when the one below it has changed, **Merged** when its work is in its parent, or **Gone** if the branch was deleted.

**Restack** shows what each layer would do and rebases the ones that need it, moving their own commits only. It works after amending the bottom branch or merging it, by squash too, once the base branch is pulled. A merged layer leaves the stack.

If a layer conflicts, it stops with the usual banner. Finish or abort it, then **Restack** again for the layers above. **Undo restack** puts every branch back, unless one has changed since. The ordinary **Undo** doesn't cover a restack.

**Push all** pushes each layer that isn't merged with `--force-with-lease`. If someone else has pushed to a layer since your last fetch, the push stops, and on servers that allow it none of the layers are pushed.

Stacks are remembered by the app on this computer. Nothing about them is stored in the repository or sent anywhere.

## Related

- **[Read through](Read-Through):** **Read through**, in a branch's menu, opens every file the branch changes against its target, to read before it goes anywhere.
- **[Conflict grid](Conflict-Grid):** which branches would conflict with each other, from **Conflict grid** in Branch review or from Go to anything.
- **[Pull requests](Pull-Requests-and-Reviews#markers-on-branches):** a branch whose upstream has a pull request or merge request shows a square marker with its number, and with [host integration](Host-Integration) on, its state and CI result. Click it to open it on the host.
