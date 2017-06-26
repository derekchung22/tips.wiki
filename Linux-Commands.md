## Copy directory
cp -avr /tmp/source /tmp/target

## Copy remotely
$ scp -i osp-melbourne-1-activebatch-svx-production-private-key.pem  pubsql.tar  activebatch@10.10.0.51:/home/activebatch/testing/pubsql.tar<br>
$ scp -rp -i osp-melbourne-1-activebatch-svx-production-private-key.pem 10.10.0.51:/data/scripts/greenplum/   /d/Derek/greenplum/

## Count files in directory
ls folder -l | wc -l

## Remove directory with contents
rm -rf  directory_name

## Search string in files
grep -rnw '/path/to/somewhere/' -e 'pattern'<br>
-r or -R is recursive,<br>
-n is line number, and<br>
-w stands for match the whole word.<br>
-l (lower-case L) can be added to just give the file name of matching files.