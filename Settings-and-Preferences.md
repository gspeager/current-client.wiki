# Settings & Preferences

Theme, Git identity, tools, diff, network and integrations. Open Settings from the gear in the header or from Go to anything.

Settings shows one group at a time; pick one from the list on its left. In Go to anything (**⌘K**/**Ctrl+K**), typing a group's name or something in it (`theme`, `jira`, `editor`) opens Settings on that group.

## Appearance

- Theme: Light, Dark, or System.
- **Density** makes History, the file list and the sidebar tighter.
- Branch lane color theme: Default, Vivid, or Muted, with a live preview.

## Git

- Your global name and email (a repository-specific identity, set when committing, overrides this).
- Path to the Git executable. Current Client needs at least Git 2.23.
- Turn Conventional Commits on or off. Turning it off hides the commit-type picker and the changelog in the Releases tab, which keeps Next release; History still shows detected types either way.
- **Settings in effect**, with a repository open: the Git settings it uses and which file each comes from, so you can work out why Git is behaving unexpectedly. It flags an author name or email that's missing or overridden, `core.autocrlf`, commit signing with no program or key to be found, no credential helper, and a global ignore file. It changes nothing, signs nothing and hides credentials. Signing is only checked by finding its program and key, so a key that exists but fails isn't flagged. It needs Git 2.26 or newer.

## Tools and folders

- Your preferred external editor.
- A default folder for the Open/Clone dialogs to start from.

## Diff

- Whether whitespace-only changes are ignored by default in the diff viewer.

## Network

- Prune on fetch: every fetch also forgets remote branches that are gone from the remote. Off, **Fetch and prune** in the header's Fetch menu does it once.
- Background fetch interval: off by default, so nothing reaches the network unless you ask it to.

## Integrations

Per-host switches for GitLab and GitHub integration, off by default, with the provider type, API address, token and a connection test for each host. Below them, **Issue trackers** holds a Jira site whose issue keys link from your commits and branches. See [Host Integration](Issues-and-Jira#jira-issue-keys).

## Git hooks

**Hooks** in the sidebar's Toolbox, or **Git hooks** in Go to anything, lists the hooks Git runs in this repository: the files in its hooks folder (where `core.hooksPath` points, if it's set), and with Git 2.54 or newer, hooks set in Git config, with the config they come from. Its switch turns a hook off without deleting it, and on again; a hook that's off says **Off**. On macOS and Linux that's the file's executable bit; on Windows the file is renamed with `.off`; a hook set in config gets `hook.<name>.enabled` in this repository's config.

- A folder set by a global `core.hooksPath` applies to every repository, and worktrees share their repository's hooks; the window says so.
- When the hooks folder is tracked in the repository (`.githooks`, say), switching a hook is a change to commit, and it asks first.
- A hook written by Husky, pre-commit or Lefthook says so, without a switch: turn it off in that tool, or the tool would write it back.

Current Client never runs a hook from this window.

## Managed by your organization

An administrator can fix the network switches for every user of a machine with a `policy.json` file: lock a host's integration off, force it on, set background fetch, or set the company's Jira site as every repository's default issue tracker. A setting the policy controls shows disabled with the label **Managed by organization policy**, and the app won't contact a locked host whatever the switch said before. The file's place on each platform, and its shape, are in the [integrations guide](https://github.com/gspeager/current-client/blob/develop/docs/integrations.md#managed-policy). With no file, nothing changes.

## Identity colors

Author badge colors are assigned automatically and consistently, but you can override any author's color here, or from the color swatch on a commit's detail panel. Overrides can be reset at any time.

## Support

The **Version** row shows the version you're running and holds **Check for updates**. It contacts github.com only when you click it, never on its own, and reads the newest published release's version and date from the releases page: you're up to date, a newer version is available (with **Open releases page**; nothing is downloaded or installed for you), you're ahead of the latest release, or a development build can't be compared. It gives up after ten seconds and has a **Cancel** button meanwhile. Without network access it says why in plain words, and the releases address is always there to copy and open from another computer.

A **Diagnostics** button copies your app and Git version, OS, which hosts integration is on for, and the last 20 errors shown to the clipboard, for sharing when troubleshooting. Repository paths, tokens and host answers are deliberately left out, **Leave out hostnames** replaces host names too, and nothing is ever sent anywhere automatically.
