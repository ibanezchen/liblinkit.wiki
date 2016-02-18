# How to send the patches?
## Generate the patches by git format-patch
```
$>git fetch origin
$>git rebase origin/master
$>mkdir -p patch
$>git format-patch -o patch origin/master
```
## Send the patches
```
git send-email --to B@email.com --cc hypercos@freelists.org patch/*
```