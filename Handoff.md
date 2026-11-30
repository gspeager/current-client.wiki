# Handoff

The **Handoff** tab is where a branch is read before it goes to your peers: what an agent did in a worktree, or what a coworker pushed, against the branch it will merge into. Everything about that change is in one place: a summary, the files to read, where it changed, the other worktrees and what would conflict. Peer review comes later, in [Pull Requests & Reviews](Pull-Requests-and-Reviews).

It works with host integration off. Merges are in memory, and nothing is fetched or pushed.

## Choosing what to read

Across the top:

- **The branch,** the current one to start with. Worktrees with no branch are listed too, and a branch checked out in another worktree says **worktree**.
- **Branch**, **Committed** or **Uncommitted,** where the branch is checked out, here or in a worktree. **Branch** is everything, uncommitted work included. **Committed** leaves uncommitted work out. **Uncommitted** is only what isn't committed yet, since the last commit: what an agent has done before anything is committed.
- **Against,** the branch it's compared with: the default branch, as of your last fetch, or the branch below for a [stacked branch](Branches). Choose another in **Compare with**. **↑** and **↓** count the commits it's ahead of and behind it.
- **The view:** Summary, Files, Map, Structure, Worktrees or Conflicts.

Everything below follows what's chosen here.

## Summary

- **The headline:** files changed, lines added and removed, the commits ahead and behind, and how many files are read, with a bar. Click it to read.
- **Where it changed:** the folders the change touches, in the colors [Explore](Explore) gives them, with how many of each folder's files are read, and which to read first. **Structure** opens the drawing.
- **How it was built:** a bar for each commit, oldest first, its height the lines it wrote, with the lines it rewrote of earlier commits' work marked on it. Point at one for its subject and counts.
- **Checks,** a line each: uncommitted files, whether it merges cleanly into its target, other branches it would conflict with, the last result of each task, anything [worth a second look](Read-Through#worth-a-second-look), and the other worktrees with how many collide with this one. One that needs a look opens its view.

## The views

- **Files** is [Read Through](Read-Through): every file, ticked as you read it, with notes.
- **Map** is Explore's code map of only what changed, and **Structure** Explore's structure with what changed marked, both for this branch against its target. For **Uncommitted**, they show the uncommitted work of the branch checked out here.
- **Worktrees** is the [worktree board](Worktree-Board-and-Tasks).
- **Conflicts** is the [Conflict grid](Conflict-Grid) of every branch.

## Opening it

The tab itself, or **Handoff** in Go to anything. Everything that opens Read through or the worktree board opens it here: a branch's or worktree's **Read through**, the status bar's reading count, History's **Read through**, a pull request whose head is on this computer, a note in Go to anything, and **Worktree board**.

What's chosen is kept while the repository is open.
