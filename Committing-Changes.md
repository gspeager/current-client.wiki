# Committing Changes

Write a commit message, choose its type, and commit or commit and push, from the composer under the file list in Changes.

## Writing a commit

- A subject line (with a 72-character counter) and an optional body.
- If your team uses [Conventional Commits](https://www.conventionalcommits.org), a type and scope picker appears. It's hidden if that setting is off. History will still detect and show commit types either way.
- Add co-authors from a picker of recently used authors; this adds proper `Co-authored-by:` trailers.
- **Amend** prefills the previous commit's message so you can edit and replace it.
- After **Squash into current** (see [Branches](Branches#merging-and-rebasing)), the message starts out listing the squashed commits, ready to edit.
- **Allow empty** lets you commit with nothing staged (for marker commits).
- **Sign** signs the commit with GPG; its default comes from your Git configuration.

Press **⌘/Ctrl+Enter** to commit from the message field.

## Commit and push

The Commit button is a split button: the dropdown next to it offers **Commit and push** as a single step, plus **Undo last commit**.

If the commit you're undoing has already been pushed, the confirmation is explicit that this rewrites published history.

## If your identity isn't set

If your name or email aren't configured, an inline prompt appears so you can set them before committing, for this repository only or globally. See **[Settings & Preferences](Settings-and-Preferences)**.

## Validation

The Commit button is disabled (not silently ignored) when the message is empty or nothing is staged. Amending is the exception, since it needs no new staged changes.

## Looking at a commit afterward

Opening a commit (from History or elsewhere) shows its signature status, parent commit(s), co-authors, and its changed files with an inline diff, along with **Branch here**, **Cherry-pick**, and **Revert** actions.

## Staged changes report

Above the commit message, Changes lists anything worth a second look in what's staged:

- **Secret-looking strings:** API keys and tokens, matched on this computer with [gitleaks](https://github.com/gitleaks/gitleaks)'s rules. The value is never shown in full. Test data folders are left out.
- **Conflict markers** left in.
- **Files over 10 MB.**
- **A lockfile changed without its manifest,** or packages changed in a manifest without its lockfile.
- **Sweeping changes to generated files:** 20 or more in folders like `dist/` and `vendor/`.
- **Fewer tests** than before, or **tests skipped**. Moving or renaming a test doesn't count.
- **A checker silenced,** such as `eslint-disable`, `@ts-ignore`, `nolint` or `noqa`.
- **CI files** and **agent instructions** changed, such as `.github/workflows/` or `AGENTS.md`.
- **Database migrations** added, changed or deleted.
- **What a package exports:** names added or removed, for Go and for a JavaScript or TypeScript package's index.

Click a finding to open its file, on its line where it has one. Findings only warn: they never stop a commit. Hover over one to see why it's listed. Past 100, some of each kind are listed, with how many more there are. Each rule can be turned off in **Settings → Git → Worth a second look**.
