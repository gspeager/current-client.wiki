# Host Integration

Current Client can show what your Git host knows about a repository: merge requests / pull requests, CI results and review threads, from GitLab (gitlab.com or self-managed, 16.0 or newer) and GitHub (github.com or Enterprise Server 3.11 or newer; older servers get everything but protected-branch warnings). It is **off until you turn it on, per host**, and nothing contacts a host's API before then.

## Turning it on

When you open a repository whose remote is on a supported host, Current Client asks once:

> Turn on GitLab integration? Turns on GitLab integration for gitlab.example.com. Current Client calls its API when you open merge requests or refresh, and at no other time. Nothing is sent until then.

**Enable** turns it on. **Not now** is remembered for that host; you can turn it on later in Settings. Showing the prompt makes no request: the host is read from the remote's address. While it is off, the **Pull requests** (or **Merge requests**) and **Issues** tabs show dimmed with **off** after the name, and hovering one names the host; clicking one opens Settings → Integrations. Nothing is asked of the host until you turn it on. A host your organization has locked off in `policy.json` shows no tabs at all.

## Settings → Integrations

Every host found in the open repository's remotes is listed, with any you added by hand (**Add host…**). For each:

- **The switch.** Off by default. While it is on, the host's API may be contacted when you open merge requests or refresh. Turning it off clears everything fetched from the host.
- **Provider.** GitHub or GitLab. github.com and gitlab.com are recognized; for your own server the type is guessed from its name and you can correct it. Links to the host follow this choice.
- **API address.** Derived from the provider (`https://<host>/api/v4` for GitLab, `https://api.github.com` for github.com, `https://<host>/api/v3` for GitHub Enterprise Server) and editable for unusual installs, such as a custom port or GitLab served under a path.
- **Credential.** With no token saved, Current Client asks Git's own credential helper for the host, so if Git Credential Manager already signs you in, there is nothing to set up. **Set token…** saves a personal access token with Git's credential helper (your keychain, Git Credential Manager, `store`…); Current Client never stores it itself. Read-only scope is enough for reading: GitLab `read_api`, or GitHub read access to pull requests, checks, contents and issues. Writing (creating, reviewing and merging changes, writing to issues) needs GitLab `api` or GitHub write access. **Remove token** hands it back to the helper to delete.
- **Test connection.** Asks the host who the token belongs to, through the same rules as every other request. It is the only thing on this page that contacts the host, and only while the switch is on.
- **Remove.** Forgets the host's settings and, if one was saved, its token.

If Git is configured with `http.sslVerify = false` for the API address, the host shows a warning. Certificate checks are never turned off; point Git's `http.sslCAInfo` at your certificate authority instead, and Current Client will trust it the way Git does.

## Open on host

Whether integration is on or off, right-click a commit, a branch, a file in a commit or in Changes, or use a tag's button, and **Open on host** opens the same thing in your browser: the commit page, the file at that commit, the branch's merge request (or its tree), the tag. **Open repository on host** in Go to anything opens the repository's home page. These are built from the remote's address and contact nothing. Each shows the host's logo (GitHub or GitLab) in place of the usual external-link icon, as do the other **Open on host** buttons in the app.

## Starting a merge request after a push

After you push a branch that has no merge request yet, a line above the views offers **Create merge request** (or pull request). It opens the host's own pre-filled form in your browser, using the link the host printed when it did. The same action is in the branch's menu and in the sidebar section for your branch. This works with integration off; nothing is sent to show it.

## Creating a merge request in the app

With integration on, **Create merge request** opens a form right in the app: the title and description are filled in from your branch's commits and your repository's merge request template, the target is the default branch, and there is a draft toggle. If the branch isn't pushed yet, it is pushed first. It needs a token with write access, as merging, review writes and issue writes do (GitLab `api` scope; GitHub write access to pull requests); with a read-only token the app tells you which scope is missing, and the host's own form is still one click away. The new merge request appears on the branch at once.

When the repository has a `CODEOWNERS` file, the form lists **Suggested reviewers**: the owners of the files the branch changes against the target branch, read locally with your host's rules. The form doesn't request their review on the host; add them there once the merge request exists.

The form also says how much of the branch you've read in [Read through](Handoff-and-Read-Through), such as `12 of 40 read`. When you've left review notes on the branch, they're listed under **Review notes, only on this computer**: tick the ones to share and **Add to description** appends them, with their file and line. None is added until you click it.

## The Merge requests / Pull requests tab

While integration is on for a repository, a tab named **Merge requests** (GitLab) or **Pull requests** (GitHub) lists the open ones as cards: number, CI result, where its reviews stand (changes requested, how many approved, **Review requested** when it waits on your review, or **Waiting on** whoever it waits on), title, branches and when each was updated. The header names the host and when the list was last refreshed, filters it to **Open**, **Mine**, **To review** (the open ones asking for your review) or **Closed**, and holds **Refresh** and **New merge request**, which opens the in-app form for the branch you have checked out (disabled, saying why, when that branch already has one). The list comes from the last refresh; opening the tab the first time refreshes it, and so does **Refresh**, a fetch or a pull. Background fetch refreshes it too, so there is no separate setting. **Closed** asks the host for its most recent merged and closed ones the first time you choose it, then remembers them until the next refresh.

Select one to see its author, branches, each reviewer by state, checks, conflicts and labels, and:

- **Check out locally** fetches the merge request's commits from the remote, with Git's own credentials, and creates a local branch named after its source branch (`owner/branch` for one from a fork). From there the diff, history and blame views work as usual. A branch of that name that already exists is checked out as it is.
- **Read through** opens every file the merge request changes in [Handoff & Read Through](Handoff-and-Read-Through), to read and tick off before you review. It's there once the merge request's head is on this computer, from **Check out locally** or a refresh's conflict forecast; nothing is fetched for it.
- **Merge…** merges it on the host without leaving the app. The details' facts are what the last refresh knows about merging it, one row each with an icon for passed, needs attention or unknown: checks, where its reviews stand (everyone involved: who requested changes, who approved, who it is still waiting on and who commented), unresolved threads, conflicts, how many commits it is behind its target as of your last fetch, and whether the target branch is protected. The highlighted button follows from them: **Review…** when your review is asked for, **Merge…** once nothing stands in the way, and none otherwise. Anything the app doesn't know is said to be unknown rather than guessed; a GitHub pull request's conflicts, for instance, aren't in the list the refresh reads. The dialog asks the host once how it merges, offers the methods it allows (merge commit, squash, rebase) and, on GitLab, whether to delete the source branch, then merges with the commit the refresh saw, so a merge request that gained commits since is refused rather than merged blind. If the host refuses, you see its reason in plain words. Afterwards the merge request leaves the list, and when one of your local branches tracks it, **Clean up merged branches** opens with that branch. Needs write access (GitLab `api` scope; GitHub write access to pull requests).
- **Open on gitlab.com** (or whichever host) opens it in your browser.

Below the actions, five tabs: **Overview** is the description, **Checks** the jobs of its latest pipeline, **Threads** its review discussions, **Files** what it changes with line counts, and **Commits** its commits. The refresh brings the overview; each of the other four is asked for the first time you open it, once per merge request until the next refresh, and the tab shows a count once it knows one.

Images in descriptions are shown as links and never loaded, so a description cannot make the app contact anything but the host. A line under the list says when the host is contacted and links to the integration settings.

## Your branch's merge request

When the branch you have checked out has a merge request / pull request, the row under HEAD in the sidebar shows it: number, title, state, target branch, the CI result with the failed jobs named, and unresolved threads, with **Details** to open it in the merge request tab and **Open on host**. It updates with each refresh and never contacts the host on its own. Without one, the row reads **No pull request · Create…** when the branch is pushed, or **Push to create a pull request** when it isn't yet: that pushes the branch with an upstream and then opens the create form. On the default branch, or a branch with no commits beyond it, there is nothing to propose and the row is left out; **New** in the Pull requests tab still works from any branch.

## What changed since the last refresh

After a refresh, fetch or pull, a single line above the views says what changed on your branch's merge request since the last one: new comments, a pipeline that started failing (with the job names), or the merge request being merged or closed. Click it to go there. Nothing appears when nothing changed, and nothing interrupts you.

## Conflict forecast

Before you open a merge request, Current Client can tell you whether your branch would conflict with someone else's open one. On each refresh it fetches the heads of the open merge requests that target the same base as your branch (newest first, up to 20) and merges each with your branch in memory, without touching your working copy. The Branches sidebar then lists "Conflicts with !138 by Ada in app/x.go", or says none of the checked ones conflict, and the merge request tab shows the same from the other side when you select one. Nothing about your local work is sent to the host; fetching the heads is ordinary Git traffic to your remote.

## Merge requests and pull requests on branches

A branch whose upstream has a merge request / pull request shows a small square marker after its name in the Branches sidebar, and beside its remote-tracking ref in the History graph. With integration off, the marker shows the number alone, found through Git when you fetch (on GitLab the state can't be told that way, so it stays unknown). With integration on, a fetch or pull also refreshes the host's open merge requests, and the marker shows the state (draft, open, merged, closed) and the CI result as a small icon. Hover it for the title; click it to open the merge request on the host.

## Review threads

When your checked-out branch has a merge request, its review threads come along with each refresh. Open a file in Changes, or a file's diff from History, and each thread appears under the line it was left on, to read while you work: who wrote it, when, and the comment. History shows a file's threads only at commits where the file is the same as at the merge request's latest commit, since that's where the lines match. Resolved threads are collapsed to one line; click to expand. Threads whose code has changed since, or on lines the diff doesn't show, are listed under the diff with their original line. File lists show how many unresolved threads each file has, and the count in the sidebar's merge request section opens the first file that has one. With a token that has write access, the review happens in the merge request's **Files** tab. Under a thread, **Reply** opens a box and sends when you click Reply (Cmd/Ctrl+Enter too); **Resolve** and **Reopen** are there on GitLab, and left out on GitHub, whose API has no way to resolve a thread. Hover a line in the diff and a small comment button appears in its gutter: **Comment** sends your note to the host now, against the commit your last refresh saw, while **Add to review** keeps it in the app as a draft, shown where it will land. The bar above that diff counts your drafts, and **Submit review…** sends them together with a verdict (Approve, Request changes, or Comment) and an optional summary; the same dialog opens from **Review…** on the merge request's details. GitLab's API has no request-changes verdict, so there the choice is Approve or Comment. Nothing reaches the host until you click Comment, Reply, Resolve or Submit, and **Discard drafts** throws drafts away unsent. After each write the threads are read again, so the counts and the list follow. On GitHub, the threads are the review comments on the code; GitHub's REST API doesn't say whether a thread was resolved, so all of them count as unresolved there, and CI combines check runs and commit statuses into one result.

## CI results

With integration on, commits in History and branch tips in the sidebar show the pipeline's result as an icon in its color: a green check for passed, a red cross for failed, an amber slash for canceled, and in grey a dashed circle while running, a clock while pending and a minus for skipped, so each result reads without its color. Results for commits are fetched as they scroll into view, in batches and never twice for the same commit until the next refresh; branch tips and open merge requests get theirs on refresh, so a fetch or pull brings a finished pipeline's result to the sidebar. A result that was running or pending is the one exception to "never twice": once it is two minutes old, the next read that fetches asks for it again, so a mark doesn't stay at running after the pipeline ended. Click the icon for the pipeline's jobs at a glance: each job's status, provider and duration, with **Re-run failed jobs** and **Open on host** under the list. Click a failed job in History and the commit's details open on its **Checks**, the same list as a merge request's Checks tab, where the job's log opens under its row and **Re-run job** and **Open on host** sit on the row itself; elsewhere, such as a branch in the sidebar, a failed job opens on the host. A commit's Checks section is folded until you open it, since opening it asks the host for the jobs.

With a token that has write access, a flaky job can run again without leaving the app. **Re-run job**, on a failed job's row in Checks, runs that job again, and **Re-run failed jobs**, under the list, runs every failed or canceled job of the pipeline again. Each is one request when you click it; the list then shows the jobs as the host has them, and the pipeline's icon reads running until it is asked again. On GitHub only GitHub Actions jobs can be re-run this way, so checks from other apps and commit statuses don't offer it. A token without write access gets a message naming the scope it needs (GitLab `api`, GitHub actions write).

## Environments

If your host records deployments (GitLab environments, GitHub deployments), a refresh brings where each environment was last deployed. Current Client then shows:

- **In History,** a rocket at the end of the subject of the commit an environment runs. Rest on it for each environment there, such as `staging` or `production`, how the deployment went, when and by whom; click it to open the environment on the host.
- **In the Branches sidebar,** a branch's tooltip names the environments its tip has already reached.
- **In a commit's details and a merged merge request's details,** each environment as **Reached** or **Not yet**.
- **In the Inbox,** your merge requests merged in the last month that aren't on production yet.

"Reached" means the commit is in the history of the deployed commit, which Git checks on your machine. If you haven't fetched the deployed commit, or the commit itself, it says **Unknown** instead of guessing. Nothing here asks the host anything beyond the refresh.

## Issues

With integration on, the **Issues** tab beside Merge requests / Pull requests lists the issues assigned to you on the host and on a Jira site you added, together, each with the service it is on, shown with its logo, and the local branch named after it, if any. The tab's count is how many there are. The selected issue is the pane beside the list: its title, state, author, labels, milestone, description and comments, with **New branch from issue** (or **Check out** the branch already named after it) and **Open on host**. The list is the last refresh's: the tab's first open refreshes once, and **Refresh** asks again. **All** and **Closed** list the project's open or closed issues instead, from the host and from Jira's project keys (a Jira site without project keys lists none here), asked the first time each is chosen and kept until the next refresh.

References to issues and merge requests in commit messages and descriptions are colored links with a small logo of where they lead, GitHub, GitLab or Jira, in the same color; inside a branch name they're colored but have no logo. Clicking a `#123` reference in a commit message, a branch name or a merge request's description opens the same issue in a pane at the window's right, beside what you were reading; **Escape** or × closes it. The issue and its comments are asked for the first time it opens and kept until the next refresh; with integration off, the click opens the issue's page in your browser as before.

On GitLab and GitHub, with a token that can write, the issue's pane also takes a comment, and **Close issue** or **Reopen issue** changes its state. **New issue** creates one with a title, a description and labels separated by commas. It is the Issues tab's main button, and on a diff line's right-click menu as **Create issue from line…**: the description then names the file and line and quotes it, and a `TODO`, `FIXME`, `XXX` or `HACK` comment's text becomes the title. Nothing is sent until you click the button, and a token without write scope gets a message naming the scope it needs (GitLab `api`, GitHub issues write). Jira issues are changed on Jira.

A branch named after an issue (`123-short-title`) shows that issue under HEAD in the sidebar while it is checked out, with its title, state, **Details** and **Open on host**, as the branch's merge request shows above it.

When the create form opens for such a branch, the description ends with `Closes #123`, so the host links the two and closes the issue when the change merges. A merge request's details list the issues its description says it closes (`Closes`, `Fixes`, `Resolves`), each a link to the panel; the list is read from the description in the app, with no request.

## Jira issue keys

If your team keeps its issues in Jira while the code is on GitLab or GitHub, add the Jira site under Settings → Integrations → **Issue trackers** with **Add issue tracker…**. Choose Jira Cloud or Jira Data Center, then enter the site address, such as `https://example.atlassian.net`. Optionally, list the project keys (`PROJ, OPS`). Without them, anything shaped like `ABC-123` links, including things like `UTF-8`. The repository you have open is ticked for it as it is added; tick any others that use the tracker; a repository uses one at most. A tracker no repository uses says **Not used by any repository** on its card, since it links and reads nothing until one does. Its host's own `#123` issues keep working beside it.

After that, `PROJ-123` in a commit message, a merge request title or a branch name (`PROJ-123-fix-login`, `feature/PROJ-123`) is a link that opens the issue in your browser. The address is built in the app from the site you entered; Current Client sends nothing to Jira or Atlassian. If your organization sets a tracker, it shows as **Set by organization policy** and applies to every repository without one of its own. **Remove** forgets a tracker and its repositories' keys stop linking.

To read the issues in Current Client too, turn on the tracker's switch on its row; it starts off. **Set token…** saves a token with Git's credential helper. For Jira Cloud that's the account's email and an API token made at id.atlassian.com; for Jira Data Center, a personal access token from your profile. **Test connection** says whom the token signs in as. While it's on:

- Resting on a key shows its title and state.
- The Issues tab lists the Jira issues assigned to you beside the host's, each with its Jira status such as **In Progress**, which hover cards show too, and clicking a key opens it with its description and comments, read-only. **Open on host** takes you to Jira to change it.
- **From an issue** in the new-branch form lists the Jira issues assigned to you and names the branch after the key (`PROJ-123-fix-login`).
- The Inbox lists those issues too.
- The status bar names the Jira site; rest on it for when it was last asked.

Jira is asked only when you open an issue, when a page of history with keys loads, when you first open the picker, and on a refresh. What it answered is kept until the next refresh. Turn the switch off and nothing more is sent. Your organization can lock it off in `policy.json`, which shows as **Managed by organization policy**.

## Hover cards

Rest the pointer on a merge request marker, a CI icon or a `#123` / `!45` reference in a commit message or branch name (or give it keyboard focus) and a card shows what Current Client already knows: the merge request's title, author, state, branches, CI and unresolved threads; the pipeline's state and failed jobs; the issue's title and state. Hovering never contacts the host. Issue titles are fetched when a page of history that mentions them loads, each once until the next refresh. With integration off, a card shows the number and the link and says the rest needs the host.

## Protected branches

When you push, force-push, push a branch for the first time or delete a branch on the remote, and the host protects that branch, the app asks first and says what the host forbids: direct pushes, pushes except by some roles, force-pushes, or deleting it. A wildcard rule such as `release/*` is named with the branch. You can still go ahead; the host has the last word, as it does today. The rules come from the last refresh, so nothing is asked at push time, and without them the push simply runs. On GitLab the rules are visible to Maintainers; with a lesser role there is no warning and no error.

## The host indicator

While integration is on for the current repository, the status bar names the API host actually contacted (`api.github.com`, not just `github.com`) with a dot that fills while a request is in flight. Rest on it for when it is contacted, the request budget it last reported ("42 of 60 requests left", with the reset time once it is spent), and when it was last asked: "no requests yet" or "last request 2m ago". The promise can be watched, not just read. Clicking it opens Settings.

## What is contacted, and when

Only the host your remote already points at, and a Jira site you added, each only while its switch is on, and only on a refresh: opening a host panel, its refresh button, or a fetch or pull you start. Beyond that, a click asks for what the refresh didn't bring: the **Closed** filter, a merge request's **Checks**, **Threads**, **Files** or **Commits** tab, a CI mark, and CI results for commits as they scroll into view, each once until the next refresh. Switching branches or hovering never makes a request. The full list of endpoints, triggers and token scopes is in the repository's [integrations guide](https://github.com/gspeager/current-client/blob/main/docs/integrations.md).

A pull request says whether it can merge above its checks, and its Overview lists reviewers with their state. The sidebar's card for the current branch shows CI and unresolved threads; **Details** opens the pull request, which has **Open on host**.
