# Host Integration

Host integration shows what your Git host knows about a repository: pull requests and merge requests, CI results, review threads and issues. It works with GitLab (gitlab.com or self-managed, 16.0 or newer), GitHub (github.com or Enterprise Server 3.11 or newer; older servers get everything but protected-branch warnings), and [Gitea and Forgejo](#gitea-and-forgejo) (self-hosted, or Codeberg). It is **off until you turn it on, per host**, and nothing contacts a host's API before then.

This page covers turning it on, its settings and what is contacted. [Pull Requests & Reviews](Pull-Requests-and-Reviews) and [Issues & Trackers](Issues-and-Trackers) cover what it adds to the app.

## Turning it on

When you open a repository whose remote is on a supported host, Current Client asks once:

> Turn on GitLab integration? Turns on GitLab integration for gitlab.example.com. Current Client calls its API only when merge requests are opened or refreshed. Nothing is sent until then.

**Enable** turns it on. **Not now** is remembered for that host; turn it on later in Settings. Showing the prompt makes no request: the host is read from the remote's address. While it is off, the **Pull requests** (or **Merge requests**) and **Issues** tabs show dimmed with **off** after the name, and hovering one names the host; clicking one opens Settings → Integrations. Nothing is asked of the host until you turn it on. A host your organization has locked off in `policy.json` shows no tabs at all, and a host it manages says **Managed by organization policy** with its switch disabled.

## Settings → Integrations

Every host found in the open repository's remotes is listed, with any you added by hand (**Add host…**). For each:

- **The switch.** Off by default. While it is on, the host's API may be contacted when you open pull requests or refresh. Turning it off clears everything fetched from the host, including the pull request heads fetched for the conflict forecast.
- **Provider.** GitHub, GitLab, Gitea or Forgejo. github.com, gitlab.com and codeberg.org are recognized; for your own server the type is guessed from its name and can be corrected. Links to the host follow this choice.
- **API address.** Derived from the provider (`https://<host>/api/v4` for GitLab, `https://api.github.com` for github.com, `https://<host>/api/v3` for GitHub Enterprise Server, `https://<host>/api/v1` for Gitea and Forgejo) and editable for unusual installs, such as a custom port or GitLab served under a path.
- **Credential.** With no token saved, Current Client asks Git's own credential helper for the host, so if Git Credential Manager already signs you in, there is nothing to set up. **Set token…** saves a personal access token with Git's credential helper (your keychain, Git Credential Manager, `store`…); Current Client never stores it itself. Read-only scope is enough for reading: GitLab `read_api`, GitHub read access to pull requests, checks, commit statuses, actions, contents, issues and deployments, or Gitea and Forgejo `read:repository`, `read:issue` and `read:user`. Writing (creating, reviewing and merging pull requests, writing to issues) needs GitLab `api`, GitHub write access, or Gitea and Forgejo `write:repository` and `write:issue`. **Remove token** hands it back to the helper to delete. Where to make a token for each host is in [Connecting Hosts & Trackers](Connecting-Hosts-and-Trackers).
- **Test connection.** Asks the host who the token belongs to, through the same rules as every other request. It is the only thing on this page that contacts the host, and only while the switch is on.
- **Remove.** Forgets the host's settings and, if one was saved, its token.

If Git is configured with `http.sslVerify = false` for the API address, the host shows a warning. Certificate checks are never turned off; point Git's `http.sslCAInfo` at your certificate authority instead, and Current Client will trust it the way Git does.

## Open on host

Whether integration is on or off, right-click a commit, a branch, a tag, or a file in a commit or in Changes, and **Open on host** opens the same thing in your browser: the commit page, the file at that commit, the branch's pull request (or its tree), the tag. **Open repository on GitHub** (or GitLab) in Go to anything opens the repository's home page. These are built from the remote's address and contact nothing. Each shows the host's logo (GitHub or GitLab) in place of the usual external-link icon, as do the other **Open on host** buttons in the app.

## Hover cards

Rest the pointer on a pull request marker, a CI icon or a `#123` reference, or a tracker's `PROJ-123` / `OP#123`, in a commit message or branch name (or give it keyboard focus) and a card shows what Current Client already knows: the pull request's title, author, state, branches, CI and unresolved threads; the pipeline's state and failed jobs; the issue's title and state. Hovering never contacts the host or the tracker. Issue titles are fetched when references to them first come into view, in History, commit or pull request details, or branch names, each once until the next refresh. With integration off, a card shows the number and the link and says the rest needs the host.

## Protected branches

When you push, force-push, push a branch for the first time or delete a branch on the remote, and the host protects that branch, the app asks first and says what the host forbids. For a push, the [preview](Push-Preview) says it.

- **What it names:** direct pushes, pushes except by some roles, force-pushes, or deleting the branch. A wildcard rule such as `release/*` is named with the branch.
- **Going ahead** is still allowed. The host has the last word, as it does today.
- **The rules come from the last refresh**, so nothing is asked at push time. Without them the push runs.
- **On GitLab** the rules are visible to Maintainers. With a lesser role there is no warning and no error.
- **On GitHub** the warning comes from repository rulesets, for branches that already have an upstream. Classic branch protection rules and a branch's first push aren't covered.
- **On Gitea and Forgejo** the warning comes from each branch's own answer: whether it's protected, and whether you may push to it.

## The host indicator

While integration is on for the current repository, the status bar reads **API on** and names the API host actually contacted (`api.github.com`, not only `github.com`) with a dot that fills while a request is in flight. Rest on it for when it is contacted, the request budget it last reported ("42 of 60 requests left", with the reset time once it is spent), and when it was last asked: "no requests yet" or "last request 2m ago". Clicking it opens this session's [connections](Settings-and-Preferences#connections).

## Gitea and Forgejo

Integration works with your own Gitea or Forgejo server and with Codeberg: the Pull requests tab with reviews, threads, files and commits, CI results, the conflict forecast, protected-branch warnings, issues, creating and merging pull requests, and publishing a release. Codeberg, and a server with `gitea` or `forgejo` in its name, are recognized. For any other, choose it under **Provider**.

Some things aren't offered there:

- Writing reviews from the app: replies, resolving, comments on a line, and approving or requesting changes
- Re-running jobs and reading their logs; a failed job opens on the server
- Environments, and the host's to-do list in the Inbox
- Marking a review thread **Outdated**, and suggesting reviewers from `CODEOWNERS`

A draft pull request's title starts with `WIP:`, which is how these servers mark one.

## What is contacted, and when

Only the host your remote already points at, and a Jira or OpenProject site you added, each only while its switch is on, and only on a refresh: opening a host panel, its refresh button, or a fetch or pull you start. Beyond that, a click asks for what the refresh didn't bring: the **Closed** filter, a pull request's **Checks**, **Threads**, **Files** or **Commits** tab, an issue's panel, the Issues tab's **All** or **Closed**, **From an issue**, a CI mark, the **Merge…** dialog's merge settings, and CI results for commits as they scroll into view, each once until the next refresh. Each write is one request on its button. A failed GitHub Actions job's log is downloaded from where GitHub redirects, without the token. Switching branches or hovering never makes a request. Settings → Network lists [every request made](Settings-and-Preferences#connections) since the app started, and [Offline](Settings-and-Preferences#offline) stops them all. The full list of endpoints, triggers and token scopes is in the repository's [integrations guide](https://github.com/gspeager/current-client/blob/main/docs/integrations.md).
