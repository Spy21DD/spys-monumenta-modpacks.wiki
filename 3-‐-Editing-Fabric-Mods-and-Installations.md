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
Before you can modify a Modrinth app instance, you must first specify that you wish to change it in the settings, on a per-instance basis.
1. From your Library screen, right click on the instance you wish to modify and click "View Instance".
2. In the left sidebar, click on "Options".
3. In the "Modpack" section, click the "Unlock" button. The app will ask you to confirm you are really sure if you want to do this before you may begin editing your modpack.

## Updating and Downgrading a Pre-Built Modpack
1. From your Library screen, right click on the instance you wish to modify and click "View Instance".
2. If you are not there already, click on "Content" in the left sidebar.
3. Click the "Update Modpack" button on the top right. This will prompt the app to search for a later version of the modpack, which may include additional mods or updates to existing mods.

## Updating and Downgrading Specific Mods
### Specific Upgrades
1. From your Library screen, right click on the instance you wish to modify and click "View Instance".
2. If you are not there already, click on "Content" in the left sidebar.
3. In the list of mods, one of the actions you can take is "Update Project". This will update only this specific mod to the latest version available.

### Specific Downgrades
1. From your Library screen, right click on the instance you wish to modify and click "View Instance".
2. If you are not there already, click on "Content" in the left sidebar.
3. Click on the "Add content" button in the top box.
4. Search for the mod you wish to downgrade, and install the earlier version first.
5. Remove the later version of the mod by returning to the "Content" page in the instance settings and click the "Remove project" button on the mod.

## Editing your Configuration Files
1. From your Library screen, right click on the instance you wish to modify and click "Open folder".
2. In the File Explorer (on Windows), navigate to `/config/`
3. Most mod configuration files should be listed here. Some may be listed in a subfolder called "fabric".
4. Open your desired configuration file with your text editor of choice, such as [Notepad++](https://notepad-plus-plus.org/).

**Important Note:** Be careful modifying configuration files by hand. Most mods will attempt to repair and restore broken/missing configuration files upon game startup, but it is possible to cause game crashes if you change values indiscriminantly. Read the official documentation for each mod that you wish to change.

# Using YOSBR
You Options Shall Be Respected (YOSBR) allows you to force mods and the game to use the options you set. It does by loading them from a separate folder located at `/.minecraft/config/yosbr/config/` in Prism instances and at `/config/yosbr/config/` on Modrinth app instances. If you are importing options from a different Fabric instance, copy and paste your configuration files to that folder. You can also set a default `options.txt` file for Minecraft by creating an override at `/config/yosbr/options.txt`.