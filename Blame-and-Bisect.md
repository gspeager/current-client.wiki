# Blame & Bisect

Two tools for tracking down *when* and *who* something changed.

## Blame

Right-click any tracked file (in Changes) and choose **View blame** to see, line by line, who last touched it and when.

- Lines are tinted by age — older lines are warmer-colored, so you can spot old vs. recent code at a glance.
- Click any line to reveal its details: relative time, author (shown as "you" when it matches your own identity), and the commit's summary.

## Bisect

Bisect helps you find the exact commit that introduced a bug, by testing a small number of commits instead of checking every one.

Start it from **Bisect** in the Toolbox at the bottom of the Nav Pane, or from Go to anything:

1. **Setup** — tell it a commit you know is bad, and one you know is good.
2. **Testing** — it checks out a candidate commit partway between them. Test your app, then mark it **Good**, **Bad**, or **Skip** (if it can't be tested). Repeat — you'll see an estimate of how many steps are left.
3. **Done** — it shows the first commit it found to be bad, with an option to view it in History or end the bisect.

You can close the app mid-bisect and resume later; reopening the wizard picks up where you left off.
