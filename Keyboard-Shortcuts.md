# Keyboard Shortcuts

Every shortcut in one place, and the actions reachable from anywhere in the app.

## Keys

| macOS | Windows and Linux | Action |
|---|---|---|
| <kbd>⌘K</kbd> | <kbd>Ctrl+K</kbd> | Open Go to anything (branches, repositories, files, commits, tags, every view and action, Settings groups) |
| <kbd>⌘P</kbd> <kbd>⌘⇧P</kbd> | <kbd>Ctrl+P</kbd> <kbd>Ctrl+Shift+P</kbd> | Also open Go to anything, matching editors. Each of these keys closes it again |
| <kbd>⌘⇧F</kbd> | <kbd>Ctrl+Shift+F</kbd> | [Search in files](Search-in-Files) |
| <kbd>?</kbd> | <kbd>?</kbd> | List every keyboard shortcut (also **Shortcuts** in the status bar) |
| <kbd>⌘1</kbd> to <kbd>⌘8</kbd> | <kbd>Ctrl+1</kbd> to <kbd>Ctrl+8</kbd> | Switch views in tab order: Changes, History, Issues, Pull requests, Activity, Explore, Handoff, Releases. Without a host's tabs, the later views move up |
| <kbd>F6</kbd> <kbd>⇧F6</kbd> | <kbd>F6</kbd> <kbd>Shift+F6</kbd> | Move to the next or previous pane |
| <kbd>⌘B</kbd> | <kbd>Ctrl+B</kbd> | Collapse or expand the sidebar |
| <kbd>⌃\`</kbd> | <kbd>Ctrl+\`</kbd> | Open [the terminal panel](The-Terminal-Panel), or hide it from inside |
| <kbd>⌘⇧T</kbd> | <kbd>Ctrl+Shift+T</kbd> | Fetch |
| <kbd>⌘⇧L</kbd> | <kbd>Ctrl+Shift+L</kbd> | Pull |
| <kbd>⌘⇧K</kbd> | <kbd>Ctrl+Shift+K</kbd> | Push |
| <kbd>⌘⇧Z</kbd> | <kbd>Ctrl+Shift+Z</kbd> | Undo last operation |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Home</kbd> <kbd>End</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Home</kbd> <kbd>End</kbd> | In any list, move between rows. In History and Changes the row opens as you reach it |
| <kbd>←</kbd> <kbd>→</kbd> | <kbd>←</kbd> <kbd>→</kbd> | In any list, reach the buttons in a row |
| <kbd>⌘↩</kbd> | <kbd>Ctrl+Enter</kbd> | Commit, while focused in the commit message field |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Stage or unstage the selected working-tree file, unless a button, menu or other control has focus |
| <kbd>⌥↑</kbd> <kbd>⌥↓</kbd> | <kbd>Alt+↑</kbd> <kbd>Alt+↓</kbd> | Jump to the previous or next diff hunk, or conflict |
| <kbd>F7</kbd> <kbd>⇧F7</kbd> | <kbd>F7</kbd> <kbd>Shift+F7</kbd> | Jump to the next or previous diff hunk, or conflict |
| <kbd>S</kbd> <kbd>U</kbd> <kbd>D</kbd> | <kbd>S</kbd> <kbd>U</kbd> <kbd>D</kbd> | With focus in the diff, stage, unstage or discard the current hunk. Discard asks first |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> | <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> | With focus in a [conflicted file](Resolving-Conflicts#conflict-by-conflict), take the left side, the right side or both for the current conflict |
| <kbd>⇧↑</kbd> <kbd>⇧↓</kbd> | <kbd>Shift+↑</kbd> <kbd>Shift+↓</kbd> | In History, select [several commits](History-and-the-Commit-Graph#several-commits-as-one-change) to read as one change |
| <kbd>⇧F10</kbd> | <kbd>Shift+F10</kbd> <kbd>Menu</kbd> | On a branch, file or commit row, open the row's actions menu, the same one right-click opens. <kbd>↑</kbd>, <kbd>↓</kbd>, <kbd>Home</kbd> and <kbd>End</kbd> move through it, and <kbd>Esc</kbd> closes it |

## Code map

With the focus on [Explore](Explore)'s map, in Code or Changes:

| macOS | Windows and Linux | Action |
|---|---|---|
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> | <kbd>←</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> | Go to the next file that way |
| <kbd>Page Up</kbd> <kbd>Page Down</kbd> | <kbd>Page Up</kbd> <kbd>Page Down</kbd> | Go to the previous or next file |
| <kbd>↩</kbd> | <kbd>Enter</kbd> | Open the file |
| <kbd>⇧↩</kbd> | <kbd>Shift+Enter</kbd> | Open its folder |
| <kbd>Backspace</kbd> <kbd>Esc</kbd> | <kbd>Backspace</kbd> <kbd>Esc</kbd> | Back out of the folder |
| <kbd>Home</kbd> <kbd>End</kbd> | <kbd>Home</kbd> <kbd>End</kbd> | Go to the first or last file |

Structure, Timeline and the Conflict grid have arrow keys of their own: see [Explore](Explore#by-keyboard) and [Conflict Grid](Conflict-Grid#by-keyboard).

## With the mouse

| macOS | Windows and Linux | Action |
|---|---|---|
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | On the Push button, force-push (with lease) after asking, instead of a normal push |
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | On the Pull button, pull with rebase |
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | In the file list, select a range of files, across Staged and Unstaged |
| <kbd>⌘-click</kbd> or <kbd>Ctrl-click</kbd> | <kbd>Ctrl-click</kbd> | In the file list, add or remove one file. On macOS, Ctrl-click selects here rather than opening the right-click menu |
| <kbd>Click</kbd> <kbd>Shift-click</kbd> | <kbd>Click</kbd> <kbd>Shift-click</kbd> | On a diff line number, select a changed line or a range of lines, to stage, unstage or discard only those |

## Quick actions

Reachable from Go to anything, the Toolbox at the bottom of the sidebar, or its icon rail when the sidebar is collapsed:

- Terminal panel
- Reveal in Finder (macOS), Reveal in File Explorer (Windows) or Open in File Manager (Linux)
- Open in editor
- Open repository on the host, when the repository has one
- Undo last operation
- Recover discarded work
- Reflog
- Bisect
- Apply patch
- Git hooks
- Maintenance: Check integrity and Run cleanup

## Terminal

While [the terminal panel](The-Terminal-Panel) has the focus, every key goes to the shell, except <kbd>Ctrl+\`</kbd> (<kbd>⌃\`</kbd> on macOS), which hides the panel and returns you to where you were, and <kbd>Ctrl+Shift+C</kbd> and <kbd>Ctrl+Shift+V</kbd> (<kbd>⌃⇧C</kbd> and <kbd>⌃⇧V</kbd> on macOS), which copy and paste.
