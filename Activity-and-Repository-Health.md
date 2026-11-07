# Activity & Repository Health

The **Activity** tab is a dashboard for a repository — useful for getting your bearings in a project you don't work in every day.

## What's on it

- A stats strip summarizing the repository at a glance.
- A commit-activity heatmap (calendar style, similar to GitHub's contribution graph).
- Contributors with each one's share, and commits per week.
- The most-changed files.
- A language breakdown.

## Repository state

A dedicated card flags things worth knowing about:

- Branches that have gone stale (no activity past a configurable number of days)
- Commits you haven't pushed yet
- Whether a merge, rebase or similar has stopped on conflicts. Uncommitted changes are shown too, but not counted as an issue, since having them is normal while you work.
- A warning if loose objects have built up past a threshold, suggesting it's time to clean up

## Maintenance

Two actions live in the Toolbox at the bottom of the Nav Pane, behind **Maintenance**, and in Go to anything, rather than the dashboard itself:

- **Check integrity** — runs Git's own consistency check (`fsck`) and reports back either "healthy" or the specific issues found.
- **Run cleanup** — runs garbage collection (`gc`) to tidy up the repository's storage.

## Standup

**Standup…** at the top of the Activity tab, or in Go to anything, writes what you did, ready to paste into a standup, for **Since yesterday** (from midnight) or **This week** (from Monday). For every open repository it lists:

- **Commits**: yours on any branch, remote branch or tag, matched by that repository's `user.email`, merges left out.
- With host integration on: **Merged** and **Open**, your merge requests / pull requests updated in that time, and **Reviewed**, the ones by others updated in that time on which your approval, request for changes or comment stands.

Choose **Plain**, **Markdown** or **Rendered**, then **Copy**. Rendered shows the Markdown formatted, and copying from it keeps the headings, bold and bullets when pasted into chat or email. A repository with nothing in it is left out. The Inbox is about what waits on you; Standup is about what you did, so it lives here. The host rows come from the last refresh, so a repository whose host hasn't been refreshed yet is named under the text; merged ones come from the **Closed** list once you have opened it and from merges made in the app. Writing the summary asks no host anything.

Focus the commit heatmap and use the arrow keys to read each day: up and down move through a week, left and right move across weeks.
