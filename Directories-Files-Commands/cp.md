*** cp – Copy Files and Directories

 1. use of the command...

The `cp` command stands for **Copy**.

It is used to copy files and directories from one location to another in the Linux filesystem.

It allows users to create copies of files without removing the original files.

 2. Problem...

Suppose you are working on a Linux project and want to create a backup copy of a file named `notes.txt`.

You need to copy the file without changing or deleting the original one.

**Solution:** Use the `cp` command.

 3. Syntax...

cp  source-path destination-path


 4. Example with Output

**Example 1: Copy a file**

**Command:**

cp notes.txt backup.txt

**Verify changes:**

ls

**Output:**

backup.txt  notes.txt

**Example 2: Copy a file into another directory**

**Command:**

cp notes.txt /tmp/

**Verify changes:**

ls /tmp/

**Output:**

notes.txt

**Example 3: Copy a directory**

**Command:**

cp -r projects projects-backup

**Verify changes:**

ls

**Output:**

projects  projects-backup

5. Explanation

- `cp` stands for Copy.
- It is used to create copies of files and directories.
- The `source` represents the original file or directory.
- The `destination` represents where you want to place the copied file or directory.
- The `-r` option is used to copy directories and their contents recursively.
- The original file remains unchanged after copying.
- If a file with the same name already exists at the destination, it may be overwritten.
- The `cp` command does not display any output when copying is successful.
