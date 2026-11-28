# Getting Started

## Installing

Download the package for your system from the [Releases page](https://github.com/gspeager/current-client/releases): a DMG for macOS, an installer for Windows (x64 or ARM64), or an AppImage, `.deb`, or `.rpm` for Linux.

On Windows, Current Client installs to `C:\Program Files\Current Client`. Installing over 0.1.1 or earlier removes the old `C:\Program Files\Garrett Speager\Current Client` folder. The installer isn't code-signed yet, so Windows SmartScreen warns the first time you run it.

Current Client uses the Git already installed on your computer, version 2.23 or later. If it can't find one, it says so and offers **Download Git**, a way to point it at a Git you've installed elsewhere, and **Check again**. On a Mac, Git comes with Apple's Command Line Tools: without them, Current Client offers **Install Command Line Tools**, which opens Apple's installer (a few minutes), then **Check again**. A Git installed with Homebrew works too.

## Opening a repository

From the repository switcher you can:

- **Open** an existing repository with the native folder picker.
- **Initialize** a new repository in an empty or existing folder.
- **Clone** a repository by URL — pick a destination folder, then clone. Cloning can be cancelled mid-download. For a private repository you may need to sign in — see [Signing In to Remotes](Signing-In-to-Remotes).

Recently used repositories show up as cards with the repo name, path, current branch, ahead/behind counts, a dirty-changes indicator, and a small commit-activity sparkline. If a recent repository can't be found on disk anymore, its card is disabled and marked "Not found." You can remove any card from the list without deleting anything on disk.

## Working with multiple repositories

Open repositories appear as tabs across the top of the window. You can:

- Open another repository as a new tab.
- Drag tabs to reorder them.
- Close a tab (once more than one is open).

Each tab remembers its own state — the active view, selected file or commit, and an in-progress commit message — so switching tabs and restarting the app don't lose your place.

## The Open repository dialog

The **Open repository** dialog (the **+** in the header, **Open another…** in the repository list, or the welcome screen) has three tabs. **Open** lists your recent repositories as cards, with a filter box, a **Browse…** button for any folder, and a badge on the ones already open in a tab. **Clone** takes a URL, a destination folder and a folder name. **New** turns a folder into an empty repository. The footer shows the folder these dialogs start in, which is the default location in Settings.

## The main layout

- **Header bar** — repository tabs and the branch switcher, then **Fetch**, **Pull** and **Push**, each with a menu of its other forms, then Go to anything, Settings and your identity badge. Clicking the repository's name drops a list of recent repositories to switch to, with **Open another…** for the rest; clicking the branch drops the branch list.
- **Nav Pane** (left, collapsible) — the HEAD commit as a card at the top (click it to open the commit), one row for your branch's pull request under it (its summary when it has one; otherwise **Create…** or **Push to create** on a branch with commits beyond the default branch), then Branches, Stash, Tags, Remotes, Worktrees and Submodules (when the repository has any). Every section folds from its header and keeps its count and add button while closed; an empty section starts closed, and what you open or close is remembered per repository. At the bottom, the **Toolbox** holds **Open in** (Terminal, your file manager, your editor, and the host when the repository has one) and **Tools** (Undo, Reflog, Bisect, Apply patch, Hooks, and Maintenance); it starts open and folds like the other sections. Collapsed, the pane is a rail of the same sections and actions in the same order, with the Toolbox's at the bottom.
- **Main area** — the tabs **Changes** (with the count of changed files), **History**, **Pull requests** or **Merge requests** when host integration is on, then a divider, then **Activity** and **Releases**. A repository opens on Changes.
- **Status bar** (bottom) — current branch, when the repository was last fetched, the host line when integration is on, the repository's name (hover for its path, click to copy it), and Git/app version.

Every row in the Nav Pane (branches, stashes, tags, remotes, worktrees, submodules) has a right-click menu with all of its actions, including the ones its buttons show when you rest on it.

## Go to anything

Press **⌘K** (macOS) or **Ctrl+K** (Windows/Linux) anywhere in the app to open Go to anything — a palette for jumping to branches, other open or recent repositories, files, commits and tags, and for every feature by name, in groups:

- **Views** — Changes, History, Pull requests (or Merge requests), Issues, Activity, Releases, Inbox
- **Create** — New branch…, New issue…, New pull request…, New tag…
- **Release** — Release readiness (opens the Releases tab), Publish release…
- **Sync** — Fetch all remotes, Pull, Pull (merge), Pull (rebase), Push
- **Tools** — Standup…, Clean up merged branches, [Search in files](Search-in-Files), and the Toolbox's actions (Terminal panel, Undo last operation, Reflog, Bisect, Apply patch…, Git hooks)
- **Settings** — each Settings group by its name or what it holds, so `jira` finds Integrations and `theme` finds Appearance

**This repository** and **Open repositories**, at the top when more than one repository is open, choose where it looks for files, branches, commits and notes. With **Open repositories**, results from each other tab appear under **In** and its name as each one is searched, one after another. Choosing one switches to that repository's tab and opens it there: a file's history, a commit, a note, or a branch, which is checked out there first. Only files Git tracks are listed, commits come from each repository's current branch, and nothing is fetched. An action whose name starts with what you typed is listed above commits.

Synonyms work too: `pr` finds Pull requests, `todo` the Inbox, `release` the release entries. Entries that need a host integration appear only while one is on. When nothing matches, the palette offers Open Settings instead of a dead end.

## Opening from outside the app

- **From a terminal:** run `current-client` with a repository's path, such as `current-client .` for the folder you're in. If it's already running, that window opens the repository in a tab, or focuses the tab that has it. The `.deb` and `.rpm` install the command. Elsewhere, **Settings → Tools and folders → Terminal command → Install** adds it, after showing where: `~/.local/bin` on macOS and Linux (if that folder isn't on your `PATH`, Settings shows the line to add to your shell), and on Windows a folder of the app's own that it adds to your `PATH`, for new terminals. The command returns straight away. **Remove** takes it out.
- **From a link:** `current-client://open?path=/path/to/repo` does the same for a repository Current Client already knows. For any other, it shows the full path and asks first, because a repository's settings can run programs once Git reads it. A link never clones, runs anything or contacts anything, and network paths are refused.
- **From the file manager:** on Windows, right-click a folder and choose **Open in Current Client**. On Linux, use **Open With Other Application**. On macOS, drop a folder on the app's icon.

## Git hooks

**Hooks** in the Toolbox, or **Git hooks** in Go to anything, lists the hooks Git runs in this repository: the files in its hooks folder (where `core.hooksPath` points, if it's set), and with Git 2.54 or newer, hooks set in Git config, with the config they come from. Its switch turns a hook off without deleting it, and on again; a hook that's off says **Off**. On macOS and Linux that's the file's executable bit; on Windows the file is renamed with `.off`; a hook set in config gets `hook.<name>.enabled` in this repository's config.

- A folder set by a global `core.hooksPath` applies to every repository, and worktrees share their repository's hooks; the window says so.
- When the hooks folder is tracked in the repository (`.githooks`, say), switching a hook is a change to commit, and it asks first.
- A hook written by Husky, pre-commit or Lefthook says so, without a switch: turn it off in that tool, or the tool would write it back.

Current Client never runs a hook from this window.

## The terminal panel

**Ctrl+\`**, **Terminal** in the Toolbox, or **Terminal panel** in Go to anything, opens a shell docked under the current repository, started in its folder with Git on the `PATH`. On macOS and Linux it's your own shell. On Windows it's PowerShell, and **Settings → Tools and folders → Terminal shell** can choose Git Bash or Command Prompt.

Each repository tab has its own shells, and **+** adds another. A shell keeps running while its tab is in the background, with a mark on the tab. Closing a tab or quitting with a process still running asks first, and nothing is left running afterwards. A branch, commit or stash you make there shows up in the app. **Open Terminal** in the Toolbox still opens a separate window.

What you type and what appears stays in memory. It's never logged, written to disk or included in Diagnostics.

## Running the project's commands

**Tasks**, in the terminal panel or Go to anything, lists the commands it finds in a Taskfile, Makefile, npm scripts and `go test`, plus any you add. **Run** one, or choose **Run …** in Go to anything, to see its output, exit status and how long it took, with **Stop** while it runs. Output stays in memory until the app closes.

A result belongs to the code it ran on. When a file changes, it says **out of date**, and when the edit is undone it's current again. If files changed while it ran, it says so and names them: run it again, or have Git ignore what the task writes. An edit made and undone while it runs isn't noticed. Ignored files, such as installed dependencies, aren't counted, nor is uncommitted work inside submodules or an untracked file over 10 MB. Results last until the app closes.

A command you add is there in every worktree of the repository. Each worktree asks once before a command's first run there, since what it runs can differ between branches.

Nothing from a repository runs on its own. The first time, the command and folder are shown for you to approve, and again whenever the file it comes from changes.

Tick **On commit** or **On push** on a command to run it alongside each commit or push. The commit or push goes ahead either way, a failure shows a warning, and no Git hooks are installed.

## Stacked branches

Work as a chain of branches, each built on the one below. In a branch's menu, **New stacked branch…** starts one on top of it, and **Stack current on this** adds the checked-out branch. The **Stacks** section lists each chain, and marks a layer **Behind** when the one below it has changed, **Merged** when its work is in its parent, or **Gone** if the branch was deleted.

**Restack** shows what each layer would do and rebases the ones that need it, moving their own commits only. It works after amending the bottom branch or merging it, by squash too, once the base branch is pulled. A merged layer leaves the stack.

If a layer conflicts, it stops with the usual banner. Finish or abort it, then **Restack** again for the layers above. **Undo restack** puts every branch back, unless one has changed since. The ordinary **Undo** doesn't cover a restack.

**Push all** pushes each layer that isn't merged with `--force-with-lease`. If someone else has pushed to a layer since your last fetch, the push stops, and on servers that allow it none of the layers are pushed.

Stacks are remembered by the app on this computer. Nothing about them is stored in the repository or sent anywhere.
