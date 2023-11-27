# A Note of Caution
What we are about to do here may royally screw up your game files. Make frequent backups of anything you care about. If you don't trust me (and you shouldn't!) always verify what I tell you is true by consulting information from trusted sources such as official documentation. I have already given you the links to every mod's codebase I personally use in my modpacks in Section 0. If you've read through my guide this far you are most likely not a casual user. Therefore, this section of the guide assumes you have administrator level permissions on your system and know how to find/manage files.

# Prism
## Updating and Downgrading Specific Mods
### Batch Upgrades
1. From the Prism home screen, right click on your instance and select "Edit...".
2. On the left sidebar, click "Mods".
3. On the right sidebar, click "Check for Updates" and choose Modrinth as your default source for Modrinth based modpacks or CurseForge for CurseForge based modpacks.

### Specific Upgrades
1. From the Prism home screen, right click on your instance and select "Edit...".
2. On the left sidebar, click "Mods".
3. Right click on a mod and select "Check for Updates".

### Specific Downgrades
1. From the Prism home screen, right click on your instance and select "Edit...".
2. On the left sidebar, click "Mods".
3. On the right sidebar, select "Download mods". Type in the name of your desired mod. Select the version you wish to downgrade to in the dropdown menu on the bottom right and download the mod as normal.
4. In the "Mods" menu, right click the later version of the mod you wish to downgrade and either click "Remove" to delete it or "Disable" to leave it present in your files in case you wish to use it later.

## Updating and Downgrading a Pre-Built Modpack
Unfortunately, Prism doesn't have a clean way to upgrade/downgrade from one modpack version to another. There are two ways to proceed:
* Make a new instance and move your files (such as screenshots, resource packs, configuration files) manually
* Read the changelogs and figure out which mods were updated, then update those specific mods

## Editing your Configuration Files
1. From the Prism home screen, right click on your instance and select "Folder".
2. In the File Explorer (on Windows), navigate to `/.minecraft/config/`
3. Most mod configuration files should be listed here. Some may be listed in a subfolder called "fabric".
4. Open your desired configuration file with your text editor of choice, such as [Notepad++](https://notepad-plus-plus.org/).
**Important Note:** Be careful modifying configuration files by hand. Most mods will attempt to repair and restore broken/missing configuration files upon game startup, but it is possible to cause game crashes if you change values indiscriminantly. Read the official documentation for each mod that you wish to change.

# Modrinth App
This section is a WIP
## Updating and Downgrading a Pre-Built Modpack

## Updating and Downgrading Specific Mods
### Specific Upgrades

### Specific Downgrades

## Editing your Configuration Files

# Using YOSBR
You Options Shall Be Respected (YOSBR) allows you to force mods and the game to use the options you set. It does by loading them from a separate folder located at `/.minecraft/config/yosbr/config/`. If you are importing options from a different Fabric instance, copy and paste your configuration files to that folder. You can also set a default `options.txt` file for Minecraft by creating an override at `/.minecraft/config/yosbr/options.txt`.