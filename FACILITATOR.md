# Facilitator notes

## Slot assignments

Give each participant a slot number. They edit only their slot in `index.html`.
Slots 1 and 2 are already filled (the two example cards) so there is a pattern to copy.

| Slot | Person |
|------|--------|
| 1    | Anastasia (example, done) |
| 2    | Katharina (example, done) |
| 3    |  |
| 4    |  |
| 5    |  |
| 6    |  |
| 7    |  |
| 8    |  |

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
