# Branches

The branch list lives in the Nav Pane, and also as a dropdown from the header's branch breadcrumb.

The Nav Pane's list is in three groups: **Checked out** (the current branch, with `HEAD`, its ahead/behind counts and when it was last committed to), **Local** with a count, and **Remote** with a count, closed until you open it. A filter box above them narrows both lists. A branch that would conflict with the current one carries a **conflicts** badge (hover it for the files); when a remote branch would, the Remote header says how many.

## Basics

- **Double-click** a branch, or press **Enter** on it, to check it out.
- **Right-click**, or use the row's **More actions** button, for: Checkout, Merge into current, Merge into current (no fast-forward), Squash into current, Rebase current onto, Compare with current, Set upstream…, Unset upstream, Rename, and Delete — plus, for a branch with an upstream, Delete *upstream* on remote…
- Each branch shows ahead/behind counts against its upstream; hover a row for when it was last committed to.
- A branch named after an issue, such as `123-fix-login`, shows its number as a link to that issue on your Git host, built from the remote's URL (see [History](History-and-the-Commit-Graph#links-to-issues-and-merge-requests)). Clicking the number opens the issue without checking out the branch.
- A branch checked out in another worktree is marked as such — see [Worktrees & Submodules](Worktrees-and-Submodules).
- If switching would overwrite uncommitted changes, Git refuses and the app says **Uncommitted changes would be overwritten. Commit or stash them first.** — commit or [stash](Stashes-and-Tags) them, then switch.

## Remote branches

Checking out a remote branch from the Remote group or the branch dropdown (for example `origin/fix/login`) creates or reuses a local branch that tracks it (`fix/login`), rather than leaving you on a detached commit. This works for remotes whose names contain a `/`, such as `team/origin`.

## Creating a branch

The new-branch widget also doubles as a **GitFlow** helper: choose "Start feature," "Start release," or "Start hotfix" instead of a plain branch, and it automatically prefixes the name (`feature/`, `release/`, `hotfix/`) and checks it out.

With [host integration](Host-Integration) on, a plain branch can be named after an issue assigned to you. Choose **From an issue** under the name field to list your open issues, then pick one: the name becomes `123-short-title`, so the branch links to the issue and its hover card shows the title. The list is asked of the host the first time you open it and kept until the next refresh.

## Merging and rebasing

- "Merge into current" merges the selected branch into whatever branch you're on. When it can, Git simply moves your branch forward (a fast-forward) rather than making a merge commit.
- "Merge into current (no fast-forward)" always makes a merge commit, so the history shows where the branch was merged even when a fast-forward was possible.
- "Squash into current" stages all of the branch's changes as one change, without committing. Commit them yourself; the commit message starts out listing the squashed commits.
- If the branch is already merged, you'll see **Already up to date. Nothing to merge.**
- A shortcut merges your default branch (e.g. `main`) into the current branch directly.
- If the branch you're merging is itself behind its own upstream, you'll be warned before proceeding, with the option to pull first or merge anyway.
- Rebase moves the current branch onto another branch's tip.

## Upstreams

**Set upstream…** picks the remote branch a branch tracks, and **Unset upstream** removes it — both without pushing. A branch's upstream is what pull, push, and the ahead/behind counts use.

## Deleting a branch

Deleting a branch with unmerged commits is blocked by default; you'll be asked to confirm a force delete. Either way, an inline **Undo** appears right after deletion to recreate the branch at its previous tip — this undo only lasts for your current session. For a permanent recovery option (including after restarting the app), see **[Undo & Recovering Work](Undo-and-Recovering-Work)**.

To remove a branch from its remote, right-click it and choose **Delete *upstream* on remote…** (for example **Delete origin/feature/login on remote…**), or right-click a remote branch in the branch dropdown and choose **Delete on remote…**. It always asks for confirmation first.

## Cleaning up merged branches

Branches merged on a host with a squash or a rebase don't look merged to Git, so they pile up locally. The broom icon in the Branches header, **Clean up merged branches**, lists the local branches whose work is already on the default branch, squash and rebase merges included, each with why: **Merged into origin/main**, or, with host integration on, the merge request or pull request it was merged as. Branches with an upstream are considered; a branch with commits newer than what was merged is marked **Newer commits** and starts unselected. Pick the ones to delete and choose **Delete N branches**. If the branch you have checked out is among them, the default branch is checked out and pulled first. The same **Undo** as for a single deletion recreates all of them at their old tips. In a partial clone, squash and rebase merges aren't found, since that takes files the clone leaves out, and only a branch whose commits are all in the default branch is listed. Building the list never contacts the host; what it knows about merged changes comes from the last refresh.

## Comparing branches

"Compare with current" opens a two-branch comparison: pick any two refs and see the changed files with a full diff for each, without checking anything out.

## Conflict warnings

A **conflicts** badge appears on any local branch that would conflict with your current branch if merged — hover it to see which files would conflict. When remote branches would, the Remote group's header says how many. A remote branch last committed to more than 90 days before the repository's newest branch isn't checked; every local branch is. A branch touching the same files that would still merge cleanly is *not* flagged. In a partial clone no branch is checked, since merging would fetch the files the clone leaves out.

> This prediction needs Git 2.38 or later. On older Git versions it's simply hidden — the rest of the app still works normally (its own minimum is Git 2.23).

## Merge requests and pull requests

With [host integration](Host-Integration), a branch whose upstream has a merge request / pull request shows a square marker with its number after the branch name, and its state and CI result once the host is on. Click it to open the merge request on the host.

## Switching back puts you where you were

Each branch keeps its own place in Changes: the selected file, how far its diff was scrolled, and your draft commit message. Switch away for a moment and come back, even from a terminal, and they return. A branch you haven't been on yet starts with what you had, so a draft follows you to a new branch made to commit it on, and stays on the branch you wrote it on too. This lasts until the app closes or the branch is deleted, and nothing is written to the repository.

## Read through

**Read through**, in a branch's menu, opens every file the branch changes against its target, to read before it goes anywhere. See [Reading Through a Change](Reading-Through-a-Change).

## Branch review

**Branch review**, from the table button in the Branches sidebar or Go to anything, lists every local branch in one grid: how far it's ahead and behind its upstream and the default branch, whether it's merged (including squash merges), its last commit and author, and its pull request when a host is on. Click a column to sort by it, and filter to **Merged**, **Stale** (no commit in 30 days) or **Unpushed**.

Tick branches and **Delete** them together. The current branch, the default branch and a branch in a worktree can't be ticked. An unmerged branch asks first, and **Undo** in the sidebar puts them all back.

## Conflict grid

**Conflict grid**, from Branch review or Go to anything, shows which branches would conflict with each other. Every local branch that isn't merged is merged with every other in memory, so nothing in your files, your branches or the repository changes.

- A number is how many files would conflict, **·** is none, and **?** isn't checked yet. Above the grid, a total such as "12 of 66 pairs would conflict"; below it, a key.
- **Beside the grid,** every pair that would conflict, with how many files. Select a pair in either place and it opens to its files: open a file, or choose **Compare**, to see the two branches side by side.
- Pointing at a cell, or moving to it, traces its row and column, and the selected pair is outlined in both halves of the grid.
- **Only branches with a conflict** hides the rest.
- Branches come newest first, up to 40. Older ones, and ones that share no history with the others such as `gh-pages`, are left out and named below the grid.
- Branches years apart take long to merge, so it stops after a few seconds. **Check more** goes on.
- Only committed work counts. It needs Git 2.38 or newer, and covers 12 branches on Git 2.38 and 2.39. It isn't available in a partial clone, where merging would fetch.

Tab to the grid, move with the arrow keys, and press Enter to open a pair.

## Rebasing onto another branch

Right-click a branch and choose **Rebase current onto…** to see what will happen before anything moves:

- The commits that will move, oldest first.
- Any commit predicted to stop on a conflict, with its files. This needs Git 2.40 or newer.
- Commits that will drop because they're already applied there, and merge commits that won't be kept.
- Whether pushing afterwards needs a force push, which always uses `--force-with-lease`.
- The equivalent Git command.

**Rebase** runs it, or **Cancel** changes nothing. A rebase that stops on a conflict shows the conflict banner with **Continue** and **Abort**, and **Undo** takes a finished rebase back.
