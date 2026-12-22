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

## Copying ignored files

A new worktree has only the files Git tracks, so `.env`, local settings and installed packages are missing from it. **Copy ignored files**, under **Add worktree**, brings along the ones you choose from the worktree that's open. The choice is remembered for the repository on this computer.

- **A list to share:** a `.worktreeinclude` file at the top of the repository, with the same patterns as `.gitignore`, chooses files for everyone. What it matches is listed with a check mark before anything is copied, and can be unchecked. A file Git tracks or doesn't ignore is never copied, even if it matches.
- **What's left out:** a file the new worktree already has, a file its branch doesn't ignore, a link that leads out of the new worktree, and on Windows a junction. Each is listed after the worktree is added.
- **Added by itself:** an ignored `.gitignore` in a folder above a chosen file, because it says what's ignored there.
- **If a copy fails,** what was copied of that file or folder is removed again. The worktree and the other copies stay.
- **Files with secrets,** such as `.env`, are then in two places, which is said when it happens. Removing the worktree deletes its copy.
- **Space:** on macOS (APFS), and on Linux with Btrfs or XFS, copies take next to no space until a file changes.
- **Installed packages** can hold full paths to where they were installed, as a Python environment's scripts do. Install those again in the new worktree instead of copying them.

## Running a setup task

**No setup task**, in the same form, can be changed to one of the repository's [tasks](Worktree-Board-and-Tasks#tasks), to run in the new worktree once its files are copied. For a command that isn't listed, such as `npm ci`, use **Add a command** in Tasks first. The choice is remembered for the repository on this computer, and nothing in a repository can make it.

- The command is shown for you to approve first, unless it and its file read just as they did when it was last approved in the repository.
- Its result is shown under **Worktrees**, with **Stop** while it runs. Anything it leaves running in the background counts, and Stop ends that too. Its output is in Tasks, in the new worktree.
- If the copy ran into a problem, the task isn't started. **Run** starts it.
- A worktree can't be removed while one of its tasks is running.

## Submodules

A submodule is another repository included inside yours at a specific commit. The **Submodules** section appears only in repositories that have them.

- Each submodule shows its path, and its state when it needs attention: **not initialised**, **different commit** (it's checked out at a commit other than the one your repository records), or **conflicted**.
- **Update** checks a submodule out at the commit your repository records, initializing it (and any submodules inside it) first if needed. **Update all** does every one. Updating can be canceled.
- **Open** opens a submodule as its own repository tab.

When a commit or your working copy changes which commit a submodule points to, its diff lists the commits it moved between, instead of two commit hashes.

## Git LFS

Files stored with [Git LFS](https://git-lfs.com) are labeled **LFS** in Changes, and their diffs show the size change instead of the pointer text Git stores. If Git LFS isn't installed, the diff says so. See [The Diff Viewer](The-Diff-Viewer).
