# FAQ

## Font didn't change

No!! Meiryo UI sets system font settings.  
If program don't look system font settings, font in not changed.

## Trouble shooting

## Title bar is too big

Once you title bar's font larger after change smaller, title bar is too big.

If you occured this trouble, use [Re-Metrix](https://github.com/Tatsu-syo/ReMetrics).

## Can't restore system fonts and window elements completely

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
