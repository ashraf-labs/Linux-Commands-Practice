*** stat – Display File and Directory Information

1. Use of the command

The `stat` command is used to display detailed information about a file or directory.

It shows information such as file size, permissions, owner, group, inode number, and timestamps.

2. Problem

Suppose you have a file named `rm.md` and you want to check its size, permissions, ownership, and last modification time.

**Solution:** Use the `stat` command.

3. Syntax

stat  filename

4. Example with Output

**Example 1: Display file information**

**Command:**

stat rm.md

**Output:**

   File: rm.md
  size: 1847            Blocks: 8          IO Block: 4096   regular file
Device: 8,48    Inode: 45009       Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/  ashraf)   Gid: ( 1000/  ashraf)
Access: 2026-12-19 05:43:03.543579052 +0000
Modify: 2026-12-19 05:42:24.943579026 +0000
Change: 2026-12-19 05:42:24.943579026 +0000
 Birth: 2026-12-19 05:42:24.943579026 +0000


**Example 2: Display directory information**

**Command:**
stat Documents

**Output:**

Displays detailed information about the `Documents` directory, including its permissions, size, owner, and timestamps.

**Example 3: Display file size in bytes**

**Command:**

stat -c %s rm.md

**Output:**

1847


**Example 4: Display file permissions**

**Command:**
stat -c %A rm.md


**Output:**

-rw-r--r--


5. Explanation

- `stat` displays detailed information about files and directories.
- `File` shows the name of the file.
- `Size` displays the file size in bytes.
- `Blocks` shows the number of allocated filesystem blocks.
- `Inode` displays the file's inode number.
- `Links` shows the number of hard links.
- `Access` displays the file permissions and access timestamp.
- `Modify` shows the last time the file content was modified.
- `Change` shows the last time file metadata, such as permissions or ownership, was changed.
- `Birth` shows the file creation time when supported by the filesystem.
- `-c %s` displays only the file size in bytes.
- `-c %A` displays file permissions in a human-readable format.
