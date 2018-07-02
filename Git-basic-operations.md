# Git Repository setup
* Create repository locally: `git init`
* Clone existing repository: `git clone [url]`
# File Status
1. Untracked (`??` in `-s`)
2. Unmodified 
3. Modified (` M`[not staged] or `M `[staged] in `-s`)
4. Staged 
## ignore setting
* .gitignore, just write file type or directory in this file.
## Workflow
`git status` or `git diff` => `git add -A` => `git commit -m "info"`  
Look up current state => cache files => stage files  
`git commit -a -m "info"` to bypass `git add`
## Removal
* `git rm -f filename`: remove file from cache and disk
* `git rm --cached filename`: remove file only from cache but keep it on disk
* `git rm \*~`: need `\` backslash
## Rename
* `git mv file_from file_to`
# History(log)
* `git log [-p] [-n]`: display in details what's changed, `-n` defines how many entries to display
* `git log --stat`: display a concise statistical change
* `git log --pretty=format:"%h %s" --graph`: format the log content and using graphical display
# Undo
