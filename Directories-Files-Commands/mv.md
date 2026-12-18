*** mv – Move and Rename Files

 1. use of the command...

The `mv` command stands for **Move**.

It is used to move files and directories from one location to another in the Linux filesystem.

It can also be used to rename files and directories.

 2. Problem...

Suppose you are working on a Linux project and have a file named `notes.txt`.

You want to rename it to `linux-notes.txt` or move it into another directory without creating a copy.

**Solution:** Use the `mv` command.

 3. Syntax...

mv  source-path destination-path


 4. Example with Output

**Example 1: Rename a file**

**Command:**

mv notes.txt linux-notes.txt

**Verify changes :**

ls

**Output:**

linux-notes.txt

**Example 2: Move a file into another directory**

**Command:**

mv linux-notes.txt Documents/

**Verify changes:**

ls Documents/

**Output:**

linux-notes.txt

 5. Explanation

- `mv` stands for Move.
- It is used to move files and directories from one location to another.
- It can also rename files and directories.
- The `source` represents the original file or directory.
- The `destination` represents the new location or name.
- Unlike `cp`, the `mv` command does not create a separate copy; it moves the original item.
- If a file with the same name already exists at the destination, it may be overwritten.
- The `mv` command does not display any output when the operation is successful.
