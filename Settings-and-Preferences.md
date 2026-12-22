# Settings & Preferences

Theme, Git identity, tools, diff, network and integrations. Open Settings from your initials in the header or from Go to anything.

Settings shows one group at a time; pick one from the list on its left. In Go to anything (**⌘K**/**Ctrl+K**), typing a group's name or something in it (`theme`, `jira`, `editor`) opens Settings on that group.

## Appearance

- **Theme**: System, Dark or Light; Dark by default. System follows the operating system's setting.
- **Density**: Comfortable or Compact, for how tightly History, the file list and the sidebar pack their rows.
- **Commit sizes**: a bar on each commit in [History](History-and-the-Commit-Graph#browsing) for the lines it added and removed. Off by default.
- **Changes in other worktrees**: a row in History for each of the repository's other worktrees with uncommitted changes. On by default.
- **Lane colors**: Default, Vivid or Muted, for branches in the commit graph, branch pills and sidebar dots. Sample rows under it show the colors and density in effect.

## Git

- **Name and email**: your global Git identity (`user.name` and `user.email`). A repository's own identity, set when committing, overrides it.
- **Identity by remote**: rules for the name and email to commit as, by the host or path a repository's remotes match. See [The right email for each remote](Committing-Changes#the-right-email-for-each-remote).
- **Git executable**: the Git that Current Client runs, the one on your `PATH` unless you choose another. It needs Git 2.23 or newer.
- **Conventional Commits**: on, the commit form has the type picker. Off, the changelog in the Releases tab is hidden too, and Next release stays. History shows detected types either way.
- **Snapshots kept**: how many snapshots each repository keeps for [Recover](Undo-and-Recovering-Work#recover-discarded-work): 10, 25, 50, 100 or 200; 50 by default.
- **Worth a second look**: a switch for each check listed above the commit message for what's staged, and in [Read through](Read-Through#worth-a-second-look) for a whole branch: secret-looking strings, conflict markers, files over 10 MB, a lockfile out of step with its manifest, new dependencies, sweeping changes to generated files, fewer tests, tests skipped, test expectations changed with the code, checkers silenced, placeholders left in, CI files, agent instructions, database migrations, and what a package exports. The secrets check covers [what a push sends](Push-Preview#secrets) too. Nothing is blocked either way.
- **Settings in effect**, with a repository open: the Git settings it uses and which file each comes from, to work out why Git is behaving unexpectedly. It flags an author name or email that's missing or overridden, `core.autocrlf`, commit signing with no program or key to be found, no credential helper, and a global ignore file. It changes nothing, signs nothing and hides credentials. Signing is only checked by finding its program and key, so a key that exists but fails isn't flagged. It needs Git 2.26 or newer.

## Tools and folders

- **Editor**: what **Open in editor** opens. VS Code (`code`, on your `PATH`) unless you choose another.
- **Terminal shell**, on Windows: what [the terminal panel](The-Terminal-Panel) runs, PowerShell, Git Bash or Command Prompt. New shells use it.
- **Default repository location**: the folder the Open and Clone dialogs start in.
- **Terminal command**: where the `current-client` command goes, with **Install** to write it there and **Remove** to take it out. Then `current-client .` opens the folder a terminal is in. Where the app's package installed the command, the row says so and has no button. See [Getting Started](Getting-Started#from-outside-the-app).

## Diff

- **Ignore whitespace**: whether diffs start with whitespace-only changes hidden: in Changes, History, File history, Compare, stashes and Read through. Each diff can still switch it.

## Network

- **Prune on fetch**: every fetch also forgets remote branches that are gone from the remote. Off, **Fetch and prune** in the header's Fetch menu does it once.
- **Background fetch**: Off, or every 5, 15 or 30 minutes, or every hour. It's off by default, so a remote is only contacted when you fetch, pull or push.
- **Preview every push**: on, every push shows [what it sends](Push-Preview) first. Off, the preview shows only for a force-push, a new branch, tags, a pre-push hook or something worth a second look.
- **Offline** and **Connections**: below.

### Offline

**Offline** stops the app's own connections until you turn it off: fetch, pull, push and clone, every request to a host or an issue tracker, and **Check for updates**. Each is refused before Git starts or a credential is asked for, and the status bar says **Offline**.

- **A remote on disk** still works, since it makes no connection.
- **Background fetch** waits.
- **What Git downloads along the way** is held back too. A fetch, pull or push leaves submodules alone (Git 2.31 or newer), a partial clone doesn't fetch missing files (Git 2.44 or newer), and Git LFS files stay pointers at checkout and aren't uploaded.
- **The terminal panel, tasks and Git hooks** aren't stopped.

### Connections

**Connections** lists every connection the app made or asked Git to make since it started, newest first: each request to a host or an issue tracker, each Git command that can reach a remote, and **Check for updates**. Each has its time, where it went, what it asked for, the result, and whether an **Action** of yours or the background fetch's **Timer** started it. One that Offline refused is there as **Blocked**.

Passwords and tokens are masked. The list is kept in memory only, the latest 1,000, and is gone when the app quits; **Copy as text** copies it. In a partial clone Git can also fetch on its own, which isn't listed. The fetched time and the host and tracker names in the status bar open it.

## Integrations

**Hosts** lists the hosts in the open repository's remotes and any added with **Add host…**, each with its switch for GitHub, GitLab, Gitea or Forgejo integration (off by default), provider type, API address, token, **Test connection** and **Remove**. Below them, **Issue trackers** holds a Jira or OpenProject site whose references (`PROJ-123`, `OP#123`) link from your commits and branches, each with its own switch, token and connection test for reading its issues in the app. See [Issues & Trackers](Issues-and-Trackers#issue-trackers) and [Connecting Hosts & Trackers](Connecting-Hosts-and-Trackers).

## Identity colors

Author badge colors are assigned automatically and consistently. Change your own from **Badge color…** in the menu your initials open, and anyone's from the swatch in a commit's details in History. A color is saved on this computer only. **Custom badge colors** lists the ones you've changed, each with **Reset** to return it to its default.

## Support

**Open guide**, in the **User guide** row, opens the user guide in a window of its own. It's part of the app, so it opens without a connection and describes the version you have. **User guide** in Go to anything or the menu your initials open does too, and on macOS **Help → Current Client Guide**. A link to a website opens in your browser.

The **Version** row shows the version you're running and holds **Check for updates**. It contacts github.com only when you click it, never on its own, and reads the newest published release's version and date from the releases page: you're up to date, a newer version is available (with **Open releases page**; nothing is downloaded or installed for you), you're ahead of the latest release, or a development build can't be compared. It gives up after ten seconds and has a **Cancel** button meanwhile. Without network access it says why, and the releases address is always there to copy and open from another computer.

**Copy diagnostics**, in the **Diagnostics** row, copies your app and Git versions, OS, which hosts integration is on for, and the last 20 errors shown, to paste into a bug report. Repository paths, tokens and host answers are left out, **Leave out hostnames** replaces host names too, and nothing is sent anywhere.

## Git hooks

Git hooks aren't a Settings group: **Hooks** in the sidebar's Toolbox, or **Git hooks** in Go to anything, lists the hooks Git runs in this repository: the files in its hooks folder (where `core.hooksPath` points, if it's set), and with Git 2.54 or newer, hooks set in Git config, with the config they come from. Its switch turns a hook off without deleting it, and on again; a hook that's off says **Off**. On macOS and Linux that's the file's executable bit; on Windows the file is renamed with `.off`; a hook set in config gets `hook.<name>.enabled` in this repository's config.

- A folder set by a global `core.hooksPath` applies to every repository, and worktrees share their repository's hooks; the window says so.
- When the hooks folder is tracked in the repository (`.githooks`, say), switching a hook is a change to commit, and it asks first.
- A hook written by Husky, pre-commit or Lefthook says so, without a switch: turn it off in that tool, or the tool would write it back. With Husky 9, only the hooks with a script in `.husky` are listed.

Current Client never runs a hook from this window.

## Managed by your organization

An administrator can fix the network switches for every user of a machine with a `policy.json` file: lock a host's integration off, force it on, set background fetch, turn [Offline](#offline) on or off, set the company's Jira or OpenProject site as every repository's default issue tracker, or turn off the terminal panel and Tasks. With those off, **Terminal shell** isn't shown. A setting the policy controls shows disabled with the label **Managed by organization policy**, and the app won't contact a locked host whatever the switch said before. The file's place on each platform, and its shape, are in the [integrations guide](https://github.com/gspeager/current-client/blob/develop/docs/integrations.md#managed-policy). With no file, nothing changes.
