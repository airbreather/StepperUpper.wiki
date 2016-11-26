StepperUpper is an application that automatically sets up Skyrim modpacks.

## Requirements
1. All the base requirements for the pack you want to install.
1. .NET Framework 4.6+
  1. If you have Windows 10, you already have this.
  1. Otherwise, get the latest version from: https://www.microsoft.com/en-us/download/details.aspx?id=53344
1. Skyrim + all DLCs, including High-Resolution Texture Pack
1. 7-zip, or some other archive manager capable of handling *.7z files
  1. Used to extract the release archive only.  StepperUpper bundles its own version of 7-zip for its own purposes.
1. For STEP Extended or similar packs, 32-bin Java must be installed.

## "Simple" Usage
*Instructions are current as of version 0.9.32.0*

1. Extract the release archive somewhere.
1. Download the pack *.xml file(s) you want to install.
  1. *For a STEP Core 2.2.9.2 installation, this is the STEP Core and the STEP Core (Finalize) files.*
  1. *For a STEP Extended 2.2.9.2 installation, this is the STEP Core, the STEP Extended, and the STEP Extended (Finalize) files.*
1. Run StepperUpper.exe
1. Add the pack *.xml files to the list in order that they will be installed in.
1. Select the folder that contains all the files you've downloaded, or that you will download, for the pack.
  1. If you've already gotten started with a manual install, this will be likely be something like a "downloads" folder, located wherever you're running Mod Organizer from.
1. Select the folder where the pack will be set up.
  1. Make sure that:
    1. It's empty.  Check after a failed run; you may have to delete a "missing.html" file.
    1. The user who will be running StepperUpper has full access.
    1. It's not nested too deeply in the filesystem.  The author uses "C:\Games\STEPDump".
1. Leave the last two folders blank.
  1. If you get errors from StepperUpper saying that it can't auto-detect either or both of these, reinstall Skyrim and/or 32-bit Java.
1. Click OK.
1. After clicking OK, leave your computer alone, except to do whatever you might need to do to prevent your computer from going to sleep, locking itself, or doing something else on your behalf.
  1. You can get away with doing other stuff while **some** of the tasks are running, but as soon as it gets to the "Finalize" steps, you really need to leave it alone while it does its thing.
  1. If something goes wrong during this, you may have to close AutoHotkey by right-clicking the icon in your notification area that looks like a white "H" on a green background and choosing "Exit".
1. Once StepperUpper reports that all tasks completed successfully and tells you how long it took, you're done.  The STEP Core pack file creates a "RunSkyrim.bat" file in the output folder that you can use to just get right into the game.