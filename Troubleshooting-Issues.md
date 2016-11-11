## Did I lose my manual changes?

As long as you did not delete the json file in `C:\Users\%USERNAME%\AppData\Local\EDEngineer`, everything can be salvaged!

## My cargo used to be good, and now the numbers are completely messed up

* Make sure the application points to the right folder. The path where the application looks is written in dark cyan at the bottom right of the window. The directory should contain plenty of files with names like `Journal.161030193855.01.log`. The folder is usually `C:\Users\%USERNAME%\Saved Games\Frontier Developments\Elite Dangerous` but it can vary if your install is custom (on a secondary SSD for instance).
* Take a look at the content of `C:\Users\%USERNAME%\AppData\Local\EDEngineer`. It should contain a file `manualChanges.{Your Commander Name}.json`. For example, in the game I am `CMDR Hg` so my file is `manualChanges.Hg.json`. If your file is called something else like `manualChanges.Default.json`:
    * Close the application
    * Go to your game log folder (the one the application uses, generally `C:\Users\%USERNAME%\Saved Games\Frontier Developments\Elite Dangerous`)
    * Open any log file
    * Look for a line containing `"event":"LoadGame"` (should be the second line). If the file doesn't contain such line, try another one.
    * In this line, you'll see something like `"Commander":"Hg"`. Here, `Hg` is the name I should use to replace the `Default` in the manual changes file. 
    * To recap, we renamed `manualChanges.Default.json` to `manualChanges.Hg.json`

## I can't see the application after starting it, but it seems to run (there's an icon in the tasktray)

* Windows Key combined with Arrows (Left, Right, Up, Down) can move it from hidden places. You might have to combine these with Shift key (like Windows Key + Shift + Left) if that doesn't do it.

Or:

* Shift rightclick the icon in the taskbar and click "move", then use arrow keys