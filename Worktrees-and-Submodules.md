# Worktrees & Submodules

Both have their own sections in the Nav Pane.

## Worktrees

A worktree is an extra folder with a different branch checked out, sharing the same repository. It lets you work on several branches at once — say, a fix on `main` while a feature is half done — without stashing or switching.

- The **Worktrees** section lists the repository's worktrees and the branch each has checked out.
- **Add worktree** checks out an existing branch, or a new one you name, in a new folder. The folder goes next to your repository by default, named after the repository and the branch; you can choose a different parent folder.
- **Open** opens a worktree as its own repository tab.
- **Remove** deletes a worktree's folder, after confirming. Its commits and branches stay in the repository. If the folder is already gone, the worktree is simply forgotten.

A branch checked out in one worktree can't be checked out in another. The branch list marks those branches, and trying to check one out says it's checked out in another worktree.

## Worktree board

**Worktree board**, from the columns button in the Worktrees section or Go to anything, shows every worktree side by side:

- **Its branch, changed files and lines,** and the commits it's ahead of and behind the default branch. The base worktree's column says **Base branch** instead.
- **running,** when a process is running in its terminal.
- **What collides.** A file marked with a warning would conflict with another worktree, uncommitted work included; point at the mark for which. A colliding file that's only in committed work has a dot, **Committed**. Below the columns, a grid laid out as the [Conflict grid](Branches#conflict-grid) has every pair, with **·** for none and a number for how many files, and the pairs that would conflict beside it. Open a pair for its files.
- **Read through**, **Open** and **Terminal**, the buttons beside a column's name, go to that worktree, and **New worktree** adds one.

The board fills the window. Columns that don't fit scroll sideways, with how many more are on each side. A long file list ends with how many more files there are.

Tick **On board** beside a task in **Tasks** to show its last result in each column: whether it passed and how long ago, such as **Passed · 3m**, and whether that's on the code as it is now. Run or stop it from the column.

It updates every few seconds while it's open, less often in a very large repository. Up to 20 worktrees are shown. Untracked files over 10 MB aren't counted, and the column says so. Collisions need Git 2.38 or newer, and aren't predicted in a partial clone, where merging would fetch. Reading the board takes no lock in a worktree and changes nothing.

## Submodules

A submodule is another repository included inside yours at a specific commit. The **Submodules** section appears only in repositories that have them.

- Each submodule shows its path, and its state when it needs attention: **not initialised**, **different commit** (it's checked out at a commit other than the one your repository records), or **conflicted**.
- **Update** checks a submodule out at the commit your repository records, initialising it (and any submodules inside it) first if needed. **Update all** does every one. Updating can be cancelled.
- **Open** opens a submodule as its own repository tab.

When a commit or your working copy changes which commit a submodule points to, its diff lists the commits it moved between, instead of two commit hashes.

## Git LFS

Files stored with [Git LFS](https://git-lfs.com) are labelled **LFS** in Changes, and their diffs show the size change instead of the pointer text Git stores. If Git LFS isn't installed, the diff says so. See [The Diff Viewer](The-Diff-Viewer).
