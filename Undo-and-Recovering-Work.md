# Undo & Recovering Work

Git rarely deletes anything right away, and Current Client gives you two ways to take advantage of that.

## Undo last operation

Found in the header, under **Tools** in the Toolbox at the bottom of the Nav Pane, and in Go to anything. The header button's tooltip names what it will undo, such as "Undo commit 2e37208". This reverses whatever most recently moved your branch: a commit, amend, merge, pull, rebase, reset, cherry-pick, revert, or branch switch.

- The confirmation explains what will happen in plain language, plus the equivalent Git command (for example, "Same as `git reset --soft <sha>`").
- If undoing would remove a commit that's already been pushed, the confirmation is styled as destructive to make that clear.
- Undo is itself something that can be undone — running it twice in a row effectively redoes your last operation.

This only works for operations Current Client itself just performed, and only while the branch hasn't moved again since.

## The Reflog panel

For anything older, or from outside the app, **Reflog** (under Tools in the Toolbox) opens a sheet of your branch's last 200 HEAD movements, each with the commit it moved to. Any entry can be **Recovered**: pick a new branch name, and Current Client creates and checks out a branch at that exact point. Its **More actions** button offers everything a commit in History does — Check out, Branch here, Cherry-pick, Revert, Reset to here…, Export patch, Copy SHA. Unlike "Undo last operation," this works at any time — even after restarting the app.

## Undoing a branch delete

Deleting a branch shows its own inline **Undo** right next to the delete action, which recreates the branch at its previous tip. This one is session-only — it won't survive an app restart, so use the Reflog panel instead if you need to recover a deleted branch later.

## Recover discarded work

Undo takes back Git operations. **Recover**, in the Toolbox or Go to anything, takes back uncommitted work.

Before a discard, checkout, stash, hard reset or undo that Current Client runs, it saves your tracked and untracked changes as a snapshot. Ignored files aren't included, and untracked files of 10 MB or more are left out, which the list says. Each snapshot shows its time, branch and the action that took it, with **Restore** for all of it or **Restore one file**. Restoring first saves what it overwrites, so it can be taken back too.

Force-pushing, or deleting a branch whose commits nothing else reaches, keeps those commits too. Recover has **Create branch** to get them back.

Snapshots stay on this computer. They're never pushed or shown as branches. **Settings → Git → Snapshots kept** sets how many each repository keeps, and they're deleted when you remove the repository from the recent list. Work done in a terminal outside the app isn't covered.
