# Linux command cheat sheet

Examples assume a disposable practice directory. Review paths and options before running commands. `rm` and especially recursive removal delete data; `>` replaces a destination; permission changes affect access; and package operations can change the system. Do not paste this whole reference into a terminal. `sudo` examples require authorization and a clear understanding of the command’s effects.

## Navigation

| Syntax | Purpose | Example |
|---|---|---|
| `pwd` | Print the current directory | `pwd` |
| `ls -lah` | List visible and hidden entries with metadata and readable sizes | `ls -lah` |
| `cd PATH` | Change the current shell directory | `cd ~/linux_course/projects` |
| `cd .. / cd -` | Go to the parent / return to the previous directory | `cd ..` |
| `find . -type f` | Find regular files below the current directory | `find . -name '*.txt'` |

## Files and directories

| Syntax | Purpose | Example |
|---|---|---|
| `mkdir -p PATH` | Create a nested directory path | `mkdir -p reports/weekly` |
| `touch FILE` | Create an empty file or update its timestamp | `touch notes.txt` |
| `cp SRC DST` | Copy a file | `cp notes.txt backup.txt` |
| `cp -r SRC DST` | Copy a directory tree | `cp -r documents copy` |
| `mv SRC DST` | Move or rename a path | `mv draft.txt final.txt` |
| `rm -i FILE` | Prompt before removing a file | `rm -i practice/old.txt` |
| `rmdir DIR` | Remove an empty directory | `rmdir practice/empty` |
| `file FILE / stat FILE` | Identify content / inspect metadata | `stat -c '%A %a %s %n' notes.txt` |

> **Careful:** Never use `rm -r` unless you have checked the exact target and are inside the disposable workspace. Do not use broad paths or add `sudo` to a removal command.

## Reading and searching

| Syntax | Purpose | Example |
|---|---|---|
| `cat FILE` | Print a short file | `cat notes.txt` |
| `less -N FILE` | Page through a file with line numbers; press q to exit | `less -N app.log` |
| `head -n N FILE` | Show the first N lines | `head -n 5 app.log` |
| `tail -n N FILE` | Show the last N lines | `tail -n 5 app.log` |
| `wc -l FILE` | Count newline-terminated lines | `wc -l app.log` |
| `grep -in PATTERN FILE` | Search case-insensitively and show line numbers | `grep -in warning app.log` |
| `find . -type f -name PATTERN` | Search paths by file type and name | `find . -type f -name '*.txt'` |

## Redirection and text

| Syntax | Purpose | Example |
|---|---|---|
| `CMD > FILE` | Replace a file with stdout | `printf 'hello\n' > report.txt` |
| `CMD >> FILE` | Append stdout | `printf 'next\n' >> report.txt` |
| `CMD 2> FILE` | Redirect stderr | `cat missing.txt 2> error.log` |
| `CMD1 \| CMD2` | Connect stdout to the next command's stdin | `grep ERROR app.log \| wc -l` |
| `tee FILE` | Write a stream to stdout and a file | `printf 'row\n' \| tee saved.txt` |
| `sort -n / uniq -c` | Sort numbers / count adjacent equal rows | `sort visits.txt \| uniq -c` |
| `cut -d, -f2` | Select a simple delimiter-separated field | `cut -d, -f2 roster.csv` |
| `awk / sed` | Process fields / transform a text stream | `awk -F, 'NR>1 {print $2}' roster.csv` |

## Permissions and processes

| Syntax | Purpose | Example |
|---|---|---|
| `chmod u+x FILE` | Add execute for the owner | `chmod u+x script.sh` |
| `chmod 644 FILE` | Owner read/write; group and others read | `chmod 644 report.txt` |
| `chmod 755 FILE` | Owner full; group and others read/execute | `chmod 755 script.sh` |
| `id / groups` | Inspect current user and groups | `id` |
| `ps -o pid,ppid,stat,cmd` | Inspect selected processes | `ps -o pid,ppid,stat,cmd -C bash` |
| `jobs / fg / bg / wait` | Inspect and manage jobs of the current shell | `jobs -l` |
| `kill -TERM PID` | Ask one selected process to terminate | `kill -TERM "$job_pid"` |

## Environment and archives

| Syntax | Purpose | Example |
|---|---|---|
| `echo "$VAR"` | Expand a variable | `echo "$HOME"` |
| `export NAME=value` | Export a variable to child processes | `export COURSE_LEVEL=beginner` |
| `command -v NAME` | Ask the shell how it resolves a name | `command -v grep` |
| `tar -cf ARCHIVE PATHS` | Create a tar archive | `tar -cf backup.tar documents` |
| `tar -czf ARCHIVE PATHS` | Create a gzip-compressed tar | `tar -czf backup.tar.gz reports` |
| `tar -tf ARCHIVE` | List archive members | `tar -tf backup.tar` |
| `gzip -c FILE > FILE.gz` | Compress to stdout while retaining the input | `gzip -c app.log > app.log.gz` |

## System and help

| Syntax | Purpose | Example |
|---|---|---|
| `uname -r` | Show the shared kernel release | `uname -r` |
| `df -h PATH` | Show filesystem capacity and free space | `df -h /tmp` |
| `du -sh PATH` | Summarize a directory's size | `du -sh reports` |
| `free -h` | Show memory totals and availability | `free -h` |
| `COMMAND --help` | Show external program help | `ls --help` |
| `help BUILTIN / type NAME` | Read Bash builtin help / inspect shell resolution | `help cd` |

## Common mistakes

- Check `pwd` before relying on a relative path.
- Quote a filename containing spaces, for example `cat "weekly notes.txt"`.
- `>` replaces a destination; `>>` appends.
- `uniq` groups adjacent equal lines, so sort first when needed.
- A shell glob such as `*.txt` is not a grep regular expression.
- A directory needs execute permission for traversal.
- Avoid broad recursive deletion and unrestricted mode 777.
- `df` reports a mounted filesystem; `du` reports a selected directory tree.
- Package installation and privileged ownership changes were syntax examples only and were not executed in the course. Read the proposed effects before confirming any system change.
