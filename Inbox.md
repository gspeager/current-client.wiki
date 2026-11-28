# Inbox

The Inbox lists what is waiting on you across every repository you have open: review requests, failing CI, uncommitted and unpushed work, and branches to tidy up. Each row is a jump to what it is about.

## Opening and closing

**Inbox**, the labeled button at the right of the header beside Settings, opens a panel at the window's right, over the open repository's views. The tabs and the rest of the window stay as they are. **Inbox** in Go to anything opens it too.

Choosing a row closes the panel and opens what the row is about, in its repository's tab. **Close** at the top right, the button again, **Escape** or a click outside the panel closes it without going anywhere.

## Groups

In each repository the rows are in three groups:

- **Waiting**: review requests, changes requested or failing CI on your pull requests, and the host's to-do list.
- **In progress**: uncommitted changes, a stopped merge, conflicts, unpushed commits, assigned issues, and merged work not yet deployed.
- **Tidy up**: merged and stale branches, with **Clean up…** to remove them.

Only the repository you are in starts expanded. The others fold to a header with their count and how many are new, and a click opens one.

### Local rows, in every repository

These come from Git alone, so they work with host integration off and offline:

- **Uncommitted changes**: the working tree has changed files. Opens Changes.
- **A stopped merge, rebase, cherry-pick or revert**, with how many files are still conflicted. Opens Changes.
- **Unpushed commits**: a branch ahead of its upstream. Opens the branch in History.
- **Would conflict**: a local branch the conflict forecast flags against the checked-out branch, with the files (remote-tracking branches stay in the sidebar's forecast only). Opens the branch in History.
- **Stale branches**: no commits in 30 days or more. Opens the branch in History.
- **Merged branches**: local branches whose work is already on the default branch's upstream, squash and rebase merges included, the same list **Clean up merged branches** shows. In a partial clone, only branches whose commits are all in the default branch.

### Host rows, from the last refresh

With [host integration](Host-Integration) on for a repository, the Inbox adds, from what the last refresh brought and never by asking the host itself:

- **Review requested**: open pull requests and merge requests waiting on your review. Opens its details.
- **Changes requested** on your own open pull requests, naming who asked, and **CI failed** on them. Opens its details.
- **Issues assigned to you**, with a note when a local branch named after the issue has a pull request that is failing CI or waiting on review. Opens it in the Issues tab.
- **The host's to-do list**: GitLab's To-Do List or GitHub's notifications, the entries about this repository.
  - Each says why the host listed it: mentioned, new comment, assigned, review requested, pipeline failed, and so on.
  - One that says what a row above already says, a review request or an assignment, is that row rather than a second one.
  - A to-do about a pull request or an issue opens it in the app. One about something the app has no view for, such as a commit or a release, opens the host's page.
  - **Done**, shown while the row is hovered, marks it done on the host and needs write scope (GitLab `api`; a GitHub classic token with the `notifications` scope).

## Counts and refresh

Each repository's header says how long ago the refresh that brought its host rows ran, as other host data does.

- **New rows:** a host row the Inbox hasn't shown you yet has a small dot at its left. After a refresh the Inbox button in the header carries a count of them, and opening the Inbox clears it. Local rows aren't counted, since nothing fetches them.
- **What updates host rows:** a refresh, fetch or pull.
- **What the refresh reads:** the issues assigned to you, one request per repository, which is the same page **From an issue** shows, and the host's to-do list, one request per host however many repositories are open.
- **What is kept:** only the to-dos about repositories open in the app. Nothing about other repositories stays in memory.
- **GitHub's notifications** can't be read with a fine-grained token. The Inbox says so once, and everything else keeps working.

Opening the Inbox contacts nothing: the local rows are read from your repositories, the host rows from memory. A repository whose host is on but hasn't been refreshed since the app started says so instead of looking empty, with a **Refresh** button that asks the host then and there; that click is the one request the Inbox makes.
