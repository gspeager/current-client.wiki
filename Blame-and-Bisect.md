# Blame & Bisect

Two tools for tracking down *when* and *who* something changed.

## Blame

Right-click any tracked file, in Changes or a commit's file list, and choose **Blame** to see, line by line, who last touched it and when.

- Lines are tinted by age — older lines are warmer-colored, so you can spot old vs. recent code at a glance.
- Click any line to reveal its commit: the short hash, relative time, author (shown as "you" when it matches your own identity), and the commit's summary. A line you haven't committed yet says **Not committed yet**.

### From a line to its commit

A line's details have:

- **Open in History** — closes Blame and selects the commit in History.
- **Copy hash** — copies the commit's full hash.
- **Blame before this commit** — blames the file as it was just before that commit, under the name it had then. Use it when the newest change to a line was only a reformat or a move, to reach the change that mattered. The line above the file names the commit you're looking before, and the file's old name if it was renamed. **Back** returns one step, and **Latest** returns to the file as it is now.

There is nothing before the commit that added the file, so its lines say **The commit that added this file** instead.

### Keyboard

**↑** / **↓** move between the lines, **Enter** or **Space** opens a line's commit, and **Escape** closes it. Press **Escape** again to close Blame.

### From Go to anything

In Go to anything, a file result has **Blame** beside it, as well as opening its File history. Click it, or press **⌘↵** / **Ctrl+Enter** with the result selected. Typing `blame` and a file name still lists files to blame.

## Bisect

Bisect helps you find the exact commit that introduced a bug, by testing a small number of commits instead of checking every one.

Start it from **Bisect** in the Toolbox at the bottom of the Nav Pane, or from Go to anything:

1. **Setup** — tell it a commit you know is bad, and one you know is good.
2. **Testing** — it checks out a candidate commit partway between them. Test your app, then mark it **Good**, **Bad**, or **Skip** (if it can't be tested). Repeat — you'll see an estimate of how many steps are left.
3. **Done** — it shows the first commit it found to be bad, with an option to view it in History or end the bisect.

You can close the app mid-bisect and resume later; reopening the wizard picks up where you left off.
