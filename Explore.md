# Explore

The **Explore** tab, after Activity, draws the repository as pictures: where the code is, what a change touches, what uses what, and when and where the code changed. Its modes, at the top left, are **Code**, **Changes**, **Structure** and **Timeline**. They share the folder you're in, and **Changes**, **Structure** and **Timeline** share what's being compared.

Everything is read from the repository on this computer. Nothing is fetched.

## The code map

**Code** draws every file as a tile, sized by its lines. Files are grouped by folder, and each of the main folders has its own color, named in the legend under the map.

A tile's brightness shows how busy the file is:

- **Commits** — brighter with more commits over the period you choose: **30 days**, **90 days** (the default), **A year** or **All**. The legend gives the counts each step stands for.
- **Age** — brighter the more recently the file changed: the last 7, 30 or 180 days, or earlier.

Point at a tile, or focus the map and move with the arrow keys, and the line under the map says the file's path, its lines, its commits over the period and when it last changed. **Home** and **End** go to the first and last tile, and **Page Up** and **Page Down** step through every tile in turn. Click a tile, or press **Enter**, to open the file's history. Right-click it, or press **Shift+F10**, for **File history**, **Blame** and **Copy path**.

Click a folder's name on the map to open that folder so it fills the map, or press **Shift+Enter** on a tile to go into its folder. The path above the map steps back out, from **All** down, and **Backspace** or **Escape** goes up one folder.

With tags in the repository, the **Code at** slider steps through the releases, oldest to **Now**, and the map shows the code as it was at each one. Brightness is off at a release.

On a long history, commits are counted over the latest 20,000, and the line under the map says so.

## Changes

**Changes** maps only what differs. Choose what to compare with:

- **Uncommitted changes**
- **A branch and its base** — a local branch against where it left its target
- **Since a release** — a tag and everything after it
- **Since another point** — **Choose…** and type a commit, branch or tag

Tiles are sized by lines changed and marked by status: **A** added, **M** modified, **R** renamed, **D** deleted. For a branch, files that would conflict if it were merged into its target are marked **!**, **Predicted to conflict**. Predicting conflicts needs Git 2.38 or newer.

A tile opens its diff: uncommitted changes in Changes, a branch's file in [Read through](Handoff-and-Read-Through), and a release or another point in Compare.

## What's shown

**Tests**, **Generated**, **Lockfiles** and **Binary** beside the modes choose which files are drawn. Tests and generated files are shown at first; lockfiles and binary files are left out.

## Structure

**Structure** shows what's inside a folder as cards, with what uses them on the left and what they use on the right, joined by lines. A card gives its files and lines, or for a file, its lines and commits. Point at a card, or focus it, to light up its links. Click a card, or press **Enter**, to go into it; the arrow keys move between cards, and **Backspace** or **Escape** goes back up. A line from a folder's README, `package.json` or Go package comment says what it's for, when it has one.

Above the cards, **Widely used by** and **Widely uses** name what most cards share, instead of drawing a line from each.

Links are read from imports in Go, TypeScript and JavaScript (with workspace packages and `tsconfig` paths) and Python, and from type names in C# and Swift. The note under the cards says which languages were read in that folder, and how many files weren't. Tests, generated files and lockfiles are left out.

A busy folder shows its 14 most connected cards and 20 main links. **All links** shows every link, and the rest of the cards are listed under **more, less connected**.

Go far enough in and you reach a file. Its **Latest commits** are drawn as in History, with issue and pull request numbers linked, with buttons for its **History** and **Blame**.

### Comparing

Structure isn't compared at first. Choose a release, a branch's base, uncommitted changes or another point from the menu to see what changed on each card. New cards are marked **new**, gone ones **removed**, and a link that was added is marked **+** and one that was removed **−**. A changed file gains **Diff**.

## Timeline

**Timeline** draws a range's commits over time. Each of the folder's main areas has a lane in the code map's colors, the rest sharing **Other folders**, and each bubble is one commit's lines in one folder, its area in proportion to them.

The range is the same choice as Changes and Structure, plus **Today** and **This week**, which only Timeline offers. Releases are tagged along the top. Uncommitted changes are dashed circles at the **now** line. A long stretch without commits is left out of the axis and labelled, such as "12 days without commits".

Point at a bubble, or focus the timeline and use the arrow keys, for its subject, short hash, time, author, and lines and folders: **Left** and **Right** move through the commits, **Up** and **Down** between lanes, **Home** and **End** to the first and last. Click a bubble, or press **Enter**, to open the commit in History, or uncommitted changes in Changes. A lane's name opens its folder.

Up to the latest 5,000 commits in the range are drawn, and the line under the timeline says when there were more.

### Authors

**Authors**, beside the range, gives each author a lane in place of each folder, the most lines changed first, named with their initials badge in their color. Each commit is one bubble in its author's lane, sized by its lines in the folder. Uncommitted changes are in the lane of the user set in Git's settings. The folder, the range and what's shown apply as they do for folders. Names and colors come from the commits and your own badge colors.

## Save as image

**Save as image**, at the end of the toolbar, saves the code map, Changes or the timeline as a PNG or an SVG, in the theme it's shown in. The picture is headed with the repository's name, what it shows and the date. The SVG holds its fonts, so it looks the same on a computer without the app. The file goes where you choose and nowhere else.

## In Handoff

[Handoff & Read Through](Handoff-and-Read-Through) has the same views for a branch against its target: **Map** is Changes and **Structure** is Structure, compared with the target.
