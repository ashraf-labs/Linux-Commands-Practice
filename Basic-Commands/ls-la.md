 *** ls -la COMMAND ***
    
1. Use of ls -la Command ...
    The ls -la command displays all files and directories, including hidden files, along with their detailed information.

It combines two options:

-l : Displays files in long-list format.

-a : Displays all files, including hidden files.

2. Problem ...
    Suppose you are managing a Linux directory and want to see all available files, including hidden configuration files, along with their permissions, ownership, file size and modification date.

Solution: Use the ls -la command. 

3. Syntax ...
    ls -la 

4. Example with output ...
        ls -la
    
    *** output ...
 
total 20
drwxr-xr-x 2 ashraf ashraf 4096 Dec 17 13:41 .
drwxr-xr-x 4 ashraf ashraf 4096 Dec 10 16:03 ..
-rw-r--r-- 1 ashraf ashraf  644 Dec 17 13:41 ls-la.md
-rw-r--r-- 1 ashraf ashraf  590 Dec 15 15:17 ls.md
-rw-r--r-- 1 ashraf ashraf  488 Dec 10 15:39 pwd.md

5. Explantion ...
    
ls stands for List.

-l displays detailed information about files and directories.

-a displays all files, including hidden files.

Hidden files generally start with a dot (.), such as .bashrc and .profile.

. represents the current directory.

.. represents the parent directory.
