# Issues & Jira

With [host integration](Host-Integration) on, the **Issues** tab lists the issues assigned to you on GitLab or GitHub, and on a Jira site you add. Issue numbers and Jira keys in commit messages and branch names become links, with integration on or off.

## Issues

With integration on, the **Issues** tab beside Pull requests lists the issues assigned to you, on the host and on a Jira site you added, together.

- **Each row** has the service the issue is on, shown with its logo, and the local branch named after it, if any. The tab's count is how many there are.
- **The selected issue** opens in the pane beside the list: its title, state, author, labels, milestone, description and comments, with **New branch from issue** (or **Check out** the branch already named after it) and **Open on host**.
- **Refreshing:** the list is the last refresh's. The tab's first open refreshes once, and **Refresh** asks again.
- **All** and **Closed** list the project's open or closed issues instead, from the host and from Jira's project keys. A Jira site without project keys lists none here. Each is asked for the first time it is chosen and kept until the next refresh.

### Issue links

References to issues and pull requests in commit messages and descriptions are colored links with a small logo of where they lead, GitHub, GitLab or Jira, in the same color. Inside a branch name they're colored but have no logo.

Clicking a `#123` reference in a commit message, a branch name or a pull request's description opens that issue in a pane at the window's right, beside what you were reading. **Escape** or × closes it. The issue and its comments are asked for the first time it opens and kept until the next refresh. With integration off, the click opens the issue's page in your browser.

### Commenting, closing and creating

On GitLab and GitHub, with a token that can write:

- The issue's pane takes a comment, and **Close issue** or **Reopen issue** changes its state.
- **New issue**, the Issues tab's main button, creates one with a title, a description and labels separated by commas.
- **Create issue from line…**, on a diff line's right-click menu, opens the same form. The description names the file and line and quotes it, and a `TODO`, `FIXME`, `XXX` or `HACK` comment's text becomes the title.

Nothing is sent until you click the button. A token without write scope gets a message naming the scope it needs (GitLab `api`, GitHub issues write). Jira issues are changed on Jira.

### A branch named after an issue

A branch named after an issue (`123-short-title`) shows that issue under HEAD in the sidebar while it is checked out, with its title, state, **Details** and **Open on host**, as the branch's pull request shows above it.

When the create form opens for such a branch, the description ends with `Closes #123`, so the host links the two and closes the issue when the change merges. A pull request's details list the issues its description says it closes (`Closes`, `Fixes`, `Resolves`), each a link to the panel; the list is read from the description in the app, with no request.

## Jira issue keys

If your team keeps its issues in Jira while the code is on GitLab or GitHub, add the Jira site under Settings → Integrations → **Issue trackers** with **Add issue tracker…**:

1. Choose Jira Cloud or Jira Data Center.
2. Enter the site address, such as `https://example.atlassian.net`.
3. Optionally, list the project keys (`PROJ, OPS`). Without them, anything shaped like `ABC-123` links, including things like `UTF-8`.
4. Tick the repositories that use the tracker. The open repository is ticked already, and a repository uses one tracker at most.

A tracker no repository uses says **Not used by any repository** on its card, since it links and reads nothing until one does. The host's own `#123` issues keep working beside it.

After that, `PROJ-123` in a commit message, a pull request title or a branch name (`PROJ-123-fix-login`, `feature/PROJ-123`) is a link that opens the issue in your browser. The address is built in the app from the site you entered; Current Client sends nothing to Jira or Atlassian. If your organization sets a tracker, it shows as **Set by organization policy** and applies to every repository without one of its own. **Remove** forgets a tracker and its repositories' keys stop linking.

To read the issues in Current Client too, turn on the tracker's switch on its row; it starts off. **Set token…** saves a token with Git's credential helper. For Jira Cloud that's the account's email and an API token made at id.atlassian.com; for Jira Data Center, a personal access token from your profile. **Test connection** says whom the token signs in as. While it's on:

- Resting on a key shows its title and state.
- The Issues tab lists the Jira issues assigned to you beside the host's, each with its Jira status such as **In Progress**, which hover cards show too, and clicking a key opens it with its description and comments, read-only. **Open on host** takes you to Jira to change it.
- **From an issue** in the new-branch form lists the Jira issues assigned to you and names the branch after the key (`PROJ-123-fix-login`).
- The Inbox lists those issues too.
- The status bar names the Jira site; rest on it for when it was last asked.

Jira is asked only when you open an issue, when a page of history with keys loads, when you first open the picker, and on a refresh. What it answered is kept until the next refresh. Turn the switch off and nothing more is sent. Your organization can lock it off in `policy.json`, which shows as **Managed by organization policy**.
