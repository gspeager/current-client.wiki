# Branches

The branch list lives in the Nav Pane, and also as a dropdown from the header's branch breadcrumb.

## Basics

- **Click** a branch to check it out.
- **Right-click** for: Checkout, Merge into current, Rebase current onto, Compare with current, Rename, Delete.
- Each branch shows ahead/behind counts against its upstream and when it was last committed to.

## Creating a branch

The new-branch widget also doubles as a **GitFlow** helper: choose "Start feature," "Start release," or "Start hotfix" instead of a plain branch, and it automatically prefixes the name (`feature/`, `release/`, `hotfix/`) and checks it out.

## Merging and rebasing

- "Merge into current" merges the selected branch into whatever branch you're on.
- A shortcut merges your default branch (e.g. `main`) into the current branch directly.
- If the branch you're merging is itself behind its own upstream, you'll be warned before proceeding, with the option to pull first or merge anyway.
- Rebase moves the current branch onto another branch's tip.

## Deleting a branch

Deleting a branch with unmerged commits is blocked by default; you'll be asked to confirm a force delete. Either way, an inline **Undo** appears right after deletion to recreate the branch at its previous tip — this undo only lasts for your current session. For a permanent recovery option (including after restarting the app), see **[Undo & Recovering Work](Undo-and-Recovering-Work)**.

## Comparing branches

"Compare with current" opens a two-branch comparison: pick any two refs and see the changed files with a full diff for each, without checking anything out.

## Conflict warnings

A small warning triangle appears next to any local branch that would conflict with your current branch if merged — hover it to see which files would conflict. Remote-tracking branches that would conflict are also called out separately. A branch touching the same files that would still merge cleanly is *not* flagged.

> This prediction needs Git 2.38 or later. On older Git versions it's simply hidden — the rest of the app still works normally (its own minimum is Git 2.23).
