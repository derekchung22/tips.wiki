## Copy directory
cp -avr /tmp/source /tmp/target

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