# History & the Commit Graph

The **History** tab shows your commit history as a graph, with each branch drawn in its own lane color.

## Browsing

While your working tree has changes, a row above HEAD shows a dashed node in HEAD's lane, joined to HEAD, with how many files are changed and your name as the author: that's where your next commit will go. Click it to open Changes. The row appears when HEAD is in the list (all branches, or the current branch) and no search, date, author or type filter is on.

Your other worktrees with uncommitted changes have a row each, above the commit they're on and in their branch's color, with the branch, or the folder's name where none is checked out, and how many files are changed. Click one to open that worktree on Changes. The rows show when yours does, and keep up on their own while History is open. **Changes in other worktrees** in [Settings](Settings-and-Preferences#appearance) turns them off.

Each commit is one line, in columns that line up down the list: the graph, its ref badges (a tag starts with a tag icon) and subject, the author with their identity badge, the short hash, the CI result (with [host integration](Host-Integration) on) and how long ago it was made. Only the rows on screen are drawn, however long the history is.

- **More actions** takes the time's place while the pointer rests on a row.
- **Commit sizes:** turn on **Commit sizes** in [Settings](Settings-and-Preferences#appearance) for a bar on each row, green for lines added and red for lines removed. Its length goes up in five steps, at 10, 50, 250 and 1,000 lines, so one huge commit doesn't flatten the rest. Hover it for the numbers. Merges have none, a partial clone has none since counting could download files, and a narrow list leaves the column out.
- **Ref badges:** long branch and tag names are shortened to fit, with the full name on hover. A branch and its remote-tracking branch at the same commit share one badge with a small cloud. Hover it for both names.
- **Highlight a branch:** click a ref badge to highlight that branch's ancestor chain and dim everything else.
- **Highlight an author:** click a commit's initials badge, or choose **Highlight author's commits** from its right-click menu. That author's commits stay at full strength and the rest dim, with the graph unchanged. Click the badge again or press Escape to clear it.

One highlight applies at a time: choosing a lane clears an author, and the other way round.

## Searching and filtering

The toolbar has a free-text search (subject, author, or SHA) and a branch select: all branches (the default), the current branch, or a specific one. Your choice of branch is remembered next time; if that branch no longer exists, History shows all branches. Stashes are never part of the list, and with all branches shown, the line under it says so. Commits that only a coding agent's checkpoints (`refs/agents/`) or Git's background prefetch (`refs/prefetch/`) reach are left out too. **Read through**, in the toolbar, opens [Read Through](Read-Through) for the branch.

**First parent only**, beside the branch select, follows only each merge's first parent. A repository that merges everything then reads as its main line of merges, without every side branch's commits in between. The graph draws that line as one lane, and a merge's details still list every parent. It works with the branch select (with all branches, each branch adds its own first-parent line) and with the filters, and is remembered like the branch choice.

**Filters** opens the rest, and shows how many are in effect:

- Time (today, the past 7, 30 or 90 days)
- Commit type (if you use Conventional Commits), including a filter for breaking changes
- Author
- Until a date
- Hide merges

The same filters can be typed in the search box, beside the words you search for:

| Typed | Filters to |
|---|---|
| `author:maya`, `author:"Maya Lin"` | commits by that author (quote a name with spaces) |
| `type:fix`, `type:breaking` | that Conventional Commits type, or breaking changes |
| `since:2026-01-15`, `since:today`, `since:30d` | commits from that day, today or the past 30 days |
| `until:2026-03-31` | commits up to the end of that day |

`since:` and `until:` also take anything Git understands, such as `since:"2 weeks ago"`. Filters you type show in the Filters menu and its count, and what you choose in the menu appears in the box, so the two agree. Any other word is searched in subjects, authors and hashes, a word with an unknown key such as `path:src` included. When nothing matches, the list says so, with **Clear** to empty the box, and the toolbar stays so the filters can be changed.

The visible graph can also be copied as ASCII text.

**Save as image** in the toolbar saves the graph as a PNG or an SVG, in the theme it's shown in, headed with the repository's name, what the list is filtered to and the date. Save the rows on screen, or up to 500 from the top of the list. Clear **People's names and initials** to leave them out, along with an author filter or a search in the heading. The SVG holds its fonts, so it looks the same on a computer without Current Client. The file goes where you choose and nowhere else.

## Acting on a commit

A commit has one list of actions, in the same order wherever you find it: the right-click menu, the row's **More actions** button, and the inspector.

- Check out, to look at an old version. You're then on a detached `HEAD`: the header and status bar show `HEAD` and the commit until you check out a branch again.
- Branch here
- Cherry-pick
- Revert
- Fixup into this commit
- Reset to here… opens a dialog that names the three ways (soft, mixed, hard), says what each does to the later commits and your changes, and shows the `git reset` it is the same as. Hard is marked as destructive, since it discards uncommitted changes and any commits after that point.
- Export patch…
- Add note…
- Copy SHA
- Open on host, when the repository has one

Selecting a commit opens the inspector, a fixed-width pane on the right: author, when it was committed, its parent, how many files changed, the branches it is on, its signature status, co-authors, CI checks, the environments it's deployed to, and the changed files. **Check out** and **Branch here** are buttons there and the rest are under **More**, in the same order as the right-click menu. The author's badge color is the control next to the name. Clicking a changed file shows its diff in place of the graph, with **History** at the top left to go back; the inspector stays, so you can move between the commit's files there.

**Cherry-pick** and **Revert** also work on merge commits, using the changes the merge brought in, so a merged pull request can be backed out in one step.

## Several commits as one change

To see what a run of commits did together, select the first and **Shift**-click the last, or hold **Shift** with the up and down arrow keys. The inspector then lists the commits, who wrote them, and the files they changed between them, with one diff for each file. A line added in one commit and removed in a later one doesn't appear.

- It compares the oldest commit's parent with the newest commit, as `git diff <oldest>^ <newest>` does. The repository's first commit can be part of it.
- The commits run along one branch. A merge among them counts with everything it brought in. Commits on separate branches, or one that came in through a merge, can't be an end of the range, and the inspector says why.
- Commits from other branches that are listed between the two aren't part of it, and aren't highlighted.
- **Copy hashes**, in the inspector and in the right-click menu, copies every commit's hash, the newest first.

A plain click or arrow key goes back to one commit.

## Links to issues and pull requests

Issue, pull request and merge request references in a commit's subject or body are links: `#123`, `!45` on GitLab hosts, and `group/project#12`. Clicking one opens the page on your Git host in your browser, or with host integration on, the issue in the app. With a Jira or OpenProject [tracker](Issues-and-Trackers#issue-trackers) set, `PROJ-123` and `OP#123` link too. With integration off, links are built from the remote's address alone and nothing is asked; with it on, History asks once for each referenced issue's title, for its hover card. github.com and gitlab.com are recognized by name, and a provider set in Settings → Integrations wins; a self-hosted server gets GitLab-style links when its name contains "gitlab" or the project is in a nested group, and GitHub-style links otherwise.

## Staying current

Commits that arrived since you last looked flash briefly in the list. Go to anything (**⌘K**/**Ctrl+K**) finds a commit and opens it.

## Private notes

Keep a note on a commit, branch, tag or changed file: why something was left that way, or what to check next time. Choose **Add note…** from its context menu. A small note mark appears beside it, showing the text on hover and opening it on a click.

**Go to anything** searches your notes, and **Notes** there lists every note in the repository. If what a note was on is gone, such as a commit a rebase replaced or a deleted branch, the note stays and is marked **Gone** in that list. Notes are plain text and stay on this computer, in the app's own file, so they're never pushed or shared. Removing a repository from the recent list keeps them.

## Overview strip

The band above the graph shows when work happened: a green line of commits per day across everything the graph lists, following its branch filter and **First parent only**. Short ticks under the line mark branches in their lane colors, tags in violet and stashes in amber. Full-height lines mark `HEAD` (in cyan) and search matches (in amber), and a violet band shows the part on screen.

Click a point to jump to the nearest commit on that date, even far past what has loaded.

## Tidy up history

Tidy a branch before sharing it, with no terminal or editor. Open **Tidy up history…** from the current branch's menu or Go to anything. The list shows the branch's commits, oldest first: since its upstream if it has unpushed work, otherwise since the default branch.

- **Drag a commit** to reorder it, or focus its handle and use the arrow keys, or the move buttons.
- **Set each commit** to **Keep**, **Reword** (edit the message in place), **Squash** (fold into the commit above, joining messages), **Fixup** (fold in, keeping the message above) or **Drop**.

The preview shows the commits this will make, any conflict the new order predicts (Git 2.40 or newer), and whether pushing will need a force push, which always uses `--force-with-lease`.

A conflict stops it with the usual banner, **Continue** and **Abort**. **Undo** takes the whole thing back. Commit or stash your changes first. A range with a merge commit can't be tidied.

**Fixup into this commit**, in a commit's menu in History, commits what's staged as a fixup of that commit. It then starts in the list beside that commit, set to **Fixup**.
