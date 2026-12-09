# Pull Requests & Reviews

With [host integration](Host-Integration) on, a repository's open pull requests get a tab of their own, with their reviews, checks and threads, and the checked-out branch's pull request shows in the sidebar. GitLab calls them merge requests, and the app uses the host's word: for a GitLab repository the tab and its buttons read **Merge requests**. This page says pull request for both. [Gitea and Forgejo](Host-Integration#gitea-and-forgejo) have most of it.

## Creating a pull request

### After a push

After you push a branch that has no pull request yet, a line above the views offers **Create pull request**. It opens the host's own pre-filled form in your browser, using the link the host printed when it did. The same action is in the branch's menu as **Create pull request…**. This works with integration off; nothing is sent to show it.

### In the app

With integration on, **Create pull request** opens a form in the app: the title and description are filled in from your branch's commits and your repository's pull request template, the target is the default branch, and a switch makes it a draft. If the branch isn't pushed yet, it is pushed first. It needs a token with write access, as merging, reviewing and writing to issues do (GitLab `api` scope; GitHub write access to pull requests; Gitea and Forgejo `write:repository`); with a read-only token the app tells you which scope is missing; turn integration off to use the host's own form instead. The new pull request appears on the branch at once. Above the title, the form says how much of the branch you've read in [Read through](Read-Through), such as **Read through 12 of 40 read**. When the branch has [review notes](Read-Through#notes-to-yourself), the form lists them; choose the ones to keep and **Add to description** puts them in.

When the repository has a `CODEOWNERS` file, the form lists **Suggested reviewers**: the owners of the files the branch changes against the target branch, read locally with your host's rules. The form doesn't request their review on the host; add them there once the pull request exists.

## The Pull requests tab

While integration is on for a repository, a tab named **Pull requests** (**Merge requests** for a GitLab repository) lists the open ones as cards.

- **Each card** has its number, CI result, title, branches, when it was updated, and where its reviews stand: changes requested, how many approved, **Review requested** when it waits on your review, or **Waiting on** whoever it waits on.
- **The header** names the host and when the list was last refreshed, and filters the list to **Open**, **Mine**, **To review** (the open ones asking for your review) or **Closed**.
- **New pull request** opens the in-app form for the checked-out branch. It is disabled, saying why, when that branch already has one.
- **Refreshing:** the list comes from the last refresh. Opening the tab the first time refreshes it, and so does **Refresh**, a fetch or a pull. Background fetch refreshes it too, so there is no separate setting.
- **Mine** and **To review** appear once the host has said who you are.
- **Closed** asks the host for its most recent merged and closed ones the first time you choose it, then remembers them until the next refresh.

### Details and actions

Select one to see its author, branches, each reviewer by state, checks, conflicts and labels, and:

- **Check out locally** fetches the pull request's commits from the remote, with Git's own credentials, and creates a local branch named after its source branch (`owner/branch` for one from a fork). From there the diff, history and blame views work as usual. A branch of that name that already exists is checked out as it is.
- **Merge…** merges it on the host without leaving the app. Needs write access (GitLab `api` scope; GitHub write access to pull requests; Gitea and Forgejo `write:repository`).
  - **What the details say.** The details' facts are what the last refresh knows about merging it, one row each with an icon for passed, needs attention or unknown:
    - checks
    - where its reviews stand, for everyone involved: who requested changes, who approved, who it is still waiting on and who commented
    - unresolved threads
    - conflicts
    - whether it is a draft
    - how many commits it is behind its target as of your last fetch

    Above the rows, a line says **Ready to merge** or how many items stand in the way. A protected target is named beside the branches. Anything the app doesn't know is said to be unknown rather than guessed. A GitHub pull request's conflicts, for instance, aren't in the list the refresh reads.
  - **Which button is highlighted.** It follows from the facts: **Review…** when your review is asked for, **Merge…** once nothing stands in the way, and none otherwise. An unknown fact, such as a GitHub pull request's conflicts, counts as standing in the way.
  - **What the dialog does.** It asks the host once how it merges, and offers the methods it allows (merge commit, squash, rebase) and, on GitLab, whether to delete the source branch. It merges with the commit the refresh saw, so a pull request that gained commits since is refused rather than merged blind. If the host refuses, you see its reason in plain words. Afterward the pull request leaves the list, and when one of your local branches tracks it, **Clean up merged branches** opens with that branch.
- **Read through** opens the pull request's change in [Read through](Read-Through) when its branch is on your computer.
- **Open on host** opens it in your browser.

### Overview, Checks, Threads, Files and Commits

Below the actions, five tabs: **Overview** is the description, reviewers and its commits as your last fetch has them, **Checks** the jobs of its latest pipeline, **Threads** its review discussions, **Files** what it changes with line counts, and under a manifest or lockfile, the [packages](The-Diff-Viewer#dependency-changes) bumped, added and removed (once the pull request's head and target are on your computer), and **Commits** its commits. The refresh brings the overview; each of the other four is asked for the first time you open it, once per pull request until the next refresh, and the tab shows a count once it knows one.

Images in descriptions are shown as links and never loaded, so a description cannot make the app contact anything but the host. Under the list, **Integration settings** opens the host's settings; rest on it for when the host is contacted.

A pull request says whether it can merge above its checks, and its Overview lists reviewers with their state. The sidebar's row for the current branch shows CI and unresolved threads; **Details** opens the pull request, which has **Open on host**.

## Your branch's pull request

When the checked-out branch has a pull request, the row under HEAD in the sidebar shows it: number, title, state, the CI result with the failed jobs named, and unresolved threads. **Details** opens it in the pull request tab; click the number to open it on the host, or rest on it for its branches. The row updates with each refresh and never contacts the host on its own.

Without a pull request, the row under **Pull request** reads:

- **Check status** before the first refresh, when the branch has an upstream. Clicking it refreshes.
- **None open · Create…** when the branch is pushed.
- **Push to create** when it isn't yet. That pushes the branch with an upstream, then opens the create form.
- No row on the default branch, or on a branch with no commits beyond it, since there is nothing to propose. **New pull request** in the Pull requests tab still works from any branch.

### What changed since the last refresh

After a refresh, fetch or pull, a single line above the views says what changed on your branch's pull request since the last one: new comments, a pipeline that started failing (with the job names), or the pull request being merged or closed. Click it to go there. Nothing appears when nothing changed, and nothing interrupts you.

### Markers on branches

A branch whose upstream has a pull request shows a small square marker after its name in the Branches sidebar, and beside its remote-tracking ref in the History graph. With integration off, the marker shows the number alone, found through Git when you fetch (on GitLab the state can't be told that way, so it stays unknown). With integration on, a fetch or pull also refreshes the host's open pull requests, and the marker shows the state (draft, open, merged, closed) and the CI result as a small icon. Hover it for the title; click it to open the pull request on the host.

## Conflict forecast

Before you open a pull request, Current Client says whether your branch would conflict with someone else's open one.

On each refresh it fetches the heads of the open pull requests that target the same base as your branch, newest first, up to 20. It merges each with your branch in memory, without touching your working copy. The Branches sidebar then lists each one that would conflict, such as "Conflicts with #138 by Ada in app/x.go", and how many were checked when there were more than 20. When none conflict, nothing is shown. The pull request tab shows the same from the other side when you select one.

Nothing about your local work is sent to the host. Fetching the heads is ordinary Git traffic to your remote.

## Review threads

When your checked-out branch has a pull request, its review threads come along with each refresh.

Open a file in Changes, or a file's diff from History, and each thread appears under the line it was left on: who wrote it, when, and the comment.

- **In History,** a file's threads show only at commits where the file is the same as at the pull request's latest commit, since that's where the lines match.
- **Resolved threads** are collapsed to one line. Click one to expand it.
- **Outdated threads,** whose code has changed since or whose lines the diff doesn't show, are listed under the diff with their original line.
- **Counts:** file lists show how many unresolved threads each file has, and the count in the sidebar's pull request section opens the first file that has one.

### Writing a review

With a token that has write access, review your branch's pull request where its threads show: in a file's diff in Changes or History. Under a thread, **Reply** opens a box and sends when you click **Reply** (Cmd/Ctrl+Enter too); **Resolve** and **Reopen** are there on GitLab, and left out on GitHub, whose API has no way to resolve a thread.

Hover a line in the diff and a small comment button appears in its gutter: **Comment** sends your note to the host now, against the commit your last refresh saw, while **Add to review** keeps it in the app as a draft, shown where it will land. The bar above that diff counts your drafts, and **Submit review…** sends them together with a verdict (**Approve**, **Request changes** or **Comment**) and an optional summary; the same dialog opens from **Review…** on the pull request's details. GitLab's API has no request-changes verdict, so there the choice is **Approve** or **Comment**. **Reply** and **Resolve** are also under each thread in the pull request's **Threads** tab.

Nothing reaches the host until you click **Comment**, **Reply**, **Resolve** or **Submit review**, and **Discard drafts** throws drafts away unsent. After each write the threads are read again, so the counts and the list follow.

On GitHub, the threads are the review comments on the code; GitHub's REST API doesn't say whether a thread was resolved, so all of them count as unresolved there, and CI combines check runs and commit statuses into one result.

## CI results

With integration on, commits in History and branch tips in the sidebar show the pipeline's result as an icon. Each has its own shape, so a result reads without its color:

| Result | Icon |
|---|---|
| Passed | a green check |
| Failed | a red cross |
| Canceled | an amber slash |
| Running | a gray dashed circle |
| Pending | a gray clock |
| Skipped | a gray minus |

### When results are fetched

- **Commits:** as they scroll into view, in batches, and never twice for the same commit until the next refresh.
- **Branch tips and open pull requests:** on refresh, so a fetch or pull brings a finished pipeline's result to the sidebar.
- **Running or pending results** are the one exception to "never twice". Once one is two minutes old, the next read that fetches asks for it again, so a mark doesn't stay at running after the pipeline ended.

### A pipeline's jobs

Click the icon for the pipeline's jobs: each job's status, stage (on GitHub, the app that ran it) and duration, with **Re-run failed jobs** and **Open on host** under the list.

Click a failed job in History and the commit's details open on its **Checks**, the same list as a pull request's Checks tab. There the job's log opens under its row, and **Re-run job** and **Open on host** are on the row itself. Elsewhere, such as on a branch in the sidebar, a failed job opens on the host. A commit's Checks section is folded until you open it, since opening it asks the host for the jobs.

### Running a job again

With a token that has write access, a flaky job can run again without leaving the app.

- **Re-run job**, on a failed job's row in Checks, runs that job again.
- **Re-run failed jobs**, under the list, runs every failed or canceled job of the pipeline again.

Each is one request when you click it. The list then shows the jobs as the host has them, and the pipeline's icon reads running until it is asked again. On GitHub only GitHub Actions jobs can be re-run this way, so checks from other apps and commit statuses don't offer it. A token without write access gets a message naming the scope it needs: `api` on GitLab, `repo` on GitHub, which for a fine-grained token means write access to actions.

## Environments

If your host records deployments (GitLab environments, GitHub deployments), a refresh brings where each environment was last deployed. Current Client then shows:

- **In History,** a rocket at the end of the subject of the commit an environment runs. Rest on it for each environment there, such as `staging` or `production`, how the deployment went, when and by whom; click it to open the environment on the host.
- **In the Branches sidebar,** a branch's tooltip names the environments its tip has already reached.
- **In a commit's details and a merged pull request's details,** each environment as **Reached** or **Not yet**.
- **In the Inbox,** your pull requests merged in the last month that aren't on production yet.

"Reached" means the commit is in the history of the deployed commit, which Git checks on your machine. If you haven't fetched the deployed commit, or the commit itself, it says **Unknown** instead of guessing. Nothing here asks the host anything beyond the refresh.
