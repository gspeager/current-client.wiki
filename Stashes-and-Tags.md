# Stashes & Tags

A stash shelves uncommitted work; a tag marks a commit, usually a release. Both have a section in the sidebar.

Each section folds from its header, and starts closed while it has nothing in it; the **Stash changes** and **New tag** buttons stay on the header and open the section when used. Resting on a row shows its most-used buttons. Right-clicking it, or its **More actions** button, opens every action: for a stash, **Show changes**, **Apply (keep in list)**, **Pop (apply and remove)** and **Drop…**; for a tag, **Open on host**, **Publish release…**, **Add note…**, **Push tag**, **Copy name**, **Delete on remote…** and **Delete…**.

## Stashes

- The **Stash changes** button is disabled when your working tree is already clean, with nothing to stash.
- Add an optional message, and choose whether to include untracked files.
- **Keep staged changes** stashes only what isn't staged, leaving your staged changes in place.
- To stash only some files, select them in Changes, across Staged and Unstaged if you like, and choose **Stash** from the right-click menu. Only those files go into the stash; anything else you've staged stays staged.
- **Show changes** on a stash opens a full-height sheet listing the files it changed, with the first one's diff already open, untracked files it saved included.
- Each stash entry can be **Applied** (kept in the stash list), **Popped** (applied and removed), or **Dropped** (removed without applying, which asks for confirmation first).

## Tags

Tags mark a specific commit, typically for a release. They're listed newest first, by the date each tag was made, so the latest release is at the top and `v0.10.0` comes after `v0.9.0` rather than before `v0.2.0`.

- **New tag** tags the checked-out commit, with an optional message. Leaving the message blank creates a lightweight tag instead of an annotated one.
- Annotated tags can be expanded to show their full message.
- **Push tag** sends a tag to your remote (defaulting to `origin` or your first configured remote).
- **Delete…** removes a tag locally. It doesn't affect any copies already pushed to a remote. This can't be undone from within the app, so it asks for confirmation first.
- **Delete on remote…** removes the tag from `origin` (or your first remote), so it doesn't come back the next time you fetch. The local tag is kept.
- **Next release**, in the [Releases tab](Releases-and-the-Changelog#next-release), checks a release before you tag it.
- **Publish release…** makes a release for the tag on your host. See [Publishing a release](Releases-and-the-Changelog#publishing-a-release).
