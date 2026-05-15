# How to Extract Wads for Lexicon #
_**Guide written by cubebert, additions made by mifu**_

# About
This is a detailed guide to using the Lexicon Wad Extractor and how to implement mapsets in Lexicon. The extractor was created by Tribeam with some refinements done by cubebert, and is a very handy tool that allows megawads and many of their resources to be extracted in a neat and orderly fashion. The extractor can handle mapsets that use custom textures, flats, sprites, and other assets; you can even replace actors in the mapset as needed to make it compatible with Lexicon. Extracting wads will take some time and patience, but the general rule is that the more complex the mapset is, the more effort will be needed to convert it for Lexicon. Following this guide will allow you to learn more about the program and how to use it.

**NOTE:** This guide was written for Windows users, but the Lexicon team has provided a Linux and Mac version of the extractor. The steps listed to use the extractor may be slightly different for non-Windows users, most of the information in this guide should still be applicable.

# Tools needed
First, you will need to clone the following repos in order to go through the steps. Note that before you get started, you should always make sure that the cloned repos are up to date.

[Lexicon](https://github.com/Mythotic-Tinker-Station/lexicon)

[LexWadExtract](https://github.com/Mythotic-Tinker-Station/LexWadExtract)

You may also want to download SLADE3 and a text editor such as Notepad++ in case a mapset needs special attention to make it work with the extractor. DOOM2.wad is also needed, and it's recommended to use v1.9 instead of the later versions used in the Nerve Software or Nightdive re-releases.

[SLADE3](https://slade.mancubus.net/index.php?page=downloads)

[Notepad++](https://notepad-plus-plus.org/download/)

# The Steps

## Step 1: Setting up a desktop environment
If you’re more familiar with a command line or already have a dedicated folder for the extractor, you can go ahead and skip the first part of the step. Otherwise, you can start by downloading the extractor and putting it in a folder you can easily access. Make sure that the folder is not the same one that you cloned it from. It's also recommended to create a new folder for putting your wads after extracting them, but it's not essential.

You'll need to put DOOM2.wad and the mapsets you want to extract in the same folder you put the extractor in, but it's very important that you have explicit permission to add your mapsets to Lexicon. Generally, wads have readme files that say whether the user can use the wad's maps. If the wad wasn't licensed for re-use, then it shouldn't be used by the extractor. In this guide, the mapset Alien Vendetta will be used as an example wad; the download link for the wad will be linked below.

[Alien Vendetta](https://www.doomworld.com/idgames/?id=11790)

Once you get everything ready, you should have something like the example screenshot here.

<img width="1182" height="605" alt="2026-05-15_071305" src="https://github.com/user-attachments/assets/42836510-8e10-4e06-894c-bcb02797810a" />

**NOTE:** As of the writing of this guide, the extractor doesn't work with PK3 files. PK3s will need to be manually converted into a wad file, which may difficult depending on how much the pk3 file contains. Some wads may also need modifications in order to fix problems after extraction, which can be done with SLADE3; make sure to back up your wads before modifying them.

## Step 2: Using the extractor
Before you use the extractor, you should use SLADE3 to check if your mapset contains custom assets that aren’t textures, flats, music, or graphic lumps, as well as any Dehacked files that modify actors. For Alien Vendetta, there are custom sounds used for the Icon of Sin and the Commander Keen enemy. Both of these are used in MAP30 of that mapset, where the Commander Keens are used for hellish ambiance near the start of the level and the IOS is given a more ominous sound before launching the spawn cubes.

**NOTE:** Not all wads use the custom assets contained in them, as they could be unused for various reasons. You'll need to make sure that the assets are used in the mapset; anything that is unused can be ignored.

As mentioned before, the extractor can replace any specified actor in the wad's maps. For AV, the Commander Keen actor and the Icon of Sin's BossBrain actor will be replaced with DECORATE conversions, which will allow the unique sounds to play in Lexicon. To replace the actors in a wad, open actorlist.txt within the wad extractor folder; the text file should have comments explaining it works. For this guide, you'll need to make your text file look like this:

`// Every line must have a thing id at the beginning of the line followed by a space, then another thing id to replace the first one.`<br/>
`// For example, "3004 64" replaces every zombieman in the map with an Arch-vile. Look at https://zdoom.org/wiki/Standard_editor_numbers as a reference to what numbers belong to each actor.`<br/>
`// This list should be used if a mapset has custom actors, with each of them being replaced by Lexicon's own spawners (128-227).`<br/>
`72 128`<br/>
`89 129`

This will replace every actor in the wad with thing id 72 to a different actor with thing id 128, and every actor with thing id 89 to a new actor with thing id 129. Both of the changed actors belong to Lexicon's actor spawners, which handles custom actors for each mapset in Lexicon. When you have every actor that you want replaced, you can save the text file and move on to finally using the extractor, which can be run from Run.bat, Run.sh, or Run-Mac.sh depending on your platform of choice. When you start the program, you should have a window that looks like this:

<img width="979" height="512" alt="2026-05-15_073530" src="https://github.com/user-attachments/assets/a062f2a1-03fa-44b9-a128-596c699a2509" />

The extractor's first prompt is for the mapset acronym, which is important to choose since only 4 characters can be entered. Alien Vendetta's acronym will be ALVD and should be entered as such into the prompt. Next, you'll get a second prompt asking for a sprite acronym.

<img width="979" height="512" alt="2026-05-15_073809" src="https://github.com/user-attachments/assets/a43a006e-3149-4fc9-8163-593490827897" />

The sprite acronym uses 2 characters, but for the purposes of this guide, we'll use LX. Afterwards, a third prompt will ask you if you want to enable actor replacement.

<img width="979" height="512" alt="2026-05-15_074014" src="https://github.com/user-attachments/assets/3dfe5028-4474-45d3-bdb8-44b70d41829f" />

Any mapsets that don't have custom actors can have this feature disabled by typing N, but Alien Vendetta requires it, so type Y into the prompt. The fourth and fifth prompts will ask you for the mapset and iwad's filename respectively, including both the name and the file extension. For this guide, you'll want to type AV.WAD and doom2.wad for each of the two prompts. Finally, you'll get the last prompt asking you for the logging verbosity for the extractor. It's recommended to set it to at least 1 in case there are issues with extraction or you encounter any issues in the mapset. If you did everything correctly, you will have this for your extractor:

<img width="979" height="512" alt="2026-05-15_074557" src="https://github.com/user-attachments/assets/bfd4688b-6395-483e-bb95-1dd262dbeca9" />

**NOTE:** The extractor logs will be put in the logs file, which will be created after your first mapset is extracted. The logs will have everything outputted by the extractor, and should be used for debugging and troubleshooting.

The extractor will begin the process, and once everything is complete, a pk3 folder will be created, which contains everything extracted in the mapset. If you created a folder for extracted wads, you can rename the pk3 folder to the mapset's acronym and put it in that folder.

Merging the pk3 folder into Lexicon and defining the mapset goes beyond the guide's scope, but you can look at the base pack for reference on how the mapset is structured and added for selection within Lexicon. This includes the DECORATE and mapinfo lumps and other files not covered by this guide. If you want to contribute to Lexicon and want additional information on how to add mapsets, contact the Mythotic Tinker-Station through their [discord server](https://discord.gg/mwFZvHe).

# Actor Replacement Guidelines
In order to figure out what actors to replace, you'll need to know what ids belong to which actor. The link below lists the editor numbers for actors in the ZDoom family of source ports.

[Actor ids](https://zdoom.org/wiki/Standard_editor_numbers)

## What Actors to Replace

### Monsters

* DeadLostSoul (23)
* CommanderKeen (72)
* WolfensteinSS (84)
* BossBrain (88)
* StealthBaron (9052)

### Weapons

* Chainsaw (2005)
* BFG9000 (2006)

### Items

* Medikit (2011)
* Allmap (2026)

### Powerups

* InvulnerabilitySphere (2022)
* Berserk (2023)

## Connected Actors
Some actors re-use assets and sounds, which may need to be accounted for depending on the mapset. These lists should provide a helpful guide on what actors need to be replaced and modified if any one of them have changes either through sounds or Dehacked. Some actors, like the pistol or stealth monsters, might not need to be replaced depending on the mapset's format or structure. Not all cases are listed, but extensive testing should help out in finding what actors are connected.

* Shotgun (2001)
* Shotgun Guy (9)
* Stealth Shotgun Guy (9060)
* Chaingun Guy (65)
* Stealth Chaingun Guy (9054)
* Wolfenstein SS (84)
* Spider Mastermind (7)
* Shotgun Marine (9104)

* Pistol (5010)
* Chaingun (2002)
* Zombieman (3004)
* Stealth Zombieman (9061)
* Pistol Marine (9105)
* Chaingun Marine (9107)