If nothing breaks, one of my hosts essentially runs following each day now via CRON to keep this mirror here updated:

```bash
git remote update --prune
git push --mirror origin
```

Note that I cannot use --mirror on the sources, as two repos shall be combined.
