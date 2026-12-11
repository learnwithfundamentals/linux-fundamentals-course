# Linux command reference

The listed examples were executed in the course sandbox unless marked syntax-only. The course contained 183 executed command demonstrations. Review each command before adapting it to your own system. These are reference examples, not a script; do not paste a section or the entire file into a shell. Practice in a disposable copy of `fixtures/linux_course`.

> **Safety:** `rm` and especially `rm -r` delete files; `>` replaces a destination; `chmod` changes access; `kill` stops a process; and `sudo` runs commands with elevated privileges. The `sudo apt ...`, `chown`, and `chgrp` entries below are syntax examples only and were not executed. Check your current directory with `pwd`, inspect target paths, and understand each effect before running a command.

## Chapter 01: Introduction to Linux

No shell command demonstration in this chapter; it establishes context.

## Chapter 02: Kernel, Shell and Terminal

- `whoami` — executed; exit status 0.
- `pwd` — executed; exit status 0.
- `echo "$SHELL"` — executed; exit status 0.
- `bash --version` — executed; exit status 0.
- `type cd` — executed; exit status 0.
- `clear` — executed; exit status 0.

## Chapter 03: Linux Filesystem Hierarchy

- `ls -ld / /home /etc /usr /var /tmp /dev /proc /bin /sbin /root /opt` — executed; exit status 0.
- `ls -a /home/student` — executed; exit status 0.
- `ls -ld /home/student /home/student/linux_course` — executed; exit status 0.

## Chapter 04: Directory Navigation

- `pwd` — executed; exit status 0.
- `ls` — executed; exit status 0.
- `ls -l` — executed; exit status 0.
- `ls -a` — executed; exit status 0.
- `ls -h` — executed; exit status 0.
- `ls -lh` — executed; exit status 0.
- `ls -lah` — executed; exit status 0.
- `cd linux_cours` — executed; exit status 1.
- `cd linux_course` — executed; exit status 0.
- `pwd` — executed; exit status 0.
- `cd documents` — executed; exit status 0.
- `pwd` — executed; exit status 0.
- `cd ..` — executed; exit status 0.
- `cd .` — executed; exit status 0.
- `cd ~` — executed; exit status 0.
- `cd -` — executed; exit status 0.
- `cd /` — executed; exit status 0.
- `cd -` — executed; exit status 0.
- `history | tail -n 5` — executed; exit status 0.
- `cd ~` — executed; exit status 0.

## Chapter 05: Managing Files and Directories

Removal examples are scoped to the disposable course workspace. `rm -r` removes the named directory tree recursively; verify the full path before using it.

- `cd linux_course` — executed; exit status 0.
- `mkdir practice` — executed; exit status 0.
- `mkdir -p practice/nested/notes` — executed; exit status 0.
- `touch practice/empty.txt` — executed; exit status 0.
- `file practice/empty.txt` — executed; exit status 0.
- `stat -c '%A %a %s bytes %n' practice/empty.txt` — executed; exit status 0.
- `mkdir practice/nonempty` — executed; exit status 0.
- `touch practice/nonempty/keep.txt` — executed; exit status 0.
- `rmdir practice/nonempty` — executed; exit status 1.
- `ls practice/nonempty` — executed; exit status 0.
- `rm -i practice/nonempty/keep.txt` — executed; exit status 0.
- `rmdir practice/nonempty` — executed; exit status 0.
- `mkdir practice/empty-dir` — executed; exit status 0.
- `rmdir practice/empty-dir` — executed; exit status 0.
- `touch practice/copy-source.txt` — executed; exit status 0.
- `cp practice/copy-source.txt practice/copy.txt` — executed; exit status 0.
- `cp -r documents practice/documents-copy` — executed; exit status 0.
- `mv practice/copy.txt practice/renamed.txt` — executed; exit status 0.
- `ls -l practice` — executed; exit status 0.
- `rm -i practice/renamed.txt` — executed; exit status 0.
- `rm -r practice/documents-copy` — executed; exit status 0.

## Chapter 06: Reading and Inspecting Files

- `cat documents/handbook.txt` — executed; exit status 0.
- `less -N logs/app.log` — executed; exit status 0.
- `head logs/app.log` — executed; exit status 0.
- `head -n 4 logs/app.log` — executed; exit status 0.
- `tail logs/app.log` — executed; exit status 0.
- `tail -n 3 logs/app.log` — executed; exit status 0.
- `wc logs/app.log` — executed; exit status 0.
- `wc -l logs/app.log` — executed; exit status 0.
- `wc -w documents/handbook.txt` — executed; exit status 0.

## Chapter 07: Editing Files in the Terminal

- `nano "documents/weekly notes.txt"` — executed; exit status 0.
- `cat "documents/weekly notes.txt"` — executed; exit status 0.
- `vim documents/vim-notes.txt` — executed; exit status 0.
- `cat documents/vim-notes.txt` — executed; exit status 0.
- `vim documents/vim-notes.txt` — executed; exit status 0.
- `cat documents/vim-notes.txt` — executed; exit status 0.
- `nano --help` — executed; exit status 0.

## Chapter 08: Wildcards, Quoting and Escaping

- `touch practice/a.txt practice/b.txt practice/ab.txt` — executed; exit status 0.
- `ls practice/*.txt` — executed; exit status 0.
- `ls practice/?.txt` — executed; exit status 0.
- `ls practice/[ab].txt` — executed; exit status 0.
- `echo '$HOME'` — executed; exit status 0.
- `echo "$HOME"` — executed; exit status 0.
- `echo documents/weekly\ notes.txt` — executed; exit status 0.
- `touch practice/part-{one,two}.txt` — executed; exit status 0.
- `cat documents/weekly notes.txt` — executed; exit status 1.
- `cat "documents/weekly notes.txt"` — executed; exit status 0.

## Chapter 09: Searching Files and Content

- `find . -type f` — executed; exit status 0.
- `find . -type d` — executed; exit status 0.
- `find . -name '*.txt'` — executed; exit status 0.
- `grep -n ERROR logs/app.log` — executed; exit status 0.
- `grep -n '^2026.*ERROR' logs/app.log` — executed; exit status 0.
- `grep -i warning logs/app.log` — executed; exit status 0.
- `grep -v INFO logs/app.log` — executed; exit status 0.
- `grep -r -n TODO scripts documents` — executed; exit status 0.
- `command -v grep` — executed; exit status 0.
- `which awk` — executed; exit status 0.

## Chapter 10: Redirection and Pipes

- `printf 'first line\n' > reports/streams.txt` — executed; exit status 0.
- `cat reports/streams.txt` — executed; exit status 0.
- `printf 'second line\n' >> reports/streams.txt` — executed; exit status 0.
- `cat < reports/streams.txt` — executed; exit status 0.
- `cat missing.txt 2> reports/error.log` — executed; exit status 1.
- `cat reports/error.log` — executed; exit status 0.
- `cat missing.txt > reports/stdout.log 2> reports/stderr.log` — executed; exit status 1.
- `wc -c reports/stdout.log reports/stderr.log` — executed; exit status 0.
- `cat missing.txt 2>&1 | head -n 1` — executed; exit status 0.
- `grep ERROR logs/app.log | wc -l` — executed; exit status 0.
- `printf 'summary row\n' | tee reports/tee.txt` — executed; exit status 0.
- `cat reports/tee.txt` — executed; exit status 0.

## Chapter 11: Text Processing

- `sort projects/scores.txt` — executed; exit status 0.
- `sort -n projects/scores.txt` — executed; exit status 0.
- `sort -r projects/scores.txt` — executed; exit status 0.
- `sort -nr projects/scores.txt` — executed; exit status 0.
- `uniq logs/visits.log` — executed; exit status 0.
- `sort logs/visits.log | uniq -c` — executed; exit status 0.
- `cut -d, -f2 projects/roster.csv` — executed; exit status 0.
- `tr '[:lower:]' '[:upper:]' < documents/guide.txt` — executed; exit status 0.
- `awk -F, 'NR > 1 {print $2, $4}' projects/roster.csv` — executed; exit status 0.
- `sed 's/INFO/NOTICE/' logs/app.log | head -n 5` — executed; exit status 0.
- `grep ERROR logs/app.log | awk '{print $3}' | sort | uniq -c` — executed; exit status 0.

## Chapter 12: Users, Groups and Permissions

Only change permissions on files you own in your practice copy. Mode `755` grants execute permission to group and other users as well as the owner. Ownership changes and `sudo` below are syntax examples only.

- `whoami` — executed; exit status 0.
- `id` — executed; exit status 0.
- `groups` — executed; exit status 0.
- `ls -l scripts/hello.sh` — executed; exit status 0.
- `chmod u+x scripts/hello.sh` — executed; exit status 0.
- `ls -l scripts/hello.sh` — executed; exit status 0.
- `chmod 644 reports/summary.txt` — executed; exit status 0.
- `ls -l reports/summary.txt` — executed; exit status 0.
- `chmod 755 scripts/hello.sh` — executed; exit status 0.
- `./scripts/hello.sh` — executed; exit status 0.
- **Syntax example only; not executed:** `chown user:group file` changes ownership and commonly requires authorized privileges.
- **Syntax example only; not executed:** `chgrp group file` changes a file's group and may require group membership or privileges.
- **Syntax example only; not executed:** `sudo command` requests elevated execution; use it only when authorized and when the command's effects are understood.

## Chapter 13: Processes and Job Control

The `kill` example targets a PID captured from the lesson’s own background `sleep` process. Verify the PID before signaling a process; do not substitute a PID you have not identified.

- `ps -o pid,ppid,stat,cmd -C bash` — executed; exit status 0.
- `top -b -n 1` — executed; exit status 0.
- `sleep 60` — executed; exit status 148.
- `jobs -l` — executed; exit status 0.
- `bg %1` — executed; exit status 0.
- `jobs -l` — executed; exit status 0.
- `fg %1` — executed; exit status 130.
- `sleep 60 &` — executed; exit status 0.
- `job_pid=$!` — executed; exit status 0.
- `ps -o pid,ppid,stat,cmd -p "$job_pid"` — executed; exit status 0.
- `kill -TERM "$job_pid"` — executed; exit status 0.
- `wait "$job_pid"` — executed; exit status 143.
- `cat` — executed; exit status 0.
- `jobs -p | wc -l` — executed; exit status 0.

## Chapter 14: Environment Variables and PATH

- `echo "$HOME"` — executed; exit status 0.
- `echo "$PATH"` — executed; exit status 0.
- `COURSE_TOPIC=Linux` — executed; exit status 0.
- `echo "$COURSE_TOPIC"` — executed; exit status 0.
- `export COURSE_LEVEL=beginner` — executed; exit status 0.
- `bash -c 'echo "$COURSE_LEVEL"'` — executed; exit status 0.
- `export PATH="$PATH:$HOME/linux_course/scripts"` — executed; exit status 0.
- `command -v course-greet` — executed; exit status 0.
- `course-greet` — executed; exit status 0.
- `unset COURSE_TOPIC` — executed; exit status 0.
- `echo "$COURSE_TOPIC"` — executed; exit status 0.

## Chapter 15: Archives and Compression

- `tar -cf backups/course.tar documents projects` — executed; exit status 0.
- `tar -tf backups/course.tar` — executed; exit status 0.
- `mkdir -p extracted` — executed; exit status 0.
- `tar -xf backups/course.tar -C extracted` — executed; exit status 0.
- `ls extracted` — executed; exit status 0.
- `gzip -c logs/app.log > backups/app.log.gz` — executed; exit status 0.
- `gzip -l backups/app.log.gz` — executed; exit status 0.
- `gunzip -c backups/app.log.gz > extracted/app.log` — executed; exit status 0.
- `wc -l extracted/app.log` — executed; exit status 0.
- `tar -czf backups/project.tar.gz scripts reports` — executed; exit status 0.
- `tar -tzf backups/project.tar.gz` — executed; exit status 0.
- `tar -xzf backups/project.tar.gz -C extracted` — executed; exit status 0.
- `cat extracted/reports/summary.txt` — executed; exit status 0.

## Chapter 16: System Information and Resource Monitoring

- `uname` — executed; exit status 0.
- `uname -r` — executed; exit status 0.
- `date -u` — executed; exit status 0.
- `uptime` — executed; exit status 0.
- `df -h /tmp` — executed; exit status 0.
- `du -sh .` — executed; exit status 0.
- `free -h` — executed; exit status 0.

## Chapter 17: Package Management and Getting Help

Package changes can install or remove software and alter system state. The `sudo apt ...` commands below are syntax examples only; they were not executed. Check your distribution’s package manager and read its proposed changes before confirming.

- `ls --help | head -n 8` — executed; exit status 0.
- `help export` — executed; exit status 0.
- `type help` — executed; exit status 0.
- `man --help` — executed; exit status 0.
- `apt --help` — executed; exit status 0.
- `type cd` — executed; exit status 0.
- **Syntax example only; not executed:** `apt search package-name` and `apt show package-name` inspect repository metadata when local indexes are available.
- **Syntax example only; not executed:** `sudo apt update`, `sudo apt install package-name`, and `sudo apt remove package-name` can change system state and are not run on the host in this course.

## Chapter 18: Practical Linux Mini-Project

- `mkdir -p final_project/data final_project/reports final_project/backups` — executed; exit status 0.
- `cp logs/app.log final_project/data/application.log` — executed; exit status 0.
- `grep -n ERROR final_project/data/application.log` — executed; exit status 0.
- `grep -c ERROR final_project/data/application.log` — executed; exit status 0.
- `grep ERROR final_project/data/application.log | awk '{print $3}' | sort | uniq -c` — executed; exit status 0.
- `{ printf 'ERROR SUMMARY\n'; grep -c ERROR final_project/data/application.log; grep ERROR final_project/data/application.log | awk '{print $3}' | sort | uniq -c; } > final_project/reports/error-summary.txt` — executed; exit status 0.
- `cat final_project/reports/error-summary.txt` — executed; exit status 0.
- `chmod 644 final_project/reports/error-summary.txt` — executed; exit status 0.
- `ls -l final_project/reports/error-summary.txt` — executed; exit status 0.
- `tar -czf final_project/backups/hand-off.tar.gz final_project/data final_project/reports` — executed; exit status 0.
- `tar -tzf final_project/backups/hand-off.tar.gz` — executed; exit status 0.
- `find final_project -type f` — executed; exit status 0.
- `du -sh final_project` — executed; exit status 0.
