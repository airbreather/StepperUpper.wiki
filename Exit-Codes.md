*Instructions are current as of version 2.0.0.0*

StepperUpper will exit with one of these codes:

* 0: the pack was set up successfully.
* 1: some required files were missing.
  * *when this happens, a file called `missing.html` is created directly in the output folder and opened using whatever happens to be the user's default *.html file handler.*
* 2: the output folder was not empty, and `-x` / `--scorch` was not set.
* 3: a pack file has a `MinimumToolVersion` attribute value that's newer than the current version of StepperUpper.
* 4: a pack file's `Requires` attribute value identifies something that hasn't been seen yet.
* 5: a pack file has the same `Name` attribute value as another pack file in the same run.
* 6: a pack file requires Java, but `--javaBinFolder` was not given and could not be auto-detected.
* 7: output folder looks like it would exceed the path length limit, and `--allowLongPaths` was not set.
* 8: the command-line arguments parser indicated that we should terminate.
  * e.g.: `h` / `--help` was specified, `-o` was given without a folder, etc.
* 9: one or more of `-p`, `-o`, and/or `-d` was missing, and the user did not fix this problem through the UI.
* 10: some general unexpected error happened (details were written out to STDERR)
* 11: a pack file requires Steam (not just Skyrim), but a Steam folder was not specified. (1.x and below only)
  * in theory, this should only happen if using particularly old pack files or custom ones.
* 12: a pack file requires Skyrim, but a Steam folder was not specified and the Skyrim install path could not be auto-detected.
* 13: a pack file has a `Game` attribute identifying a game that StepperUpper does not recognize (currently only "Skyrim2011")
* 14: the Java bin folder does not contain a file called `javaw.exe`
* 15: a pack file requires a tool version lower than 2.x (2.x and above only)