## Create and checkout branch
git checkout -b "branch_name"

## Push local changes to master
$ cd folder_to_push<br>
$ git add *<br>
$ git commit<br>
$ git push --all

## Delete branch
$ git push origin --delete branch_name<br>
$ git branch -D branch_name

## Re-sync Local with master
$git fetch --all<br>
$git rebase upstream/master

## Undo local changes
$ git checkout -f