# Editing the Part Appearance Directly

Part appearances are what tells the game what parts go together for an outfit.

For example these two mods I released edit these files:

[P4 Rooks Wardrobe Edits](https://www.nexusmods.com/dragonagetheveilguard/mods/433)
[P4 Lucanis Wardrobe Edits](https://www.nexusmods.com/dragonagetheveilguard/mods/434)

Followers: Gameplay/Equipment/Armors/Followers/PartAppearances/
Others including Rook: Gameplay/Equipment/Armors/PartAppearances/

If you type in the search "prtapp_armor_" it will help you find them quicker. As some are in other locations as well, but the above two were the main ones I found.

The ones we want to edit are the PartBlueprint file type

![image one](https://github.com/user-attachments/assets/ae909bf8-4689-4905-a261-f9a5a8124983)

The above is open to the one I edited for my Rook mod.

Now currently this is a case of going through each file and checking the meshes linked until you find the outfit you want to edit. So it is time consuming however let's go into how to check that.

Open up the file you want to edit, go to Object > Part Behaviour Data.

Then AppearanceItemData if there is a femme version of the outfit you will also find that AltFeminineAppearanceItemData is also white rather than grey.

In this example that is greyed out so only has one variation. 

Video below shows how to navigate to the mesh from this file.

https://github.com/user-attachments/assets/ce7cda82-4d48-42b6-ac64-c65988ea7655

Now look through the mesh parts the same way as above.

When you know which ones you want to remove, go back to the first file and press X next to the parts you want to remove like the image below. For example when I wanted to remove the jacket and bag I removed the two I put a colour box around.

![image two](https://github.com/user-attachments/assets/c8f2da3b-3528-410d-a33f-58158a9b45a8)

Save your project, then click launch to test in game. 

Be sure to check if the parts you removed caused any gaps in the mesh, not all will have gaps but sadly some do.

Once you're happy with what you edited, go to File > Export as Mod

# Alternative Method via Simple Appearance Item Data

Not sure if other mods need to edit these PartBlueprint files, but it seems this method also works if you ever have mods clashing with your own.

When you open the AppearanceItemData section of the PartBlueprint and click the three dots to open asset. Clear the Blueprint line of the newly opened asset by going to the three dots and Clear assigned object. So far from testing this does seem to work as well.

For some outfits which have AltFeminineAppearanceItemData as well, this will mean editing more outfits. 

![image three](https://github.com/user-attachments/assets/71ced7c8-f920-4a84-a368-3796328bc6aa)

