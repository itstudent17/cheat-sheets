# Git

Squash last N commits:

`git reset --soft HEAD~N`

Remove local branch:

`git branch -D <branch-name>`

Remove all local branches except `develop`:

`git branch | grep -v "develop" | xargs git branch -D`

Create alias for `git status`:

`git config --global alias.st status`

# Learning

## Docker, CI / CD, Devops

[Что такое DevOps: зачем он нужен, где применяется и в чём его плюсы и минусы](https://practicum.yandex.ru/blog/chto-takoe-tehnologiya-devops/)

[Что такое GitHub и как он работает](https://practicum.yandex.ru/blog/chto-takoe-github-kak-on-rabotaet/)
