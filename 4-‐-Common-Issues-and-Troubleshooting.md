# This page is still a WIP, feel free to suggest edits/additions

# How to Read This Page
* This is a common problem
  * This is one possible solution to your problem. If this top solution doesn't work for you...
  * This is a secondary solution to your problem

# Fabric Installation Issues
* My game refuses to load because of a missing or mismatched Java version
  * Refer to my guide on how to install Java [here](https://github.com/Spy21DD/spys-monumenta-modpacks/wiki/1-%E2%80%90-Setting-up-a-Third-Party-Launcher#instructions)
* One of my mods is preventing my game from loading
  * This could be caused by a variety of issues. The most common problem is that you're missing a dependency. Read any crash/loader reports carefully and look for names of mods. You may need to perform updates, or try disabling/removing offending mods.
* Minecraft loads and starts up, but none of my mods from a modpack seem to work
  * You may have only downloaded the `.mrpack` file. This file only specifies links to mods on Modrinth that certain launchers use when setting up modpacks. Follow the directions listed [here](https://github.com/Spy21DD/spys-monumenta-modpacks/wiki/1-%E2%80%90-Setting-up-a-Third-Party-Launcher#instructions) to set up a third-party launcher.

# Monumenta Resource Pack Issues
Adapted from the famous [#rp-discussion pinned post](https://discord.com/channels/313066655494438922/481866127471804427/1105461367848325160)
* I can't see any custom textures
  * Install [OptiFine](https://optifine.net/downloads)
  * If you're using OptiFine, make sure to enable custom textures: Options -> Video Settings -> Quality -> Custom Items and Custom Models
  * If you are using a Fabric installation, install Entity Model Features 2.0.2, Entity Texture Features 6.0.1, Enhanced Block Entities 0.9+, and CIT Resewn 1.1.3 (all for 1.19.4 or above). Do not use both OptiFabric and these mods at the same time.
  * Badlion, Lunar, Feather, and other clients have known issues with the resource pack and Monumenta in general. You may need to switch off in case you run into performance issues.
  * If you are using Lunar, make sure to set your mod loader to the appropriate setting (OptiFine or Fabric). You may need to make adjustments if you are running other mods

* Custom textures with animations cause frame drops or the resource pack in general causes frame drops
  * In `/.minecraft/config/citresewn.json`, change `"cache_ms": 50` to `"cache_ms": 5000` (This is the default if you use either one of my modpacks)
  * Install NickNackGus's custom build of CIT Resewn available [here](https://discord.com/channels/313066655494438922/320923526133579776/1107360701028237394) (This is included by default if you use either one of my modpacks)
  * Switch from OptiFine/OptiFabric to a Fabric installation with Entity Model Features 2.0.2, Entity Texture Features 6.0.1, Enhanced Block Entities 0.9+, and CIT Resewn 1.1.3 (all for 1.19.4 or above).
  * Disable the Continuity mod
  * If you are using Model Gap Fix, set Quad_expansion to 0 in the config

* Custom GUIs seem to have broken
  * Update to Monumenta Resource Pack 5.0.1+

* I'm using a Fabric installation and NPC/Iron Golems have missing textures and/or weird model issues
  * Update Entity Model Features to 2.0.2+
  * Enable "Use OptiFine folder" in your Custom Entity Models config
  
* Items in item frames don't have a custom texture
  * If you are using MoreCulling, disable "Custom item frame renderer" in the config

* Sometimes blocks show up as custom trident textures
  * If you are using ModernFix, disable "mixin.perf.dynamic_resources" in the config

* NPCs that previously were textured/had custom models are now villagers
  * Update your Monumenta Resource Pack to 5.0.1+
  * If you are purposefully running an older Monumenta Resource Pack, downgrade Entity Texture Features to 4.5.1. Due to a quirk of OptiFine's pattern matching for text, some NPCs with colored names won't match the resource pack's expected pattern.

* Custom trident textures don't work when held
  * Download and install [Njol's Unofficial Monumenta Mod](https://modrinth.com/mod/unofficial-monumenta-mod)

* Custom trident textures don't work when the trident is thrown
  * Use [Vlado's Gross Hacks](https://github.com/Vladomeme/gross-hacks/releases/). Be warned that this will impact your computer's performance when many tridents are present in an area.

# Monumenta Music Pack Issues
* The custom music doesn't seem to play
  * You may need to switch towns the first time you load it for a track to play.
  * If that doesn't work, make sure your "Music" slider in Volume settings is turned up.