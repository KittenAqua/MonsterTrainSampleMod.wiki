# Playing Mods

To install and play modded content in Monster Train, you will need to first install [BepInEx](https://github.com/BepInEx/BepInEx/releases), which allows mods (known as plugins) to load with the game.

1. On the releases page of the BepInEx repo, download either of the two zipped BepInEx folders, depending on what type of computer you have. If you don't know, you probably just want to download the x64 (64 bit) version. Either way, make sure you have the right file, or BepInEx will not install correctly.
2.  Now you want to extract the contents of the zip file you downloaded into the Monster Train game directory. This can be found at this path:
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train
```
3. The BepInEx folder and the MonsterTrain_Data folder should be on the same level. You should also see a file called ```winhttp.dll```. If you see any files called ```version.dll```, delete them. You can also safely delete both the zip folder you downloaded from BepInEx and any other files BepInEx has extracted (such as ```changelog.txt```).
4. Launch Monster Train normally through Steam. This will allow BepInEx to fully install itself and generate all the necessary subfolders. If you go back to the game directory and look under the BepInEx folder, you should now see more folders than just 'core'. You should also see cache, config, plugins, and some other folders. If you do not see anything generated here, you may have downloaded the wrong zip from the BepInEx repo.
5. Now BepInEx is fully installed and you are ready to start downloading and playing mods!