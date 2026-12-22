# Resolving Conflicts

When a merge, rebase, cherry-pick or revert stops on a conflict, the app shows what stopped, which files conflict, and each side by branch name.

The same happens when `git am` stops on one. While the operation is unfinished:

- A banner across the top says what is happening ("Merging feature into main"), how many files are still conflicted, and lists them as chips. Clicking one opens it in Changes. **Abort** is there too.
- The repository chip in the header and the checked-out branch in the sidebar read **merging** (or rebasing, cherry-picking, reverting, applying); the branch coming in reads **incoming**.
- The Changes tab counts the conflicted files.
- The commit composer becomes the **merge commit**: its message is the one Git prepared, and its button is **Continue merge**. It stays disabled, saying how many files are still conflicted, until every file is resolved.
- Checking out, creating a branch, Bisect, Undo in the Toolbox, and the header's Fetch / Pull / Push are dimmed until the operation is finished or aborted; hover one for why. The header's Undo says why when clicked.

## Resolving a conflict

Files are grouped as **Conflicted** and **Resolved** in Changes; a resolved file moves to the second group already staged for the merge commit. Open a conflicted one, then use the buttons above its diff, or right-click it in the list:

- **Mark resolved** marks the file resolved once its conflicts are settled, here or in your editor. If any are left, it asks before marking it.
- **Keep main's version** or **Keep feature-x's version** resolves the whole file with one side, named by branch, and marks it resolved. The other side's changes to that file are discarded, so it asks first. During a rebase the branch you're rebasing onto and the branch being rebased are named the same way, so you don't have to remember which one Git calls "ours". If one side deleted the file, its button says **Keep it deleted, as in main**; if only the other side added it, **Remove it, as in main**. This works for binary files too.
- **Open in editor** opens that file in your editor at its first conflict marker.

The conflicted file itself has three views, chosen above it: **Resolve**, where its conflicts are settled, and **Side by side** and **File**, which only show it. A file that can't be settled part by part, such as an image or one that a side deleted, has only the last two; use a **Keep** button for it.

## Conflict by conflict

**Resolve** shows each conflict in three columns: your branch's version, the result, and the incoming branch's version, with each side named after its branch. In a narrow window they're stacked. For each conflict:

- **Use main** and **Use feature-x** take one side. **Use both** takes the left side followed by the right one, and **Other way around** the reverse.
- The result can be typed in, whether or not a side was taken first. An empty result keeps nothing. If you take a side after typing, **Typed text** brings back what you typed.
- **Show base** shows what both sides started from.
- **Reset** leaves the conflict to be settled again.

The text between conflicts can be edited too. A long stretch is folded; click its line count to open it.

The header counts the conflicts left. Alt+↑ and Alt+↓, or F7 and Shift+F7, go from one to the next, and then 1 takes the left side, 2 the right one and 3 both.

Nothing is written to the file until you say so:

- **Save** writes what you've chosen so far into the file. It stays conflicted, and conflicts you haven't settled keep their markers.
- **Mark resolved** saves, then marks the file resolved. It asks first when conflicts or lines that look like conflict markers are left.

Until then your choices are kept while you look at other files or tabs, but not after the app closes. If something else changes the file in the meantime, your choices stay on screen but can't be saved over it. Copy what you need, then use **Read it again** to start from the file as it is now.

Once every conflicted file is resolved, **Continue merge** in the composer becomes enabled. Edit the message if you like, then continue; the operation finishes with that message.

### Conflicts that need no decision

Some conflicts can be settled by a fixed rule. The strip under the file list counts them ("4 of 6 conflicts need no decision"), and **Review…** lists each with its reason and both sides:

- Both sides made the same change, such as with different line endings.
- The sides differ only in whitespace at the start or end of lines, or in blank lines.
- The sides have the same imports in a different order.

Nothing is changed until you accept. Clear the box beside any you want to decide yourself, then **Accept** keeps your branch's lines for the rest and marks a file resolved once it has no conflicts left. The app takes a [snapshot](Undo-and-Recovering-Work) first, and **Undo** in the strip brings the conflicts back, the latest accepted first, until their files change again, the operation ends or the app closes.

In **Resolve**, the reason is shown on the conflict itself. There you also see where both sides only added lines, or have the same lines in a different order. The order may matter, so those aren't in the list.

Lockfiles and generated files are never proposed, because a text merge of them is often wrong. Differences in whitespace are proposed only for languages where it has no meaning, so not in Python, YAML, Makefiles or Markdown, nor in a file with a string that runs over several lines.

### Viewing the file

**Side by side** shows your branch's version on the left and the incoming branch's on the right, with only the lines that differ marked and each column numbered by that side's version of the file. **File** shows the file as it is on disk, conflict markers and all. A footer under either walks the conflict blocks ("Block 1 of 3", with previous and next; the same keys work here).

## Backing out

If you'd rather not go through with the operation, **Abort** returns the repository to the state it was in before the operation started. Because this discards the in-progress merge/rebase entirely, it always asks for confirmation.
