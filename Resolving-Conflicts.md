# Resolving Conflicts

Whenever a merge, rebase, cherry-pick, revert, or `git am` leaves conflicts, a banner appears across the top of the app — you don't need to go looking for it.

The banner tells you:

- **What operation** is in progress (merge, rebase, etc.)
- **Which files** are conflicted, as clickable chips — clicking one opens it directly in Working Copy

## Resolving a conflict

Conflicted files have their own **Conflicted** group in Working Copy. Open one, then use the buttons above its diff, or right-click it in the list:

- **Keep main's version** or **Keep feature-x's version** resolves the whole file with one side, named by branch, and marks it resolved. The other side's changes to that file are discarded, so it asks first. During a rebase the branch you're rebasing onto and the branch being rebased are named the same way, so you don't have to remember which one Git calls "ours". If one side deleted the file, its button says **Keep it deleted, as in main**. This works for binary files too.
- **Open in editor** opens that file in your editor at its first conflict marker.
- **Mark resolved** marks the file resolved once you've edited it. If it still has conflict markers, it asks before marking it.

Once every conflicted file is resolved, the banner's **Continue** button becomes enabled.

## Backing out

If you'd rather not go through with the operation, **Abort** returns the repository to exactly the state it was in before the operation started. Because this discards the in-progress merge/rebase entirely, it always asks for confirmation.
