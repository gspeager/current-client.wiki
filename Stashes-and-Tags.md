# Stashes & Tags

Both panels live in the Nav Pane.

## Stashes

A stash shelves your current uncommitted changes so you can come back to a clean working tree, then bring them back later.

- The **Stash** button is disabled when your working tree is already clean — there'd be nothing to stash.
- Add an optional message, and choose whether to include untracked files.
- Each stash entry can be **Applied** (kept in the stash list), **Popped** (applied and removed), or **Dropped** (removed without applying — this is destructive and asks for confirmation).

## Tags

Tags mark a specific commit, typically for a release.

- Create a tag against any commit, with an optional message — leaving the message blank creates a lightweight tag instead of an annotated one.
- Annotated tags can be expanded to show their full message.
- **Push** sends a tag to your remote (defaulting to `origin` or your first configured remote).
- **Delete** removes a tag locally — it doesn't affect any copies already pushed to a remote. This can't be undone from within the app, so it asks for confirmation first.
