1. To install a mod, you need to download the .dll file that corresponds with the mod you want. Usually this file can be found on the releases tab of a mod's github repo, or perhaps in the repo itself.
2. Once you have the .dll file, simply place it inside the folder at this path: 
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train\BepInEx\plugins
```
3. If you wish, you can nest plugins inside subfolders inside this plugins directory, BepInEx will still find and load all appropriate .dll files in this folder. For example, you could install a mod properly like this: 
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train\BepInEx\plugins\Nyoxide\SomeMod.dll
```
4. That's it! The mod you downloaded should now run when you launch Monster Train through Steam!