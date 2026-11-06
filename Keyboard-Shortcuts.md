# Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| **⌘K** / **Ctrl+K** | Open Go to anything (branches, repos, files, commits, tags, every view and action, Settings groups) |
| **⌘⇧F** / **Ctrl+Shift+F** | [Search in files](Search-in-Files) |
| **⌘/Ctrl+Enter** | Commit (while focused in the commit message field) |
| **Space** | Toggle stage/unstage for the selected working-tree file |
| **Alt+↑** / **Alt+↓** | Jump to the previous/next diff hunk |
| **Shift-click** (Push button) | Force-push instead of a normal push |
| **Shift-click** (Pull button) | Pull with rebase |
| **Shift+F10** / **Menu key** (branch, file or commit row) | Open the row's actions menu, the same one right-click opens. **↑**/**↓**, **Home** and **End** move through it; **Esc** closes it. |
| **Shift-click** / **Ctrl/Cmd-click** (file list) | Select a range of files / add or remove one file — across Staged and Unstaged. On macOS, Ctrl-click selects here rather than opening the right-click menu. |
| **Click** / **Shift-click** (diff line number) | Select a changed line / a range of lines, to stage, unstage, or discard just those |

## Always-available quick actions

Reachable from Go to anything, the Toolbox at the bottom of the Nav Pane, or its icon rail when the pane is collapsed:

- Open Terminal
- Reveal in Finder (macOS), Reveal in File Explorer (Windows) or Open in File Manager (Linux)
- Open in editor
- Undo last operation
- Reflog
- Bisect
- Apply patch

## Terminal

**Ctrl+\`** opens the terminal panel and puts the focus in it. Pressed inside the panel, it hides the panel and returns you to where you were. While the terminal has the focus, every other key goes to the shell, except **Ctrl+Shift+C** and **Ctrl+Shift+V**, which copy and paste.
