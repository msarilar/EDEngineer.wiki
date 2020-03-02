[EDEngineer can't find my logs and the ingredients list isn't populated](https://github.com/msarilar/EDEngineer/issues/58)

# Since Windows April Update, EDEngineer doesn't launch

See this https://github.com/msarilar/EDEngineer/issues/371#issuecomment-385653808 and this https://github.com/msarilar/EDEngineer/issues/390#issuecomment-386174152

# Whenever I try to install/update, I got some messed up error that doesn't seem to come from the application itself

## First

Save the file at https://raw.githubusercontent.com/msarilar/EDEngineer/master/EDEngineer/releases/EDEngineer.application (open in a new tab then ctrl+S somewhere on your computer) and then open that file (file extension must be `.application`).

## Still doesn't work?

If you can't update the app, uninstall first then try to go in this folder :
C:\Users\%USERNAME%\AppData\Local\Apps\2.0

then navigate until you find a manifests folder. delete any file in there that starts with `eden..`

then install using the setup https://cdn.rawgit.com/msarilar/EDEngineer/master/EDEngineer/releases/setup.exe

## If that doesn't work

Make sure in the task manager:

* The application is not running
* Any "ClickOnce" process is killed
* Any "SmartScreen" process is killed
Then try again (just by running the setup.exe, it doesn't require any specific folder and the installation is handled by ClickOnce).

## Still doesn't work?

try this command in an admin terminal : 

`rundll32 %windir%\system32\dfshim.dll CleanOnlineAppCache`

and try the uninstall/install again

## One last thing

might want to make sure the application isn't visible in the "add/remove programs" window (and uninstalling it if it is) and check this answer on SO : http://stackoverflow.com/a/21427009/1054649

## No luck heh?

Might be this is related to IE settings:
http://feedback.veodin.com/knowledgebase/articles/52576-installation-fails-with-error-message-urldownload

Or:

Try saving [this file](https://raw.githubusercontent.com/msarilar/EDEngineer/master/EDEngineer/releases/EDEngineer.application) (CTRL+S) and double clicking on it once it's downloaded.

Or:

Check the permissions on your user name folder. Something might be messed up. Otherwise open an issue here on GitHub!

# Windows doesn't let me install the application because of security settings

Change "HKLM\SOFTWARE\MICROSOFT\\.NETFramework\Security\TrustManager‌​\PromptingLevel\Inte‌​rnet" to Enabled

via

https://superuser.com/questions/1252575/unable-to-install-clickonce-application-due-to-security-settings-windows-10

# Did I lose my manual changes?

As long as you did not delete the json file in `C:\Users\%USERNAME%\AppData\[Local~Roaming]\EDEngineer`, everything can be salvaged!

# All I have is a black screen...

Try the unlock/lock and reset commands in the task tray icon!

# My cargo used to be good, but after updating some numbers are _slightly_ off

Means I pushed a fix to handle some logs I did not handle before. Since the application reads all logs at every start, it will encounter these logs and interpret them. However, you probably manually fixed the number in the past ; but now it's not needed. Just revert the modification you did (by overriding the number to the correct value).

# My cargo used to be good, and now the numbers are completely messed up

* Make sure the application points to the right folder. The path where the application looks is written in dark cyan at the bottom right of the window. The directory should contain plenty of files with names like `Journal.161030193855.01.log`. The folder is usually `C:\Users\%USERNAME%\Saved Games\Frontier Developments\Elite Dangerous` but it can vary if your install is custom (on a secondary SSD for instance).
* Take a look at the content of `C:\Users\%USERNAME%\AppData\Roaming\EDEngineer`. It should contain a file `manualChanges.{Your Commander Name}.json`. For example, in the game I am `CMDR Hg` so my file is `manualChanges.Hg.json`. If your file is called something else like `manualChanges.Default.json`:
    * Close the application
    * Go to your game log folder (the one the application uses, generally `C:\Users\%USERNAME%\Saved Games\Frontier Developments\Elite Dangerous`)
    * Open any log file
    * Look for a line containing `"event":"LoadGame"` (should be the second line). If the file doesn't contain such line, try another one.
    * In this line, you'll see something like `"Commander":"Hg"`. Here, `Hg` is the name I should use to replace the `Default` in the manual changes file. 
    * To recap, we renamed `manualChanges.Default.json` to `manualChanges.Hg.json`

# I can't see the application after starting it, but it seems to run (there's an icon in the tasktray)

* Try the commands in the task tray (Lock/Unlock Window and Reset Window Position)

Or:

* Windows Key combined with Arrows (Left, Right, Up, Down) can move it from hidden places. You might have to combine these with Shift key (like Windows Key + Shift + Left) if that doesn't do it.

Or:

* Shift rightclick the icon in the taskbar and click "move", then use arrow keys