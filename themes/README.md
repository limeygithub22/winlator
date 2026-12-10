# Windows XP UI files (optional, user-supplied)

Winlator applies the desktop look through registry color values (see `WineThemeManager`).
The "Windows XP" desktop theme option uses the Windows XP Luna color scheme and the
Bliss-style wallpaper bundled in `app/app/src/main/assets/wallpapers/wallpaper-4`.

## Visual style (.msstyles)

`WineThemeManager.applyMSStyles()` copies a user-supplied `.msstyles` file into its own
folder in the container's Wine prefix (for example
`drive_c/windows/resources/themes/Zune/Zune.msstyles`) and activates it through the Wine
ThemeManager registry keys. The folder name comes from the file name, because Wine looks
for `Shell/<ColorName>/ShellStyle.dll` next to the `.msstyles` file.

Winlator does not bundle any .msstyles file. To use an XP visual style:

1. Obtain a valid `.msstyles` file (for example from a licensed Windows XP install or
   a community Wine theme pack such as https://github.com/listumps/wine_themes).
2. Place it at `<container>/.wine/drive_c/windows/resources/themes/<Name>/<Name>.msstyles`
   with `Shell/<ColorName>/ShellStyle.dll` beside it, or set the container extra key
   `msstylesPath` to its absolute path.

The style is applied automatically when the container starts.

## Official Microsoft DLLs

Official Windows XP UI DLLs (uxtheme.dll, shellstyle.dll, cursors, icons) are
copyrighted by Microsoft and are not included. They are not required for the color
scheme; they are only needed for a full visual style via the .msstyles above.
"