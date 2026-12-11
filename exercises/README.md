# Practice exercises

There are 25 exercises covering the course topics. Work in a disposable copy of the fictional fixtures, not in the repository itself or in a system directory.

## Prepare your workspace

Start from the repository root. The destination must not already exist. If `~/linux_course` already exists, keep it and replace `linux_course` in the commands below with another unused name.

```bash
cp -r fixtures/linux_course "$HOME/linux_course"
cd "$HOME/linux_course"
pwd
```

Run the tasks from the copied workspace root. The solution file uses this same starting location. Tasks that create a destination file replace it if it already exists, so inspect paths and rerun in a fresh copy when you want to start over.

## Exercises

1. Print your current working directory, then list visible and hidden entries.
2. Create a directory named `practice` and a nested path named `practice/week1/notes`.
3. Create an empty file, write one line into it, then append a second line.
4. Copy `documents/guide.txt` into `practice/guide-source.txt`, make a backup copy, and verify that both copies exist.
5. Rename the backup file from Exercise 4 and explain how `mv` differs from `cp`.
6. Use `head` and `tail` to inspect the first and last three lines of `logs/app.log`.
7. Count the lines and words in `documents/handbook.txt`.
8. Copy `documents/weekly notes.txt` into `practice/weekly-notes.txt`. Open the copy in Nano, add a line, save, exit, and verify it with `cat`.
9. List every `.txt` file below the workspace using `find`.
10. Search `logs/app.log` for `ERROR` and include line numbers.
11. Find warning records without matching letter case.
12. Count error lines using `grep` and `wc` in a pipeline.
13. Save command output to a file, then append another line without replacing the first.
14. Redirect a missing-file error to a separate stderr file and inspect it. Expect the `cat` command to return a nonzero status.
15. Sort the score values numerically and in reverse numeric order.
16. Count repeated visit locations; explain why `sort` appears before `uniq`.
17. Extract the name and program columns from the simple roster CSV. This fixture is simple comma-separated text, not a general CSV parsing example.
18. Set a report copy to mode `644` and explain each digit.
19. Set the copied hello script to mode `755` and run it using an explicit relative path.
20. Start `sleep` as a background job, inspect its PID, send it `SIGTERM`, and wait for it. The wait reports the signal-related nonzero status.
21. Export a variable and verify that a child Bash process receives it.
22. Add a practice scripts folder to `PATH` for the current shell only, then run its greeting command.
23. Create an uncompressed tar archive, list its members, and extract them into a new folder.
24. Create a gzip-compressed tar archive and verify an extracted file.
25. Build an error summary report from the app log, set it to mode `644`, and archive the data and report.

See [SOLUTIONS.md](SOLUTIONS.md) after you have attempted the tasks. Each solution number corresponds to the exercise with the same number.
