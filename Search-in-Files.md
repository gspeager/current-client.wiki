# Search in Files

**Search in files** finds text across the files in your repository, skipping binary and ignored files. It shows the first 1,000 matches and asks you to narrow the search for more. Open it with **⌘⇧F** (macOS) or **Ctrl+Shift+F** (Windows/Linux), or choose **Search in files** in Go to anything.

## Searching

- Type what you're looking for; results update as you type, grouped by file with each matching line.
- **Search in** chooses where to look: your working tree, including uncommitted changes and untracked files, or any branch or tag, without checking it out.
- **Match case**, **Whole word**, and **Regular expression** narrow the search.
- **Open repositories**, when more than one is open, searches the working tree of every open repository too, one after another, with each repository's matches under its name. Clicking one opens that repository's file in your editor. A long line is shown from just before its first match.

## Opening a match

When searching your working tree, click a matching line to open the file in your configured editor at that line. Set your editor in [Settings & Preferences](Settings-and-Preferences).

When searching a branch or tag, clicking a match opens that file's history instead, since the version you found may not be the one on disk.
