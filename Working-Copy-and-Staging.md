# Working Copy & Staging

The **Working Copy** tab is where you review and stage changes before committing.

## Layout

A file list sits on the left (switch between a flat list or a folder tree, and filter by typing), with the diff for the selected file on the right. Files are grouped into **Staged** and **Unstaged** sections; during a merge or rebase, a **Conflicted** section appears too. A file can appear in both Staged and Unstaged at once if you've staged part of it and kept editing.

## Staging and unstaging

- Click a file's checkbox to stage or unstage it.
- **Stage all** / **Unstage all** act on an entire section. This button is intentionally not offered for conflicted files — conflicts need to be resolved, not mass-staged.
- Select multiple files with Shift-click (range) or Ctrl/Cmd-click, then right-click for a group action: stage, unstage, export as a patch, copy paths, or discard.
- With a file open, press **Space** to toggle staging without touching the mouse.

## Right-click actions on a file

- Stage / unstage
- Copy path
- View file history
- View blame (tracked files only — see [Blame & Bisect](Blame-and-Bisect))
- Add to `.gitignore`, or add its extension to `.gitignore` (untracked files only)
- Discard changes
- Open in your configured external diff tool

## Discarding changes

Discard behaves differently depending on the file's state, to avoid surprises:

- **Untracked files** are removed entirely (`git clean`).
- **Tracked files** only drop the unstaged edit — anything already staged is kept.

Discarding is destructive and always asks for confirmation first.

## Exporting patches

You can export the whole working tree, or just a selection of files, as a patch file — useful for sharing a change without committing or pushing it.

## Staying in sync

The file list refreshes automatically when files change on disk, and there's a manual refresh button if you'd rather control it yourself.

For how the diff itself works, see **[The Diff Viewer](The-Diff-Viewer)**.
