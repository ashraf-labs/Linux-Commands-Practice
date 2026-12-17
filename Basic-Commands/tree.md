***  tree – Display Directory Structure

1. use of tree  command?

The tree command displays files and directories in a hierarchical (tree-like) structure.

It helps users understand how files and folders are organized inside a directory.

 2. Problem...

Suppose you are working on a Linux project containing multiple folders and subfolders.

You want to see the complete directory structure without opening each folder individually.

**Solution:** Use the `tree` command.

 3. Syntax...
tree 

 4. Example with  Output ...

**Example 1: Display the current directory structure**

**Command:**
tree

**Output:**
.
├── Documents
│   ├── notes.txt
│   └── projects
├── Downloads
├── Music
└── Pictures

5 directories, 1 file

**Example 2: Display directory structure at a specific location**

**Command:**

tree /home/ashraf

**Output:**

/home/ashraf
├── Documents
├── Downloads
├── Music
└── Pictures

5 directories, 0 files


 5. Explanation...

- `tree` displays directories and files in a tree-like structure.
- It displays nested folders and their contents.
- You can use `tree` with a specific directory path to view its structure.

** More Useful Options:**

 `tree -L 1` | Display only one directory level. 
 `tree -L 2` | Display up to two directory levels. 
 `tree -d`   | Display directories only. 
 `tree -a`   | Include hidden files and directories. 

