# Removing Files

The bulk of signage files that take up disk space are located in the `/var/www/signage/shared/public/uploads` in the `slide` and `tmp` directory containing images and videos.

## Find All Files

Use the `mtime` in the find option to find files by modified date

### find and count all files to delete
`find /var/www/signage/shared/public/uploads/slide -type f -mtime +720 -printf '.' | wc -c`

### print out all files to file
`find /var/www/signage/shared/public/uploads/tmp -type f -mtime +30 >> ~/output.tx`

## Delete Files

Using the `-mtime` option find combined with `rm` all files older than a specified date can be removed [see here for syntax explanation](http://mywiki.wooledge.org/UsingFind#Actions)
`find /var/www/signage/shared/public/uploads/ -type f -mtime +720 -exec rm -f {} \;`