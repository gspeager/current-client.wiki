# Changes & Staging

The **Changes** tab lists what has changed, to review and stage before committing.

## Layout

The file list is on the left, as a flat list or a folder tree, with a filter box. The selected file's diff is on the right. Files are grouped into **Staged** and **Unstaged**, with **Conflicted** during a merge or rebase, when **Staged** becomes **Resolved**. A file is in both Staged and Unstaged when part of it is staged, or it was edited after staging.

Changes opens the first changed file straight away: a conflicted one if there is one, then unstaged, then staged. When the open file is staged, discarded or committed, the next file in its list opens.

When the repository has a `CODEOWNERS` file (in `.github/`, `.gitlab/`, `docs/` or the root), each changed file with owners shows a people icon after the path that names them on hover, and the diff's header lists them in full. The file is read from your working tree with your host's matching rules: GitHub's, or GitLab's with its sections, optional sections and approval counts. Nothing is asked of the host.

**Open in external tool**, in the diff header, opens the file in the diff tool set in your Git config (`diff.tool` or `merge.tool`).

**Expand diff** hides the file list so the diff runs across to the sidebar for long or wide changes. **Show file list** brings it back.

## Staging and unstaging

- Click a file's checkbox to stage or unstage it. Its row is highlighted for a moment where it lands.
- **Stage all** and **Unstage all** act on a whole section. Conflicted files have no **Stage all**: resolve them one at a time.
- Select multiple files with Shift-click (everything between two clicks) or Ctrl/Cmd-click (one file at a time), then right-click for a group action: stage, unstage, stash, export as a patch, copy paths, or discard.
- A selection can span both Staged and Unstaged. Then the group actions are stash, export as a patch, and copy paths; staging and unstaging need a selection within one section, and discarding a selection within Unstaged.
- With a file open, press **Space** to stage or unstage it.

## Right-click actions on a file

Right-click a file, or use its **More actions** button:

- Stage / unstage
- Stash (this file only)
- Copy path
- **File history** and **Blame** (tracked files only; see [Blame & Bisect](Blame-and-Bisect))
- **Add note…** or **Edit note…**
- Add to `.gitignore`, or add its extension to `.gitignore` (untracked files only)
- **Discard** (unstaged changes)

## Staging single lines

To stage only some of a hunk's lines, click their line numbers in the diff, then use the hunk's **Stage** button. See [The Diff Viewer](The-Diff-Viewer#staging-single-lines).

## Fixing up an earlier commit

A change to lines you wrote earlier on the branch, such as after a review comment, often belongs in the commit that wrote them. When every line a hunk changes or removes was last written by one unpushed commit on this branch, the hunk names that commit once the diff is up.

- **Fixup into** the commit's hash commits just that hunk, as a fixup of it. Everything else stays as it was, staged or not.
- **Fix up hunks…**, under the file list, lists every such hunk in the unstaged files with its commit, or in the staged ones while a staged file is open. It reads the first 200 files. Untick any to leave out, then make one fixup for each commit.
- **Tidy up history…** is offered in the same place once fixups are waiting, and folds them in. See [Tidy up history](History-and-the-Commit-Graph#tidy-up-history).

Nothing is offered when there's doubt: a hunk that only adds lines, or changes lines from more than one commit, or ones older than the branch, already pushed or only staged. The same goes for a branch with a merge in it, which Tidy up history can't rewrite, and for two commits with the same subject, since a fixup names its commit by that. In a partial clone nothing is offered at all, as finding who wrote a line can mean a download.

## Stashing some files

Right-click a file, or a selection of files across Staged and Unstaged, and choose **Stash** to shelve only those, leaving everything else as it is. Other staged files stay staged and out of the stash. See [Stashes & Tags](Stashes-and-Tags).

## Discarding changes

What Discard does depends on the file:

- **Untracked files** are removed entirely (`git clean`).
- **Tracked files** only drop the unstaged edit. Anything already staged is kept.

Discard always asks first, and saves a snapshot to [Recover](Undo-and-Recovering-Work#recover-discarded-work) before it changes anything.

## Exporting patches

**Export patch** saves the working tree, or a selection of files, as a patch file. It shares a change without committing or pushing it.

## Staying in sync

The file list refreshes when files change on disk. The refresh button above it reloads it by hand.

For how the diff itself works, see **[The Diff Viewer](The-Diff-Viewer)**.
