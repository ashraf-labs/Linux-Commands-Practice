*** tac – Display File Contents in Reverse Order

1. Use of the command

The `tac` command is used to display the contents of a file in reverse line order.

It prints the last line first and the first line last.

2. Problem

Suppose you have a file named `notes.txt` containing multiple lines of information. You want to display the file contents starting from the last line and ending with the first line.

**Solution:** Use the `tac` command.

3. Syntax

tac  filename


4. Example with Output

**Example 1: Display file contents in reverse order**

**Command:**

tac notes.txt

**Output:**

Linux is used in servers and IT environments.
Linux is an open-source operating system.
Welcome to Linux.
```

**Example 2: Display multiple files in reverse order**

tac file1.txt file2.txt

**Output:**

Content of file1 - Last line
Content of file1 - First line
Content of file2 - Last line
Content of file2 - First line

5. Explanation

- `tac` stands for concatenate in reverse.
- `tac filename` displays file contents from the last line to the first line.
- It reverses the order of lines, not the characters within each line.
- `tac file1.txt file2.txt` displays the contents of multiple files in reverse line order, processing each file separately.
- `tac` does not modify the original file; it only displays the contents in reverse order.
