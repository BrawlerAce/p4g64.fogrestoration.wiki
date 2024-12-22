As of writing this, I am working on this mod mostly alone. This mod is a massive undertaking, and I have very limited free time to work on mods. So I've written all this up in hopes that maybe someone else will be willing to help out; even one more person helping could make this go so much faster.

# How to help out
If you are interested in helping, please let me know in the [P4 Fog Restoration project thread](https://discord.com/channels/746211612981198989/1182897587838275614) in the [Persona Modding Discord server](https://discord.gg/naoto). This is where we've been collaborating on this mod, and I plan to continue using that thread until further notice.

# Basic Assumptions

This guide assumes:
* You have a basic understanding of how to make mods for P4G64
* You have access to the Persona 4 PS2 ENVs (stored in DATA/FIELD/PACK)
* You have a way to easily access the required fields (having the necessary saves, using Custom Sub-Menu for [P4G](https://gamebanana.com/mods/470352) or [P4](https://github.com/Amicitia/P4-PS2-Custom-Sub-Menu), etc.)
* You have Persona 4 (PS2) on PCSX2. You can also use screenshots or videos as desired, but having the game itself open leads to the best results.
* You have a controller for your PC.

# Setup

1. Enable Print File Access in the configuration of CRI FileSystem V2 Hook.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/printFileAccess.png)
2. Download and enable [P4G Debug Stuff](https://github.com/AnimatedSwine37/p4g64.debugStuff). NOTE: If the game crashes on boot _repeatedly_ with a fatal error in the log, let AnimatedSwine know!
3. Navigate to your Persona 4 Golden folder, and inside this directory, create nested folders `field/env`. This is where your edited ENV files will be saved.

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/filePath.png)
* If this directory isn’t made, your ENVs will not be saved!
3. Find the ID of a field ENV you want to edit. You can find this by checking the log when loading a field to see what archive is loaded.
The log folder can be accessed by going to Mod Loader Settings (the default window when opening Reloaded-II) and clicking on View Log Files.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/logLocation.png)
4. Find the corresponding field ENV(s) from Persona 4 and copy them into the P4 Fog Restoration Files.
* Persona 4 ENVs are found within P00 archives inside `DATA/FIELD/PACK`.
* The P4 Fog Restoration ENVs are stored inside `p4g64.fogrestoration\FEmulator\PAK\field\pack`.
5. Open P4G and P4 on the same monitor, windowed. It helps to have a larger and/or high resolution monitor to more easily compare the differences.
6. Load the field you want to edit in P4G and P4 PS2. Compare the two fields, and using the P4G debug menu, do whatever tweaks are necessary to make it match P4 PS2 as closely as possible. It helps to have a good eye for detail!
* Sometimes, the fields will already match very closely without any edits. Sometimes though, especially with P4G's different textures, models, and lighting system, you may need to make some tweaks.
* See the debug menu usage section below for more details on how to use debug menu.
* The most common tweaks will likely be to the filter, fog and BG, and field ambient lighting (both static and dynamic). Player ambient lighting often does not need to be touched but is sometimes necessary.
7. Scroll to the bottom of the debug menu and save the ENV. Follow the prompts and choose an appropriate minor ID (you can always change the file name later if needed!).
* Even if you didn't make any major changes, I highly recommend saving anyways so the ENV is in a P4G format rather than a P4 format.
8. Replace the desired ENV in P4 Fog Restoration with your edited ENV.
9. Reboot and load in the edited field again to make sure everything looks right.

**If you find anything new, please make sure to document it!!** Post in the P4 Fog Restoration thread on the Persona Modding discord, leave a comment on the P4 Fog Restoration mod page, or message me directly!

# Debug Menu Usage

_Note: this section documents most functional features of the debug menu, but does not document everything right now! Some features can crash your game so make sure to save your ENV work often so you don't lose everything if you accidentally crash the game!_

_Note: Some debug menu screenshots may have a slightly different layout depending on the version used, but this doesn't change how the debug menu actually works._

## Opening the debug menu

To open the debug menu, press F4 once. (it is possible to open multiple debug menus simultaneously, and it's annoying to have multiple windows open, so be careful!)

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugMain.png)

## Basic controls

The following section will assume you have a DS4/5 controller. If not, you'll need to adapt these steps to your own controller.

* DPad: navigates through the menu
* X: confirm
* O: go back
* Left stick: moves the active debug menu window around. Can be useful for getting a better view of certain parts of the screen.

When adjusting numerical values, the following modifiers exist:
* Holding R1 multiplies the input step by 10
* Holding L1 multiplies the input step by 100
* Holding R1 + □ multiplies the input step by 1,000
* Holding L1 + □ multiplies the input step by 10,000
* Holding R1 + L1 + □ multiplies the input step by 100,000

## Settings

This section documents the different features of the debug menu as it relates to ENVs. Only relevant and functional features are documented at this time. I recommend testing for yourself to see exactly what each of these features do.

### Filter ID (0 — 255)
Choose between several overlays of various gradients and colors. A few IDs don't appear to do anything different; they may have been in P4 but cut from P4G, with their entries still being present regardless.

### Filter Mode (0 — 3)
Chooses how the filter is applied. In image editing terms, they can roughly be described as:
* 0: Multiplication
* 1: Addition
* 2: Subtraction

There is a third filter mode, 3, but it is unclear what exactly this does, and it often breaks visuals. I've never seen any P4 or P4G field use it, so I recommend ignoring it.

### Filter Alpha (0 — 255)
How transparent the filter is.

### Fog Edit
Fog Edit holds the parameters for fog, camera, and background values. Note that the FOG variable in the parent menu doesn't actually do anything, it's all handled in Fog Edit.

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugFog.png)

* FOG (TRUE/FALSE): enables or disables fog.
* FOG R/G/B (0 — 255): sets the color of the fog using RGB values.
* BG R/G/B (0 — 255): sets the color of the background using RGB values. If the field has an opaque sky texture, changing this likely won't result in any visual changes.
* CAMERA FAR (-5000.00 — 200000.00): controls how far the camera renders
* CAMERA NEAR (-5000.00 — 200000.00): unclear what exactly this does. Can probably be ignored for the most part, but visuals will break if CAMERA NEAR > CAMERA FAR.
* FOG FAR (-5000.00 — 200000.00): controls how far away the fog starts to build up in the background
* FOG NEAR (-5000.00 — 200000.00): controls how far away the fog starts to build up in the foreground. Visuals will break if FOG NEAR > FOG FAR.

### Ambient Light (Field)

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugFieldStatic.png)

* Red/Green/Blue (0.00 — 1.00): sets the static ambient lighting color
* Alpha (0.00 — 1.00): unclear what this does. Can probably be ignored.
* Radius (Point only) (0.00 — 1000.00): unclear what this does. Can probably be ignored.
* PreSet Angle(RR) (20 — 75): unclear what this does. Can probably be ignored.

### Directional Light (Field)

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugFieldDirectional.png)

* Red/Green/Blue (0.00 — 1.00): sets the directional ambient lighting color
* Alpha (0.00 — 1.00): unclear what this does. Can probably be ignored.
* Radius (Point only) (0.00 — 1000.00): seems to set a preset light angle, but doesn't have much effect in practice. Can be ignored.
* PreSet Angle(RR) (20 — 75): seems to set a preset light angle, but doesn't have much effect in practice. Can be ignored.
* The right stick can be moved to change the angle of the directional light. This can be ignored most of the time.

### Ambient Light (Chara)

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugCharaStatic.png)

* Red/Green/Blue (0.00 — 1.00): sets the static ambient lighting color
* Alpha (0.00 — 1.00): unclear what this does. Can probably be ignored.
* Radius (Point only) (0.00 — 1000.00): unclear what this does. Can probably be ignored.
* PreSet Angle(RR) (20 — 75): unclear what this does. Can probably be ignored.
* Note that in some fields, results may not show in real time. You will have to reboot the game with the edited field to see the changes.
* In battle fields, the player ambient lighting changes will not save. In this case, a workaround is to load the battle field as a different field (ex: a dungeon floor), adjust there, save, and then load in this ENV as your desired battle field.

### Directional Light (Chara)

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugCharaDirectional.png)

* Red/Green/Blue (0.00 — 1.00): sets the directional ambient lighting color
* Alpha (0.00 — 1.00): unclear what this does. Can probably be ignored.
* Radius (Point only) (0.00 — 1000.00): seems to set a preset light angle, but doesn't have much effect in practice. Can be ignored.
* PreSet Angle(RR) (20 — 75): seems to set a preset light angle, but doesn't have much effect in practice. Can be ignored.
* The right stick can be moved to change the angle of the directional light. This can be ignored most of the time.
* Note that in some fields, results may not show in real time. You will have to reboot the game with the edited field to see the changes.
* In battle fields, the player ambient lighting changes will not save. In this case, a workaround is to load the battle field as a different field (ex: a dungeon floor), adjust there, save, and then load in this ENV as your desired battle field.

### Contrast (0.00 — 2.00)
Changes the contrast of the field. In 99% of cases, you won't need to touch this. By default, most P4 fields have a contrast of 1.00, while most P4G fields have a contrast of 1.05. For this mod, I just use the default 1.00 contrast in almost all cases, with maybe one or two exceptions.

### Blur
Applies multipass lighting. Not dissimilar to filter ID, but this is a solid color overlay and the RGBA values can be freely edited. This can be useful in certain fields for increasing the overall light of the environment (or decreasing it, or tinting it, etc.) beyond what the normal filter and ambient lighting settings can do.

This is actually the reason why P4G has motion blur, but it seems to be tied to the lighting system, so you can't just remove it without visual consequences in many cases.

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/contributions/debugBlur.png)

* DISP (TRUE/FALSE): enables/disables the blur overlay. Note that in some fields, enabling or disabling this will cause the game to hang or crash. It is highly advised to save your ENV before changing this setting in case of a crash! If you need to edit the blur setting but can't, a workaround is to load the desired field as a different field (ex: a dungeon floor), adjust there, save, and then load in this ENV as your desired field.
* Color(Red/Green/Blue) (0 — 255): sets the color of the overlay using RGB values.
* Color(Alpha) (0 — 255): sets the transparency of the blur overlay.

### Save
Self explanatory; saves the ENVs to Persona 4 Golden\field\env (see Setup step 3 for reference).
* You can change the minor ID of the saved ENV, but not the major ID. In some cases, the major ID in the save menu does not correspond with the actual file name, so make sure you are replacing the correct file!
* After choosing a file to save to, select Yes to save the file. The resulting ENV can be copied into the P4 Fog Restoration files.

### Load
Self explanatory; loads the ENVs from Persona 4 Golden\field\env (see Setup step 3 for reference).
* Try not to load a file that doesn't exist.

### Other, undocumented features
The current undocumented features that were not listed fall under one of the following categories:
* Soft locks the game
* Crashes the game
* Doesn't save properly
* Doesn't seem to do anything
* Is not relevant or useful for this mod
* Not understood at this time

**If you find anything new, please make sure to document it!!** Post in the P4 Fog Restoration thread on the Persona Modding discord, leave a comment on the P4 Fog Restoration mod page, or message me directly!

### Hex editing .ENV files
While I have not experimented with this yet, if you want to try manually editing them using a hex editor, there is a 010 Editor template for .ENV files that was likely written with Persona 3 FES in mind. As a result, it may be missing some functions present in P4G, but the core functionality will likely work as expected.

The template can be [downloaded here](https://github.com/Pioziomgames/010-Editor-Templates/blob/master/atlus_env.bt).