# Linux and Git Command Cheat Sheet 
## By Neta Rogovsky - IS218 Module 1 

## Linux Commands 

### 1. pwd - Print Working Directory
Displays the current directory path you are in. ("Where am I") 
Output: /Users/netarogovsky/Documents/IS218

### 2. ls - List 
Lists all files and folders in the current directory. ("What is in here")
Example: ls -l (shows detailed list)

### 3. cd - Change Directory
Moves you into a folder. ("Take me there")
Example: cd Desktop

### 4. mkdir - Make Directory
Creates a new directory. (a folder)
Example: mkdir IS218 

### 5 touch - Create a File (within a directory)
Creates a new empty file.
Example: touch hello.py

### 6. rm - Remove
Permanently deletes a file. No trash, no undo option
Example: rm hello.py

### 7. cp - Copy
Copies a file to a new location.
Example: cp hello.py hello__copy.py

### 8. mv - Move or Rename
Moves or renames a file or folder. (Two different uses)
Example: mv hello.py newname.py

## Git Commands

### 9. git init - Initialize Repository         
Creates a new Git repository in current folder. (Start tracking)

### 10. git status - Check Status of files
Shows tracked, untracked and modified files. 

### 11. git add - Stage Changes       
Stages a file to be committed.
Example: git add hello.py

### 12. git commit - Save Snapshot (state of the code)
Saves a snapshot of staged changes.
Example: git commit -m "your message here"

### 13. git push - Push to GitHub   
Uploads local commits to GitHub.

### 14. git log - View History         
Displays all previous commits.

### 15. git branch - Create a Branch (branch of code)     
Creates a new branch to work on.
Example: git branch feature-branch:wq

