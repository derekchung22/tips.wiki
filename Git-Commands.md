## Fresh Start
To ready an environment to use GitHub,<br>
$ git clone https://github.customerlabs.com.au/iagcl/ActiveBatch-EDH-Repo<br>
$ cd ActiveBatch-EDH-Repo/<br>
$ git remote add upstream https://github.customerlabs.com.au/iagcl/ActiveBatch-EDH-Repo<br><br>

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

## Remove commits from pull request
'$ git checkout -f`   # undo local changes<br>
'$ git checkout <branch>`   #Checkout the desired branch<br>
'$ git revert <commit>`    # Undo the desired commit<br>
'$ git push origin <branch>`    # Update the remote with the undo of the code<br>

## Change file mode
$ git update-index --chmod=+x  export_sas_policy_table.sh

## Check file mode at Git
$ git ls-files --stage

