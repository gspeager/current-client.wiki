# Releases & the Changelog

The **Releases** tab has the release you are finishing at the top, under **Next release**, and below it the changelog it will carry: your commits grouped by their [Conventional Commits](https://www.conventionalcommits.org) types (`feat`, `fix`, `chore`, and so on).

> The changelog needs **Conventional Commits** on in Settings; with it off, only Next release is shown. When no commit in the range has a type, a short guide shows instead. The help icon opens the same guide, which links to conventionalcommits.org.

## Next release

**Next release** (**Release readiness** in Go to anything) checks the release before you tag it, and checks again whenever the repository changes, so it is current while you fix what it finds. Its first line names the version it proposes (from the commits since the last tag, or the last tag with its last number raised, such as `v1.1` → `v1.2`), the last release, the candidate (`HEAD`) and the target branch; **Edit** changes them and lists the repository's version files, one path per line, kept for that repository. **Refresh** checks again at once, and the line beside it says when it last checked.

Each check is one row: whether the working tree is clean, whether each version file has the new version and no longer the old one, whether the changelog as committed at the candidate has a section for the version, how many commits came since the last tag (the changelog below lists them), and with [host integration](Host-Integration) on, CI on the candidate and protection on the target branch, from the last refresh, with how long ago. A row that needs attention lists what it found, such as the lines that still name the old version; the others show it on hover.

The steps follow, in order: **Tag v1.2…** tags the candidate with an annotated tag, and once it is tagged **Publish release…** pushes the tag and makes the release on your host. The next step due is the highlighted one. Checks that need attention come first, and the rest are folded under **N other checks**; with warnings open, nothing is highlighted and the steps say to review them first. Nothing is tagged or published until you click.

## Publishing a release

**Publish release…** makes a release for a tag on the host. It is Next release's last step, and is also in a tag's menu in the sidebar and in Go to anything, where it takes the newest tag. It needs [host integration](Host-Integration) on for GitLab or GitHub and a token that can write.

The form's notes come from your changelog's section for that version as it was committed at the tag, or, when it has none, from the tag's commits since the tag before it, grouped as the changelog below groups them. Edit the name and notes, then **Publish release**: the tag is pushed to your remote first, and then the release is made. A host that already has a release for the tag says so.

## Building a changelog

- Pick a **From** and **To** ref. From defaults to your latest tag, and also offers **First commit**.
- Quick presets are available for the past 7, 30, or 90 days.
- **Split by release** groups entries under their respective tags instead of one flat list.
- Filter with **Types** and **Authors**, and turn **Author names** and **Dates** on or off.
- Untick a commit to leave it out; its hash opens it in History.
- An untagged section takes a **Version**: the suggested one, or **Unreleased**.
- Switch between a rendered preview and the raw Markdown, which can be edited by hand; changing a filter asks before discarding the edits. **Copy Markdown** copies it.

## Exporting

**Write to CHANGELOG.md** puts the sections into the repository's CHANGELOG.md, asking first before replacing a section that's already there; commit it from Changes. Its menu has **Save Markdown…**, **Save as HTML…** and **Save as PDF…**.

Your preferences (which types to show, author/date display, split mode, preview mode) are remembered between sessions.
