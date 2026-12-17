  *** cd Command ***

 1. use of cd  command ...

The cd command stands for **Change Directory**.

It is used to navigate from the current working directory to another directory in the Linux filesystem.

"/path" represents the location of the directory you want to access.

 2. Problem ...

Suppose you are working in your home directory but need to access files stored inside `/var/log`.

Instead of navigating through multiple folders, you want to move directly to that directory.

**Solution:** Use the `cd /path` command.

 3. Syntax

cd /path/to/directory

 4. Example + Output

**Example 1: Navigate to a specific directory**

**Command:**
cd /var/log

**Output:**
/var/log


**Example 2: Navigate to the home directory**

**Command:**
cd /home/ashraf


**Output:**
/home/ashraf

 5. Explanation

- 'cd' stands for Change Directory.
- '/' represents the root directory of the Linux filesystem.
- '/path' specifies the directory you want to access.
- 'cd /var/log' moves directly to the '/var/log' directory.


**Other Useful Examples:**

 "cd ~"  | Navigate to your home directory. |
 "cd .." | Move one directory backward (to the parent directory). |
 "cd /"  | Navigate to the root directory. |
 "cd -"  | Return to the previous working directory. 
