*Instructions are current as of version 0.9.3.2*

There are a few things you can, and really should, customize yourself.  The defaults should be sufficient to get a "working" installation, but beyond the curtain, there's a bit more out there than just straight "plug-and-play".

If you look at the pack *.xml files, it should become apparent that for the most part, there's a __lot__ of opportunity to customize the process yourself.  This is going to just be a list of customizations that the author thinks are __particularly__ important and worth calling out.

The author recommends putting customizations into separate pack *.xml files that you run alongside the originals, rather than editing the originals yourself, wherever possible.  This will let you update the originals by just replacing the files without losing your customizations.

## Additional INI Tweaks

StepperUpper's installation of STEP Core uses Bethesda's `Skyrim_default.ini` file as a baseline for `skyrim.ini` and Bethesda's `VeryHigh.ini` file as a baseline for `skyrimprefs.ini`, then tweaks both of them according to the STEP recommendations.  It also sets the MEMORY section in `enblocal.ini` to some "sample" / "safe" values, which for most users will be too "safe".

If you have additional tweaks you want to do, the author recommends creating a pack *.xml file modeled off of "[My STEP Core Tweaks](https://github.com/airbreather/StepperUpper/blob/da4eda7c751a6f7680d2cccdb20e911c5285a5d2/ModpackFiles/My_STEP_Core_Tweaks.xml)" and running that immediately after the STEP Core pack file.  It has a section for each of the *.ini files that you may want to customize.

*Note: the author does not recommend using the values from that file exactly as-written, especially the memory values and everything after the Reddit link, unless you understand what they do.  This should only be used as a template to fill in your own tweaks.*

Pay **particular** attention to the `MEMORY` tweaks in `enblocal.ini`.  Very likely, you will want to put different numbers there.  See [this page](http://wiki.step-project.com/ENBoost#Configure_enblocal.ini) for how to figure out the right numbers to put there.

## Manual Tweaks: Tools
Most of the time when you change to your loadout, there's a stack of tools you need to run through.  The author is admittedly unsure about when it's OK to skip running which tools, so it's just become a bit of a ritual for him to just run through the whole stack of things every time.  StepperUpper sets it up so this is all possible.

Even though StepperUpper doesn't directly use LOOT, xEdit, or Wrye Bash for any of its own purposes (the load order is hardcoded, cleaning is done using a completely different custom process, and the bashed patches are pre-generated and embedded), all of these tools will show up in your Mod Organizer executables list fully configured and ready to run.  The other tools also show up as you'd expect.

At the time of writing and as far as I know, the only major thing you lose by running through StepperUpper that wouldn't be a problem with a manual install is that StepperUpper [does not create Mod Organizer metadata files](https://github.com/airbreather/StepperUpper/issues/11).  You don't lose anything earth-shattering (probably the most useful feature you lose this way is notifications on version updates), but it's still a potential inconvenience.

Special notes about how StepperUpper sets up the tools:

1. Generally, all of the "first-timer" messages will pop up the first time you load them.
1. Generally, "absolute" / "full" paths are used in the config files, so do not move your output folder after setting it up.
1. Mod Organizer is set up with separate profiles for STEP Core and STEP Extended, each of which has its own profile-specific save folder that's separate from anything else you've run before.
  1. This makes it so you won't accidentally corrupt your vanilla or other pre-existing save files.
  1. It also means you will delete your save files if you delete your output directory (perhaps to reset your environment from scratch), so be careful to copy these out before resetting.
1. LOOT uses a custom data directory with the STEP-mandated meta rules pre-loaded into it, and **only** those meta rules.  Any other custom user-specific meta rules will intentionally not be used by LOOT unless you specifically change them yourself.
1. Wrye Bash gets run through a special batch file that copies a special `bash.ini` file from the current Mod Organizer profile's virtual data directory before running Wrye Bash itself, to ensure that all of the bashed patch settings, etc., are isolated to the individual Mod Organizer profile instead of the default machine-wide folder.

StepperUpper takes care to at least try to isolate profiles from one another as much as possible so that you can have both a complete STEP Core **and** a complete STEP Extended setup that you can use to base further changes on.

## Extra Mods
The STEP idea is to get the base STEP system installed and working first before you go "off the rails" and start adding things on.  StepperUpper makes that first part easy, but then you're still pretty much on your own for things after that... well, kinda.

If you're so inclined, you could make your own add-on pack *.xml file and run that after running through a set of original ones.  Heck, there's no law that even says you need to start with any of the original ones in the first place.  It's [a bit of a nightmare to set these things up](https://github.com/airbreather/StepperUpper/issues/10), so unless you find yourself running through this stuff a lot (like the author), you're probably better off just jotting down a list of manual steps and running through them.

If you **really** want an example for how to do this, see the author's personal tweaks that get run after STEP Extended:
* [My STEP Extended Tweaks](https://github.com/airbreather/StepperUpper/blob/da4eda7c751a6f7680d2cccdb20e911c5285a5d2/ModpackFiles/My_STEP_Extended_Tweaks.xml)
* [My STEP Extended Tweaks (Finalize)](https://github.com/airbreather/StepperUpper/blob/da4eda7c751a6f7680d2cccdb20e911c5285a5d2/ModpackFiles/My_STEP_Extended_Tweaks_Finalize-2.2.9.2.xml)

Probably the most notable thing there is [FISS](http://www.nexusmods.com/skyrim/mods/48265) and its preset for [Timing is Everything](http://www.nexusmods.com/skyrim/mods/38151).  The preset there comes directly from [this page](http://wiki.step-project.com/Project:MCM_Recommendations#tab=Timing_is_Everything) on the STEP wiki: it's just Kryptopyr's preset, changing `DA09MinLevel` back to 12 as a few people recommended on that page.