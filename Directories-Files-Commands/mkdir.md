*** mkdir – Make Directory

 1. use of the command...

The `mkdir` command stands for **Make Directory**.

It is used to create new directories (folders) in the Linux filesystem.

 2. Problem...

Suppose you are working on a Linux project and want to organize your files into separate folders such as `projects`, `backups`, and `logs`.

You need to create these directories directly from the terminal.

**Solution:** Use the `mkdir` command.

 3. Syntax...


mkdir directory-name

 4. Example with Output

**Example 1: Create a single directory**

**Command:**

mkdir projects

**Output:**

No output is displayed when the command executes successfully.

**Verify changes:**
ls

**Output:**

projects

**Example 2: Create multiple directories**

**Command:**

mkdir documents backups logs

**Output:**

No output is displayed when the command executes successfully.

**Verify changes:**

ls

**Output:**

backups  documents  logs

**Example 3: Create nested directories**

**Command:**

mkdir -p company/IT/Linux

** verify changes:
tree company

**Output:**

company
└── IT
    └── Linux

3 directories

 5. Explanation

- `mkdir` stands for Make Directory.
- It is used to create new directories in Linux.
- You can create multiple directories using a single command.
- The `-p` option creates parent directories automatically if they do not exist.
- If a directory with the same name already exists, Linux displays an error.
- You can specify a directory path to create a folder at a particular location.
- By default, `mkdir` does not display any output when a directory is created successfully.
