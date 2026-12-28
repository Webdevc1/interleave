# Interleave

You are the operating system. Choose which thread runs next and try to cause a race or a deadlock, or decide the code is safe.

**To run it:** double-click `Interleave.html`. Nothing to install.

- 18 puzzles, 7 of them safe. Puzzles you miss come back.

## How it is built
Everything is in the one HTML file.

- `CASES` holds the puzzles. Each line of a thread is one step with a small function behind it.
- `explore()` tries every possible order, so the answers are proven, and finds the break with the fewest thread switches.
- `luck()` estimates how often the bug would appear by itself.

Each line counts as one step that can't be split. Real CPUs can also reorder memory, which this leaves out.
