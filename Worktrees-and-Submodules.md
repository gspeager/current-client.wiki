# Worktrees & Submodules

Both have their own sections in the Nav Pane.

## Worktrees

A worktree is an extra folder with a different branch checked out, sharing the same repository. It lets you work on several branches at once — say, a fix on `main` while a feature is half done — without stashing or switching.

- The **Worktrees** section lists the repository's worktrees and the branch each has checked out.
- **Add worktree** checks out an existing branch, or a new one you name, in a new folder. The folder goes next to your repository by default, named after the repository and the branch; you can choose a different parent folder.
- **Open** opens a worktree as its own repository tab.
- **Read through** opens everything the worktree's branch changes, uncommitted work included, in [Handoff & Read Through](Handoff-and-Read-Through).
- **Remove** deletes a worktree's folder, after confirming. Its commits and branches stay in the repository. If the folder is already gone, the worktree is simply forgotten.

A branch checked out in one worktree can't be checked out in another. The branch list marks those branches, and trying to check one out says it's checked out in another worktree.

## Worktree board

**Worktree board**, the columns button in the Worktrees section's header or in Go to anything, shows every worktree side by side. It opens in the **Handoff** tab as its **Worktrees** view and fills the window; columns that don't fit scroll sideways. **New worktree** at the top adds another.

Each worktree has a column with:

- Its folder name and its branch, or **detached** and the commit. **current**, **locked** and **missing** mark the worktree you're in, a locked one, and one whose folder is gone.
- **running** while a process is running in its [terminal panel](Getting-Started#the-terminal-panel).
- How many files are changed, with lines added and removed, or **No changes**.
- Commits ahead (↑) and behind (↓) the default branch, or **Base branch** on the worktree that has it checked out.
- **Would conflict with *main* in N files** when merging its work, uncommitted included, into the default branch would conflict.
- How much of its change has been read, such as `12 of 40 read · 3 again`. Click it for its Read through.
- The tasks ticked **On board** in Tasks, each with its last result in that worktree and a button to run or stop it there. See [Running the project's commands](Getting-Started#running-the-projects-commands).
- Its changed files, the ones that collide first.

The buttons at the top of a column open its Read through, open it as a repository tab, and open a terminal in it.

Below the columns, **Collisions** is a grid of every pair of worktrees, uncommitted work included: a dot where two would merge cleanly, and the number of files where they'd conflict. Pairs that would conflict are listed beside it with their files. In a column, a file that collides is marked with a warning sign; hover it for which worktrees, or the default branch, it collides with. A colliding file that's committed on the branch, not changed in the folder, is listed too. Predicting collisions needs Git 2.38 or newer and isn't done in a partial clone; the board says so in their place.

The board reads every worktree again while it's open, so edits, commits and checkouts show up on their own. Up to 20 worktrees get a column, and the board says how many more there are. Reading takes no lock, so it never holds up Git in your terminals, and it leaves nothing in the repository. Nothing is started and nothing is contacted: a task runs only when you click its run button, after the same approval as in Tasks.

## Submodules

A submodule is another repository included inside yours at a specific commit. The **Submodules** section appears only in repositories that have them.

- Each submodule shows its path, and its state when it needs attention: **not initialised**, **different commit** (it's checked out at a commit other than the one your repository records), or **conflicted**.
- **Update** checks a submodule out at the commit your repository records, initialising it (and any submodules inside it) first if needed. **Update all** does every one. Updating can be cancelled.
- **Open** opens a submodule as its own repository tab.

When a commit or your working copy changes which commit a submodule points to, its diff lists the commits it moved between, instead of two commit hashes.

## Git LFS

Files stored with [Git LFS](https://git-lfs.com) are labelled **LFS** in Changes, and their diffs show the size change instead of the pointer text Git stores. If Git LFS isn't installed, the diff says so. See [The Diff Viewer](The-Diff-Viewer).
