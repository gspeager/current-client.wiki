# Handoff & Read Through

The **Handoff** tab shows a branch's whole change against the branch it will merge into, for reading what an agent or a coworker wrote before it goes to peers. **Read through** is where you read it, file by file. Everything is worked out on this computer: merges are done in memory, and nothing is fetched or pushed.

## Handoff

Open **Handoff** from its tab, between Explore and Releases, or from Go to anything (**⌘K**/**Ctrl+K**). Its toolbar says what's compared:

- The branch — any local branch, starting on the current one. A branch checked out in another worktree is marked **· worktree**, and a worktree with no branch is listed by its folder, marked **· detached**.
- **against** — the target, such as `develop`. Until you choose one, it's the branch this one is stacked on, or the default branch.
- **Branch**, **Committed** and **Uncommitted** — where the branch is checked out, look at all of it, only what's committed, or only what isn't committed yet, such as an agent's work in progress. **Uncommitted** is compared with the last commit.
- **↑** and **↓** — commits ahead of and behind the target.

The views beside them all show the same branch and target:

- **Summary** — where the change stands; see below.
- **Files** — Read through.
- **Map** — the code map of what changed. See [Explore](Explore).
- **Structure** — the folders the change touches, and the links between them it adds or removes.
- **Worktrees** — the worktree board. See [Worktrees & Submodules](Worktrees-and-Submodules).
- **Conflicts** — the conflict grid, of which branches would conflict with which.

**Map** and **Structure** need a branch, and show uncommitted work only for the branch checked out in this window.

### Summary

The top line has the files changed, the lines added and removed, and the commits ahead and behind. Beside it is how much is read, such as `12 of 40 read`; click it to start reading. Below:

- **Where it changed** — folder by folder, in the code map's colors, with each folder's lines and how many of its files are read, and the file to read first. **Structure** opens the view.
- **How it was built** — a bar for each commit, oldest first, as tall as the lines it wrote, with what later commits rewrote marked at its foot. Rest the pointer on a bar for its subject and counts.
- **Checks** — uncommitted files; whether it merges cleanly into the target, or how many files would conflict; conflicts with other branches; the tasks' last results; facts worth a second look; and the other worktrees in flight, and whether any collide with this one. A check with more to see opens the view that shows it.

## Opening Read through

Read through opens in Handoff, on **Files**. Open it from:

- **Read through** in a branch's or remote branch's menu, or a worktree's menu, in the Nav Pane.
- **Read through** in a pull request's or merge request's details, when its head is on this computer.
- **Read through** and the current branch's name, in Go to anything.
- The book button in History's toolbar, for the branch History shows.
- The status bar. Once the current branch has commits of its own, it says how much is read, such as `12 of 40 read · 3 again`. Click it.
- A column of the worktree board, which says the same for its worktree.

The form to create a pull request or merge request says how much of the branch is read, too.

Read through compares the change with where it left its target, as of the last fetch: the default branch, or its parent when it's stacked. Where the branch is checked out, uncommitted changes are included.

## Reading

Files are listed by folder, with tests beside their code, under **Overview**. Select a file for its diff.

- Tick **Read**, on the file's row or in the diff's toolbar, once you've read it. **Next unread** moves to the next file you haven't.
- **Mark all as read** marks the whole change.
- A file marked **↺** with a number had that many lines rewritten along the way; see below.

A file's tick clears when it changes again. Ticks follow the content, not the commits: a rebase that leaves a file as it was leaves its tick.

### Since last read

Once something is read, **Whole change** and **Since last read** appear above the list. **Since last read** lists only what isn't read yet and the files that changed again. Each of those is marked **again**, and its diff shows only the lines that changed since you read it, uncommitted ones included. **Show the whole change** shows the file's whole diff again.

After a rebase, an amend or a merge of the target, the content is compared. What you read is first brought onto the new base, so a commit that only moved and the target's own changes don't show as new. Where what you read doesn't merge with the new base, the file says so, and the base's changes are among the lines shown. A change that was undone shows too.

The status bar's `3 again` counts the files changed since you read them.

## The overview

**Overview** comes first, under a line of totals: files, lines added and removed, and counts by status and kind. Each part folds to a line saying what it holds, and opens itself when there's something to look at. With **Since last read** on, the parts still cover the whole change, and say **Whole change**.

- **Read first** — the folders the rest of the change uses and the files much of the code uses, so you meet them before what depends on them. Under **Skim**: lockfiles, generated files, files renamed without changes, and folders with only a few lines, each with why on hover. Choosing a folder lists only its files, with **Show all** to list them all again.
- **Worth a second look** — see below.
- **Would conflict** — the files that would conflict if the change, uncommitted work included, were merged into its target, and where it's checked out, with other branches. It needs Git 2.38 or newer.
- **Tasks** — where the change is checked out, each task's last result in that worktree and whether it ran on the code as it is now, with the checklist's tasks that haven't run there. Tasks run from Tasks, not here.
- **Rewritten along the way** — the lines one commit wrote and a later commit in the same change changed or removed, files ranked by what was rewritten. When agents write code, it's where to read most carefully. Moved lines, blank lines and lines from before the change don't count, and only commits are read. Each file here is marked **↺** in the list.
- **Notes** — every note on the change.

## Notes

Add a note to a file with **Add note** in its diff's toolbar, or to a line with the button that appears in the gutter beside it. A note on a line is marked **Outdated** once that line changes.

The overview lists every note with its file and line; select one to go there. **Copy review notes** copies them as a list, each with its file and line, which reads as plain text and as Markdown.

When you create a pull request or merge request for the branch, its notes are listed under **Review notes, only on this computer**. None is chosen to start with: tick the ones you want and **Add to description**.

## Worth a second look

Read through lists facts about the whole change worth a second look. Rest the pointer on one for what it says and why it's there, and select it to open its file at its line. Handoff's summary counts them.

- **Secret-looking strings** — matched with [gitleaks](https://github.com/gitleaks/gitleaks)'s rules, never shown in full. A secret added in one commit and removed in a later one is found too, since it's still in what you push. Commits are read one by one up to 500; past that, only the total change is, and the list says so.
- **Conflict markers** left in.
- **Files over 10 MB.**
- **Lockfile out of step with its manifest.**
- **New dependencies** — each package a manifest lists that it didn't before, on the line that adds it: `package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml` and `requirements*.txt`. A version bump isn't new, and neither is a `go.mod` line marked `// indirect`. Nothing is looked up online.
- **Sweeping changes to generated files.**
- **Fewer tests** — tests removed, and not added back elsewhere in the change.
- **Tests skipped** — a test marked to skip, such as `it.skip` or `t.Skip`, or one marked to run alone, such as `.only`, which skips the rest.
- **Test expectations changed with the code** — when the change edits code, each assertion or expected value it removes or rewrites in a test, on its old line, such as `expect(total).toBe(30)` or `want := 30`. A test may pass because it changed, not the code. A change to tests alone has none.
- **Checkers silenced** — a directive added to quiet a linter or type checker, such as `eslint-disable`, `@ts-ignore`, `nolint` or `# noqa`.
- **Placeholders left in** — an added `TODO`, `FIXME`, `XXX` or `HACK` comment, and code that stops for lack of an implementation, such as `throw new Error('Not implemented')`, `raise NotImplementedError` or `todo!()`. Documentation and generated files are left out.
- **CI files** — such as `.github/workflows/` or `.gitlab-ci.yml`, which decide what runs on every push, and with which secrets.
- **Agent instructions** — such as `AGENTS.md`, `CLAUDE.md` or `.cursor/`, which coding agents follow.
- **Database migrations.**
- **What a package exports** — names a Go package, or a JavaScript or TypeScript package's index, now exports or no longer exports.

A long list stops at 100, shared among the kinds that match, and says how many more there are. Nothing is blocked. Each kind can be turned off in **Settings → Git → Worth a second look**, which turns it off for what's staged as well (see [Committing Changes](Committing-Changes#staged-changes-report)).

## What's kept, and where

What you've read is kept on this computer, uncommitted work included, and is never pushed. It isn't one of Recover's snapshots. Notes are kept outside the repository, in the app's own file, and Go to anything's **Notes** lists them with your other [private notes](History-and-the-Commit-Graph#private-notes).
