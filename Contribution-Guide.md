# How to Extract Wads for Lexicon (like a boss)
_**Guide Prepared by cubebert, additions made by mifu**_


# About
This is a casual, yet thorough guide to using the Lexicon Wad Extractor and how to implement mapsets
in Lexicon. The Wad Extractor was created by Tribeam with some refinements done by me, and it is a
powerful tool that allows megawads and many of their resources to be extracted in a neat and orderly
fashion. Although it isn’t perfect and there are still a small amount of bugs in it, it can be a great tool
for Lexicon development and it’s easy to use. There are several steps that need to be done to convert a
mapset for use in Lexicon, but the method I use for extracting wads seems to be working out for the
best, so we’ll be following them in this guide. You don’t have to follow this guide to a T or read
through all of it, but this will allow you to learn more about the program and how to use it, as well as
how to put mapsets in Lexicon.

**NOTE:** _This guide was written under the assumption that the reader does this on a desktop computer_
_running Windows. If you’re following this guide on a Linux or Mac computer, I can’t guarantee that_
_the program will work since it was designed primarily for Windows. Perhaps in the future, the program_
_can be rewritten to support those operating systems…_

# Code Repos you need
You will need to clone the following repos in order to go through the steps.

[The Lexicon Core Repo](https://github.com/Mythotic-Tinker-Station/lexicon)

[Lexicon Base Map Pack](https://github.com/Mythotic-Tinker-Station/lexicon-base)

[Lexicon Slaughter Mapset Expansion Pack](https://github.com/Mythotic-Tinker-Station/lexicon-slaughter)

[Lexicon Single Map Expansion Pack](https://github.com/Mythotic-Tinker-Station/lexicon-singlemaps)

[LexWadExtract - The Extractor itself!](https://github.com/Mythotic-Tinker-Station/LexWadExtract)


Depending on the type of map you would like to add, will determine what "Map Pack" you need to clone. It is also important to ensure that your copy of the repos are up to date before getting started.

# The Steps

## Step 1: Setting up a desktop environment
If you’re more familiar with a command line or already have a dedicated folder for the Wad Extractor,
you can go ahead and skip the first part of the step. Otherwise, you may want to follow my method of
organizing and setting up the tool. You’ll want to start by getting the extractor, which can generally be
found on the Mythotic Tinker-Station’s GitHub page. After getting the tool, you’ll want to create a
folder on an area that you can easily access; in my case, it’s the work folder I put on the root of my
desktop. Name your folder “LexWadExtract”, and then extract the zipped file containing the tool into
it; if the zipped file extracts into another folder, you’ll want to go ahead and move the contents in it into
the folder you created.

Now, there is one thing you will need to do in order to make the extractor work, and that’s to copy
DOOM2.wad into the Wad Extractor folder. The extractor will need the iwad in order to get the
essential resources ready; I’d strongly recommend the 1.9 version of the iwad rather than the BFG
Edition or the Unity versions. Optionally, you can create another folder with the Wad Extractor folder
for the extracted mapsets and give it a name like “output” to represent the mapsets. If you did
everything correctly, you should have something similar to this.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/1f6aaec6-93d7-4791-a25b-5c0f8f1b560e)

## Step 2: Getting a mapset ready
For this guide, we’ll be using the popular mapset Alien Vendetta as an example of how to extract a wad
in this guide. It’s a good mapset to demonstrate the wad extractor as AV contains custom textures, flats,
and sounds. First, you will need to get the wad if you haven’t already; we’ll be using the 2002 release
that can be found on idgames: https://www.doomworld.com/idgames/?id=11790. Once you find
av.wad, you will need to put the wad into the same folder as the wad extractor; you don’t need to worry
about putting the other files into the folder. The folder should now look like the screenshot below.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/85f359a2-e7df-45e0-a8b9-e21e2b40db4d)

**NOTE:** _The Lexicon Wad Extractor hasn’t been tested with pk3 files as of the writing of this guide._
_Assuming that it doesn’t work out of the box, the pk3 file will have to be manually converted into a_
_wad file, which could be difficult for some users depending on how much the pk3 file contains. If_
_assistance is needed, you could ask Tribeam and me for assistance over at the Mythotic Tinker-_
_Station’s Discord server._

This may cover the majority of the wads that you can find, but some mapsets may require several wads
to be merged together. For example, Hell Revealed 1 has its music in a different wad from the main
one containing everything else in the mapset. In that event, SLADE can be used to combine the assets
of the wads into a singular wad for the extractor to read. If you have an output folder like I do, I would
recommend putting the wads you have into the root of that folder, so that you’ll have a location for
your wads that’s easy to find.

## Step 3: Using the extractor
This is an important step to go over, so if you find yourself having difficulties with using the tool, make
sure that you read this part. Before you run the extractor, you should check if your mapset contains
custom assets that aren’t textures, flats, or graphic lumps, as well as seeing if the mapset uses Dehacked
to modify any actors. In Alien Vendetta’s case, there are three custom sounds for the Icon of Sin and
the Commander Keen enemy. Both of these are used in MAP30 of that mapset, where the Commander
Keens are used for hellish ambiance near the start of the level and the IOS is given a more ominous
sound before launching the spawn cubes.

**NOTE:** _Not all wads use the custom assets contained within them, as they could be unused for various_
_reasons. You will need to make sure that the assets in question aren’t used as they could be placed in_
_the mapset sparingly. If you find that whatever is on the wad isn’t used, then you can safely ignore it in_
_this step._

The reason we’re checking for custom sounds, sprites, and other actors is because the extractor has the
ability to replace any given actor in all of the maps within the wad, allowing for custom actors to be
kept for the mapset once it gets implemented in Lexicon. It generally goes on a case-by-case basis, but
for the purposes of Lexicon, we’ll be replacing most monsters that use Dehacked, Commander Keen or
Icon of Sin enemies that have different sprites or sounds, decoration actors with custom sprites, or other
actors that are used for special purposes in the wad. For AV, we’ll be replacing the Commander Keen
because of its unique sounds, and since the IOS’s custom sounds is just the one from Doom 2 but
pitched down, we can ignore that one for the purposes of this guide.
To replace the actors in a wad, you must open actorlist.txt within the wad extractor folder. The text file
should have some comments explaining the directions on how to use it for the extractor, but as a quick
guide, you will need to write one thing id that should be replaced with another thing id. For our wad,
we’ll do the following:

`// Every line must have a thing id at the beginning of the line followed by a space, then another thing id
to replace the first one.
// For example, "3004 64" replaces every zombieman in the map with an Arch-vile. Look at
https://zdoom.org/wiki/Standard_editor_numbers as a reference to what numbers belong to each actor.
// This list should be used if a mapset has custom actors, with each of them being replaced by Lexicon's
own spawners (128-236).
72 128`

This causes all of the actors in the wad with an id of 72 to have a changed id of 128. In other words,
this will replace every Commander Keen in Alien Vendetta to an actor with an id of 128, which is one
of Lexicon’s actor spawners. The details behind how the spawners work isn’t important, but the code
for them can be read in the repository if desired. Once you save the text file, you are finally ready to
use the extractor, which can be launched from run.bat. When you start the program, you should have a
window that looks like this:

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/bb1dc8f5-aefe-4a5e-96c7-b82a6e1273cf)

The program’s first prompt is for the mapset acronym, which will be important to choose since only 4
characters can be entered for the acronym. As it explains in the window, any input less than 4
characters will cause an error, and anything more than that will be cut off. There are different ways of
abbreviating Alien Vendetta with 4 characters, but I find that “ALVD” fits it perfectly. After you enter
the acronym, you’ll get a second prompt for the sprite acronym.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/8c1092ea-e189-4d2d-86ac-bcbc5b660bb6)

This time, the acronym uses 2 characters, so it’ll be even more limited. Because Alien Vendetta doesn’t
have custom sprites, you won’t need to worry about picking a good abbreviation, but because of how
the program works, you still need to input something that has 2 characters. Next, you will get a third
prompt asking if you want to enable actor replacement.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/8e588bac-fdf1-4ad5-8788-07dafb9691a6)

In any mapset that doesn’t use custom assets for the actors, this can be disabled by inputting N or any
other setting, but since we’ve already determined that Alien Vendetta should have actor replacement
enabled, we’ll input Y. Before you confirm your decision, make sure that actorlist.txt lists the correct
ids and that the right mapset is being done for actor replacement.

The fourth prompt from the program asks for the wad filename, which will include both the name and
the file extension. In our case, we’ll input “av.wad” so that the extractor can find it. The fifth and last
prompt is for determining the verbosity of the output logs for the extractor. I would recommend
inputting 2 or 3, depending on how large the mapset you want to extract is. If any errors are found
within the extractor or if there is something wrong with how the mapset was processed, the logs can be
sent to the Lexicon crew, and they can find out what the problem is.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/79658251-f80c-49ea-b2e1-f61c3e64fcc4)

The program should then begin extracting the mapsets. It will create another window, but don’t panic,
it’s perfectly safe and normal. After it’s complete, the windows should disappear and the wad extractor
folder should now have two new folders, one called “pk3” and another called “logs”.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/b2ac5fcf-64ce-489e-844a-7bddcb9850ac)

## Step 4: Putting the mapset in Lexicon
The pk3 folder that was created contains everything that the program extracted. The folder should
contain multiple folders and a few text files, and the files within those folders should have the mapset
abbreviation in their filename.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/7336d968-da13-437a-a840-fd3aa2af6e48)

What I would do after this is copy the pk3 folder to the output folder, then rename the pk3 folder to the
mapset acronym that you’ve inputted. This allows me to quickly find the extracted mapset without
having to use the program again unless there’s something that went wrong during the extraction
process. The next step is to move the extracted assets over to the Lexicon map pack. The Lexicon base
mapset is the perfect fit for Alien Vendetta, so we’ll need to open the lexicon-base pk3 folder. The pk3
folder may look different because the screenshot was taken during the writing of this guide, but it
should look similar to this:

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/a61a7488-4cad-4c41-b175-01d04132b67b)

The folders in the mapset you’ve extracted will need to be copied over to the folders in lexicon-base,
and the text files will have to be merged manually if there’s something within them. For Alien
Vendetta, animdefs.txt and sndinfo.txt will need to be merged, but not all mapsets may use them. For
example, this is what animdefs.txt should look like when it’s merged with the extracted file:

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/d81023ac-9c93-4305-865a-aa63eee607a8)

After copying the folders and merging the files, there are other files that will need to be copied over
from the wad; this includes the graphics lumps for the intermission screen and level names and any
music files. This may take a bit of time, so I would refer to any mapsets within lexicon-base as a guide
on how to sort and organize the assets not extracted by the program. For this part of the step, SLADE
will be your best friend again, although if there aren’t any custom graphic lumps or music, this can be
skipped.

_“D_<acronym>XX” → Music lump (XX is the map number of the wad)_

_“<acronym>INT” → Intermission screen_

_“<acronymVXX>” → Level name lump (XX correlates to the level name lump number in the wad)_

## Step 5: Testing the mapset
After doing all that work, we’re ready to test the mapset and see how it handles in-game, but we’ll need
to compile the Lexicon map pack first using Compile.bat. Lexicon-base has the compiler next to the
pk3 folder, so run that first and wait for it to finish doing its job. Afterwards, you can run it using your
chosen method of running Doom mods on Zandronum or GZDoom, but make sure that you load the
main Lexicon file first. If you’re like me and prefer using a frontend such as ZDL, you’ll want to put
the files in this load order:

* Lexicon.pk3
* Lexicon-Base.pk3

When you boot up the game, you should warp to the mapset that you’ve added. This can be done by
going to the console and typing “map <acronym>01”, which will put you in the first map of the
mapset. Depending on how thorough you want to be or how much time you have, you could play
through the entire mapset and look for any oddities not present in the wad, but for this guide, we’ll
warp to the last level to check our custom actors. I didn’t cover this in our guide, but the custom actor
can easily be created and defined in the map pack we’ve compiled, so you can look at the decorate
folder for examples on how custom actors should be written.

When you go to the last level of Alien Vendetta, you’ll want to pay attention to an area near your
starting location, where the screenshot below is. This should be where the custom actor is located, and
if you hear a low-pitched groan, that’s a sign that the actor successfully spawned where it should. From
there, you can either play the rest of the map to check for any extractor-related errors, or quit the game
and do whatever it is you need to do like create a pull request for the mapset to be included in the map
pack’s GitHub repository.

![image](https://github.com/Mythotic-Tinker-Station/lexicon/assets/9428278/000d83c0-e692-4dfe-802d-ca117a7ae157)



