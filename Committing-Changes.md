# Committing Changes

Write a commit message, choose its type, and commit or commit and push, from the composer under the file list in Changes.

## Writing a commit

- A subject line (with a 72-character counter) and an optional body.
- A type picker, and a scope field once a type is chosen, add a [Conventional Commits](https://www.conventionalcommits.org) prefix to the subject. Turn them off with **Conventional Commits** in **Settings → Git**. History shows commit types either way.
- Add co-authors from a picker of recently used authors: this adds `Co-authored-by:` trailers.
- **Amend last commit** prefills the previous commit's message, to edit and replace it; the button then reads **Amend**.
- After **Squash into current** (see [Branches](Branches#merging-and-rebasing)), the message starts out listing the squashed commits, ready to edit.
- **Allow empty commit** commits with nothing staged (for marker commits).
- **Sign this commit** signs it with the key Git is set up to sign with; it starts on when `commit.gpgsign` is set.

Press **⌘/Ctrl+Enter** to commit from the message field.

## Commit and push

The Commit button is a split button. Its dropdown has **Amend last commit**, **Allow empty commit** and **Sign this commit**, then **Commit and push**, as one step, and **Undo last commit**, which removes the last commit and keeps its changes staged.

If the commit being undone is already pushed, the confirmation says that this rewrites published history.

## If your identity isn't set

If your name or email isn't set, a prompt in the composer sets them before committing, for this repository only or globally. See **[Settings & Preferences](Settings-and-Preferences)**.

## Validation

The Commit button is disabled, and says why, when the message is empty, nothing is staged, or your name and email aren't set. **Amend last commit** and **Allow empty commit** need no staged changes.

## Looking at a commit afterward

Opening a commit, from History or anywhere else, shows its signature status, parents, co-authors and changed files, each with its diff, and the commit's actions, such as **Branch here**, **Cherry-pick** and **Revert**.

## Staged changes report

Above the commit message, Changes lists anything worth a second look in what's staged:

- **Secret-looking strings:** API keys and tokens, matched on this computer with [gitleaks](https://github.com/gitleaks/gitleaks)'s rules. The value is never shown in full. Test data folders are left out.
- **Conflict markers** left in.
- **Files over 10 MB.**
- **A lockfile changed without its manifest,** or packages changed in a manifest without its lockfile.
- **New dependencies:** each package a manifest such as `package.json` or `go.mod` lists that it didn't before, on the line that adds it. A version bump isn't new, and neither is a `go.mod` line marked `// indirect`.
- **Sweeping changes to generated files:** 20 or more in folders like `dist/` and `vendor/`.
- **Fewer tests** than before, or **tests skipped**. Moving or renaming a test doesn't count.
- **Test expectations changed with the code:** an assertion or expected value removed or rewritten in a test file, such as `expect(total).toBe(30)` or `want := 30`, when the same change edits code. A test may pass because it changed, not the code. Changes to tests alone don't count.
- **A checker silenced,** such as `eslint-disable`, `@ts-ignore`, `nolint` or `noqa`.
- **Placeholders left in:** a `TODO`, `FIXME`, `XXX` or `HACK` comment, or code that stops for lack of an implementation, such as `throw new Error('Not implemented')`, `raise NotImplementedError` or `todo!()`.
- **CI files** and **agent instructions** changed, such as `.github/workflows/` or `AGENTS.md`.
- **Database migrations** added, changed or deleted.
- **What a package exports:** names added or removed, for Go and for a JavaScript or TypeScript package's index.

Click a finding to open its file, on its line where it has one. Findings only warn: they never stop a commit. Hover over one to see why it's listed. Past 100, some of each kind are listed, with how many more there are. Each rule can be turned off in **Settings → Git → Worth a second look**.
