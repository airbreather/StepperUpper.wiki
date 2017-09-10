*Instructions are current as of version 2.0.0.0*

StepperUpper supports these arguments:

1. `-h` / `--help`: Display all the command-line arguments and exits.
1. `-p` / `--packDefinitionFiles`: The *.xml pack files to use.
    1. Specify all files in the order they should be run, separated by spaces.
1. `-d` / `--downloadFolder`: Where to look for download files.
1. `-s` / `--steamFolder`: Where Steam is.
    1. This is the folder that contains `steamapps` as a direct subfolder.
    1. This overrides an auto-detected Skyrim install folder.
1. `-o` / `--outputFolder`: Where to put the modpack files.
    1. Must be empty, unless `-x` / `--scorch` is specified.
1. `-x` / `--scorch`: A flag that says it's OK to delete files in the output folder before starting.
    1. Danger: **all** files and folders in the output folder will be deleted.
    1. This also might cause StepperUpper to hang indefinitely if it runs into problems deleting files that are already open.
    1. It's really best not to bother with this; just delete things manually before starting.  It's only there to make life easier for the developer, who's constantly running and re-running this with small tweaks.
1. `-g` / `--graphicsPreset`: The BethINI graphics preset to use (options: poor, low, medium, high, ultra) (default: ultra)
1. `--javaBinFolder`: The path to the "bin" folder in a 32-bit Java home directory.
    1. Overrides what StepperUpper would have auto-detected from the registry.
    1. Must contain a file called "javaw.exe".
    1. Must be 32-bit.  StepperUpper doesn't check this for you.
1. `--allowLongPaths`: A flag that says to skip the path length pre-validation check.
    1. Do not use unless you're sure that will StepperUpper run correctly **and** that Skyrim and Mod Organizer will be fine with it too. 
1. `--detectMaxPath`: A flag that says to output the value to use for the `LongestOutputPathLength` attribute for pack files.
    1. This impacts the performance of StepperUpper, perhaps significantly.
    1. It's only useful to turn this on when creating / updating pack *.xml files themselves.
1. `--noPauseAtEnd`: A flag that says to skip the pause at the end.
    1. Normally, StepperUpper emulates a `pause` normally seen in batch files to keep the window alive after completion so that the user can see what happened.  This is likely undesirable if StepperUpper itself is used in batch files.
1. `--screenHeight`: Vertical resolution for the game, in pixels (default: primary screen height).
1. `--screenWidth`: Horizontal resolution for the game, in pixels (default: primary screen width).
1. `--fullScreenMode`: Full-screen mode (options: windowed, fullScreen, windowedNoBorders, fullScreenNoBorders) (default: fullScreen)