# FAQ

## Font didn't change

No!! Meiryo UI sets system font settings.  
If program don't look system font settings, font in not changed.

If you want to change such fonts, you will change registry or edit font itself.

For example, FontCreator to edit the font file information, and use xcopy command to replace the edited font files with the original font files.

## Trouble shooting

### To avoid lost your font settings

Some trigger action resets your system font settings.

To avoid reset your system font settings, use this method.

1. Save your font settings file using the File - Save Font settings... menu option.
2. Create batch file `(Absolute path where you installed No!! Meiryo UI)noMeiryoUI.exe (your font settings file) -set`
3. Copy the batch file in the startup folder.
4. When you sign in, your font settings are automatically applied.

### Title bar is too big

Once you title bar's font larger after change smaller, title bar is too big.

If you occured this trouble, use [Re-Metrix](https://github.com/Tatsu-syo/ReMetrics).

### Can't restore system fonts and window elements completely

If you can't restore system fonts and window elements completely, you can use these way.

* Change system DPI and display resolution temporary, and change again.
* Change display language and change again.
* Get initial system fonts and window elements settings and restore by registry(see below)

### How to get initial system fonts and window elements settings and restore by registry

Thanks for [mon-jai](https://github.com/mon-jai)

1. Create a temporary user
2. Export the value of HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics of the new user
3. Restore the exported registry key in your current user profile
4. Sign out
5. Sign in
