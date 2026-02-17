# Git

Squash last N commits:

`git reset --soft HEAD~N`

Remove local branch:

`git branch -D <branch-name>`

Remove all local branches except `develop`:

`git branch | grep -v "develop" | xargs git branch -D`

Create alias for `git status`:

`git config --global alias.st status`
