# Settings & Preferences

**Density** under Appearance makes History, the file list and the sidebar tighter. Settings shows one section at a time; pick one from the list on its left. Open Settings from the gear icon in the header, or jump to it from Go to anything (**⌘K**/**Ctrl+K**), where typing a group's name or something in it (`theme`, `jira`, `editor`) opens Settings on that group. The groups are listed down the left; click one to jump to it, and the list follows as you scroll.

## Appearance

- Theme: Light, Dark, or System.
- Branch lane color theme: Default, Vivid, or Muted, with a live preview.

## Git

- Your global name and email (a repository-specific identity, set when committing, overrides this).
- Path to the Git executable — Current Client needs at least Git 2.23.
- Toggle Conventional Commits on or off. Turning it off hides the commit-type picker and the changelog in the Releases tab, which keeps Next release; History still shows detected types either way.
- **Settings in effect**, with a repository open: the Git settings it uses and which file each comes from, so you can work out why Git is behaving unexpectedly. It flags an author name or email that's missing or overridden, `core.autocrlf`, commit signing with no program or key to be found, no credential helper, and a global ignore file. It changes nothing, signs nothing and hides credentials. Signing is only checked by finding its program and key, so a key that exists but fails isn't flagged. It needs Git 2.26 or newer.
- **Worth a second look**: a switch for each kind of finding listed above the commit message and in Read through, such as **Secret-looking strings**, **New dependencies**, **Placeholders left in** or **Agent instructions**. Turn a kind off and it isn't listed. Nothing is ever blocked either way.

## Tools and folders

- Your preferred external editor.
- A default folder for the Open/Clone dialogs to start from.
- **Terminal command**: **Install** adds `current-client` to your terminal, so `current-client .` opens the folder you're in. The row shows where it writes before it does. On macOS and Linux that's `~/.local/bin`; when that folder isn't on your `PATH`, the row gives the line to add to your shell's startup file; add it and open a new terminal. On Windows it's a folder of the app's own, which Install adds to your `PATH`, and new terminals have it. The command returns at once, even when the app wasn't running. **Remove** takes it out again. Where the `.deb` or `.rpm` package already installed the command, the row only says where it is. **Install terminal command** in Go to anything opens this row.

## Diff

- Whether whitespace-only changes are ignored by default in the diff viewer.

## Network

- Prune on fetch — every fetch also forgets remote branches that are gone from the remote. Off, **Fetch and prune** in the header's Fetch menu does it once.
- Background fetch interval — off by default, so nothing reaches the network unless you ask it to.

## Integrations

Per-host switches for GitLab and GitHub integration, off by default, with the provider type, API address, token and a connection test for each host. Below them, **Issue trackers** holds a Jira site whose issue keys link from your commits and branches. See [Host Integration](Host-Integration#jira-issue-keys).

## Managed by your organization

An administrator can fix the network switches for every user of a machine with a `policy.json` file: lock a host's integration off, force it on, set background fetch, or set the company's Jira site as every repository's default issue tracker. A setting the policy controls shows disabled with the label **Managed by organization policy**, and the app won't contact a locked host whatever the switch said before. The file's place on each platform, and its shape, are in the [integrations guide](https://github.com/gspeager/current-client/blob/develop/docs/integrations.md#managed-policy). With no file, nothing changes.

## Identity colors

Author badge colors are assigned automatically and consistently, but you can override any author's color here, or from the color swatch on a commit's detail panel. Overrides can be reset at any time.

## Support

The **Version** row shows the version you're running and holds **Check for updates**. It contacts github.com only when you click it, never on its own, and reads the newest published release's version and date from the releases page: you're up to date, a newer version is available (with **Open releases page**; nothing is downloaded or installed for you), you're ahead of the latest release, or a development build can't be compared. It gives up after ten seconds and has a **Cancel** button meanwhile. Without network access it says why in plain words, and the releases address is always there to copy and open from another computer.

A **Diagnostics** button copies your app and Git version, OS, which hosts integration is on for, and the last 20 errors shown to the clipboard, for sharing when troubleshooting. Repository paths, tokens and host answers are deliberately left out, **Leave out hostnames** replaces host names too, and nothing is ever sent anywhere automatically.
