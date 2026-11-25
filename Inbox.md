# Inbox

**Inbox**, the labelled button at the right of the header beside Settings, opens a panel at the window's right that lists what is waiting on you across every repository you have open; the tabs and the rest of the window stay as they are. Each row opens what it is about in the panel's place, and the button's count stays. In each repository the rows are grouped: **Needs you** (review requests, changes requested or failing CI on your changes, the host's to-do list), **Your work** (uncommitted changes, a stopped merge, conflicts, unpushed commits, assigned issues, merged work not yet deployed) and **Tidy up** (merged and stale branches, with **Clean up…** to remove them). Only the repository you are in starts expanded; the others fold to a header with their count and how many are new, and a click opens one. While it is open it takes the place of the open repository's views and their tabs; **Close** at the top right, the icon again, or taking a row brings the views back.

## Local rows, in every repository

These come from Git alone, so they work with host integration off and offline:

- **Uncommitted changes**: the working tree has changed files. Opens Changes.
- **A stopped merge, rebase, cherry-pick or revert**, with how many files are still conflicted. Opens Changes.
- **Unpushed commits**: a branch ahead of its upstream. Opens the branch in History.
- **Would conflict**: a local branch the conflict forecast flags against the checked-out branch, with the files (remote-tracking branches stay in the sidebar's forecast only). Opens the branch in History.
- **Stale branches**: no commits in 30 days or more. Opens the branch in History.
- **Merged branches**: local branches whose work is already on the default branch's upstream, squash and rebase merges included, the same list **Clean up merged branches** shows. In a partial clone, only branches whose commits are all in the default branch.

## Host rows, from the last refresh

With [host integration](Host-Integration) on for a repository, the Inbox adds, from what the last refresh brought and never by asking the host itself:

- **Review requested**: open merge requests / pull requests waiting on your review. Opens the change's details.
- **Changes requested** on your own open changes, naming who asked, and **CI failed** on them. Opens the change's details.
- **Issues assigned to you**, with a note when a local branch named after the issue has a change that is failing CI or waiting on review. Opens it in the Issues tab.
- **The host's to-do list**: GitLab's To-Do List or GitHub's notifications, the entries about this repository. Each says why the host listed it: mentioned, new comment, assigned, review requested, pipeline failed, and so on. One that says what a row above already says, a review request or an assignment, is that row rather than a second one. A to-do about a change or an issue opens it in the app; one about something the app has no view for, such as a commit or a release, opens the host's page. **Done**, shown while the row is hovered, marks it done on the host and needs write scope (GitLab `api`; a GitHub classic token with the `notifications` scope).

Each repository's header says how long ago the refresh that brought its host rows ran, as other host data does. A host row the Inbox hasn't shown you yet has a small dot at its left, and after a refresh the Inbox button in the header carries a count of them, so you know there is something to look at; opening the Inbox clears the count. Local rows aren't counted, since nothing fetches them. A refresh, fetch or pull updates them; the refresh also reads the issues assigned to you, one request per repository, which is the same page **From an issue** shows, and the host's to-do list, one request per host however many repositories are open. Only the to-dos about repositories open in the app are kept; nothing about other repositories stays in memory. GitHub's notifications can't be read with a fine-grained token: the Inbox says so once, and everything else keeps working.

Opening the Inbox contacts nothing: the local rows are read from your repositories, the host rows from memory. A repository whose host is on but hasn't been refreshed since the app started says so instead of looking empty, with a **Refresh** button that asks the host then and there; that click is the one request the Inbox makes.
