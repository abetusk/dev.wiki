### Remove highlights from less search

`ESC` `u`

### Gzip without timestamps

By default, gzip keeps timestamp information for the file you're compressing.  This is problematic when you want reproducibility.

```bash
$ gzip -n inp.txt
```

This will create a file `inp.txt.gz` that, when uncompressed, will create a file with the current system timestamp.

As far as I know, `bgzip` does not keep file timestamp information.

### Read lines in a bash script

http://stackoverflow.com/questions/10929453/bash-scripting-read-file-line-by-line

```bash
#!/bin/bash
while IFS='' read -r line || [[ -n "$line" ]]; do
    echo $line
done < <( echo -e "this small script\nreads multiple\n lines" )
```

> IFS='' (or IFS=) prevents leading/trailing whitespace from being trimmed.
> -r prevents backslash escapes from being interpreted.
> || [[ -n $line ]] prevents the last line from being ignored if it doesn't end with a \n (since read returns a non-zero exit code when it encounters EOF).


sometimes you can just get away with this:

```bash
#!/bin/bash
while read line ; do
  echo $line
done < <( echo -e "this small script\nreads multiple\n lines" )
```

### Diff two streams

```bash
$ diff <( echo -e "stream\na" ) <( echo -e "stream\nb" )
2c2
< a
---
> b
```

### Find all files ending in `.md` and do an `ls -l`

```bash
$ find . -type f -name '*.md' -exec ls -l {} \;
```

### Put pairs of lines on their own line

```bash
$ echo -e 'a\nb\nc\nd\ne\nf' | paste - - | tr '\t' ' '
a b
c d
e f
```

### Differences, overlaps in two files

```bash
$ comm <( echo -e 'c\na\nb\nd' | sort ) <( echo -e 'e\nb\nd' | sort )
a
                b
c
                d
        e
```

### Print formatted columns

```bash
$ echo -e "column_0\tcol1\na\tbbbb\n"
column_0        col1
a       bbbb
$ echo -e "column_0\tcol1\na\tbbbb\n" | column -t
column_0  col1
a         bbbb
```

### bgzip

```bash
$ bgzip -i inp.txt
$ bgzip --stdout --offset 100 --size 32 inp.txt.gz
```

### parallel

```bash
#!/bin/bash
function process {
  z=$1
  echo $z
}
export -f process

echo -e 'cats\nsloths\nkoalas' | parallel --max-procs 5 process {}
```

### xargs (parallel)

```bash
#!/bin/bash
function process {
  z=$1
  echo $z
}
export -f process

echo -e 'cats\nkoalas\nsloths' | xargs -n 1 -P 5 -I{} bash -c 'process {}'
```
###### 2016-01-23
