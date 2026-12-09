# Remotes & Syncing

Current Client contacts a remote only when you fetch, pull or push, or when background fetching (off by default; see below) fetches for you. After a fetch or pull it also lists each remote's branches with `git ls-remote`, and refreshes host integration and issue trackers that are on. [Offline](Settings-and-Preferences#offline) stops all of it.

## Remotes panel

Listed in the sidebar, each remote shows its name and host (or, for a remote on disk, the end of its path) with per-remote **Fetch**, **Edit…** and **Remove…**. **+** in the section header adds a remote by name and URL. A **Fetch all** button appears once you have two or more remotes.

If a remote's URL has a password or token in it, the panel hides it: the row shows the host alone, and its tooltip and **Edit…** show `<token>` instead. Fetch, pull and push still use it. To change that URL in **Edit…**, replace `<token>` with the sign-in, or remove it to sign in through Git's credential helper (see [Signing In to Remotes](Signing-In-to-Remotes)).

**Certificate unchecked** beside a remote means Git doesn't check its server's certificate, because `http.sslVerify` is off for its address or `GIT_SSL_NO_VERIFY` is set. A server posing as the remote would go unnoticed. Hover it for the setting that turns the check off.

## Fetch, pull, push

- **Fetch** downloads new commits without touching your working copy or current branch. The header's **Fetch** button fetches `origin` (or your first remote); its menu has **Fetch and prune**, which also forgets remote branches that were deleted on the remote, and **Fetch all remotes**. Hover the button for when the repository was last fetched; the status bar says so too. To prune on every fetch, turn on **Prune on fetch** in Settings → Network.
- **Pull** brings your current branch up to date using its configured upstream, following your Git `pull.rebase` setting.
- **Pull with rebase** replays your local commits on top of the upstream instead of merging: Shift-click the header's Pull button, or choose **Pull (rebase)** from the menu beside it or in Go to anything.
- **Pull (merge)**, in the same menu and in Go to anything, merges the upstream into your branch whatever your `pull.rebase` setting says.
- **Push** uploads your commits, after a [preview](Push-Preview) of what it sends and where. If no upstream is set yet, it sets one. The Push menu has **Push tags**, **Set upstream…** and **Force-push (with lease)…**, which never overwrites commits someone else pushed since your last fetch; shift-clicking Push does the same. After pushing a branch with no pull request, a notice offers **Create pull request**; see [Pull Requests & Reviews](Pull-Requests-and-Reviews#after-a-push).
- All of these can be canceled mid-operation. Their progress and any error show in the tab of the repository they're for, and keep running if you switch to another tab.

If a remote needs you to sign in, see [Signing In to Remotes](Signing-In-to-Remotes).

The header's Pull and Push buttons show how many commits you're behind and ahead of your upstream: **Pull** turns amber while there is something to pull, and **Push** green while there is something to push. The keys are **⌘⇧T** / **Ctrl+Shift+T** for Fetch, **⌘⇧L** / **Ctrl+Shift+L** for Pull and **⌘⇧K** / **Ctrl+Shift+K** for Push.

If your branch and its upstream have both gained commits and `pull.rebase` isn't set, Git won't choose how to combine them. Current Client says the branch has diverged and offers **Pull (merge)** or **Pull (rebase)**.

## Force push, safely

Force-pushing always shows the [preview](Push-Preview#before-a-force-push) first, with the commits it takes off the remote and who wrote them. It then uses `--force-with-lease`, not a raw force push: if the remote branch is no longer at the commit the preview showed, it refuses and says so, rather than overwriting someone's work.

Shift-click the header's Push button to force-push. It always goes to your branch's configured upstream, even when that branch has a different name from your local one or is on a remote whose name contains a `/`.

With host integration on, the preview of a push or force-push to a branch the host protects names what the host forbids. See **[Host Integration](Host-Integration#protected-branches)**.

## Background fetching

Off by default. **Settings → Network → Background fetch** fetches all remotes of the open repository every 5, 15 or 30 minutes or every hour. Organization policy can lock it, and it waits while [Offline](Settings-and-Preferences#offline) is on.

## Common sync errors, explained

- Pushing when the remote has commits you don't have says to pull first, in place of Git's raw error.
- Pulling over uncommitted changes that would be overwritten says **Uncommitted changes would be overwritten. Commit or stash them first.**
- **Offline is on. Turn it off in Settings → Network to connect.** means the app's own [Offline](Settings-and-Preferences#offline) switch refused it. Nothing was sent.

## After a sync

The status bar says how the last action went, such as "Pushed main to origin/main" or "Fetched", in place of **Ready**. After a commit or pull, it also offers **Undo**. The message stays until the next action or a repository switch.

A failure appears above the view with Git's message:

- **Show Git output** under it opens the command that ran, its exit code and everything Git said, with **Copy** to paste it into a search or a bug report.
- Passwords in a remote's address, `http.extraheader` values and token-shaped text are masked first.
- The same is under a failure in a dialog or in the Toolbox.
- A failed fetch from the header says **Fetch failed** beside the buttons. Click it for Git's message and output, and click elsewhere or press Escape to close it.
