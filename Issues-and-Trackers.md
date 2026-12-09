# Issues & Trackers

With [host integration](Host-Integration) or an [issue tracker](#issue-trackers) on, the **Issues** tab lists the issues assigned to you on your Git host, and on a Jira or OpenProject site you add. Issue numbers, Jira keys and OpenProject references in commit messages and branch names become links, with integration on or off.

## Issues

The **Issues** tab beside Pull requests shows while host integration is on, or while the repository's issue tracker is switched on, and lists the issues assigned to you on each, together.

- **Each row** has the service the issue is on, shown with its logo, and the local branch named after it, if any. The tab's count is how many there are.
- **The selected issue** opens in the pane beside the list: its title, state, author, labels, milestone, description and comments, with **New branch from issue** (or **Check out** the branch already named after it) and **Open on host**.
- **Refreshing:** the list is the last refresh's. The tab's first open refreshes once, and **Refresh** asks again.
- **Mine**, the default, is the issues assigned to you. **All** and **Closed** list the project's open or closed issues instead, from the host and from the tracker's project keys or identifiers. A tracker without them lists none here. Each is asked for the first time it is chosen and kept until the next refresh.

### Issue links

References to issues and pull requests in commit messages and descriptions are colored links with a small logo of where they lead, GitHub, GitLab, Jira or OpenProject, in the same color. Inside a branch name they're colored but have no logo.

Clicking a `#123` reference in a commit message, a branch name or a pull request's description opens that issue in a pane at the window's right, beside what you were reading. **Escape** or × closes it. The issue and its comments are asked for the first time it opens and kept until the next refresh. With integration off, the click opens the issue's page in your browser.

### Commenting, closing and creating

On GitHub, GitLab, Gitea and Forgejo, with a token that can write:

- The issue's pane takes a comment, and **Close issue** or **Reopen issue** changes its state.
- **New issue**, the Issues tab's main button, creates one with a title, a description and labels separated by commas.
- **Create issue from line…**, on a diff line's right-click menu, opens the same form. The description names the file and line and quotes it, and a `TODO`, `FIXME`, `XXX` or `HACK` comment's text becomes the title.

Nothing is sent until you click the button. A token without write scope gets a message naming the scope it needs: `api` on GitLab, `repo` on GitHub, which for a fine-grained token means Issues read and write, and `write:issue` on Gitea and Forgejo. Jira issues and OpenProject work packages are changed on Jira or OpenProject.

### A branch named after an issue

A branch named after an issue (`123-short-title`) shows that issue under HEAD in the sidebar while it is checked out, with its title, state, **Details** and **Open on host**, as the branch's pull request shows above it.

When the create form opens for such a branch, the description includes `Closes #123`, so the host links the two and closes the issue when the change merges. A pull request's details list the issues its description says it closes (`Closes`, `Fixes`, `Resolves`), each a link to the panel; the list is read from the description in the app, with no request.

## Issue trackers

If your team keeps its issues in Jira or OpenProject while the code is on another host, add the site under Settings → Integrations → **Issue trackers** with **Add issue tracker…**:

1. Choose **Jira Cloud**, **Jira Data Center** or **OpenProject**.
2. Enter the site address, such as `https://example.atlassian.net` or `https://openproject.example.com`. A site served under a path keeps its path.
3. Optionally, list the project keys (Jira, such as `PROJ, OPS`) or project identifiers (OpenProject, as OpenProject shows them, case kept).
4. Click **Add**. The open repository uses it at once; tick other open repositories under **Repositories** on its row. A repository uses one tracker at most.

A tracker no repository uses says **Not used by any repository** on its card, since it links and reads nothing until one does. The host's own `#123` issues keep working beside it.

After that, references in a commit message, a pull request title or a branch name are links that open the issue in your browser:

| Tracker | Reference | Opens | In a branch name |
| --- | --- | --- | --- |
| Jira | `PROJ-123` | `<site>/browse/PROJ-123` | `PROJ-123-fix-login`, `feature/PROJ-123-fix-login` |
| OpenProject | `OP#123` | `<site>/work_packages/123` | `OP#123-fix-login`, `feature/OP#123-fix-login` |

On Jira, project keys limit which keys link. Without them, anything shaped like `ABC-123` links, including things like `UTF-8`. On OpenProject, `OP#123` is the form OpenProject's own GitHub and GitLab integrations read, and it names no project, so every `OP#` reference links; project identifiers only choose which projects' work packages are listed. A branch named `123-fix-login` stays the code host's issue 123.

The address is built in the app from the site you entered; Current Client sends nothing to the tracker to make a link. If your organization sets a tracker, it shows as **Set by organization policy** and applies to every repository without one of its own. **Remove** forgets a tracker and its repositories' references stop linking.

To read the issues in Current Client too, turn on the tracker's switch on its row; it starts off. **Set token…** saves a token with Git's credential helper: for Jira Cloud, the account's email and an API token; for Jira Data Center, a personal access token; for OpenProject, an API key from the account. Where to make each one is in [Connecting Hosts & Trackers](Connecting-Hosts-and-Trackers). **Test connection** says whom the token signs in as. While it's on:

- Resting on a reference shows its title and state.
- The Issues tab lists the issues or work packages assigned to you beside the host's, each with its status on the tracker, such as **In Progress**, which hover cards show too. Clicking a reference opens it with its description and comments, read-only. **Open on host** takes you to the tracker to change it.
- **From an issue** in the new-branch form lists the tracker's issues assigned to you, in place of the host's, and names the branch after the reference (`PROJ-123-fix-login`, `OP#123-fix-login`).
- The Inbox lists them too.
- The status bar names the tracker's site; rest on it for when it was last asked.

On OpenProject, the Issues tab's **All** and **Closed** need project identifiers; without them those lists show none from OpenProject, and the assigned list still works.

The tracker is asked only when you open an issue, when references to it first come into view (in History, commit or pull request details, or branch names), when you first open the picker or the Issues tab's **All** or **Closed**, on **Test connection**, and on a refresh. What it answered is kept until the next refresh. Turn the switch off and nothing more is sent. Your organization can lock it off in `policy.json`, which shows as **Managed by organization policy**.
