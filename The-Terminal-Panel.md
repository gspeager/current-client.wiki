# The Terminal Panel

The terminal panel is a shell docked under the current repository, started in its folder with Git on the `PATH`.

## Opening it

**Ctrl+\`** (**⌃\`** on macOS), **Terminal** in the status bar or the Toolbox, or **Terminal panel** in Go to anything opens the panel and puts the focus in it. Pressed inside the panel, the same key hides it and returns you to where you were, as does **Hide**. Hiding it doesn't end its shells.

Your organization can turn the terminal panel and Tasks off in `policy.json`. They are then gone from the app.

On macOS and Linux the shell is your own. On Windows it's PowerShell (PowerShell 7 when it's installed), and **Settings → Tools and folders → Terminal shell** can choose Git Bash or Command Prompt.

## Shells and tabs

Each repository tab has its own shells, and **+** adds another. A shell keeps running while its tab is in the background, with a mark on the tab. Closing a tab or quitting with a process still running asks first, and nothing is left running afterward.

A branch, commit or stash you make there shows up in the app. **Tasks**, in the panel, runs the project's own commands: see [Worktree Board & Tasks](Worktree-Board-and-Tasks#tasks).

## Keys

While the terminal has the focus, every key goes to the shell, except **Ctrl+\`**, which hides the panel, and **Ctrl+Shift+C** and **Ctrl+Shift+V** (**⌃⇧C** and **⌃⇧V** on macOS), which copy and paste.

## What's kept

What you type and what appears stays in memory. It's never logged, written to disk or included in Diagnostics.
