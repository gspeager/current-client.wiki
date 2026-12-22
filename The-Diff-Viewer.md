# The Diff Viewer

One diff viewer is used throughout the app: in Changes, commit details, History, and branch comparison. It works the same way in each.

## Reading a diff

- Switch between **Split** and **Unified** view. In a narrow window the diff is unified only.
- Clearing **Wrap lines**, in the diff header's **View** menu, keeps each line on one row. Side by side, each half then has its own scroll bars, and scrolling one side scrolls the other to match; unified, the diff scrolls sideways. The choice is remembered everywhere in the app.
- Changed words are highlighted within the line.
- Code gets syntax highlighting.
- Long stretches of unchanged lines collapse. Click to expand them.
- **Alt+↑** and **Alt+↓** (**⌥↑** and **⌥↓** on macOS) jump to the previous or next hunk, as do **F7** and **Shift+F7**. With focus in the diff, **S**, **U** and **D** stage, unstage or discard the current hunk.

## Acting on a hunk

Where staging applies (Changes), each hunk has its own **Stage hunk** or **Unstage hunk** and **Discard** buttons, so a file needn't be staged or discarded whole. Discarding a hunk always asks for confirmation; discarding a staged hunk removes it from both the index and the working tree. A new, untracked file is staged or discarded whole.

## Staging single lines

Click the line number of a changed line to select it; Shift-click another to select every changed line in between. The hunk's buttons then act on only those lines: **Stage 2 lines**, **Unstage 1 line**, and so on. Discarding selected lines is available for unstaged changes.

## Moved code

Code a change takes out of one place and puts in another is marked in its own color at both ends, in the same file or in two. The first line of a moved block names the other end; click it to go there.

- **Edited on the way:** a block that moved and changed a little is still recognized, and the lines that changed inside it show as added and removed. A different indentation doesn't count as a change.
- **Not marked between files:** imports, braces and other lines many files share, unless they're part of a larger block, and lockfiles and generated files. Within one file, any two or more lines put back unchanged somewhere else are marked, without a link when they're only lines like these.
- The diff shows first, and the marks come once the whole change has been read. In Changes, that's everything staged or everything unstaged, whichever the open file is in. Staging works the same with or without them.
- In a partial clone, code is matched only where both versions of the files are already here, since with Git 2.45 or newer nothing is downloaded for it.
- Marks between files show in Changes, in a commit or a range of commits, in Compare, and in [Read through](Read-Through#moved-code).

## Special cases

- **Whitespace**: **Ignore whitespace**, in the same **View** menu, hides whitespace-only changes. The default is in Settings.
- **Images**: PNG, JPEG, GIF, WebP, BMP, ICO, AVIF, and SVG files are shown as images: side by side, with a swipe slider, or as an onion skin that fades one over the other. SVG files can switch between the image and their text diff.
- **Other binary files** show a placeholder, **Binary file changed.**
- **Submodules**: a changed submodule lists the commits it moved between, instead of two commit hashes. See [Worktrees & Submodules](Worktrees-and-Submodules).
- **Git LFS files**: labeled **LFS** in Changes, and show their size change instead of the pointer text Git stores. If Git LFS isn't installed, the diff says so.
- **Large files**: files over 1 MiB show their size and **Load anyway**.

## Opening elsewhere

In Changes, **Open in external tool** in the diff header opens the file in the diff tool set by `diff.tool` or `merge.tool` in your Git config.

## Dependency changes

A lockfile diff can run to thousands of lines. For `package.json`, `package-lock.json`, `npm-shrinkwrap.json`, `go.mod`, `go.sum`, `Cargo.toml`, `Cargo.lock`, `pyproject.toml` and `requirements*.txt`, the diff opens on a **Summary** of the packages bumped, added and removed, with their versions. **Raw diff** shows the lines as usual, including to stage them by hunk. A file that can't be read as its format just shows the raw diff.

A pull request's **Files** tab shows the same summary under the file once the change's head is on your computer, from **Check out locally** or a refresh's conflict forecast. Current Client doesn't fetch it for this alone.

The summary compares the file's two versions from Git. Nothing is looked up online, so it says what changed, not whether a package is safe: it isn't a vulnerability check.
