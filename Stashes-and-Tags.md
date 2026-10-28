# Stashes & Tags

Both panels live in the Nav Pane. Each folds from its header, and starts closed while it has nothing in it; the **Stash** and **New tag** buttons stay on the header and open the section when used. A stash or tag row's buttons appear when you rest on it, and right-clicking the row opens a menu with the same actions: for a stash, Show changes, Apply, Pop and Drop; for a tag, Open on host, Publish release…, Push tag, Copy name, Delete on remote… and Delete….

## Stashes

A stash shelves your current uncommitted changes so you can come back to a clean working tree, then bring them back later.

- The **Stash** button is disabled when your working tree is already clean — there'd be nothing to stash.
- Add an optional message, and choose whether to include untracked files.
- **Keep staged changes** stashes only what isn't staged, leaving your staged changes in place.
- To stash just some files, select them in Changes — across Staged and Unstaged if you like — and choose **Stash** from the right-click menu. Only those files go into the stash; anything else you've staged stays staged.
- **Show changes** on a stash opens a full-height sheet listing the files it changed, with the first one's diff already open — including untracked files it saved.
- Each stash entry can be **Applied** (kept in the stash list), **Popped** (applied and removed), or **Dropped** (removed without applying — this is destructive and asks for confirmation).

## Tags

Tags mark a specific commit, typically for a release. They're listed newest first, by the date each tag was made, so the latest release is at the top and `v0.10.0` comes after `v0.9.0` rather than before `v0.2.0`.

- Create a tag against any commit, with an optional message — leaving the message blank creates a lightweight tag instead of an annotated one.
- Annotated tags can be expanded to show their full message.
- **Push** sends a tag to your remote (defaulting to `origin` or your first configured remote).
- **Delete** removes a tag locally — it doesn't affect any copies already pushed to a remote. This can't be undone from within the app, so it asks for confirmation first.
- **Delete on remote** removes a tag from the remote it was pushed to, so it doesn't come back the next time you fetch.
- **Release readiness** moved to the [Releases tab](Changelog-Generator#next-release), where it stays up to date while you finish a release, with **Tag** and **Publish release…** as its steps.
- **Publish release on host**, with [host integration](Host-Integration) on for GitLab or GitHub and a token that can write, makes a release for the tag on the host. The form's notes come from your changelog's section for that version as it was committed at the tag, or, when it has none, from the tag's commits since the tag before it, grouped as the [Changelog Generator](Changelog-Generator) groups them. Edit the name and notes, then **Publish release**: the tag is pushed to your remote first, and then the release is made. A host that already has a release for the tag says so.
