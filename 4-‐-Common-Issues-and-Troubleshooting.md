# This Page is still a WIP

# How to Read This Page
* This is a common problem
  * This is one possible solution to your problem. If this top solution doesn't work for you...
  * This is a secondary solution to your problem

# Monumenta Resource Pack Issues
* I can't see any custom textures
  * Install [OptiFine](https://optifine.net/downloads)
  * If you are using a Fabric installation, install Entity Model Features 1.0.2, Entity Texture Features 4.5.1, Enhanced Block Entities 0.9+, and CIT Resewn 1.1.3 (all for 1.19.4 or above)

* I'm using a Fabric installation and NPC/Iron Golems have missing textures and weird model issues
  * Enable "Use OptiFine folder" in your Custom Entity Models configuration
  * Install Entity Model Features 1.0.2

* Items in item frames don't have a custom texture
  * If you are using MoreCulling, disable "Custom item frame renderer" in the configuration

* Sometimes blocks show up as custom trident textures
  * If you are using ModernFix, disable "Dynamic Resources" in the configuration

* NPCs that previously were textured/had custom models are now villagers
  * Downgrade Entity Texture Features to 4.5.1. Due to a quirk of OptiFine's pattern matching for names, some NPCs with colored names won't match the resource pack's expected pattern. This will hopefully be fixed in a future resource pack release.

* Custom trident textures don't work when held
 * Download and install [Njol's Unofficial Monumenta Mod](https://modrinth.com/mod/unofficial-monumenta-mod)

* Custom trident textures don't work when the trident is thrown
  * Use [Vlado's Gross Hacks](https://github.com/Vladomeme/gross-hacks/releases/). Be warned that this may impact your computer's performance.

* Custom textures with animations cause frame drops or the resource pack in general causes frame
  * Disable the Continuity mod
  * If you are using Model Gap Fix, set Quad_expansion to 0 in the configuration

# Monumenta Music Pack Issues
* The custom music doesn't seem to play
  * You may need to switch towns the first time you load it for a track to play.
  * If that doesn't work, make sure your "Music" slider in Volume settings is turned up.