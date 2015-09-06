Welcome to the mitoo wiki!
Backup, mirror, synchronize data content.
Getting started instructions.
****
# STEP 1:
[Download mitoo executable](https://github.com/sanscreative/mitoo/releases/tag/1.0)

# STEP 2:
Create remote to local directories list file. for Example 
To synchronize "local_folder" on local with "remote_folder" on remote create  "folderlist.txt"
with following content.
****
; local and remote directory path mapping, please use with caution.
c:\Users\guest\local\local_folder=d:\guest\remote\remote_folder   
****
lines starting with ";" will be regarded as comment.
***
# STEP 3:
on Command prompt execute above downloaded 32 bit or 64 bit version of MirrorTool.exe by tying   
MirrorTool.exe folderlist.txt pull --hard 

Done! "local_folder" is now exact mirror of "remote_folder"

#Options:
* MirrorTool.exe folderlist.txt pull --hard  
* MirrorTool.exe folderlist.txt pull       
* MirrorTool.exe folderlist.txt   same like above             
* MirrorTool.exe folderlist.txt push --hard  
* MirrorTool.exe folderlist.txt push 

*Option "pull" pulls recent files **from remote to local ** (folder after "=" folder before )
*Option "push" pushes modified **local directory to remote**(folder before"=" folder after).
*--hard options creates exact mirror.  
*without --hard option source files not present on destination are preserved and not deleted.
##  Creating clickable version 
*Crete a batch file(say mitoo.bat)with appropriate option mentioned above.
*For example content of mitoo.bat could be following to create mirror 

***
*------- mitoo.bat ------------
*C:\Users\guest\test\mitoo-download\64bit\MirrorTool.exe "C:\Users\guest\test\folderlist.txt" pull --hard 
*Done!
## Scheduling synchronizaton

***
add mitoo.bat in Windows Task Scheduler and adjust 5 minutes to 24 hours.