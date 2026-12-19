*** rm – Remove Files and Directories

1. Use of the command

The `rm` command is used to remove (delete) files and directories from the Linux system.

It helps users delete unwanted files and directories when they are no longer needed.

2. Problem ...

Suppose you have an old file named `old-notes.txt` that you no longer need. You want to delete it from your current directory.

**Solution:** Use the `rm` command.

3. Syntax...

rm filename

4. Example with Output

**Example 1: Remove a file**

**Command:**

rm old-notes.txt

**Output:**

No output is displayed when the file is successfully removed.

**Verify changes:**

ls

The file `old-notes.txt` will no longer appear in the directory listing.

**Example 2: Remove multiple files**

**Command:**
rm file1.txt file2.txt

**Output:**

No output is displayed when both files are successfully removed.

**Verify changes:**

ls

Both files will no longer appear in the directory listing.

**Example 3: Remove a file with confirmation**

**Command:**

rm -i notes.txt

**Output:**

rm: remove regular file 'notes.txt'?

Type `y` and press Enter to confirm deletion.

**Example 4: Remove a directory and its contents**

**Command:**

rm -r backup

**Output:**

No output is displayed when the directory and its contents are successfully removed.

**Verify changes:**

ls


The `backup` directory will no longer appear in the directory listing.

5. Explanation ... 

- `rm` stands for remove.
- `rm filename` deletes a specific file.
- `rm file1.txt file2.txt` deletes multiple files.
- `-i` asks for confirmation before deleting.
- `-r` removes a directory along with its contents.
- `rm` does not move deleted files to the Trash; deletion is generally permanent.
- Be careful when using `rm`, especially with `-r` and `-f`, because deleted files may be difficult or impossible to recover.
