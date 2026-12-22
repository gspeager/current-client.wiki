# Getting Started

## Installing

Download the package for your system from the [Releases page](https://github.com/gspeager/current-client/releases): a DMG for macOS, an installer for Windows (x64 or ARM64), or an AppImage, `.deb`, or `.rpm` for Linux.

On Windows, Current Client installs to `C:\Program Files\Current Client`. The installer isn't code-signed yet, so Windows SmartScreen warns the first time you run it.

Current Client uses the Git already installed on your computer, version 2.23 or later. If it can't find one, it says so and offers **Download Git**, **Set git executable path…** for a Git installed elsewhere, and **Check again**. On a Mac, Git comes with Apple's Command Line Tools: without them, Current Client offers **Install Command Line Tools**, which opens Apple's installer (a few minutes), then **Check again**. A Git installed with Homebrew works too.

## Opening a repository

The **Open repository** dialog (the **+** in the header, **Open another…** in the repository list, or the welcome screen) has three tabs:

- **Open** lists your recent repositories as cards, with a filter box, a **Browse…** button for any folder, and a badge on the ones already open in a tab.
- **Clone** takes a URL, a destination folder and a folder name. Cloning can be canceled mid-download. A private repository may ask you to sign in: see [Signing In to Remotes](Signing-In-to-Remotes).
- **New** turns a folder, empty or not, into a repository.

The footer shows the folder these dialogs start in, which is the default location in Settings.

A recent repository's card has its name, path, current branch, ahead and behind counts, a mark for uncommitted changes and a small sparkline of commit activity. If a recent repository can't be found on disk anymore, its card is disabled and marked **Not found**. Removing a card from the list deletes nothing on disk.

### Several repositories at once

Open repositories appear as tabs across the top of the window. Open another as a new tab, drag tabs to reorder them, and close one once more than one is open.

Each tab remembers its own state while the app is open: the active view, the selected file or commit, and a commit message in progress. After a restart, the same repositories reopen as tabs, each on Changes.

### From outside the app

- **From a terminal:** run `current-client` with a repository's path, such as `current-client .` for the folder you're in. If it's already running, that window opens the repository in a tab, or focuses the tab that has it. The `.deb` and `.rpm` install the command. Elsewhere, **Settings → Tools and folders → Terminal command → Install** adds it, after showing where: `~/.local/bin` on macOS and Linux (if that folder isn't on your `PATH`, Settings shows the line to add to your shell), and on Windows a folder of the app's own that it adds to your `PATH`, for new terminals. The command returns straight away. **Remove** takes it out.
- **Straight to a view:** `current-client history`, `blame`, `show` and `handoff` open the repository that holds the folder you're in, and go there:
  - `current-client history` shows the history, or a branch's or a file's with its name after it. A branch comes before a file of the same name; `./name` means the file.
  - `current-client blame <file>` shows who last changed each line.
  - `current-client show <commit>` shows the history from a commit on, with it selected. Name it by its ID, a tag or anything else Git takes for one.
  - `current-client handoff` opens Handoff for the branch that's checked out, or the one named after it.

  A script, an editor or an agent can run them too. What can't be found is said in the app. A folder with one of these names still opens with `current-client ./history`, and a link can't use them.
- **From a link:** `current-client://open?path=/path/to/repo` does the same for a repository Current Client already knows. For any other, it shows the full path and asks first, because a repository's settings can run programs once Git reads it. A link never clones, runs anything or contacts anything, and network paths are refused.
- **From the file manager:** on Windows, right-click a folder and choose **Open in Current Client**. On Linux, use **Open With Other Application**. On macOS, drop a folder on the app's icon.

## The main layout

- **Header bar**: the repository, its branch, and the sync buttons.
  - Repository tabs and the branch switcher come first. Clicking the repository's name drops a list of recent repositories to switch to, with **Open another…** for the rest. Clicking the branch drops the branch list.
  - **Fetch**, **Pull** and **Push** each have a menu of their other forms, followed by **Undo** for the last operation.
  - Go to anything and your initials are at the end. Your initials open a menu with the Inbox, Settings, the user guide and your badge color, and carry a count of what's new in the Inbox.
- **Sidebar** (left, collapsible): HEAD, your branch's pull request and issue, and a section for each kind of ref.
  - The HEAD commit is a card at the top. Click it to open the commit.
  - Under it is one row for your branch's pull request: its summary when it has one, otherwise **Create…** or **Push to create** on a branch with commits beyond the default branch. When the branch is named after an issue, a row for that issue follows, with **Details** and **Open on host**.
  - Then Branches, Stash, Tags, Remotes, Worktrees and Submodules (when the repository has any). Every section folds from its header and keeps its count and add button while closed. An empty section starts closed, and what you open or close is remembered per repository.
  - At the bottom, the **Toolbox** holds **Open in** (Terminal, your file manager, your editor, and the host when the repository has one) and **Tools** (Undo, Recover, Reflog, Bisect, Apply patch, Hooks, and Maintenance). It starts folded, with Undo, Recover, Reflog and Bisect as buttons on its header.
  - Collapsed, the sidebar is a rail: a button for each of Branches, Stash, Tags, Remotes and Worktrees, which expands the sidebar at that section, and a Toolbox button at the bottom whose menu holds every Toolbox action.
- **Main area**: one tab for each view.
  - **Changes** (with the count of changed files) and **History** come first.
  - **Pull requests** (**Merge requests** on GitLab) follows while [host integration](Host-Integration) is on, and **Issues** while a host or an [issue tracker](Issues-and-Trackers#issue-trackers) is on. With a host found but its integration off, both show dimmed, and clicking one opens Settings → Integrations.
  - After a divider: **Activity**, **Explore**, **[Handoff](Handoff)** and **Releases**.
  - A repository opens on Changes.
- **Status bar** (bottom): where the repository stands.
  - The current branch and its upstream, when the repository was last fetched, and the host and issue tracker while their integration is on.
  - The outcome of the last action, with **Undo** when it can be undone, and Read through progress for the branch.
  - **Terminal** and **Shortcuts** buttons.
  - The repository's name (hover for its path, click to copy it), and the Git and app versions.

Every row in the sidebar (branches, stashes, tags, remotes, worktrees, submodules) has a right-click menu with all of its actions, including the ones its buttons show when you rest on it.

## Go to anything

Press **⌘K** (macOS) or **Ctrl+K** (Windows/Linux) anywhere in the app to open Go to anything, a palette for jumping to branches, other open or recent repositories, files, commits, tags, pull requests, stashes and notes, and for every feature by name, in groups:

- **Views**: Keyboard shortcuts, User guide, Changes, History, Issues, Pull requests (or Merge requests), Activity, Explore, Handoff, Releases, Inbox
- **Create**: New branch…, New issue…, New pull request…, Stash changes, Add worktree, Add remote, New tag…
- **Release**: Release readiness (opens [Next release](Releases-and-the-Changelog#next-release) in the Releases tab), Publish release…
- **Sync**: Fetch all remotes, Pull, Pull (merge), Pull (rebase), Push
- **Tools**: Read through for the current branch, Worktree board, Conflict grid, Branch review, Tasks and **Run** for each task, Standup…, Notes, Tidy up history, Restack current stack, Clean up merged branches, [Search in files](Search-in-Files), and the Toolbox's actions (Terminal panel, Undo last operation, Recover discarded work, Reflog, Bisect, Apply patch…, Git hooks, Check integrity, Run cleanup)
- **Settings**: each Settings group by its name or what it holds, so `jira` finds Integrations and `theme` finds Appearance

**This repository** and **Open repositories**, at the top when more than one repository is open, choose where it looks for files, branches, commits and notes. With **Open repositories**, results from each other tab appear under **In** and its name as each one is searched, one after another. Choosing one switches to that repository's tab and opens it there: a file's history, a commit, a note, or a branch, which is checked out there first. Only files Git tracks are listed, commits come from each repository's current branch, and nothing is fetched. An action whose name starts with what you typed is listed above commits.

Synonyms work too: `pr` finds Pull requests, `todo` the Inbox, `release` the release entries. Entries that need a host integration appear only while one is on. When nothing matches, the palette says so. Type `blame` and a file name, or press **⌘↵** (**Ctrl+Enter**) on a file, to blame it.

## Where next

- The [user guide](Settings-and-Preferences#support) built into the app, which opens without a connection.
- [Understanding Your Agents](Understanding-Your-Agents), to follow what coding agents do to a repository, and [Explore](Explore) for a map of the code.
- [Changes & Staging](Changes-and-Staging) and [Committing Changes](Committing-Changes) for the first commit.
- [The Terminal Panel](The-Terminal-Panel) for a shell under the repository, and [Tasks](Worktree-Board-and-Tasks#tasks) for running the project's commands.
- [Branches](Branches#stacked-branches) for stacked branches.
- [Settings & Preferences](Settings-and-Preferences#git-hooks) for Git hooks.
