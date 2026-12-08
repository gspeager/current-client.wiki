# Activity & Repository Health

The **Activity** tab is a dashboard for a repository: commits over time, contributors, and the state of its branches and storage.

## What's on it

- A strip of the repository's main numbers.
- A calendar of commits by day. Focus it and use the arrow keys to read each day: up and down move through a week, left and right move across weeks.
- Contributors with each one's share, over all time, the past 30 or 90 days, or the past year.
- Commits per week over the last 12 weeks, with the average and the busiest day.
- The most-changed files.
- A language breakdown.

## Repository state

Repository state lists:

- **Stale branches:** those with no commit in 30 days.
- **Unpushed commits:** how far the current branch is ahead of its upstream.
- **Working tree:** whether a merge, rebase or similar has stopped on conflicts. Uncommitted files are shown too, but not counted as a problem.
- **Loose objects,** once 1,000 or more have built up, with the cleanup command.

## Maintenance

Two actions are in the Toolbox at the bottom of the sidebar, under **Maintenance**, and in Go to anything:

- **Check integrity** runs Git's consistency check (`fsck`) and reports **Repository is healthy.** or the problems found.
- **Run cleanup** runs garbage collection (`gc`).

## Standup

**Standup summary…** at the top of the Activity tab, or **Standup…** in Go to anything, writes what you did, ready to paste into a standup, for **Since yesterday** (from the start of yesterday) or **This week** (from Monday). For every open repository it lists:

- **Commits**: yours on any branch, remote branch or tag, matched by that repository's `user.email`, merges left out.
- With host integration on: **Merged** and **Open**, your pull requests and merge requests updated in that time, and **Reviewed**, the ones by others updated in that time on which your approval, request for changes or comment stands.

Choose **Plain**, **Markdown** or **Rendered**, then **Copy**. Rendered shows the Markdown formatted, and copying from it keeps the headings, bold and bullets when pasted into chat or email. A repository with nothing in it is left out. The Inbox is what waits on you; Standup is what you did. The host rows come from the last refresh, so a repository whose host hasn't been refreshed yet is named under the text; merged ones come from the **Closed** list once you have opened it and from merges made in the app. Writing the summary asks no host anything.
