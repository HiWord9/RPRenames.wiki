# OUTDATED ! NOT WORKING FOR >=0.5.0

# Custom textures for RPR's menu

Basicaly, there are some rps included in mod, they are marked with "(build-in)" and "rprenames" in pack selection menu, like "vanillish" and "default_dark_mode" interpretations.

There is an example of custom rp for RP Renames: it is interpretation of "Maffhew's Excalibur" resource pack for RP Renames menu made by @GrandPappyJay. U can take a look of how exactly textures should be storen. U also cen even use this example as prepared skelet of ur rp and u just change its name, "pack.mcmeta" and, ofc, texture files.
[Maffhew's Excalibur.zip](https://github.com/HiWord9/RPRenames-fabric/files/11327099/Maffhew.s.Excalibur.zip)


# There i will tell u how to make ur own resource pack for RP Renames menu and button. It is very simple, but requiring knowing some special moments.
# Guide's plan:
1. Get prepared (make dirs)
2. To draw textures
    * Specials with "rename_button.png"
    * Specials with "rename_menu.png"
3. Start renaming ur tools with better menu's look!
# 1. Let's make the skelet of ur rp
![Снимок экрана 2023-04-15 004236](https://user-images.githubusercontent.com/46609661/232169369-6e9ca2dd-4846-4950-9874-b3c63c02fe46.png)

* The rp's tree should looks like this: it has default "pack.png" and "pack.mcmeta" files, "assets" folder an no "minecraft" folder in it. 
* Insteed of using "minecraft" folder we are using "rprenames" because we are creating rp for mod with mod-is "rprenames". U can add assets/minecraft if u want the rp influance on default minecraft textures too.
* In folder assets/rprenames/textures/gui there are two pngs: "rename_button.png" and "rename_menu.png"
# 2. What is "rename_button.png" and "rename_menu.png"?
"rename_button.png" is a png for texture of button that appears in anvil menu. "rename_menu.png" is a texture that contains assets for mod's menu, it has background field, buttons and arrows for page turn.

![g1](https://user-images.githubusercontent.com/46609661/232173637-75bbdffa-ba65-4253-8c82-1f11d8ac25a2.png)

rename_button 20x100

![g2 2](https://user-images.githubusercontent.com/46609661/234130215-1ed0e068-ce0d-4fa5-9bc3-f2afc68fe510.png)

rename_menu 256x206

* CITs avaible texture appears if there are renames for current item, No CITs avaible appears when the are no renames.
* Hovered variants are shows when the cursor is in this button's area.
* Opened variants are shows if the menu is open.

# 3. Finish
If all steps were followed correctly the rp should work in game!
Put the folder of ur rp of ur pr's zip file in .minecraft/resourcepacks or drag it into the game's window on pack selection screen.
