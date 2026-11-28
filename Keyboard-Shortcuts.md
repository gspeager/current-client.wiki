# Keyboard Shortcuts

Every shortcut in one place, and the actions reachable from anywhere in the app.

## Keys

| macOS | Windows and Linux | Action |
|---|---|---|
| <kbd>⌘K</kbd> | <kbd>Ctrl+K</kbd> | Open Go to anything (branches, repositories, files, commits, tags, every view and action, Settings groups) |
| <kbd>⌘P</kbd> <kbd>⇧⌘P</kbd> | <kbd>Ctrl+P</kbd> <kbd>Ctrl+Shift+P</kbd> | Also open Go to anything, matching editors. Each of these keys closes it again |
| <kbd>⌘⇧F</kbd> | <kbd>Ctrl+Shift+F</kbd> | [Search in files](Search-in-Files) |
| <kbd>?</kbd> | <kbd>?</kbd> | List every keyboard shortcut (also **Shortcuts** in the status bar) |
| <kbd>⌘1</kbd> to <kbd>⌘6</kbd> | <kbd>Ctrl+1</kbd> to <kbd>Ctrl+6</kbd> | Switch between Changes, History and the other views, in tab order |
| <kbd>F6</kbd> <kbd>Shift+F6</kbd> | <kbd>F6</kbd> <kbd>Shift+F6</kbd> | Move to the next or previous pane |
| <kbd>⌘B</kbd> | <kbd>Ctrl+B</kbd> | Collapse or expand the sidebar |
| <kbd>⌘⇧T</kbd> | <kbd>Ctrl+Shift+T</kbd> | Fetch |
| <kbd>⌘⇧L</kbd> | <kbd>Ctrl+Shift+L</kbd> | Pull |
| <kbd>⌘⇧K</kbd> | <kbd>Ctrl+Shift+K</kbd> | Push |
| <kbd>⌘⇧Z</kbd> | <kbd>Ctrl+Shift+Z</kbd> | Undo last operation |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Home</kbd> <kbd>End</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Home</kbd> <kbd>End</kbd> | In any list, move between rows. In History and Changes the row opens as you reach it |
| <kbd>←</kbd> <kbd>→</kbd> | <kbd>←</kbd> <kbd>→</kbd> | In any list, reach the buttons in a row |
| <kbd>⌘Enter</kbd> | <kbd>Ctrl+Enter</kbd> | Commit, while focused in the commit message field |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Stage or unstage the selected working-tree file, unless a button, menu or other control has focus |
| <kbd>Alt+↑</kbd> <kbd>Alt+↓</kbd> | <kbd>Alt+↑</kbd> <kbd>Alt+↓</kbd> | Jump to the previous or next diff hunk |
| <kbd>F7</kbd> <kbd>Shift+F7</kbd> | <kbd>F7</kbd> <kbd>Shift+F7</kbd> | Jump to the next or previous diff hunk |
| <kbd>S</kbd> <kbd>U</kbd> <kbd>D</kbd> | <kbd>S</kbd> <kbd>U</kbd> <kbd>D</kbd> | With focus in the diff, stage, unstage or discard the current hunk. Discard asks first |
| <kbd>Shift+F10</kbd> | <kbd>Shift+F10</kbd> <kbd>Menu</kbd> | On a branch, file or commit row, open the row's actions menu, the same one right-click opens. <kbd>↑</kbd>, <kbd>↓</kbd>, <kbd>Home</kbd> and <kbd>End</kbd> move through it, and <kbd>Esc</kbd> closes it |

## With the mouse

| macOS | Windows and Linux | Action |
|---|---|---|
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | On the Push button, force-push instead of a normal push |
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | On the Pull button, pull with rebase |
| <kbd>Shift-click</kbd> | <kbd>Shift-click</kbd> | In the file list, select a range of files, across Staged and Unstaged |
| <kbd>⌘-click</kbd> or <kbd>Ctrl-click</kbd> | <kbd>Ctrl-click</kbd> | In the file list, add or remove one file. On macOS, Ctrl-click selects here rather than opening the right-click menu |
| <kbd>Click</kbd> <kbd>Shift-click</kbd> | <kbd>Click</kbd> <kbd>Shift-click</kbd> | On a diff line number, select a changed line or a range of lines, to stage, unstage or discard only those |

## Quick actions

Reachable from Go to anything, the Toolbox at the bottom of the sidebar, or its icon rail when the sidebar is collapsed:

- Terminal panel
- Reveal in Finder (macOS), Reveal in File Explorer (Windows) or Open in File Manager (Linux)
- Open in editor
- Undo last operation
- Reflog
- Bisect
- Apply patch

## Terminal

<kbd>Ctrl+\`</kbd> (<kbd>⌃\`</kbd> on macOS) opens the terminal panel and puts the focus in it. Pressed inside the panel, it hides the panel and returns you to where you were. While the terminal has the focus, every other key goes to the shell, except <kbd>Ctrl+Shift+C</kbd> and <kbd>Ctrl+Shift+V</kbd> (<kbd>⌃⇧C</kbd> and <kbd>⌃⇧V</kbd> on macOS), which copy and paste.
