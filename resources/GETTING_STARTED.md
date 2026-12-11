# Getting started with a Linux terminal

You can follow the course on a Linux computer, in a virtual machine, or in Windows Subsystem for Linux (WSL). A virtual machine or WSL gives you a contained Linux environment for practice. You do not need to install Linux on your main computer to start learning.

## Choose an environment

- **Linux already installed:** Open the Terminal app and use the Bash shell if available.
- **Windows:** WSL provides a Linux distribution alongside Windows. Follow [Microsoft's WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install). The `wsl --install` setup changes Windows features and may require a restart; follow the current Microsoft instructions for your Windows version.
- **A separate computer or virtual machine:** Get installation instructions from the Linux distribution's official site. [Ubuntu Desktop's installation guide](https://ubuntu.com/os/docs/latest/tutorial/install-ubuntu/install-ubuntu-desktop/) explains the installer. Read its disk options carefully and back up important files before installing an operating system.
- **macOS:** For a consistent Linux environment, use a Linux virtual machine. macOS includes a terminal, but some commands, options, and outputs differ from Linux.

If you only want to look around before installing, use a live session offered by your distribution when available. Creating installation media can erase the selected USB drive; verify the target and back up the drive first.

## Check your shell

Open a terminal and run these read-only commands one at a time:

```bash
pwd
bash --version
echo "$SHELL"
```

`pwd` prints your current directory. `bash --version` identifies Bash if it is installed. `$SHELL` usually names your account's configured shell; the current interactive shell can be checked with `echo "$0"`.

A prompt identity shown in the course, such as `student@linux`, is fictional. When copying a command, type only the command itself, not the prompt text or the trailing `$`/`#` marker.

## Copy the practice workspace

From the root of this repository, copy the fictional workspace into a location that does not already exist. If `~/linux_course` exists, use another unused destination name in both commands below.

```bash
cp -r fixtures/linux_course "$HOME/linux_course"
cd "$HOME/linux_course"
pwd
ls -a
```

Use this copied directory for the exercises. Avoid practicing file operations in `/`, `/etc`, `/usr`, or any directory containing personal work. The course's `.course_config` file is a harmless hidden fixture. The separate `fixtures/home-hidden.txt` file can be copied into your home directory under a dot-prefixed name if you want an additional `ls -a` example.

## Editors and optional tools

The course introduces Nano and Vim. Use the editor you are comfortable with, or install one using the package manager for your distribution. Package installation changes your system and may require administrator permission; do not copy a package command from a reference without checking what it will install.

The exercises use common Bash and GNU/Linux tools such as `find`, `grep`, `awk`, `sed`, `tar`, and `gzip`. Some options differ across Linux distributions and macOS. When output does not match the lesson, check `COMMAND --help` or `man COMMAND` and note the difference.

## Keep practice safe

- Check your location with `pwd` before changing or removing a path.
- Quote paths containing spaces.
- Inspect archive contents with `tar -tf` or `tar -tzf` before extracting an unfamiliar archive.
- Remember that `>` replaces a file and `>>` appends to it.
- `rm -r` recursively deletes files; `sudo` elevates privileges. Avoid these unless the target and effect are fully understood.
