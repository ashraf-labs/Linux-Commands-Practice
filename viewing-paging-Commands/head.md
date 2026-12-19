*** head – Display the Beginning of a File

1. Use of the command

The `head` command is used to display the first few lines of a file in the Linux terminal.

By default, it displays the first 10 lines of a file. It is useful when you want to quickly check the beginning of a file without displaying its entire contents.

2. Problem

Suppose you have a file named `notes.txt` containing 50 lines of information. You only want to see the first 10 lines instead of displaying the entire file.

**Solution:** Use the `head` command.

3. Syntax

```bash
head  filename

4. Example with Output

**Example 1: Display the first 10 lines of a file**

head notes.txt

**Output:**

Line 1: Welcome to Linux.
Line 2: Linux is an open-source operating system.
Line 3: Linux is widely used in servers.
Line 4: Linux supports multiple users.
Line 5: Linux provides strong security.
Line 6: Linux uses a command-line interface.
Line 7: Linux supports file management.
Line 8: Linux supports networking.
Line 9: Linux is used in cloud computing.
Line 10: Linux is popular among developers.

**Example 2: Display the first 5 lines of a file**

head -n 5 notes.txt

**Output:**

Line 1: Welcome to Linux.
Line 2: Linux is an open-source operating system.
Line 3: Linux is widely used in servers.
Line 4: Linux supports multiple users.
Line 5: Linux provides strong security.


**Example 3: Display the first 3 lines of a file**

**Command:**

head -n 3 notes.txt

**Output:**

Line 1: Welcome to Linux.
Line 2: Linux is an open-source operating system.
Line 3: Linux is widely used in servers.


5. Explanation

- `head` displays the beginning of a file.
- `head filename` displays the first 10 lines by default.
- `-n` specifies the number of lines to display.
- `head -n 5 filename` displays the first 5 lines.
- `head -n 3 filename` displays the first 3 lines.
- `head` does not modify the original file; it only displays its contents.
- It is useful for quickly checking log files, configuration files, and other text files.
