# Explore

Explore draws the repository from its own data in four modes: Code, a map of every file; Changes, what differs; Structure, what uses what; Timeline, when and where it changed. Nothing leaves this computer. It works on any repository; the [agents guide](Understanding-Your-Agents) uses it to see where work went.

## Code

**Code** draws every file as a tile, sized by its lines and grouped by folder.

- **Color is the folder.** The eight largest areas have a color each, named under the map, and the rest are gray. A folder keeps its color whatever else you change.
- **Brightness is commits** over 30 days, 90 days, a year or all of them, or with **Age**, how recently the file changed. What each step means is under the map, headed with what's shaded, such as **Commits in 90 days** or **Last changed**. Commits are counted under the file's present name, over the last 20,000 at most.
- **A tile** names its file, lines and commits below the map. Click it for the file's history; its context menu has **Blame** too.
- **A folder's name** opens it to fill the map. The path at the top goes back.
- **The slider**, **Code at**, steps through your tags, oldest first, to see the code grow. At a release, brightness is off.
- The **Tests**, **Generated**, **Lockfiles** and **Binary** boxes choose what's shown. Lockfiles and binary files are off to begin with.

### Just edited

**Just edited**, beside **Commits** and **Age**, brightens the files written in the last 5, 15 or 60 minutes, by you or by any program working in the folder. The map keeps itself up to date while it's open.

- **The brightest** files are the latest, and they dim in steps as time passes. Under the map are how many files were written and which was the latest, with its time.
- **One tile** brightens and dims slowly while its file is being written. With reduced motion turned on in your system, it stays still.
- **Worktrees**, shown when the repository has more than one, adds the edits in the others. A file edited in several has a frame and their number.
- **Click a tile** to open an uncommitted file in Changes, or else its history.
- **Pause** keeps the map as it is until **Resume**.

Ignored files are left out, and so are files Git wrote as it switched branches, pulled, merged or rebased. Files it brings back uncommitted, such as from a stash, are included, and so are ones whose changes you discard. A deleted file has no time of its own, so it's timed from when the map first noticed it was gone, and one deleted before you turned **Just edited** on isn't marked. The times come from your disk: nothing is recorded, and what was seen is forgotten when you leave.

## Changes

**Changes** maps only what differs, sized by lines changed:

- **Uncommitted changes.** A tile opens in Changes.
- **A branch and its base,** as of your last fetch, or its parent for a stacked branch. A tile opens in [Read through](Read-Through). Files predicted to conflict have a red border and **!** (Git 2.38 or newer).
- **Since a release.** A tile opens the difference between the tag and now.
- **Since another point.** **Choose…** takes a commit, branch or tag; a tile opens the difference between it and now.

Each tile has its status as a letter on a small square: **A** added, **M** modified, **R** renamed with a line inside, **D** deleted as an outline. A changed file is filled with its folder's quietest shade, outlined in its color.

## Structure

**Structure** shows the code as cards to go into, from the whole repository down to a file. A line goes from a card to what it uses. What uses the folder is on the left, and what it uses outside is on the right.

### Reading Structure

- **Click a card** to go into it. The path at the top goes back up. A folder that holds only one folder isn't a step.
- **Point at a card** to dim what it doesn't touch.
- **A file** ends at its latest commits, with **History** and **Blame**, and **Diff** when it's changed. As in History, a commit's issue or pull request number opens it, and its type is dimmed in a repository that uses conventional commits.
- **Compare** with uncommitted changes, a branch's base, a release or any other point: each card says how many of its files changed, new and removed folders and files are marked, and a link that's new has a **+** and one that's gone a **−** and dashes.

### Structure's limits

- **A busy folder** shows its 14 most connected cards and lists the rest, and draws its 20 main links. Cards with no line to them are under **Not linked**. **All links** draws every one. What most cards share is said in words.
- **Links** are read from imports in Go, TypeScript and JavaScript (`tsconfig` paths and workspace packages included) and Python, and from type names in C# and Swift, where a few links are missed or wrong. The line at the bottom says which languages were read.
- Tests, generated files and lockfiles are left out.
- In a partial clone only uncommitted changes can be compared, since another point's files would be fetched. A sparse partial clone can't be read at all.

## Timeline

**Timeline** shows when and where the code changed, folder by folder: what agents did this afternoon, or a branch since it began.

### Reading Timeline

- **A lane is a folder** the range changed, in the same color as on the map. A folder's name opens it, so its own folders become the lanes.
- **A bubble is one commit's lines in one folder**, larger with more lines. The row above counts the commits, and your tags are marked along the top.
- **The range** is **Today**, **This week** (from Monday), a branch since its base, since a release, since another point, or uncommitted changes alone. Today and This week are only in Timeline, and choosing one doesn't change what the other modes compare.
- **Uncommitted changes** are dashed circles at the **now** line, when the range reaches the code you have checked out. With nothing committed in the range, the axis is the day up to now.
- **Point at a bubble** for its subject, hash, author, time, lines and folders. Click it to open the commit in History. An uncommitted bubble opens its largest file in Changes.

### By author

**Authors**, beside the range, gives each author a lane in place of each folder: who worked when, and how much. The authors with the most lines changed come first, each with their initials badge in their color. Each commit is one bubble in its author's lane, sized by its lines in the folder, and uncommitted changes are in the lane of the user set in Git's settings. The folder, the range and the Tests, Generated and Lockfiles boxes apply as for folders, and Save as image draws the author lanes. **Folders** goes back. Names come from the commits, and their colors from your own badge colors; nothing is fetched.

### Timeline's limits

- **Ten lanes.** The first ten folders, or authors, have a lane each, and the rest share **Other folders** or **Other authors**, an eleventh lane. **More below** says when there are more lanes than fit.
- **A very large commit** is drawn at the largest size, so the rest stay visible.
- **A long stretch without commits** is left out of the axis and labeled, such as **12 days without commits**, so the rest has room. The dates stay in view.
- **A merge** on your branch counts what it brought in.
- At most the latest 5,000 commits are drawn.

## Save as image

**Save as image**, at the end of the toolbar in Code, Changes and Timeline, saves the picture as it's shown, with its legend, as a PNG or an SVG. It's headed with the repository's name, what colors the map or what's compared, and the date.

## By keyboard

- **Code and Changes:** Tab to the map. The arrow keys go to the next file that way, and Page Up and Page Down through all of them in turn. Enter opens the file, Shift+Enter its folder, and Backspace or Escape goes back out.
- **Structure:** Tab to the cards and move with the arrow keys. Enter goes into a card, and Escape or Backspace goes back up.
- **Timeline:** Tab to the chart. Left and right move by commit, up and down by lane, and Enter opens the commit in History.
