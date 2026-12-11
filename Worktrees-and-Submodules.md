# Worktrees & Submodules

A worktree is a second folder with its own branch checked out, sharing one repository. Submodules are repositories nested inside this one. Each has a section in the sidebar.

## Worktrees

With worktrees, several branches are checked out at once, such as a fix on `main` while a feature is half done, without stashing or switching.

- The **Worktrees** section lists the repository's worktrees and the branch each has checked out.
- **Add worktree** checks out an existing branch, or a new one you name, in a new folder. The folder goes next to your repository by default, named after the repository and the branch; a different parent folder can be chosen.
- **Open** opens a worktree as its own repository tab.
- **Remove…** deletes a worktree's folder after confirming, and asks again if it has uncommitted changes, which are lost. It isn't offered for the main worktree, the one that's open, or a locked one. Its commits and branches stay in the repository. If the folder is already gone, the worktree is forgotten.

A branch checked out in one worktree can't be checked out in another. The branch list marks those branches and opens the worktree in place of checking one out. To delete such a branch, remove its worktree first.

The [worktree board](Worktree-Board-and-Tasks) shows every worktree side by side, with what each has changed and which would collide.

## Submodules

A submodule is another repository included inside yours at a specific commit. The **Submodules** section appears only in repositories that have them.

- Each submodule shows its path, and its state when it needs attention: **not initialised**, **different commit** (it's checked out at a commit other than the one your repository records), or **conflicted**.
- **Update** checks a submodule out at the commit your repository records, initializing it (and any submodules inside it) first if needed. **Update all** does every one. Updating can be canceled.
- **Open** opens a submodule as its own repository tab.

When a commit or your working copy changes which commit a submodule points to, its diff lists the commits it moved between, instead of two commit hashes.

## Git LFS

Files stored with [Git LFS](https://git-lfs.com) are labeled **LFS** in Changes, and their diffs show the size change instead of the pointer text Git stores. If Git LFS isn't installed, the diff says so. See [The Diff Viewer](The-Diff-Viewer).
