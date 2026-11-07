# Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| **⌘K** / **Ctrl+K** | Open Go to anything (branches, repos, files, commits, tags, every view and action, Settings groups) |
| **⌘P**, **⇧⌘P** / **Ctrl+P**, **Ctrl+Shift+P** | Also open Go to anything, matching editors. Each of these keys and **⌘K** / **Ctrl+K** closes it again |
| **⌘⇧F** / **Ctrl+Shift+F** | [Search in files](Search-in-Files) |
| **?** | List every keyboard shortcut (also **Shortcuts** in the status bar) |
| **⌘1**–**⌘6** / **Ctrl+1**–**Ctrl+6** | Switch between Changes, History and the other views, in tab order |
| **F6** / **Shift+F6** | Move to the next or previous pane |
| **⌘B** / **Ctrl+B** | Collapse or expand the sidebar |
| **⌘⇧T** / **Ctrl+Shift+T** | Fetch |
| **⌘⇧L** / **Ctrl+Shift+L** | Pull |
| **⌘⇧K** / **Ctrl+Shift+K** | Push |
| **⌘⇧Z** / **Ctrl+Shift+Z** | Undo last operation |
| **↑** / **↓**, **Home** / **End** (any list) | Move between rows. In History and Changes the row opens as you reach it |
| **←** / **→** (any list) | Reach the buttons in a row |
| **⌘/Ctrl+Enter** | Commit (while focused in the commit message field) |
| **Space** | Toggle stage/unstage for the selected working-tree file, unless a button, menu or other control has focus |
| **Alt+↑** / **Alt+↓** | Jump to the previous/next diff hunk |
| **F7** / **Shift+F7** | Jump to the next/previous diff hunk |
| **S**, **U**, **D** (focus in the diff) | Stage, unstage or discard the current hunk. Discard asks first |
| **Shift-click** (Push button) | Force-push instead of a normal push |
| **Shift-click** (Pull button) | Pull with rebase |
| **Shift+F10** / **Menu key** (branch, file or commit row) | Open the row's actions menu, the same one right-click opens. **↑**/**↓**, **Home** and **End** move through it; **Esc** closes it. |
| **Shift-click** / **Ctrl/Cmd-click** (file list) | Select a range of files / add or remove one file — across Staged and Unstaged. On macOS, Ctrl-click selects here rather than opening the right-click menu. |
| **Click** / **Shift-click** (diff line number) | Select a changed line / a range of lines, to stage, unstage, or discard just those |

## Always-available quick actions

Reachable from Go to anything, the Toolbox at the bottom of the Nav Pane, or its icon rail when the pane is collapsed:

- Terminal panel
- Reveal in Finder (macOS), Reveal in File Explorer (Windows) or Open in File Manager (Linux)
- Open in editor
- Undo last operation
- Reflog
- Bisect
- Apply patch

## Terminal

**Ctrl+\`** opens the terminal panel and puts the focus in it. Pressed inside the panel, it hides the panel and returns you to where you were. While the terminal has the focus, every other key goes to the shell, except **Ctrl+Shift+C** and **Ctrl+Shift+V**, which copy and paste.
