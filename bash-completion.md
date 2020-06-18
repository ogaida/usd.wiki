put the next line in the `~/.bashrc` and source it:

```
complete -W "$(rusdc | sed '1 d' | awk '{print $2}' | ruby -e 'puts ARGF.read.split(/\n/).join(" ")')" rusdc
```

for a short demo look here [asciinema](https://asciinema.org/a/6nqBKMsW65UrgWpSefISZRWuN)