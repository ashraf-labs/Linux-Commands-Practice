*** cat – Display and Combine File Contents

1. Use of the command

The `cat` command is used to display the contents of a file in the terminal. It can also be used to create files, combine multiple files, and add content to files.

2. Problem

Suppose you have a file named `notes.txt` containing some information. You want to read its contents directly in the terminal without opening a text editor.

**Solution:** Use the `cat` command.

3. Syntax
cat  filename

4. Example with Output

**Example 1: Display the contents of a file**

cat notes.txt

**Output:**

Linux is an open-source operating system.
It is widely used in servers and IT environments.

**Example 2: Display contents of multiple files**

cat file1.txt file2.txt

**Output:**

This is the content of file1.
This is the content of file2.

**Example 3: Create a new file and add content**

**Command:**

cat > newfile.txt

Type the following content:

Welcome to Linux.
This is my first practice file.


Press `Ctrl + D` to save the content and return to the terminal.

**Verify changes:**

cat newfile.txt

**Output:**

Welcome to Linux.
This is my first practice file.

**Example 4: Display line numbers**


cat -n notes.txt

**Output:**

     1  Linux is an open-source operating system.
     2  It is widely used in servers and IT environments.

5. Explanation

- `cat` stands for concatenate.
- `cat filename` displays the contents of a file.
- `cat file1.txt file2.txt` displays the contents of multiple files in sequence.
- `cat > filename` creates a new file or overwrites an existing file with the content you enter.
- `Ctrl + D` ends the input when creating a file with `cat`.
- `-n` displays line numbers, including blank lines.
- `cat` can also combine the contents of multiple files.
