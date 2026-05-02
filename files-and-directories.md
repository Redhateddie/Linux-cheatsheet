# Files & Directories

## Where am I, what's here?

| Command | What it does |
| --- | --- |
| `pwd` | Print working directory |
| `ls` | List files |
| `ls -la` | Long format, including hidden files |
| `ls -lah` | Same, with human-readable sizes |
| `cd /path` | Change directory |
| `cd -` | Jump back to previous directory |
| `cd ~` | Go to home directory |

## Creating, copying, moving, deleting

```bash
mkdir new-folder
mkdir -p a/b/c
touch newfile.txt
cp source.txt dest.txt
cp -r src/ dest/
mv old.txt new.txt
rm file.txt
rm -r folder/
rm -i file.txt
```

> Be very careful with `rm -rf`. There is no undo.

## Finding things

```bash
find . -name "*.log"
find . -type f -mtime -7
find /var/log -size +10M
locate filename
which python
```

## Disk usage

```bash
df -h
du -sh *
du -sh ~/*
```
