# Worktree Board & Tasks

The worktree board shows every [worktree](Worktrees-and-Submodules) of a repository side by side: what each has changed, which would collide, and the last result of a task in each. Tasks runs the project's own commands in the terminal panel, and a result says when the code has changed since it ran.

## Worktree board

**Worktree board**, from the columns button in the Worktrees section or Go to anything, opens the **Worktrees** view of the [Handoff](Handoff) tab. It has a column for each worktree:

- **Its branch, changed files and lines,** and the commits it's ahead of and behind the default branch. The base worktree's column says **Base branch** instead.
- **running,** when a process is running in its terminal.
- **How much is read,** such as **12 of 40 read**, for its [Read through](Read-Through) against the default branch. Click it to read. The base worktree's column doesn't have one.
- **Would conflict with** the default branch, when its work, uncommitted included, would conflict if merged there, with the files on pointing.
- **What collides.** A file marked with a warning would conflict with another worktree, uncommitted work included; point at the mark for which. A colliding file that's only in committed work has a dot, **Committed**. Below the columns, a grid laid out as the [Conflict grid](Conflict-Grid) has every pair, with **·** for none and a number for how many files, and the pairs that would conflict beside it. Open a pair for its files.
- **Read through**, **Open** and **Terminal**, the buttons beside a column's name, go to that worktree, and **New worktree** adds one.

The board fills the tab. Columns that don't fit scroll sideways, with how many more are on each side. A long file list ends with how many more files there are.

Tick **On board** beside a task in **Tasks** to show its last result in each column: whether it passed and how long ago, such as **Passed · 3m**, and whether that's on the code as it is now. Run or stop it from the column.

### What it reads, and its limits

The board updates every few seconds while it's open, less often in a very large repository. Up to 20 worktrees are shown. Untracked files of 10 MB or more aren't counted, and the column says so. Collisions need Git 2.38 or newer, and aren't predicted in a partial clone, where merging would fetch. Reading the board takes no lock in a worktree and changes nothing.

## Tasks

**Tasks**, in the terminal panel or Go to anything, lists the commands it finds in a Taskfile, Makefile, npm scripts and `go test`, plus any you add. **Run** one, or choose **Run …** in Go to anything, to see its output, exit status and how long it took, with **Stop** while it runs. Output stays in memory until the app closes.

### A result belongs to the code it ran on

When a file changes, the result says **out of date**, and when the edit is undone it's current again. If files changed while it ran, it says so and names them: run it again, or have Git ignore what the task writes. An edit made and undone while it runs isn't noticed. Ignored files, such as installed dependencies, aren't counted, nor is uncommitted work inside submodules or an untracked file over 10 MB. Results last until the app closes.

### Nothing runs on its own

The first time, the command and folder are shown for you to approve, and again whenever the file it comes from changes. A command you add is there in every worktree of the repository. An approval holds in every worktree, and it asks again only where the command or its file differs. Scripts that the command itself runs aren't compared, and those can differ between branches.

Tick **On commit** or **On push** on a command to run it alongside each commit or push. The commit or push goes ahead either way, a failure shows a warning, and no Git hooks are installed. A command not approved yet isn't run then, and Tasks names it.

Your organization can turn the terminal and Tasks off in `policy.json`.

## The terminal panel

Tasks run in the terminal panel, a shell docked under the repository. It has its own page: [The Terminal Panel](The-Terminal-Panel).
