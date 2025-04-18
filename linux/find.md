# find: delete files older than N days
    find /var/log/myapp -type f -mtime +30 -delete
Use `-mmin` for minutes. `-print0 | xargs -0` when names may contain spaces.
