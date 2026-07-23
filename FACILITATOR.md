# Facilitator notes

## The 4 tasks (conflict-free by design)

One small task per participant, each on their own branch. Slots 4, 6 and 8 stay
empty on purpose: they are buffer lines so the merges never conflict. Slots 1
and 2 are already filled (example cards to copy).

Everyone runs the same loop: branch -> task -> commit -> push -> pull request.

| # | Person | Task | Say to Claude |
|---|--------|------|---------------|
| 1 |  | Card in **slot 3** | `In index.html, replace the SLOT 3 comment with a card for me: emoji 🎯, name <name>, role <role>` |
| 2 |  | Card in **slot 5** | `In index.html, replace the SLOT 5 comment with a card for me: emoji 🌱, name <name>, role <role>` |
| 3 |  | Card in **slot 7** | `In index.html, replace the SLOT 7 comment with a card for me: emoji 🚀, name <name>, role <role>` |
| 4 |  | **Footer** date | `In index.html, change the footer text to "Built together at our GitHub workshop, <date>"` |

Before each task: `Create a branch called <name>`.
After each task: `Commit my changes` -> `Push my changes` -> `Open a pull request`.

You (facilitator) review and merge the 4 PRs; any order works. The motto line is
reserved for the conflict demo below, keep it out of these tasks.

## The built-in merge conflict (optional)

To show a real conflict on purpose:

1. Pick TWO people. Give both the extra task: change the motto line in `index.html`
   (`<p class="motto">...</p>`) to something different.
2. Person A: branch, change the motto, commit, push, open a PR, you merge it.
3. Person B: change the SAME motto line to something else, commit, push, open a PR.
   When they try to merge, GitHub reports a conflict.
4. Resolve together: open the file, keep one version, delete the
   `<<<<<<<` `=======` `>>>>>>>` markers, commit.

Message: a conflict is git asking "which version wins", not a failure.

## Push this repo to GitHub

This repo is ready locally with history. To put it online:

    gh auth login
    gh repo create team-wall-workshop --public --source . --push

Or create an empty repo on github.com and follow its "push an existing repository" steps.

Keep the branches (do NOT delete them after merging) so Insights -> Network shows
each person's branch as a labelled line into main.
