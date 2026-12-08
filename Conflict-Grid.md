# Conflict Grid

The Conflict grid shows which local branches would conflict with each other, before any merge. Run it before merging several agents' branches, to pick the order.

## Opening it

- **Branch review:** **Conflict grid**, in [Branch review](Branches#branch-review), which the table button in the Branches sidebar opens.
- **Go to anything:** **Conflict grid**.
- **Handoff:** the **Conflicts** view, or **Other branches** in its Summary.

Every local branch that isn't merged is merged with every other in memory, so nothing in your files, your branches or the repository changes.

## Reading the grid

- A number is how many files would conflict, **·** is none, and **?** isn't checked yet. Above the grid, a total such as "12 of 66 pairs would conflict"; below it, a key.
- **Beside the grid,** every pair that would conflict, with how many files. Select a pair in either place and it opens to its files: open a file, or choose **Compare**, to see the two branches side by side.
- Pointing at a cell, or moving to it, traces its row and column, and the selected pair is outlined in both halves of the grid.
- **Only branches with a conflict** hides the rest.

## What's covered

- Branches come newest first, up to 40, with the default branch always among them. Above the grid, a note says how many older branches were left out and names the ones that share no history with the others, such as `gh-pages`.
- Branches years apart take long to merge, so it stops after a few seconds. **Check more** goes on.
- Only committed work counts. For uncommitted work in worktrees, the [worktree board](Worktree-Board-and-Tasks) has its own grid.
- It needs Git 2.38 or newer, and covers 12 branches on Git 2.38 and 2.39. It isn't available in a partial clone, where merging would fetch.

## By keyboard

Tab to the grid, move with the arrow keys, Home and End, and press Enter or Space to open a pair.

## Conflicts with the current branch

The sidebar marks each branch that would conflict with the one checked out, without opening the grid. See [Branches](Branches#conflict-warnings).
