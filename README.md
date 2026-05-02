# Linux Cheatsheet

My personal, growing reference of Linux commands I'm learning on the job.
Organized by topic. Examples are tested on Red Hat Enterprise Linux.

This is a living document — I add to it every time I learn (or re-learn) a command.

## Contents

- [Files & Directories](files-and-directories.md) — navigating, finding, moving, and inspecting
- [Text Processing](text-processing.md) — searching and transforming file contents
- [Processes & Services](processes-and-services.md) — what's running and how to control it

## Why this repo

Writing things down makes them stick. Pushing them to GitHub means I can grep my own
notes from any machine, and someone else might find them useful too.

If you spot a mistake or have a better example, open an issue or a pull request.

cat > files-and-directories.md << 'EOF'
# Files & Directories

## Where am I, what's here?

| Command | What it does |
| --- | --- |
| `pwd` | Print working directory (where you are) |
| `ls` | List files in the current directory |
| `ls -la` | Long format, including hidden files |
| `ls -lah` | Same, but with human-readable sizes |
| `cd /path/to/dir` | Change directory |
| `cd -` | Jump back to the previous directory |
| `cd ~` or `cd` | Go to your home directory |

## Creating, copying, moving, deleting

\`\`\`bash
mkdir new-folder              # make a directory
mkdir -p a/b/c                # nested directories at once
touch newfile.txt             # create empty file (or update timestamp)
cp source.txt dest.txt        # copy a file
cp -r src/ dest/              # copy a directory and contents
mv old.txt new.txt            # move/rename a file
rm file.txt                   # delete a file (no trash — gone forever)
rm -r folder/                 # delete directory and everything inside
rm -i file.txt                # ask before deleting
\`\`\`

> Be very careful with \`rm -rf\`. There is no undo. Always double-check the path.

## Finding things

\`\`\`bash
find . -name "*.log"                  # files matching a pattern
find . -type f -mtime -7              # modified in the last 7 days
find /var/log -size +10M              # bigger than 10 megabytes
locate filename                       # fast pre-indexed search
which python                          # path of an executable
\`\`\`

## Disk usage

\`\`\`bash
df -h          # disk free, human-readable, per filesystem
du -sh *       # sizes of items in current directory
du -sh ~/*     # sizes in home directory
\`\`\`
