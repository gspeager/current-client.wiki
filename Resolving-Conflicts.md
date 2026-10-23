# Resolving Conflicts

Whenever a merge, rebase, cherry-pick, revert, or `git am` leaves conflicts, the app switches into that mode — you don't need to go looking for it:

- A banner across the top says what is happening ("Merging feature into main"), how many files are still conflicted, and lists them as clickable chips — clicking one opens it in Changes. **Abort** is there too.
- The repository chip in the header and the checked-out branch in the sidebar read **merging** (or rebasing, cherry-picking, reverting); the branch coming in reads **incoming**.
- The Changes tab counts the conflicted files.
- The commit composer becomes the **merge commit**: its message is the one Git prepared, and its button is **Continue merge**. It stays disabled, saying how many files are still conflicted, until every file is resolved.

## Resolving a conflict

Files are grouped as **Conflicted** and **Resolved** in Changes; a resolved file moves to the second group already staged for the merge commit. Open a conflicted one, then use the buttons above its diff, or right-click it in the list:

- **Mark resolved** marks the file resolved once you've edited it. If it still has conflict markers, it asks before marking it.
- **Keep main's version** or **Keep feature-x's version** resolves the whole file with one side, named by branch, and marks it resolved. The other side's changes to that file are discarded, so it asks first. During a rebase the branch you're rebasing onto and the branch being rebased are named the same way, so you don't have to remember which one Git calls "ours". If one side deleted the file, its button says **Keep it deleted, as in main**. This works for binary files too.
- **Open in editor** opens that file in your editor at its first conflict marker.

Once every conflicted file is resolved, **Continue merge** in the composer becomes enabled. Edit the message if you like, then continue; the operation finishes with that message.

## Backing out

If you'd rather not go through with the operation, **Abort** returns the repository to exactly the state it was in before the operation started. Because this discards the in-progress merge/rebase entirely, it always asks for confirmation.
