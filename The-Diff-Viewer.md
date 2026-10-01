# The Diff Viewer

The same diff viewer shows up throughout the app — in Working Copy, commit details, History, and the branch-compare view. It works the same way everywhere.

## Reading a diff

- Toggle between **side-by-side** (synced scrolling, independent horizontal scroll per side) and **unified** view.
- Changed lines are highlighted down to the word level, not just the whole line, so you can see exactly what changed.
- Code gets syntax highlighting.
- Long stretches of unchanged lines collapse automatically — click to expand them if you need the context.
- Press **Alt+↑** / **Alt+↓** to jump between changed hunks without scrolling manually.

## Acting on a hunk

Where staging applies (Working Copy), each hunk has its own **Stage**, **Unstage**, and **Discard** buttons — you don't have to stage or discard an entire file at once. Discarding a hunk always asks for confirmation.

## Special cases

- **Whitespace** — an "Ignore whitespace" checkbox hides whitespace-only changes. You can set the default for this in Settings.
- **Binary files** — shown as a placeholder rather than an attempted (and meaningless) text diff.
- **Large files** — files over 1 MiB show a size warning instead of rendering immediately, with a "Load anyway" option. This protects against the app freezing on huge files.

## Opening elsewhere

Any diff can be opened in your configured external diff tool instead, if you prefer it for a particular comparison.
