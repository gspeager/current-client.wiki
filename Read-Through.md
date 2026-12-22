# Read Through

Read through opens a branch, worktree or pull request to read file by file before it goes anywhere. It's the **Files** view of the [Handoff](Handoff) tab, which has the branch, its target and what's included across the top.

It is for a large change, whoever or whatever wrote it: your own branch before a pull request, or what an agent did in a worktree. It works with host integration off, and nothing is fetched or pushed.

## Opening it

Each of these opens the Handoff tab on **Files**:

- **A branch or remote branch:** its context menu in the Branches sidebar.
- **The current branch:** Go to anything, **Read through**, or the reading count in the status bar, such as **12 of 40 read · 3 again**, shown once the branch has commits of its own.
- **The branch History shows:** **Read through** in History's toolbar, the current branch under All branches.
- **A worktree:** the book button on its row in Worktrees, or its context menu.
- **A pull request or merge request:** **Read through** on its page, when its head is on this computer. **Check out locally** brings it here.

## What's compared

Every file that changed since the branch left its target, as of your last fetch. The target is the default branch, the branch below for a [stacked branch](Branches#stacked-branches), or a pull request's own target. Choose another in Handoff's **Compare with**.

Where the branch is checked out, here or in a worktree, uncommitted work is included. Handoff's **Committed** leaves it out, and **Uncommitted** shows only what isn't committed yet. Untracked files of 10 MB or more, and any past 100 MB in all, are left out, and the overview says how many. With **Uncommitted**, **Would conflict** and **Rewritten along the way** aren't shown. Another worktree isn't watched, so changes there show when you come back to the window or press **Refresh**.

## The overview

First, one line of totals: files, lines added and removed, and how many of each status and kind (tests, generated files, lockfiles). Then a section for each thing worth knowing, one line each, with what it holds beside its title. Click a section to open or close it. One that needs a look opens by itself, and one you open or close stays that way until the app quits, unless it comes to need a look or stops needing one. The list groups files by folder, with a test after the code it's for.

## Read first

The folders the rest of the change uses, so you read them before what depends on them, and files much of the code uses. **Skim** is one line of lockfiles, generated files, renames with nothing else changed, and folders with a few lines; point at one for why. A folder opens its files alone in the list, with **Show all** to go back. The folders and the links between them are drawn in Handoff's **Structure**.

## Worth a second look

Facts about the whole change: the same checks as [what's staged](Committing-Changes#staged-changes-report) when you commit. Each is one line, its file and line and its kind; point at it for what it found and why that's worth a look. Click one to open its file, on its line where it has one, in the old version for something removed. A secret added in one commit and removed in a later one is listed too, since it's still in what you push; past 500 commits only the total change is read. Past 100 findings, some of each kind are listed, with how many more there are. They're facts, not a score, and nothing is blocked. Opens by itself when there's anything. Turn any off in **Settings → Git → Worth a second look**.

## Would conflict

The files that would conflict if the change, uncommitted work included, were merged into its target, or **Merges into** the target **cleanly**. Where the branch is checked out, the other branches it would conflict with and their files too. Opens by itself when something conflicts with the target. Merges are in memory, against what was last fetched, and leave nothing behind. It needs Git 2.38 or newer, and isn't shown in a partial clone, where merging would fetch.

## Moved code

How much of the change is code that only moved, such as **412 lines moved, 3 changed**, uncommitted work included. Opened, it lists each two files something moved between, the most first; click one to see where it went, and follow the [link in the diff](The-Diff-Viewer#moved-code) back to where it was. In the file list, a file code moved into or out of has a mark, and pointing at it says how much. Closed to start, and not shown when nothing moved.

## Tasks

The last result of each of the worktree's [tasks](Worktree-Board-and-Tasks#tasks), and whether it ran on the code as it is now. Tasks ticked **On commit** or **On push** that haven't run there are listed as **not run here**. Its line says how many results are out of date, failed or passed. Opens by itself when one failed. Run them from Tasks.

## Rewritten along the way

Where the change redid its own work: lines one commit wrote and a later commit in the same change changed or removed. When an agent writes something and rewrites it two commits later, that's where to read most carefully. Closed to start.

- Its line gives the lines rewritten, of those written, and in how many files.
- Opened, it ranks files by rewritten lines, with a bar of what was kept and what was rewritten, and how many commits touched it. Click one to open it.
- In the file list, a file with rework shows **↺** and its count.
- Handoff's Summary has a bar for each commit, **How it was built**.

A line deleted and added back unchanged in the same commit, apart from indentation, was moved, and doesn't count. Neither do blank lines, or lines written before the change began. Only commits are read, so uncommitted changes aren't counted, and a change of more than 300 commits counts its newest 300. Nothing shows when nothing was rewritten.

## Notes

Your notes on the change, open to start, with **Copy review notes**. See [Notes to yourself](#notes-to-yourself).

## Ticking files as read

Tick a file once you've read it, in the list or above its diff. The top of the screen shows how far through you are, and **Next unread** goes to the next file. **Mark all as read** ticks every file. A file that changes again loses its tick and is marked **again**.

Ticks are kept per branch, or per worktree when no branch is checked out in it. They follow a renamed branch and go when the branch or worktree is deleted. They're kept as a ref of the app's own in your repository, so what you read survives a rebase; it isn't a branch and an ordinary push doesn't send it.

## Since last read

Once something is read, **Since last read** above the list shows only what's new: files not read yet, and files that changed again with the lines that changed since, uncommitted ones included. The overview's sections still cover the whole change, and say **Whole change**. Above such a file's diff, **Show the whole change** and **Show what changed since** go between the two. A change you read that has since been undone is listed as well.

A rebase, an amend or a merge of the target doesn't make a file new. What you read is first brought onto the new base, so the base's own changes aren't among what's shown. Where the two conflict, the file says so and the base's changes show too.

## Notes to yourself

**Add note**, above the diff, is for the whole file; **Save note** keeps it. For one line, use the button beside it, with the diff unified or lines wrapped. An added or deleted file is always shown unified. A note keeps the line it was written on: it moves with that line, and is marked **Outdated** when the line changes, with the line as it was.

**Copy review notes** copies them all as text, with file and line. Notes are kept in the app's own file, outside the repository. If the branch is deleted they stay, marked **Gone** under **Notes** in Go to anything.

When you create a pull request or merge request in the app, the form lists the branch's notes. Choose the ones you want and click **Add to description**. None is added unless you do.
