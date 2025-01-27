# Requirements

* [Daemons Dragon Age Veilguard dump tools](https://reshax.com/files/file/81-dragon-age-veilguard-dumpmodel-tools/)
* [Blender 4.1 or later (link goes to 4.1)](https://www.blender.org/download/releases/4-1/)
* [Blender Source Tools](http://steamreview.org/BlenderSourceTools/)
* text editing software

# Facefix

So in the daemon tool download you will find a folder called `facefix`, first check this folder to see if the head morph you want to apply is available. If it is, you can skip to the blender steps of this guide. If not continue to the next heading.

# Dumping Game Files

First and foremost make sure where you are dumping the game files has enough room.

## Ufbe.ini

Now open the ufbe.ini file included in the files from daemons tool download.

> C:\Games\Dragon Age The Veilguard\Data

> D:\dump

> all

These are the lines that show up by default.

### First line of ufbe

You want the first line to be the path to your games directory data folder. So for me;

> C:\Games\Dragon Age The Veilguard\Data

becomes

> C:\Program Files (x86)\Steam\steamapps\common\Dragon Age The Veilguard\Data

### Second line of ufbe

The second line is where you want the tool to dump the game files.

So for me I changed it from;

> D:\dump

to

> D:\Modding\DAV\Daemon\Dump

### third line of ufbe

and finally the last line 

> all

this is the file types you want the tool to dump. all means it will extract all of them. Normally what I do is change it to ebx, dump the files and then change it to res and dump them. This way not too much is being extracted that I have no use for. However if you have enough space and want to, keep it all.

## toc_dav.exe

So now you've edited the ufbe.ini we can start extracting files from the game using the `toc_dav.exe`.

However as per the sites instructions we want to first grab the `oo2core_9_win64.dll` from our game directory, and paste it into the same folder where the `toc_dav.exe` is. 

Keep your game directory open as we need it to extract the game files. 

Go into the Win32 folder and you want to drag the .toc files over the toc_dav.exe to have it extract files from it, and let it run it's course.

Once finished the console window will close.
