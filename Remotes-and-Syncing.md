# Remotes & Syncing

Current Client never contacts a remote on its own, only when you fetch, pull, or push, or ask it to check for updates in the background (off by default; see below).

## Remotes panel

Listed in the sidebar, each remote shows its name and host (or, for a remote on disk, the end of its path) with per-remote **Fetch**, **Edit**, and **Remove** actions. A **Fetch all** button appears once you have two or more remotes.

If a remote's URL has a password or token in it, the panel hides it: the row shows the host alone, and its tooltip and **Edit** show `<token>` instead. Fetch, pull and push still use it. To change that URL in **Edit**, replace `<token>` with the sign-in, or remove it to sign in through Git's credential helper (see [Signing In to Remotes](Signing-In-to-Remotes)).

## Fetch, pull, push

- **Fetch** downloads new commits without touching your working copy or current branch. The header's **Fetch** button fetches `origin` (or your first remote); its menu has **Fetch and prune**, which also forgets remote branches that were deleted on the remote, and **Fetch all remotes**. Hover the button for when the repository was last fetched; the status bar says so too. To prune on every fetch, turn on **Prune on fetch** in Settings → Network.
- **Pull** brings your current branch up to date using its configured upstream, following your Git `pull.rebase` setting.
- **Pull with rebase** replays your local commits on top of the upstream instead of merging: Shift-click the header's Pull button, or choose **Pull (rebase)** from the menu beside it or in Go to anything.
- **Pull (merge)**, in the same menu and in Go to anything, merges the upstream into your branch whatever your `pull.rebase` setting says.
- **Push** uploads your commits. If no upstream is set yet, you'll be asked to confirm and it's set for you automatically. The Push menu has **Push tags**, **Set upstream…** and **Force-push (with lease)…**, which asks first and never overwrites commits someone else pushed since your last fetch; shift-clicking Push does the same.
- All of these can be canceled mid-operation. Their progress and any error show in the tab of the repository they're for, and keep running if you switch to another tab.

If a remote needs you to sign in, see [Signing In to Remotes](Signing-In-to-Remotes).

The header's Pull and Push buttons show how many commits you're behind and ahead of your upstream: **Pull** turns amber while there is something to pull, and **Push** green while there is something to push.

If your branch and its upstream have both gained commits and `pull.rebase` isn't set, Git won't choose how to combine them. Current Client says the branch has diverged and offers **Pull (merge)** or **Pull (rebase)**.

## Force push, safely

Force push uses `--force-with-lease`, not a raw force push: if someone else has pushed since your last fetch, it refuses and tells you so, rather than silently overwriting their work. Force-pushing always shows a plain, explicit confirmation describing exactly what it will do.

Shift-click the header's Push button to force-push directly. It always goes to your branch's configured upstream, even when that branch has a different name from your local one or is on a remote whose name contains a `/`.

With host integration on, a push or force-push to a branch the host protects is confirmed first, naming what the host forbids. See **[Host Integration](Host-Integration#protected-branches)**.

## Background fetching

Off by default. Turn it on in Settings to have Current Client fetch automatically at an interval you choose (5, 15, 30, or 60 minutes).

## Common sync errors, explained

- Pushing with changes you don't have locally is translated into a plain "Pull first" message rather than a raw Git error.
- Pulling over uncommitted changes that would be overwritten says **Uncommitted changes would be overwritten. Commit or stash them first.**

## After a sync

The status bar says how the last action went, such as "Pushed main to origin/main" or "Fetched", in place of **Ready**. After a commit or pull, it also offers **Undo**. The message stays until the next action or a repository switch.

A failure appears above the view with Git's message:

- **Show Git output** under it opens the command that ran, its exit code and everything Git said, with **Copy** to paste it into a search or a bug report.
- Passwords in a remote's address, `http.extraheader` values and token-shaped text are masked first.
- The same is under a failure in a dialog or in the Toolbox.
- A failed fetch from the header says **Fetch failed** beside the buttons. Click it for Git's message and output, and click elsewhere or press Escape to close it.
