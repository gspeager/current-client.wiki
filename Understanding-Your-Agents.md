# Understanding Your Agents

A coding agent writes a branch faster than anyone can read it. Current Client doesn't run agents or talk to them. It reads what they leave in the repository on your computer (worktrees, commits and uncommitted files) and shows it to you, so you know what changed before it's merged.

This page follows an agent's work from start to finish, and names the part of the app for each step.

## 1. Give each agent a worktree

Run each agent in its own [worktree](Worktrees-and-Submodules): a folder with its own branch, sharing the one repository. Agents then can't edit each other's files, and each one's work can be read on its own.

- **Add worktree** in the **Worktrees** section checks out a new branch, or one that exists, in a new folder.
- Start the agent in that folder. **Terminal** on the worktree's column of the board opens a shell there.
- Name the branch after the task, such as `agent/coupon-codes`. Later the name says what the work was for.

Then open the [worktree board](Worktree-Board-and-Tasks), from the columns button in Worktrees or Go to anything; it's a view of the [Handoff](Handoff) tab. It has a column for each worktree: its branch, its changed files and lines, the commits it's ahead of and behind the default branch, how much of it you've read, and **running** while its terminal has a process running.

## 2. Watch while they work

The board updates every few seconds while it's open, so one place shows every agent.

- **Collisions.** A file with a warning mark would conflict with another worktree, uncommitted work included, and a column says when its work would conflict with the default branch. The grid below the columns counts the files for every pair. When two agents are in the same file, stop one of them, or merge one before the other carries on, while the change is still small.
- **Test results.** In [Tasks](Worktree-Board-and-Tasks#tasks), tick **On board** beside your test command to show its last result in each column. A result belongs to the code it ran on, so when the agent changes a file after the tests ran, it says **out of date**. An agent that says it's finished, beside a result that's out of date, hasn't run the tests on what it handed over.
- **Where the work goes.** **Open** on a column opens that worktree as its own tab. There, **Explore → Timeline** on **Today** shows its commits as bubbles in a lane for each folder, with uncommitted changes as dashed circles at the **now** line. An agent working in folders the task never mentioned shows as a lane you didn't expect. **Explore → Changes** on uncommitted changes maps what it's edited so far, each file sized by its lines changed.

## 3. Read the change before it's merged

When an agent says it's done, open the [Handoff](Handoff) tab on its branch: pick it at the top, or use **Read through** on its column of the board, the book button on its row in Worktrees, a branch's context menu, or a pull request whose head is on your computer. Every file the change touches is there, against where its branch left the default branch, with uncommitted changes included. To see only what the agent did since its last commit, choose **Uncommitted**.

Start with **Summary**: the files and lines, which folders it touched, a bar for each commit, and a line each for whether it merges cleanly, its tasks, what's worth a second look and the other worktrees. [Reading an agent's work](Handoff#reading-an-agents-work) on the Handoff page goes through the checks in order. Then:

- **Structure** draws the folders the change touches and the links between folders it adds or removes. Did the agent stay where you expected? A new link from one folder to another is a design decision, made without anyone deciding it.
- **Files** is [Read through](Read-Through). Its overview starts with **Read first**, the folders the rest of the change uses, so you read them before what depends on them, and **Skim**: lockfiles, generated files, renames with nothing else changed, and small edits.
- **Worth a second look** lists facts worth checking, such as tests skipped or removed, test expectations changed with the code, checkers silenced, placeholders left in, a secret added (even one removed in a later commit, since it's still in what you push), new dependencies, CI files changed, and changes to agent instructions such as `AGENTS.md`. The full list is in [Committing Changes](Committing-Changes#staged-changes-report). Each opens its file on its line.
- **Would conflict** names the files that would conflict with its target, usually the default branch, and **Tasks** whether the tests ran on the code as it is now.
- **Rewritten along the way** counts the lines one commit wrote and a later commit in the same change changed or removed. Moved lines don't count. In the Summary's **How it was built**, a commit marked with rewritten lines is one where the agent redid its earlier work, and the files at the top of the section's list are where it took several tries. Read those most carefully.

Then read file by file. Tick each file once you've read it, and **Next unread** goes on to the next. **Add note** leaves a note on a file, or on one line from the button beside it.

## 4. Send it back, and read only what's new

- **Copy review notes** copies every note as text, each with its file and line. Paste them to the agent as its next instructions.
- When the agent has made its changes, **Since last read** shows only what's new to you: files you haven't read, and files that changed again, marked **again**, with only the lines that changed since you read them. A rebase or a merge of the default branch doesn't make what you've read new again.
- A note whose line changed is marked **Outdated**, with the line as it was. Check each one: the agent either fixed what the note was about or wrote over it.
- When you create a pull request in the app, its form lists your notes, and **Add to description** puts the ones you choose in it.

## 5. Before merging several at once

- The [Conflict grid](Conflict-Grid), from [Branch review](Branches#branch-review) (the table button in the Branches sidebar) or Go to anything, merges every pair of branches in memory and counts the files each pair would conflict in, listing the pairs that would conflict beside the grid. Nothing in your files or branches changes. Merge the branches that conflict with nothing first, then the rest one at a time.
- **Explore → Changes** for a branch since its base gives files predicted to conflict a red border. A tile opens that file in Read through.

## 6. After it's merged

- **Explore → Timeline** on **This week** or since a release shows what landed, commit by commit and folder by folder.
- The **code map**'s brightness shows where the commits of the last 30 or 90 days, a year, or all time went, and the slider steps through releases to see the code grow.
- If a merge went wrong, [Undo](Undo-and-Recovering-Work) shows what will move before it puts it back, and Recover has the working tree saved before any discard, checkout or reset.

## Getting better work from your agents

What you see here shows where your instructions to an agent were missing something:

- **The same fact keeps coming up under Worth a second look.** Write the rule into the agent's instructions, such as "fix failing tests, don't skip them". Read through lists any change to `AGENTS.md` or similar files too, so an agent editing its own instructions doesn't go unnoticed.
- **A lot is rewritten in one folder.** The task or the context for that part of the code was unclear. Say more about it, or give it to the agent as a smaller task of its own.
- **Structure shows links you didn't want.** Put the boundary in the instructions, such as "the frontend doesn't import from the server code".
- **Worktrees keep colliding on the same files.** The tasks overlap. Split them by folder, or run them one after another.
- **A long Read through.** Smaller tasks make shorter changes, and a short change gets read properly.
- **Ask agents to commit after each step.** Rewritten along the way only reads commits, and Timeline only adds what's uncommitted now. A commit per step shows how the agent got there, not only where it ended.

## What it doesn't do

Current Client doesn't start, stop or prompt agents, and sends nothing to them or to any service. It doesn't know which agent wrote what, beyond the commit author and the worktree it was written in. Uncommitted states between commits aren't kept, so work an agent wrote and threw away before committing leaves no trace.
