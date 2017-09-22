## Copy directory
cp -avr /tmp/source /tmp/target

## Copy remotely
$ scp -i osp-xxx-private-key.pem  source_file  remote_server_name@remote_server_ip:target_file<br>
$ scp -rp -i osp-xxx-private-key.pem remote_server_name@remote_server_ip:source_folder   target_folder

## Count files in directory
ls folder -l | wc -l

## Split variable into parts
$ cat derektest.sh<br>
#!/bin/bash<br>
tname='ctx.mytable'<br>
echo ${tname}<br>
echo ${tname%.\*}<br>
echo ${tname#*.}<br>
<br>
$ sh derektest.sh<br>
ctx.mytable<br>
ctx<br>
mytable

## Remove directory with contents
rm -rf  directory_name

## Search string in files
grep -rnw '/path/to/somewhere/' -e 'pattern'<br>
   -r or -R is recursive,<br>
   -n is line number, and<br>
   -w stands for match the whole word.<br>
   -l (lower-case L) can be added to just give the file name of matching files.<br>

## Unzip file
tar -xf zip_filename.tar

## Zip file
tar -cvf  zip_filename.tar  folder_to_zip

## Host name of machine
$ hostname

