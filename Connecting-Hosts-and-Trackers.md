# Connecting Hosts & Trackers

How to connect each service [Host Integration](Host-Integration) works with: where to make its token, what to grant it, and how Current Client uses it. Each one is off until you turn it on.

This page is about the API token for host integration. Signing in to a remote for fetch, pull and push is Git's, and is covered in [Signing In to Remotes](Signing-In-to-Remotes).

## How every connection works

- **Off by default.** Each host and each tracker has its own switch in Settings → Integrations, and nothing is sent to it until that switch is on. Your organization can lock a switch off or force it on in `policy.json`; the switch then says **Managed by organization policy**.
- **Tokens stay with Git.** **Set token…** hands the token to Git's credential helper (your keychain, Git Credential Manager, `store`…) under the app's own key, `https://current-client-api@api.<host>`, such as `https://current-client-api@api.gitlab.example.com`. No Git fetch or push ever asks for that key, so it never mixes with your Git sign-in. Current Client stores no token itself; the settings file records only that one was saved. **Remove token** hands it back to the helper to delete.
- **Test connection** asks the service which account the token signs in as, and says so: "Connected to … as …" for a host, "Signed in to … as …" for a tracker. It works only while the switch is on.
- **Read-only is enough to read.** A host's write scope is needed only for writes, which the app names when one is missing. Jira and OpenProject are read-only in Current Client: change an issue or work package on the tracker itself.

What each service is asked, and when, is in [What is contacted, and when](Host-Integration#what-is-contacted-and-when).

## GitHub

For github.com and GitHub Enterprise Server 3.11 or newer.

**You may not need a token.** With no token saved, Current Client asks Git's own credential helper for the remote's host (`github.com`, not `api.github.com`). If Git Credential Manager already signs you in to GitHub, the host's row says **Uses Git's own credential for the host.** and there is nothing to set up. Make a token when your remotes use SSH, or when the helper has nothing for the host.

**Where to make the token.** On GitHub, or on your Enterprise Server: your profile picture → **Settings** → **Developer settings** → **Personal access tokens**, then either:

- **Fine-grained tokens** → **Generate new token**. Pick the resource owner and the repositories it can reach, then set its permissions. If the owner is an organization that reviews tokens, it reads only public resources until an administrator approves it.
- **Tokens (classic)** → **Generate new token** → **Generate new token (classic)**, with the `repo` scope. If your organization uses SAML single sign-on, authorize the token for that organization.

GitHub's guide: [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

**What to grant.** For a fine-grained token:

| Permission | Read | Read and write |
| --- | --- | --- |
| Pull requests | The Pull requests tab, details, reviewers, threads, files and commits | Create, comment on, review and merge pull requests |
| Checks, Commit statuses | CI results and job lists | |
| Actions | Failed job logs | **Re-run job**, **Re-run failed jobs** |
| Issues | The Issues tab, issue panels, hover cards, **From an issue** | Create, comment on, close and reopen issues |
| Contents | Checking a tag before **Publish release** | **Publish release** for a tag |
| Deployments | Environments | |

GitHub adds read access to metadata, which the protected-branch warning and the **Merge…** dialog use. A classic token's `repo` scope covers all of this. The Inbox's GitHub notifications need a classic token (`notifications` or `repo`); fine-grained tokens can't read them, and the Inbox says so.

**In Current Client.** Settings → Integrations → the host's row: turn the switch on, **Set token…** if you made one, then **Test connection**. If the host isn't listed, add it with **Add host…**.

## GitLab

For gitlab.com and GitLab Self-Managed 16.0 or newer.

**You may not need a token.** As with GitHub, Current Client first asks Git's own credential helper for the remote's host. If Git Credential Manager already signs you in, there is nothing to set up.

**Where to make the token.** On gitlab.com or your server: your avatar → **Edit profile** → **Access** → **Personal access tokens** → **Generate token** → **Legacy token**. Give it a name and an expiration date, choose its scopes, and **Generate token**. The token is shown once. Older Self-Managed versions show **Access tokens** → **Add new token** instead.

GitLab's guide: [Personal access tokens](https://docs.gitlab.com/user/profile/personal_access_tokens/).

**What to grant.**

| Scope | Unlocks |
| --- | --- |
| `read_api` | Everything that reads: merge requests, reviewers and approvals, threads, CI, job logs, issues, environments, protected-branch warnings, the To-Do List in the Inbox |
| `api` | Also every write: creating, commenting on, reviewing and merging merge requests, writing to issues, re-running jobs, publishing releases, and **Done** in the Inbox |

Protected-branch rules are visible only to Maintainers. With a lesser role there is no warning.

**In Current Client.** Settings → Integrations → the host's row: turn the switch on, **Set token…** if you made one, then **Test connection**. If the host isn't listed, add it with **Add host…**.

## Gitea and Forgejo

For your own server, or Codeberg, which runs Forgejo.

**You may not need a token.** As with the other hosts, Current Client first asks Git's own credential helper for the remote's host. If a token with the scopes below is already saved there, there is nothing to set up.

**Where to make the token.** On your server or Codeberg: your profile picture → **Settings** → **Applications** → **Manage Access Tokens** → **Generate New Token**. Give it a name, choose its permissions, and copy the token, which is shown once. On Forgejo, give it access to all your repositories: a token limited to chosen ones can't have the user permission.

Guides: [Gitea](https://docs.gitea.com/development/api-usage), [Forgejo token scopes](https://forgejo.org/docs/latest/user/token-scope/) and [Codeberg](https://docs.codeberg.org/advanced/access-token/).

**What to grant.**

| Permission | Read | Read and write |
| --- | --- | --- |
| repository | Pull requests, reviews, threads, CI results, protected-branch warnings | Create and merge pull requests, publish releases |
| issue | The Issues tab, issue panels, hover cards, **From an issue** | Create, comment on, close and reopen issues |
| user | Who you are, for **Mine** and the issues assigned to you | |
| organization | Labels that belong to the organization, only to put one on a new issue | |

**In Current Client.** Settings → Integrations → the host's row: check **Provider**, turn the switch on, **Set token…** if you made one, then **Test connection**. If the host isn't listed, add it with **Add host…**. What isn't offered on these hosts is in [Host Integration](Host-Integration#gitea-and-forgejo).

## Jira Cloud

For a site at `https://<company>.atlassian.net`. A tracker always needs its own token; Git's sign-in is never used for it.

**Where to make the token.** At [id.atlassian.com, API tokens](https://id.atlassian.com/manage-profile/security/api-tokens): **Create API token**, give it a name and an expiration date (up to a year), **Create**, then copy it. It can't be shown again. Choose the plain **Create API token**, not the one with scopes: a scoped token works only through Atlassian's gateway, not at your site's address, which is where Current Client sends it.

Atlassian's guide: [Manage API tokens for your Atlassian account](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/).

**What to grant.** An API token acts as your account, with what it may see. Current Client only reads, and sees the issues in the projects you can browse.

**In Current Client.** Settings → Integrations → **Issue trackers** → **Add issue tracker…**, kind **Jira Cloud**, with the site address. Then on its row: turn the switch on, **Set token…**, which asks first for **The Atlassian account's email** and then the token, and **Test connection**. The email and token are sent together as basic auth.

## Jira Data Center

For a self-hosted Jira site, Jira 8.14 or newer, with a path in its address if it has one.

**Where to make the token.** In Jira: your avatar → **Profile** → **Personal access tokens** → **Create token**. Give it a name, and optionally have it expire after a number of days, then **Create**. Copy it before closing; it can't be shown again. Your administrator may limit how long tokens last.

Atlassian's guide: [Using personal access tokens](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html).

**What to grant.** A personal access token has your own permissions. Current Client only reads, and sees the issues in the projects you can browse.

**In Current Client.** Settings → Integrations → **Issue trackers** → **Add issue tracker…**, kind **Jira Data Center**, with the site address. Then on its row: turn the switch on, **Set token…**, and **Test connection**. The token is sent as a bearer token.

## OpenProject

For an OpenProject site, cloud or self-hosted, with a path in its address if it has one.

**Where to make the key.** In OpenProject: your avatar → **Account settings** → **Access tokens** → in the **API** section, **+ API token**. Give it a name and an expiry, then **Create**. The key is shown once. If there is no way to add one, an administrator may need to allow API tokens under **Administration** → **API and webhooks**.

OpenProject's guides: [Access tokens](https://www.openproject.org/docs/user-guide/account-settings/access-tokens/) and [API authentication](https://www.openproject.org/docs/api/introduction/#api-token-through-basic-auth).

**What to grant.** An API key acts as your account. Current Client only reads, and needs permission to view work packages in the projects you want to see, and to view users, for the names on comments.

**In Current Client.** Settings → Integrations → **Issue trackers** → **Add issue tracker…**, kind **OpenProject**, with the site address. Then on its row: turn the switch on, **Set token…** with the API key, and **Test connection**. The key is sent as basic auth with the user name `apikey`.

References are written `OP#123` and branches named like `feature/OP#123-fix-login`; see [Issue trackers](Issues-and-Trackers#issue-trackers). List project identifiers on the row if you want the Issues tab's **All** and **Closed** lists; the assigned list works without them.
