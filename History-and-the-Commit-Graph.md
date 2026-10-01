# History & the Commit Graph

The **Branch Graph & History** tab shows your commit history as a graph, with each branch drawn in its own lane color.

## Browsing

The commit list is virtualized, so it stays fast even in large repositories, and shows ref badges and author identity badges alongside each commit. Clicking a ref badge highlights that branch's ancestor chain and dims everything else.

## Searching and filtering

The toolbar lets you filter by:

- Free-text search (subject, author, or SHA)
- Branch (current, all, or a specific one)
- Date range
- Author
- Commit type (if you use Conventional Commits) — including a dedicated filter for breaking changes
- A "hide merges" toggle

You can also copy the currently visible graph as ASCII text.

## Acting on a commit

Right-click any commit for:

- Copy SHA
- Branch here
- Export as a patch
- Reset to here (soft, mixed, or hard)

A hard reset always asks for explicit confirmation, since it discards uncommitted changes and any commits after that point.

Opening a commit shows its full detail: metadata, signature status, changed files with an inline diff, and **Branch here** / **Cherry-pick** / **Revert** actions.

## Staying current

New commits that arrive since you last looked briefly flash in the list. Quick Switch (**⌘K**/**Ctrl+K**) can jump straight to a commit you search for.
