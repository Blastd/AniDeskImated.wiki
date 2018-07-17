AniDeskImated has recently implemented a new feature, allowing .net developers (Visual Basic and C#) to create their own desktop backgrounds, with custom controls, aiming for an interactive experience.
# To load a custom theme just repeat the steps that you would follow when loading a new image located on your harddisk.
If the custom theme has a settings page, you would find a button with a Gear on the right of the application interface.
## What the developer must know:
* In order to make the application load your custom theme correctly, you must use **only** one **UserControl** in the entire assembly, as well as providing, if the developer wants, **only** one **form**, as a way to let the user customize the Theme settings
* The compiled assembly must be compiled and distributed as a 'library' ( a "dll" file).