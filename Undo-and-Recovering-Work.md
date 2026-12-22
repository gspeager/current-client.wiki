# Undo & Recovering Work

Undo takes back the last Git operation. Reflog brings back older commits, and Recover brings back discarded work.

## Undo last operation

**Undo** is in the header, under **Tools** in the Toolbox at the bottom of the sidebar, and in Go to anything. The header button's tooltip names what it will undo, such as "Undo commit 2e37208". It reverses whatever most recently moved your branch: a commit, amend, merge, pull, rebase, reset, cherry-pick, revert, or branch switch.

- The confirmation says what will happen, with the equivalent Git command (for example, "Same as `git reset --soft <sha>`").
- If undoing would remove a commit that's already been pushed, the confirmation is marked destructive.
- Undo can be undone: running it twice in a row redoes your last operation.

Undo reads Git's reflog, so it works for the last operation however it was run, including in a terminal and after a restart. It isn't available during a merge, rebase, cherry-pick or revert, and anything other than a commit or amend needs a clean working tree first. If `HEAD` moves between the confirmation and the click, it stops.

## The Reflog panel

For anything before the last operation, **Reflog** (under Tools in the Toolbox) opens a sheet of the last 200 places `HEAD` has been, on any branch, each with the commit it moved to. **Recover** on an entry asks for a branch name, then creates and checks out a branch at that point. Its **More actions** button offers everything a commit in History does: Check out, Branch here, Cherry-pick, Revert, Fixup into this commit, Reset to here…, Export patch, Add note…, Copy SHA.

## Undoing a branch delete

Deleting a branch shows its own **Undo** beside the delete action, which recreates the branch at its old tip. It lasts until another branch is deleted. To get a deleted branch back later, use **Recover**, or the Reflog panel if it was checked out.

## Recover discarded work

Undo takes back Git operations. **Recover** in the Toolbox (**Recover discarded work** in Go to anything) takes back uncommitted work.

Before a discard, checkout, stash, hard reset or undo that Current Client runs, and before it settles conflicts by rule or takes that back, it saves your tracked and untracked changes as a snapshot. Ignored files aren't included, and untracked files of 10 MB or more are left out, which the list says. Each snapshot shows its time, branch and the action that took it, with **Restore** for all of it or **Restore one file**. Restoring first saves what it overwrites, so it can be taken back too.

Force-pushing, or deleting a branch whose commits nothing else reaches, keeps those commits too. Recover has **Create branch** to get them back.

Snapshots stay on this computer. They're never pushed or shown as branches. **Settings → Git → Snapshots kept** sets how many each repository keeps, and they're deleted when you remove the repository from the recent list. Work done in a terminal outside the app isn't covered.
