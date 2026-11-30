# Terminal + git cheat sheet

## Terminal
- `pwd` — shows which folder I'm in right now
- `ls -la` — lists everything in the folder, including hidden dotfiles, with details
- `cd folder` — move into a folder (`cd ..` goes back up one)
- `mkdir name` — make a new folder
- `touch file` — make a new empty file
- `cat file` — print what's inside a file
- `cp a b` — copy a to b, original stays
- `mv a b` — move or rename a to b, original is gone
- `rm file` — delete a file for good, no trash can
- `>` — send output into a file, wipes what was there
- `>>` — send output into a file, adds to the end
- `|` — pass the output of one command into the next one

## Git
- `git init` — turn the current folder into a git repo
- `git status` — see what's changed and what's staged
- `git add file` — stage a file so it goes into the next commit
- `git commit -m "msg"` — save the staged changes as a snapshot with a message
- `git log` — list past commits (`--oneline` for the short version)
- `git push` — send my commits up to GitHub
