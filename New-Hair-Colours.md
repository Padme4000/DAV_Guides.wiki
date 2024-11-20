Note if reading this before the mod release, when released it will have a link to it.

So with the use of my Character Creation Expanded I have added 12 new hair colours. This is the maximum amount the UI currently allows. 

Download the fbproject from my mod page under Optional Files. The one you want is 12 more hair colours.

Open the project once you have Frosty Editor running.

You will be greeted with this:

![2024-11-20_23h21_07](https://github.com/user-attachments/assets/fce6d872-6156-4a69-9d24-ab5b448df98e)

Expand the side names until you get to the HairColorPresets folder. Inside here are the 12 new presets.

Now your mod will require my mod to work, this is due to my mod also acting like a framework, for files that get added to that same file. Such as hair colours and [nose presets](https://github.com/Padme4000/DAV_Guides/wiki/New-Nose-Presets).

![2024-11-20_23h21_26](https://github.com/user-attachments/assets/abd4eac8-34b1-4b98-8104-d67b20ff31cb)

Due to your hair colour edits requiring my mod, you don't have to worry about deleting any of the colours if you don't plan to make all 12 into your own hair colours. Just means the ones you don't edit will remain the ones I made in my base mod.

Now to make things easier on yourself you will this [Frosty Color Picker Plugin](https://github.com/natv1337/FrostyColorPicker/releases/tag/1.0.0.0) plugin by natv1337, extract the files into the Frosty Editor plugins folder.

Open up one of the hair colours by double clicking on it.

Below is what it will open to:
![2024-11-20_23h26_18](https://github.com/user-attachments/assets/764bbf05-0a42-4c62-974f-e2b57f7aa9eb)

Expand ShaderVecParams and then the 3 numbers. You will see the below

![2024-11-20_23h26_30](https://github.com/user-attachments/assets/650d3cb8-b6a3-4971-b755-cc820b984625)

Now go to Tools > Color Menu and this will open:
![2024-11-20_23h27_56](https://github.com/user-attachments/assets/ae1875f7-ce65-4601-a846-8cbb15f751b0)

This is where we are going to get our colours from. For this you will want to tick Vector4 on.

0 = Highlight, this you want brighter than your Midtone

1 = Midtone, this is the base colour

2 = Shadow, you want this darker than your Midtone.

So what I do first is pick my Midtone, click on Export to Clipboard and then right click on the ParamValue line on 1 and paste. This should paste the values you see in the Color Menu.

Repeat for shadow and highlights following the tips above.

Save the project.

When happy with the colours go to File > Export to Mod

You will find this already partially filled in:
![2024-11-20_23h33_48](https://github.com/user-attachments/assets/09d43bfe-dac6-42f4-9d6b-7a4d23819c3d)

Feel free to change anything that is already filled in. I just left in examples.

The "no icon" is if you want to add a small icon to your mods, that makes them easier to identify in the mod manager.

The other images are for showing previews of your mod. Which you can add after testing in game. So don't close Frosty editor yet.

Open Mod Manager, load your mod below my CCE in the load order so it overrides my hair colours, launch the game and see your hair colours.

If you want to then add images to your mod, go back into editor File > Export to Mod and add your images before saving again.

Happy Modding!


