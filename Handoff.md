# Handoff

The **Handoff** tab is where a branch is read before it goes to your peers: what an agent did in a worktree, or what a coworker pushed, against the branch it will merge into. Everything about that change is in one place: a summary, the files to read, where it changed, the other worktrees and what would conflict. Peer review comes later, in [Pull Requests & Reviews](Pull-Requests-and-Reviews).

It works with host integration off. Merges are in memory, and nothing is fetched or pushed.

## Reading an agent's work

An agent can write a branch faster than anyone can read it. Handoff is the order to read it in, from the agent's first round to the pull request:

1. **See what it did since its last commit.** While an agent works in a [worktree](Worktrees-and-Submodules), choose its branch and **Uncommitted**. Only what isn't committed yet is listed, against its own last commit: what this round changed, before it's committed and before it's mixed with the rest. **Summary** shows the files, the folders and anything worth a second look, and **Files** reads them. Commit it, or send the agent back.
2. **Check where the branch stands.** Choose **Branch** for everything against the branch it will merge into, such as `develop`. Read **Summary**'s checks from the top:
   - **Merge** says whether it merges cleanly into its target. A conflict opens the files.
   - **Other branches** names the branches it would conflict with, and **Worktrees** the other agents working on the same files. Merge or stop one of them while the change is small.
   - **Tasks** says whether your tests ran on the code as it is now. **out of date** means they ran on something else.
   - **Second look** counts anything [worth a second look](Read-Through#worth-a-second-look), such as skipped tests, changed test expectations, silenced checkers, placeholders, secrets, new dependencies, CI files and agent instructions.
3. **Look at the shape before the lines.** **Where it changed** lists the folders, largest first, and which to read first. **Structure** draws the links between folders the change adds or removes: a new link is a design decision nobody made. **How it was built** marks the commits that redid earlier work; that's where the agent took several tries.
4. **Read it file by file.** **Files** is [Read through](Read-Through). Its overview opens what needs a look: findings, conflicts, failed tasks. Tick each file as you read it, and add notes to a file or a line.
5. **Send it back, then read only what's new.** **Copy review notes** gives the agent its next instructions, each with its file and line. When it's done, **Since last read** in Files shows only what's new: files not read yet, and files that changed again with only their new lines.
6. **Hand it on.** When everything is read, merges cleanly and the tasks are current, create the pull request. Its form says how much of the branch you've read, and **Add to description** puts your notes in it. From there it's your peers' turn, in [Pull Requests & Reviews](Pull-Requests-and-Reviews).

The same order works for a coworker's branch: fetch, choose it, and start at step 2.

## Choosing what to read

Across the top:

- **The branch,** the current one to start with. Worktrees with no branch are listed too, and a branch checked out in another worktree says **worktree**.
- **Branch**, **Committed** or **Uncommitted,** where the branch is checked out, here or in a worktree. **Branch** is everything, uncommitted work included. **Committed** leaves uncommitted work out. **Uncommitted** is only what isn't committed yet, since the last commit: what an agent has done before anything is committed.
- **Against,** the branch it's compared with: the default branch, as of your last fetch, or the branch below for a [stacked branch](Branches#stacked-branches). Choose another in **Compare with**. **↑** and **↓** count the commits it's ahead of and behind it.
- **The view:** Summary, Files, Map, Structure, Worktrees or Conflicts.

Everything below follows what's chosen here.

## Summary

- **The headline:** files changed, lines added and removed, the commits ahead and behind, how many lines are [moved code](Read-Through#moved-code), and how many files are read, with a bar. Click it to read.
- **Where it changed:** the folders the change touches, in the colors [Explore](Explore) gives them, with how many of each folder's files are read, and which to read first. **Structure** opens the drawing.
- **How it was built:** a bar for each commit, oldest first, its height the lines it wrote, with the lines it rewrote of earlier commits' work marked on it. Point at one for its subject and counts.
- **Checks,** a line each: uncommitted files, whether it merges cleanly into its target, other branches it would conflict with, the last result of each task, anything [worth a second look](Read-Through#worth-a-second-look), and the other worktrees with how many collide with this one. One that needs a look opens its view.

## The views

- **Files** is [Read Through](Read-Through): every file, ticked as you read it, with notes.
- **Map** is Explore's code map of only what changed, and **Structure** Explore's structure with what changed marked, both for this branch against its target. They include uncommitted work for the branch checked out in this window, and **Uncommitted** shows only that. A branch checked out in another worktree shows its commits; open the worktree as its own tab for its uncommitted work.
- **Worktrees** is the [worktree board](Worktree-Board-and-Tasks).
- **Conflicts** is the [Conflict grid](Conflict-Grid) of every branch.

## Opening it

The tab itself, or **Handoff** in Go to anything. Everything that opens Read through or the worktree board opens it here: a branch's or worktree's **Read through**, the status bar's reading count, History's **Read through**, a pull request whose head is on this computer, a note in Go to anything, **Read through** *branch* in Go to anything, a tile in Explore's **Changes** for a branch, and **Worktree board**.

What's chosen is kept while the repository is open.
