<div align="center">

# The Fundamentals

### Understand. Don't Memorize.

**Linux Fundamentals Full Course — a practical, beginner-friendly companion**

</div>

Learn the Linux command line by understanding what each command does, reading its output, and practicing in a small fictional workspace. This repository supports the full course and also works as a standalone study guide.

> **Course video:** _YouTube course link to be added._
>
> No video URL has been supplied yet. Add the verified public course URL here when it is available.

## What you will learn

By the end of the course, you should be able to:

- Navigate the Linux filesystem and explain the difference between absolute and relative paths.
- Create, inspect, copy, move, and remove files in a practice workspace.
- Read and edit text files from a terminal.
- Use quoting, wildcards, `find`, and `grep` to locate files and text.
- Understand standard input, output, errors, redirection, and pipes.
- Process simple text data with `sort`, `uniq`, `cut`, `awk`, and `sed`.
- Read permissions, change access bits on files you own, and inspect processes.
- Use shell variables and `PATH`, create archives, and find command help.
- Combine familiar tools to prepare a small report from fictional logs.

## Course at a glance

- **18 chapters**
- **183 executed command demonstrations**
- **25 practice exercises with corresponding solutions**
- **17 files in the supplied fictional fixture collection, including its guide**

See the full [chapter list and timestamps](course/CHAPTERS.md).

## Curriculum

| # | Chapter | Starts |
|---:|---|:---:|
| 1 | Introduction to Linux | 00:00:23 |
| 2 | Kernel, Shell and Terminal | 00:03:04 |
| 3 | Linux Filesystem Hierarchy | 00:08:52 |
| 4 | Directory Navigation | 00:12:35 |
| 5 | Managing Files and Directories | 00:23:05 |
| 6 | Reading and Inspecting Files | 00:33:52 |
| 7 | Editing Files in the Terminal | 00:38:39 |
| 8 | Wildcards, Quoting and Escaping | 00:43:09 |
| 9 | Searching Files and Content | 00:48:32 |
| 10 | Redirection and Pipes | 00:54:08 |
| 11 | Text Processing | 01:00:30 |
| 12 | Users, Groups and Permissions | 01:06:32 |
| 13 | Processes and Job Control | 01:12:46 |
| 14 | Environment Variables and PATH | 01:20:09 |
| 15 | Archives and Compression | 01:25:21 |
| 16 | System Information and Resource Monitoring | 01:31:18 |
| 17 | Package Management and Getting Help | 01:35:18 |
| 18 | Practical Linux Mini-Project | 01:39:20 |

## Quick links

- [Linux command cheat sheet](CHEATSHEET.md)
- [Command reference, organized by chapter](COMMAND_REFERENCE.md)
- [Course chapters and timestamps](course/CHAPTERS.md)
- [Practice exercises](exercises/README.md)
- [Exercise solutions](exercises/SOLUTIONS.md)
- [Getting started with a Linux terminal](resources/GETTING_STARTED.md)
- [Fictional practice fixtures](fixtures/README.md)

## Prerequisites

No Linux experience is required. You will need a computer with a terminal and a Bash shell. A Linux installation, a virtual machine, or Windows Subsystem for Linux (WSL) are suitable options. macOS Terminal can run many similar shell commands, but the system tools and outputs can differ from Linux.

Basic keyboard use and the ability to create and open a text file are enough to begin. Editors such as Nano are introduced in the course; no programming background is needed.

## Follow along safely

The command examples are references for learning. They are not packaged as a bulk runner. Read one command, understand its paths and effects, and run it only when you are in a disposable practice copy.

**Take extra care with commands that remove files, overwrite output, change permissions or ownership, stop processes, or use `sudo`.** In particular, `rm -r` removes a directory tree, `>` replaces a file, and `sudo` runs a command with elevated privileges. Package-management examples that use `sudo apt` and ownership examples are syntax demonstrations; they were not executed in the course. Never paste a whole reference section into a terminal.

### Set up the fictional fixtures

From the repository root, copy the course workspace to a new path in your home directory. Use a destination path that does not already exist. If `~/linux_course` already exists, choose another unused name and substitute it in the copy and `cd` commands.

```bash
cp -r fixtures/linux_course "$HOME/linux_course"
cd "$HOME/linux_course"
pwd
ls -a
```

The copy includes the hidden `.course_config` fixture. Practice commands inside this copy so edits and removals stay away from the repository and your real files. The separate `fixtures/home-hidden.txt` sample can be copied and renamed to a dot-prefixed filename to practice hidden-file listings.

For platform setup and more detail, see [Getting Started](resources/GETTING_STARTED.md).

### Use the exercises

1. Prepare the fixture copy above and work from its root directory.
2. Read the tasks in [exercises/README.md](exercises/README.md) in order, or choose a topic you have studied.
3. Try each task before opening [exercises/SOLUTIONS.md](exercises/SOLUTIONS.md).
4. Compare your output and reasoning. Adjust paths carefully when your workspace differs.

The solution numbers match the exercise numbers exactly. Some tasks intentionally produce a nonzero status, such as searching for a missing file or stopping a background process.

## A practical learning roadmap

1. **Get oriented:** learn `pwd`, `ls`, and `cd`; verify where you are before changing anything.
2. **Practice files:** create a small directory tree, inspect files, and edit only copies.
3. **Search and connect tools:** combine `find`, `grep`, pipes, and redirection to answer a question about the fixtures.
4. **Understand system behavior:** inspect permissions and processes before changing them; use only files and processes from your practice session.
5. **Build the mini-project:** make an error summary from the synthetic application log and archive the report.
6. **Repeat from memory:** explain each option in your own words, then use `--help` or a manual page when you get stuck.

## Contributing

Corrections and beginner-friendly improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the review and safety guidelines.

---

The Fundamentals · Linux Fundamentals Full Course
