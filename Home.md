Welcome to the mitoo wiki!

[Download mitoo executable](https://github.com/sanscreative/mitoo/releases/tag/1.0)



--------------------------------------------------------
 Usage: MirrorTool folderlist.txt [push ,pull] [--hard ] 
----------------------Examples:-------------------------


Usage:
MirrorTool folderlist.txt pull --hard pulls content from 
                                 remote to local creating 
                                 exact mirror, meaning local
                                 files not present on remote
                                 is deleted. 
MirrorTool folderlist.txt pull  pushes only modified remote
                               directory to local without
                               deleting local files which
                               are not presnet in remote.
MirrorTool folderlist.txt       same as  MirrorTool.exe folderlist.txt pull
MirrorTool folderlist.txt push --hard pushes local directory to remote
                                 to create exact mirror
MirrorTool folderlist.txt push  pushes only modified local directory to remote
 --------------------------------------------------------
Where folderlist.txt contains local folder and remote mapping
 e.g To mirror "destination" directory to "source "file has content
 --------------------------------------------------------
 C:\Users\destination=C:\Users\source   
 NOTE: multiple source and desination can be specified.