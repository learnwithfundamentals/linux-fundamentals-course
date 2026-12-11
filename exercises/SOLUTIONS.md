# Practice solutions

These reference solutions assume you are in the root of your disposable `linux_course` fixture copy. Review each path before running a command. `>` replaces the destination file, and `rm` removes paths; no exercise requires `rm` or `sudo`.

1. `pwd` then `ls -a`.
2. `mkdir -p practice/week1/notes`.
3. `touch practice/notes.txt`; `printf 'first\n' > practice/notes.txt`; `printf 'second\n' >> practice/notes.txt`.
4. `cp documents/guide.txt practice/guide-source.txt`; `cp practice/guide-source.txt practice/guide-backup.txt`; `ls -l practice/guide-source.txt practice/guide-backup.txt`.
5. `mv practice/guide-backup.txt practice/guide-renamed.txt`. `cp` leaves the source in place; `mv` moves or renames the path.
6. `head -n 3 logs/app.log`; `tail -n 3 logs/app.log`.
7. `wc -l documents/handbook.txt`; `wc -w documents/handbook.txt`.
8. `cp "documents/weekly notes.txt" practice/weekly-notes.txt`; run `nano practice/weekly-notes.txt`, press Ctrl+O then Enter to save, and Ctrl+X to exit; verify with `cat practice/weekly-notes.txt`.
9. `find . -type f -name '*.txt'`.
10. `grep -n ERROR logs/app.log`.
11. `grep -i warning logs/app.log`.
12. `grep ERROR logs/app.log | wc -l`.
13. `printf 'one\n' > practice/out.txt`; `printf 'two\n' >> practice/out.txt`; `cat practice/out.txt`.
14. `cat missing.txt 2> practice/error.log`; then `cat practice/error.log`. The first command is expected to fail because the input file is intentionally absent.
15. `sort -n projects/scores.txt`; use `sort -nr projects/scores.txt` for descending numeric order.
16. `sort logs/visits.log | uniq -c`. Sorting places equal lines next to one another so `uniq` can count them.
17. `awk -F, 'NR > 1 {print $2, $4}' projects/roster.csv`. This works for the simple fixture, but `awk -F,` is not a general CSV parser when quoted fields contain commas.
18. First create a report copy with `cp reports/summary.txt practice/summary-copy.txt`, then run `chmod 644 practice/summary-copy.txt`. Six means read and write; four means read only.
19. `chmod 755 scripts/hello.sh`; `./scripts/hello.sh`. Seven means read, write, and execute; five means read and execute.
20. `sleep 60 &`; `job_pid=$!`; `ps -o pid,ppid,stat,cmd -p "$job_pid"`; `kill -TERM "$job_pid"`; `wait "$job_pid"`. `wait` returns a nonzero status because the process ended from a signal.
21. `export COURSE_LEVEL=beginner`; `bash -c 'echo "$COURSE_LEVEL"'`.
22. `mkdir -p practice/scripts`; `cp scripts/course-greet practice/scripts/course-greet`; `chmod u+x practice/scripts/course-greet`; `export PATH="$PATH:$PWD/practice/scripts"`; `command -v course-greet`; `course-greet`. This change applies to the current shell and its children.
23. `mkdir -p backups extracted`; `tar -cf backups/course.tar documents projects`; `tar -tf backups/course.tar`; `tar -xf backups/course.tar -C extracted`. List archive contents before extracting an archive you did not create.
24. `mkdir -p backups extracted-gzip`; `tar -czf backups/practice.tar.gz documents/guide.txt reports/summary.txt`; `tar -tzf backups/practice.tar.gz`; `tar -xzf backups/practice.tar.gz -C extracted-gzip`; `cat extracted-gzip/documents/guide.txt`.
25. Create the folders, copy the log, build the summary, set report permissions, and archive the data and report:

    ```bash
    mkdir -p final_project/data final_project/reports final_project/backups
    cp logs/app.log final_project/data/application.log
    {
      printf 'ERROR SUMMARY\n'
      grep -c ERROR final_project/data/application.log
      grep ERROR final_project/data/application.log | awk '{print $3}' | sort | uniq -c
    } > final_project/reports/error-summary.txt
    cat final_project/reports/error-summary.txt
    chmod 644 final_project/reports/error-summary.txt
    tar -czf final_project/backups/hand-off.tar.gz final_project/data final_project/reports
    tar -tzf final_project/backups/hand-off.tar.gz
    ```
