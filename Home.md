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
* MirrorTool.exe folderlist.txt pull --hard  [OPTIONS]
* MirrorTool.exe folderlist.txt pull --soft [OPTIONS]      
* MirrorTool.exe folderlist.txt   same like pull             
* MirrorTool.exe folderlist.txt push --hard [OPTIONS] 
* MirrorTool.exe folderlist.txt push --soft [OPTIONS]

***
 Option "pull" pulls recent **files from remote to local**(folder after "=" to folder before )
*** 
 Option "push" pushes modified **local directory to remote**(folder before"=" to folder after).
***
 --hard options creates exact mirror.  
***
OPTIONS include  /XN  exclude Newer files, /XO exclude Older files during synchronization. 
***
 without --hard option, source files not present on destination are preserved therefore not deleted.
## Creating clickable version 
***
 Create a batch file(say mitoo.bat)with appropriate option mentioned above.
***
 For example content of mitoo.bat could be following to create mirror 
***
C:\Users\guest\64bit\MirrorTool.exe C:\Users\guest\folderlist.txt pull --hard 
Done!
## Scheduling synchronizaton
***
Add mitoo.bat in Windows Task Scheduler and adjust 5 minutes to 24 hours. 
[Click here for How to schedule batch file run automatically on windows  ](http://www.thewindowsclub.com/how-to-schedule-batch-file-run-automatically-windows-7)

***
To copy files listed in file use following 
MirrorTool.exe filelist.txt collect dest_folder 
 where filelist.txt lists files to copied in dest_folder.