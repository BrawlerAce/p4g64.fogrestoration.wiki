This guide assumes:
* You have a basic understanding of how to make mods for P4G64
* You have access to the P4 ENVs (stored in DATA/FIELD/PACK)
* You have a way to easily access the required fields
* Depending on the field, have the necessary saves or Custom Sub-Menu ([P4G](https://gamebanana.com/mods/470352), [P4](https://github.com/Amicitia/P4-PS2-Custom-Sub-Menu))

It’s always a good idea to back up your files before you follow the guide.

Enable Print File Access in the configuration of CRI FileSystem V2 Hook.
Download P4G Debug Menu from here https://github.com/AnimatedSwine37/p4g64.debugStuff, and enable it in Reloaded-II. This is the tool used to edit the ENV files.
If the game crashes with a fatal error in the log, let AnimatedSniwe know
Find the ID of a field ENV you want to edit. You can find this by checking the log when loading a field to see what archive is loaded.
In the P4 Fog Restoration files, copy in the field ENV you want to edit from Persona 4.
Boot up P4G and P4 PS2 on the same monitor, windowed. helps to have a larger and/or high res monitor
Load the desired field in P4G and P4 PS2
do whatever tweaks you need to do to the P4G ENV using debug menu to make it match P4 PS2 as closely as possible (this is why I wanted people with a good eye for detail)
 your tweaks will likely be to the filter, fog, BG, and field ambient lighting, both static and dynamic. you likely won't need to touch the player ambient lighting but it is an option if you need to
In the directory where your Persona 4 Golden is set for your Reloaded II, create a folder named data and inside the data folder, create a folder named field, then inside the field folder, create a folder named myfolder
This is where your env files will be saved.
If these directories aren’t made your ENVs will not be saved!
Save the ENV information.
By following step 8, your ENVs will be saved on myfolder
Replace the ENV in P4 Fog Restoration with your edited ENV.
Reboot and make sure it loads in properly

Please ensure you document any findings. Information that has been gathered so far can be [found here]

F4 to open debug menu (only press it once bc you can open multiple debug menus at once and it's annoying)
navigate the debug menu by using the dpad, x to confirm, o to go back. use lstick to move the debug menu window around
when adjusting values, 
R1 multiplies the input step by 10
L1 multiplies the input step by 100
R1 + square multiplies the input step by 1,000
L1 + square multiplies the input step by 10,000
R1 + L1 + square multiplies the input step by 100,000

now for settings
filter ID allows you to choose between several overlays. ranges from 0-255 but some dont appear to do anything different (most do though)
filter mode chooses how the filter is applied. the best i can describe them is 0 = multiplies, 1 = adds, 2 = subtracts. there is an option 3 but it's super fucky and i've never seen it used before so i just ignore it
filter alpha is how transparent the filter is. 0-255
fog true/false doesn't actually seem to do anything, funny enough

within fog edit....
fog true/false enables or disables fog.
fog rgb changes the color of the fog
bg rgb changes the color of the background if applicable. in some cases the skybox texture actually fucks with this but its easier to understand by testing with it. maybe you can write a better explanation
camera near/far controls the closest and furthest the camera renders. i think. i'm not sure what the near value does to be honest but the far value certainly does what i describe. note that things look incorrect if camera near > camera far
fog near/far is similar in concept. the lower fog near is, the more foggy it is at where the camera is located. the lower fog far is, the less distance there is before the fog starts. i know this isn't a good explanation but again it's easier to understand by testing with it

field ambient light
the rgb values control the ambient lighting of the environment. this is pretty self explanatory.
i don't know what alpha, radius, or preset angle do, but I just ignore them and it's fine

field directional light
same as field ambient light controls wise
this controls directional ambient lighting
you can use rstick to change the direction of the directional lighting
you cannot enter precise values for that unfortunately

the same stuff applies to chara ambient and directional light. that just affects the characters instead. results on these may not show in real time, you might have to reboot the game with the new field to see the changes
contrast goes from 0-2. this is self explanatory. i recommend leaving it untouched if possible, it's not necessary to edit it
blur is the new setting i found, this is a simple color filter as far as i can tell but it's useful for increasing the overall light of the environment (or decreasing it, or tinting it, etc)
disp true/false toggles it on or off. in my experience this can sometimes cause the game to hang as it cant find the texture to load for some reason. best option is to set DISP to true (if it's not already set) and if that works, you're good, if it hangs then try again after rebooting the game lol
RGB controls the color
alpha controls the transparency

save menu
saves to Persona 4 Golden\data\field\myfolder (the myfolder part is not a placeholder. I don't remember whether you have to manually create that directory but I think you might have to)
choose a minor ID for the field, the major ID is locked in. this doesn't mean the major ID is necessarily correct, it looks at the field .arc being loaded but within that .arc the actual ENV major ID may occasionally differ (mostly relevant for dungeons)
after choosing that, click yes to save the file. this is your ENV that you can copy to your mod

everything else in the debug menu
soft locks the game
crashes the games
doesn't save properly
is not relevant or useful
i don't understand it