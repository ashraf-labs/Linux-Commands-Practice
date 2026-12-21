*** wc -l – Count Lines in a File

1. Use of the command

The `wc -l` command is used to count the number of lines in a file.

It helps users quickly find out how many lines a text file contains without displaying its entire content.

2. Problem

Suppose you have a file named `notes.txt` containing multiple lines of information. You want to know the total number of lines in the file.

**Solution:** Use the `wc -l` command.

3. Syntax

wc -l filename

4. Example with Output

**Example 1: Count the total number of lines in a file**

**Command:**

wc -l notes.txt

**Output:**

5 notes.txt


**Example 2: Count lines in multiple files**

**Command:**

wc -l file1.txt file2.txt

**Output:**

```text
5 file1.txt
8 file2.txt
13 total


5. Explanation

wc stands for word count.

-l counts the number of newline characters in the input.

wc -l filename displays the line count along with the filename.

wc -l < filename displays only the line count.

wc -l file1.txt file2.txt counts lines in multiple files and displays their individual counts and total.

wc -l does not modify the original file; it only counts lines.

It is useful for checking the number of lines in log files, text files, and configuration files.
