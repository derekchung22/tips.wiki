## Count files in directory
ls folder -l | wc -l

## Remove directory with contents
rm -rf  directory_name

## Search string in files
grep -rnw '/path/to/somewhere/' -e "pattern"