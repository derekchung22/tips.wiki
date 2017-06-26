Welcome to the Derek's tips wiki!

*  *  *  G i t   C o m m a n d s   *  *  *

* * * Before making any change, do the following to refresh local:

$git fetch --all
$git rebase upstream/master

$ sh /ftp2webserver.sh /ActiveBatch-EDH-Repo/hyperanna/sql DerekTest2.sql hyperanna

-- Trigger ActiveBatch job EDH_FTP_Script_To_Server

* * * Migrate EDH job:

$ git checkout -b "TM1_Extracts"
$ mkdir TM1_extract
$ cd TM1_extract/
$ mkdir sql
$ vi pub.mv_summary_gwp_movement.sql
$ vi pub.mv_summary_claim_movement.sql
$ git add *
$ git commit
$ git push --all


* * * Create project folder TM1_Extract if not exist.

$ sh /upload.sh pub.mv_summary_claim_movement.sql /data/scripts/greenplum/TM1_extract


*** Open GitHub repo in Browser.

1. Open https://github.customerlabs.com.au/s55349/ActiveBatch-EDH-Repo
2. Select branch
3. Create new pull request
4. Merge pull request


* * * Delete branch

$ git push origin --delete branch_name
$ git branch -d branch_name


* * * Undo all local changes

$ git checkout -f



*  *  *  L i n u x   C o m m a n d s   *  *  *

** Copy file to Linux server:
$ scp -i osp-melbourne-1-activebatch-svx-production-private-key.pem  pubsql.tar  activebatch@10.10.0.51:/home/activebatch/testing/pubsql.tar

** copy folders
$ scp -rp -i osp-melbourne-1-activebatch-svx-production-private-key.pem 10.10.0.51:/data/scripts/greenplum/   /d/Derek/greenplum/

** Zip file
tar -cvf op_supplychain.tar /u/EDH/op_supplychain

** Extract zip file
tar -xf archive.tar


** Remove directory with files without prompt
rm -rf mydir

** Search string in files
grep -rnw '/path/to/somewhere/' -e "pattern"

AUIAG Machine
	L99204190

*** Count files in folder
ls folder -l | wc -l

*** Mail attachment from EDH:
sh /home/activebatch/derek/mailfile.sh  


*** Search files with string pattern:
grep -rnw '/path/to/somewhere/' -e 'pattern'
-r or -R is recursive,
-n is line number, and
-w stands for match the whole word.
-l (lower-case L) can be added to just give the file name of matching files.

*** copy directory with files.
cp -avr /tmp/conf/ /tmp/backup
