# Explore

**Explore** draws the code as a map: every file is a tile, sized by its lines and grouped by folder. Everything in it comes from your repository on this computer.

## The code

- **Color is the folder.** The eight largest areas have a color each, named under the map, and the rest are gray. A folder keeps its color whatever else you change.
- **Brightness is commits** over 30 days, 90 days, a year or all of them, or with **Age**, how recently the file changed. What each step means is under the map. Commits are counted under the file's present name, over the last 20,000 at most.
- **A tile** names its file, lines and commits below the map. Click it for the file's history; its context menu has **Blame** too.
- **A folder's name** opens it to fill the map. The path at the top goes back.
- **The slider** steps through your tags, oldest first, to see the code grow. At a release, brightness is off.
- **Show** leaves out tests, generated files, lockfiles and binary files. Lockfiles and binary files are out to begin with.

## Changes

**Changes** maps only what differs, sized by lines changed:

- **Uncommitted changes.** A tile opens in Changes.
- **A branch and its base,** as of your last fetch, or its parent for a stacked branch. A tile opens in [Read through](Reading-Through-a-Change). Files predicted to conflict have an amber border and **!** (Git 2.38 or newer).
- **Since a release.** A tile opens the difference between the tag and now.

Each tile has a letter: **A** added, **M** modified, **R** renamed with a line inside, **D** deleted as an outline.

## Save as image

**Save as image**, at the end of the toolbar, saves the map as it's shown, with its legend, as a PNG or an SVG. It's headed with the repository's name, what colors the map or what's compared, and the date.

## By keyboard

Tab to the map. The arrow keys go to the next file that way, and Page Up and Page Down through all of them in turn. Enter opens the file, Shift+Enter its folder, and Backspace goes back out.
