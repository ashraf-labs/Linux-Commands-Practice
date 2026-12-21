*** nl – Number Lines in a File

1. Use of the command

The `nl` command is used to display the contents of a file with line numbers.

It helps users identify and refer to specific lines in a file, making it easier to read and manage text.

2. Problem

Suppose you have a file named `notes.txt` containing multiple lines of information. You want to display its contents with line numbers so that you can easily identify each line.

**Solution:** Use the `nl` command.

3. Syntax

nl  filename


4. Example with Output

**Example 1: Display a file with line numbers**

**Command:**

nl notes.txt


**Output:**

     1  Welcome to Linux.
     2  Linux is an open-source operating system.
     3  Linux is widely used in servers.
     4  Linux supports multiple users.
     5  Linux provides strong security.
```

**Example 2: Display line numbers including blank lines**

**Command:**

nl -ba notes.txt


**Output:**

     1  Welcome to Linux.
     2
     3  Linux is an open-source operating system.
     4
     5  Linux is widely used in servers.

**Example 3: Display line numbers with a custom starting number**

**Command:**

nl -v 10 notes.txt


**Output:**

    10  Welcome to Linux.
    11  Linux is an open-source operating system.
    12  Linux is widely used in servers.
    13  Linux supports multiple users.
    14  Linux provides strong security.

5. Explanation

- `nl` stands for number lines.
- `nl filename` displays a file with line numbers.
- `-ba` numbers all lines, including blank lines.
- `-v` specifies the starting line number.
- By default, `nl` numbers non-empty lines only.
- `nl` does not modify the original file; it only displays numbered content.
- It is useful when reading configuration files, scripts, and log files.
