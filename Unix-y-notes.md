### Remove highlights from less search

`ESC` `u`

### Gzip without timestamps

By default, gzip keeps timestamp information for the file you're compressing.  This is problematic when you want reproducibility.

```bash
gzip -n inp.txt
```

This will create a file `inp.txt.gz` that, when uncompressed, will create a file with the current system timestamp.

As far as I know, `bgzip` does not keep file timestamp information.