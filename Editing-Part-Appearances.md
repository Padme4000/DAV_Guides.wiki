Part appearances are what tells the game what parts go together for an outfit.

For example these two mods I released edit these files:

[P4 Rooks Wardrobe Edits](https://www.nexusmods.com/dragonagetheveilguard/mods/433)
[P4 Lucanis Wardrobe Edits](https://www.nexusmods.com/dragonagetheveilguard/mods/434)

Followers: Gameplay/Equipment/Armors/Followers/PartAppearances/
Others including Rook: Gameplay/Equipment/Armors/PartAppearances/

If you type in the search "prtapp_armor_" it will help you find them quicker. As some are in other locations as well, but the above two were the main ones I found.

The ones we want to edit are the PartBlueprint file type

![](https://i.imgur.com/xpL5Ws1.png)

The above is open to the one I edited for my Rook mod.

Now currently this is a case of going through each file and checking the meshes linked until you find the outfit you want to edit. So it is time consuming however let's go into how to check that.

Open up the file you want to edit, go to Object > Part Behaviour Data.

Then AppearanceItemData if there is a femme version of the outfit you will also find that AltFeminineAppearanceItemData is also white rather than grey.

In this example that is greyed out so only has one variation. 

[![Watch the video]()](https://i.imgur.com/NoeHN8i.mp4)