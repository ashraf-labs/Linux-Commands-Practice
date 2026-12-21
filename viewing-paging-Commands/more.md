*** more – View File Contents Page by Page

1. Use of the command

The `more` command is used to display the contents of a file one screen at a time in the Linux terminal.

It is useful for reading large files without displaying all their contents at once. It mainly allows users to move forward through a file.

2. Problem

Suppose you have a file named `system.log` containing hundreds of lines. You want to read its contents one screen at a time instead of displaying the entire file in the terminal.

**Solution:** Use the `more` command.

3. Syntax

more  filename

4. Example with Output

**Example 1: View a file page by page**

**Command:**

more system.log

**Output:**

System started successfully.
Network connection established.
User logged in.
Service is running.
Disk check completed.
...
--More


**Example 2: Display line numbers**

**Command:**

more -d system.log

**Output:**

System started successfully.
Network connection established.
User logged in.
Service is running.
Disk check completed.
...
--More

The `-d` option displays helpful messages when more input is needed.

**Example 3: Display a specific number of lines per screen**

**Command:**

more -5 system.log

**Output:**

The terminal displays five lines at a time.

Press `Space` to move to the next screen.

**Example 4: Search for a word inside a file**

**Command:**

more system.log

Inside the `more` viewer, type:

/error

Press Enter to search for the word `error`.

**Useful navigation keys:**

- `Space` – Move forward one screen.
- `Enter` – Move forward one line.
- `b` – Move backward one screen (when supported).
- `/word` – Search forward for a word.
- `q` – Quit the more viewer.

5. Explanation

- `more` is a Linux command-line file viewer.
- It displays file contents one screen at a time.
- `Space` moves to the next screen.
- `Enter` moves forward one line.
- `-d` displays helpful navigation messages.
- `-5` displays five lines per screen.
- `/word` searches for a specific word in the file.
- `more` mainly supports forward navigation, unlike `less`, which supports both forward and backward navigation.
- `more` does not modify the original file; it only displays its contents.
- It is useful for reading large text files, log files, and configuration files.
