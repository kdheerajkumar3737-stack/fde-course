# Terminal cheat sheet

## Moving around
- `pwd` — print the current directory
- `ls` — list files (`ls -la` shows hidden files and details)
- `cd <dir>` — change directory (`cd ..` up one level, `cd ~` home, `cd -` previous)

## Files and folders
- `mkdir <dir>` — make a directory (`mkdir -p a/b/c` for nested)
- `touch <file>` — create an empty file
- `cp <src> <dst>` — copy (`cp -r` for directories)
- `mv <src> <dst>` — move or rename
- `rm <file>` — delete a file (`rm -r <dir>` for a directory; there is no undo)

## Looking inside files
- `cat <file>` — print the whole file
- `less <file>` — scroll through a file (`q` to quit)
- `head <file>` / `tail <file>` — first / last 10 lines
- `grep "text" <file>` — search for text (`grep -r` to search a folder)

## Handy extras
- `echo "text" > file` — write to a file (overwrites); `>>` appends
- `cmd1 | cmd2` — pipe output of one command into another
- `which <cmd>` — show where a command lives
- `man <cmd>` — read the manual for a command
- `clear` — clear the screen
- `Ctrl+C` — stop the running command; `Tab` — autocomplete; `↑` — previous command
