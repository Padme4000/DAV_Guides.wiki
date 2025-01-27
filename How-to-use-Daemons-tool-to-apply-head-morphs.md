# Requirements

* [Daemons Dragon Age Veilguard dump tools](https://reshax.com/files/file/81-dragon-age-veilguard-dumpmodel-tools/)
* [Blender 4.1 or later (link goes to 4.1)](https://www.blender.org/download/releases/4-1/)
* [Blender Source Tools](http://steamreview.org/BlenderSourceTools/)

# Facefix

So in the daemon tool download you will find a folder called `facefix`, first check this folder to see if the head morph you want to apply is available. If it is, you can go to the blender steps of this guide. If not go to the Dumping Game Files heading.

# Applying the Morph

You want to first export the fbx of the characters head mesh from Frosty editor. So in this example we want to export Emmrich's head from Frosty.

> characters/actors/emmrich/head/models/f_hed_emmrich_head_model_mesh

When wanting to apply the morph to a mesh, I use the below export settings from frosty.

![2025-01-27_13h27_39](https://github.com/user-attachments/assets/16c1e325-7c59-4ef7-84ba-eba315da011d)

## Blender

Video showing the blender steps [Mighty Morphin` DatV Heads](https://youtu.be/XjDQx9LdhgY)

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

this is the file types you want the tool to dump. all means it will extract all of them. if you want you can change it to res, extract, change to ebx, extract, change to chunks, extract. If you don't want it doing all at once.

## toc_dav.exe

So now you've edited the ufbe.ini we can start extracting files from the game using the `toc_dav.exe`.

However as per the sites instructions we want to first grab the `oo2core_9_win64.dll` from our game directory, and paste it into the same folder where the `toc_dav.exe` is. 

Keep your game directory open as we need it to extract the game files. 

Go into the Win32 folder and you want to drag the `.toc` files over the `toc_dav.exe` to have it extract files from it, a console window will pop up.

Once finished the console window will close.

I suggest the `globals` and `default` toc. And then `Data\Win32\levels\root\rootlevel\rootlevel.toc`
