*Instructions are current as of version 0.9.4.0*

**It is highly recommended**, after this process is completed, to edit the values in the `MEMORY` section of `enblocal.ini` according to what [this page](http://wiki.step-project.com/ENBoost#Configure_enblocal.ini) says.  If you do not do this, then you will probably **not** be getting the most out of your hardware.

There are other things [over here](https://github.com/airbreather/StepperUpper/wiki/Pre-&-Post-Process-Tweaks) you might want to check as well, if you're not strapped for time.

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
1. Set your screen resolution and preferred full-screen mode as appropriate.
1. Click OK.
    1. StepperUpper will start verifying files in your download folder and Skyrim Data folder.
    1. If any files fail to verify and cannot be downloaded automatically, a file called `missing.html` will be created in your selected output folder and opened directly showing which files were not found and giving links to download each one.
    1. If that did happen, you will probably want to delete `missing.html` after downloading, before you try running it again.
1. After clicking OK and all files are verified, leave your computer alone, except to do whatever you might need to do to prevent your computer from going to sleep, locking itself, or doing something else on your behalf.
    1. You can get away with doing other stuff while **some** of the tasks are running, but as soon as it gets to the "Finalize" steps, you really need to leave it alone while it does its thing.
    1. If something goes wrong during this, you may have to close AutoHotkey by right-clicking the icon in your notification area that looks like a white "H" on a green background and choosing "Exit".

Once StepperUpper reports that all tasks completed successfully and tells you how long it took, you're done.  The STEP Core pack file creates a "RunSkyrim.bat" file in the output folder that you can use to just get right into the game.