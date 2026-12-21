*** less – View File Contents Page by Page

1. Use of the command

The `less` command is used to view the contents of a file one screen at a time in the Linux terminal.

It allows users to move forward and backward through a file without loading the entire content onto the screen. It is especially useful for viewing large files and log files.

2. Problem

Suppose you have a file named `system.log` containing thousands of lines. You want to read its contents without displaying all the lines at once.

**Solution:** Use the `less` command.

3. Syntax


less  filename


4. Example with Output

**Example 1: Open a file using less**

**Command:**

less system.log

**Output:**

System started successfully.
Network connection established.
User logged in.
Service is running.
Disk check completed.



**Example 2: Search for a word inside a file**

**Command:**

less system.log

Inside the `less` viewer, type:

/error

Press Enter to search for the word `error`.

now it  moves to the next matching occurrence.


Useful navigation keys:

- `Space` – Move forward one screen.
- `b` – Move backward one screen.
- `Down Arrow` – Move down one line.
- `Up Arrow` – Move up one line.
- `/word` – Search forward for a word.
- `?word` – Search backward for a word.
- `n` – Find the next search result.
- `N` – Find the previous search result.
- `g` – Go to the beginning of the file.
- `G` – Go to the end of the file.
- `q` – Quit the less viewer.

5. Explanation

- `less` is a Linux command-line file viewer.
- It displays file contents one screen at a time.
- It allows navigation in both forward and backward directions.
- It supports searching for specific words or text.
- `less` does not modify the original file; it only displays its contents.
- It is commonly used by Linux administrators to read large log files and configuration files.
