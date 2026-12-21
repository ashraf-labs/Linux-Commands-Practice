*** tail – Display the End of a File

1. Use of the command

The `tail` command is used to display the last few lines of a file in the Linux terminal.

By default, it displays the last 10 lines of a file. It is especially useful for checking recent entries in log files and monitoring system activities.

2. Problem

Suppose you have a file named `notes.txt` containing 50 lines of information. You only want to see the last 10 lines instead of displaying the entire file.

**Solution:** Use the `tail` command.

3. Syntax

tail  filename

4. Example with Output

**Example 1: Display the last 10 lines of a file**

**Command:**

tail notes.txt


**Output:**

Line 41: Linux supports networking.
Line 42: Linux is used in cloud computing.
Line 43: Linux supports multiple users.
Line 44: Linux provides strong security.
Line 45: Linux is widely used in servers.
Line 46: Linux supports file management.
Line 47: Linux uses a command-line interface.
Line 48: Linux is popular among developers.
Line 49: Linux is an open-source operating system.
Line 50: Welcome to Linux.
```

**Example 2: Display the last 5 lines of a file**

**Command:**

tail -n 5 notes.txt

**Output:**

Line 46: Linux supports file management.
Line 47: Linux uses a command-line interface.
Line 48: Linux is popular among developers.
Line 49: Linux is an open-source operating system.
Line 50: Welcome to Linux.


**Example 3: Display the last 3 lines of a file**

**Command:**

tail -n 3 notes.txt


**Output:**

Line 48: Linux is popular among developers.
Line 49: Linux is an open-source operating system.
Line 50: Welcome to Linux.

5. Explanation

- `tail` displays the ending portion of a file.
- `tail filename` displays the last 10 lines by default.
- `-n` specifies the number of lines to display.
- `tail -n 5 filename` displays the last 5 lines.
- `tail -n 3 filename` displays the last 3 lines.
- `tail` does not modify the original file; it only displays its contents.
- It is commonly used by Linux administrators to monitor application logs and system log files.
