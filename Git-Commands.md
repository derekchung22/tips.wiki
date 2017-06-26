## Re-sync Local with master
$git fetch --all<br>
$git rebase upstream/master

## Delete branch
$ git push origin --delete branch_name<br>
$ git branch -D branch_name

## Undo local changes
$ git checkout -f