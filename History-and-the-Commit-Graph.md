# History & the Commit Graph

The **History** tab shows your commit history as a graph, with each branch drawn in its own lane color.

## Browsing

While your working tree has changes, a row above HEAD shows a dashed node in HEAD's lane, joined to HEAD, with how many files are changed and your name as the author: that's where your next commit will go. Click it to open Changes. The row appears when HEAD is in the list (all branches, or the current branch) and no date, author or type filter is on.

The commit list is virtualized, so it stays fast even in large repositories. Each commit is one line: the graph, its ref badges (a tag starts with a tag icon) and subject, the author with their identity badge, the short hash, the CI result (with [host integration](Host-Integration) on) and how long ago it was made, each in its own column so they line up down the list. Rest the pointer on a row and **More actions** takes the time's place. Long branch and tag names are shortened to fit, with the full name on hover. A branch and its remote-tracking branch at the same commit share one badge with a small cloud; hover it to see both names. Clicking a ref badge highlights that branch's ancestor chain and dims everything else. Clicking a commit's initials badge, or choosing **Highlight author's commits** from its right-click menu, keeps that author's commits at full strength and dims the rest, with the graph unchanged, so you can see which commits on which branches are theirs; click the badge again or press Escape to clear it. One highlight applies at a time: choosing a lane clears an author, and the other way round.

## Searching and filtering

The toolbar has a search box (subject, author, or SHA) and a branch select: all branches (the default), the current branch, or a specific one. Your choice of branch is remembered next time; if that branch no longer exists, History shows all branches. Stashes are never part of the list, and the line under it says so.

**First parent only**, beside the branch select, follows only each merge's first parent, so a repository that merges everything reads as its main line of merges without every side branch's commits in between; the graph draws that line as one lane, and a merge's details still list every parent. It works with the branch select (with all branches, each branch contributes its own first-parent line) and with the filters, and is remembered like the branch choice.

**Filters** opens the rest, and its badge shows how many are in effect:

- Time (today, the past 7, 30 or 90 days)
- Commit type (if you use Conventional Commits) — including a dedicated filter for breaking changes
- Author
- **Until** — commits up to a date
- Hide merges

### Typing filters in the search box

Type `author:`, `type:`, `since:` or `until:` beside the words you search for, such as `author:"Ada Lovelace" since:7d login`. They set the same filters as the Filters menu and count toward its badge, and a change in the menu shows in the box.

- `author:` — part of a name or email. Put a name with a space in quotes.
- `type:` — a Conventional Commit type, such as `type:fix`. `type:breaking` finds breaking changes.
- `since:` and `until:` — a date such as `2026-11-01`, `today`, a number of days such as `30d`, or anything Git reads, such as `since:"2 weeks ago"`.

Any other word, an unknown key included, is searched as text. When nothing matches, the toolbar stays so you can change the filter, and **Clear** empties the box.

### Copying and saving the graph

You can copy the currently visible graph as ASCII text.

**Save as image** saves the graph as a PNG or an SVG, in the theme it's shown in, headed with the repository's name, the branch and filters, and the date. Choose the rows **On screen**, or **From the top**, up to 500. Clear **People's names and initials** to leave out who wrote each commit; an author filter or a search, which may name a person, is then described instead of quoted. The SVG holds its fonts, so it looks the same on a computer without the app. The file goes where you choose and nowhere else.

**Read through**, the last button in the toolbar, reads through the branch shown, or the current branch when all branches are shown, in [Handoff & Read Through](Handoff-and-Read-Through).

## Acting on a commit

A commit has one list of actions, in the same order wherever you find it — the right-click menu, the row's **More actions** button, and the inspector:

- Check out — to look at an old version. You're then on a detached `HEAD`: the header and status bar show `HEAD` and the commit until you check out a branch again.
- Branch here
- Cherry-pick
- Revert
- Reset to here… — opens a dialog that names the three ways (soft, mixed, hard), says what each does to the later commits and your changes, and shows the `git reset` it is the same as. Hard is marked as destructive, since it discards uncommitted changes and any commits after that point.
- Export patch…
- Copy SHA
- Open on host, when the repository has one

Selecting a commit opens the inspector, a fixed-width pane on the right: author, when it was committed, its parent, how many files changed, the branches it is on, its signature (**Verified** or **Unverified**, checked when the details open), and the changed files. The first four actions are buttons there and the rest are under **More**. The author's badge colour is the control next to the name. Clicking a changed file shows its diff in place of the graph, with **History** at the top left to go back; the inspector stays, so you can move between the commit's files there.

**Cherry-pick** and **Revert** also work on merge commits, using the changes the merge brought in — so a merged pull request can be backed out in one step.

## Links to issues and merge requests

Issue and merge request references in a commit's subject or body are links: `#123`, `!45` on GitLab hosts, and `group/project#12`. Clicking one opens the page on your Git host in your browser. The links are built from the remote's URL alone, so they work without signing in to anything and make no request until you click. github.com and gitlab.com are recognised by name; a self-hosted server gets GitLab-style links when its name contains "gitlab" or the project is in a nested group, and GitHub-style links otherwise.

## Staying current

New commits that arrive since you last looked briefly flash in the list. Go to anything (**⌘K**/**Ctrl+K**) can jump straight to a commit you search for.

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

Commit detail keeps **Check out** and **Branch here** in view; the other actions are under **More**, in the same order as the right-click menu.
