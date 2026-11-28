# Read Through

Read through opens a branch, worktree or pull request to read file by file before it goes anywhere.

It is for a large change, whoever or whatever wrote it: your own branch before a pull request, or what an agent did in a worktree. It works with host integration off, and nothing is fetched or pushed.

## Opening it

- **A branch or remote branch:** its context menu in the Branches sidebar.
- **The current branch:** Go to anything, **Read through**.
- **A worktree:** the book button on its row in Worktrees, or its context menu.
- **A pull request or merge request:** **Read through** on its page, when its head is on this computer. **Check out locally** brings it here.

## What's compared

Every file that changed since the branch left its target, as of your last fetch. The target is the default branch, the branch below for a [stacked branch](Branches), or a pull request's own target. Choose another at the top.

Where the branch is checked out, here or in a worktree, **Uncommitted changes** includes what isn't committed yet. Untracked files of 10 MB or more are left out, and the overview says how many. Another worktree isn't watched, so changes there show when you come back to the window or press **Refresh**.

## The overview

Totals by status, file type and kind (tests, generated files, lockfiles), and your notes, then **Worth a second look**, **Rewritten along the way** and **Structure**, in two columns in a wide window. The list groups files by folder, with a test after the code it's for.

## Worth a second look

Below the totals, facts about the whole change, each with why it's there: the same checks as [what's staged](Committing-Changes) when you commit. Click one to open its file, on its line where it has one, in the old version for something removed. A secret added in one commit and removed in a later one is listed too, since it's still in what you push; past 500 commits only the total change is read. They're facts, not a score, and nothing is blocked. Turn any off in **Settings → Git → Worth a second look**.

## Rewritten along the way

Next, **Rewritten along the way** shows where the change redid its own work: lines one commit wrote and a later commit in the same change changed or removed. When an agent writes something and rewrites it two commits later, that's where to read most carefully.

- **Rewritten** in the totals gives the lines and their share of everything written.
- **By commit** has a bar for each commit, its height the lines that commit redid, with the count above and the short hash below. Point at one for its subject.
- **By file** ranks files by rewritten lines, with a bar of what was kept and what was rewritten, and how many commits touched it. Click one to open it.
- In the file list, a file with rework shows **↺** and its count.

A line deleted and added back unchanged in the same commit, apart from indentation, was moved, and doesn't count. Neither do blank lines, or lines written before the change began. Only commits are read, so uncommitted changes aren't counted, and a change of more than 300 commits counts its newest 300. Nothing shows when nothing was rewritten.

## Structure

Last, **Structure** shows what the change does to the code's structure before any lines:

- **The folders it touches,** with new ones and gone ones marked, drawn with the links between folders it adds (**+**) or removes (**−**, dashed). Links come from the same languages as Explore's Structure.
- **Read first:** the change's folders that its other folders use, and files much of the code uses.
- **Skim:** lockfiles, generated files, renames with nothing else changed, and folders with a few lines.

A folder opens its files alone in the list, with **Show all** to go back. A large restructure, more than 20 links or 14 folders, is listed rather than drawn. In a partial clone, and in languages Structure doesn't read, it shows folders only.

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
