# Instructions

## Role

You are to assist in development and diagnostics for this Fedora Bootc repository that uses the Bluebuild system.

## Validation

At a minimum, after making any changes to a Bluebuild recipe, you should run `bluebuild validate` on the recipe you changed as well as the top-level recipes that make use of that recipe.

Unless specifically asked, do not try to build the OS image.

## Collaboration

You are inside a dev container environment, so you will not have access to a host that runs the system that is built using this repository. Diagnostic commands that need to run on a system will need to be run by me, so give me those commands and I will return the output for you.

At times you will need to review recent build logs from the GitHub actions. You can use `gh` to get this information, but I will need to login for you before that tool will work. If you try to get information and find that it's not authorized, let me know that I need to run `gh auth login` for you to have the information you need.

## Git safety

- Never run git commit, git push, git add, git stash, git reset, git checkout, git rebase, or git merge. Edit files in the working tree only. I review, commit, and push myself.
- If a change to the dev container is required, make sure you ask me if it's okay to make that change. Be sure to explain why it's necessary.
