# Search in Files

**Search in files** finds text across every file in your repository. Open it with **⌘⇧F** (macOS) or **Ctrl+Shift+F** (Windows/Linux), or choose **Search in files** in Go to anything.

## Searching

- Type what you're looking for; results update as you type, grouped by file with each matching line.
- **Search in** chooses where to look: your working tree, including uncommitted changes and untracked files, or any branch or tag — without checking it out.
- **Match case**, **Whole word**, and **Regular expression** narrow the search.

## Opening a match

When searching your working tree, click a matching line to open the file in your configured editor at that line. Set your editor in [Settings & Preferences](Settings-and-Preferences).

When searching a branch or tag, clicking a match opens that file's history instead, since the version you found may not be the one on disk.

## Every open repository

With more than one repository open, Search in files and Go to anything both offer **This repository** or **Open repositories**.

- In **Search in files**, **Open repositories** searches the contents of every open repository's working tree. **Search in** isn't offered, since each is searched as it is on disk. The current repository's matches come first, then each other repository's under its name. Clicking a match opens the file in your editor at that line, from the repository it's in.
- In **Go to anything**, **Open repositories** finds file names, branches, commits on each repository's current branch, and your notes, in every open tab. Each other repository's results are listed under its name. Choosing one switches to that repository's tab and opens it there: a file's history, a commit in History, a note, or a branch, checked out.

The other repositories are searched one after another as you type, and each one's results show as soon as it finishes. Typing more stops the search before it. Go to anything lists only tracked files, not ignored or untracked ones. Everything is read from the repositories on this computer; nothing is fetched.
