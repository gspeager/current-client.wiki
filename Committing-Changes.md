# Committing Changes

The commit composer sits below the file list in Changes.

## Writing a commit

- A subject line (with a 72-character counter) and an optional body.
- If your team uses [Conventional Commits](https://www.conventionalcommits.org), a type/scope picker appears — it's hidden if that setting is off. History will still detect and show commit types either way.
- Add co-authors from a picker of recently used authors; this adds proper `Co-authored-by:` trailers.
- **Amend** prefills the previous commit's message so you can edit and replace it.
- After **Squash into current** (see [Branches](Branches#merging-and-rebasing)), the message starts out listing the squashed commits, ready to edit.
- **Allow empty** lets you commit with nothing staged (useful for marker commits).
- **Sign** signs the commit with GPG; its default comes from your Git configuration.

Press **⌘/Ctrl+Enter** to commit from the message field.

## Commit and push

The Commit button is a split button — the dropdown next to it offers **Commit and push** as a single step, plus **Undo last commit**.

If the commit you're undoing has already been pushed, the confirmation is explicit that this rewrites published history.

## If your identity isn't set

If your name or email aren't configured, an inline prompt appears so you can set them before committing — either for this repository only, or globally. See **[Settings & Preferences](Settings-and-Preferences)**.

## Validation

The Commit button is disabled (not silently ignored) when the message is empty or nothing is staged — except when amending, which doesn't require new staged changes.

## Looking at a commit afterward

Opening a commit (from History or elsewhere) shows its signature status, parent commit(s), co-authors, and its changed files with an inline diff, along with **Branch here**, **Cherry-pick**, and **Revert** actions.

## Staged changes report

Above the commit message, Changes lists anything worth a second look in what's staged:

- **Secret-looking strings:** API keys and tokens, matched on this computer with [gitleaks](https://github.com/gitleaks/gitleaks)'s rules. The value is never shown in full. Test data folders are left out.
- **Conflict markers** left in.
- **Files over 10 MB.**
- **A lockfile changed without its manifest,** or packages changed in a manifest without its lockfile.
- **New dependencies:** a package a manifest lists that it didn't before, such as in `package.json` or `go.mod`. A version bump isn't new.
- **Sweeping changes to generated files:** 20 or more in folders like `dist/` and `vendor/`.
- **Fewer tests,** and **tests skipped,** or marked to run alone so the rest are skipped.
- **Test expectations changed with the code:** an assertion or expected value removed or rewritten in a test, when code changes too.
- **Checkers silenced:** a directive such as `eslint-disable` or `@ts-ignore` added.
- **Placeholders left in:** an added `TODO` or `FIXME`, or code such as `throw new Error('Not implemented')`.
- **CI files,** **agent instructions** such as `AGENTS.md`, and **database migrations.**
- **What a package exports,** added or removed.

[Handoff & Read Through](Handoff-and-Read-Through#worth-a-second-look) describes each, and checks a whole branch the same way.

Click a finding to open its file, on its line where it has one. A long list stops at 100 and says how many more there are. Findings only warn: they never stop a commit. Each rule can be turned off in **Settings → Git → Worth a second look**.

## Git hooks

Git runs a repository's hooks on its own when you commit, push and more, and one can stop a commit. **Git hooks**, in Go to anything, or **Hooks** under Tools in the Toolbox, lists each hook Git would run: the files in the hooks folder, wherever `core.hooksPath` points, and with Git 2.54 or newer, hooks set in config, at any scope. With an older Git, it says hooks set in config don't run.

Turn a hook off with its switch, and on again later, without deleting it:

- On macOS and Linux, by its executable bit.
- On Windows, by renaming it with `.off` on the end.
- A hook set in config, by `hook.<name>.enabled` in the repository's own config.

The list says when the hooks folder applies to every repository, set by `core.hooksPath` in your global or system config, and when it's shared by worktrees. When the folder is tracked in the repository, turning a hook off or on is a change to commit, and the app asks first. A hook written by Husky, pre-commit or Lefthook is named as theirs, and is turned off and on in that tool. Listing and switching hooks never runs one.
