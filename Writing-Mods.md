You must install BepInEx to develop plugins for Monster Train. Refer to the above instructions for 'Playing Mods' for a walkthrough on how to install BepInEx for Monster Train.

It is recommended that during the installation of BepInEx, that you enable the BepInEx debug console. To do this, head to BepInEx's config folder and edit the BepInEx config file there. Set the logging console to enabled, and you should see it start up with the game when you launch through Steam.

Now you can create a new Visual Studio project, or use the sample project in this repo as a base. If you make your own, select "Class Library (.NET Standard)" as the project template. If you use this project as a base, clone it into the game's root folder. Once open, you should add the following references to your project:

In BepInEx/core:
```	
- BepInEx.dll
- BepInEx.Harmony.dll
- 0Harmony.dll
```	
In MonsterTrain_Data/Managed:
```	
- Assembly-CSharp.dll
- UnityEngine.dll
- UnityEngine.CoreModule.dll
- UnityEngine.UI.dll
```

```NOTE: If you intend to upload your project to Github, be sure NOT to check these files into git, as some contain the source code of game, and it would be best to not distribute them.```

Build the project and put your mod's .dll in BepInEx's plugins folder. The .dll can be in a subfolder of the plugins folder; as long as it's somewhere in there, BepInEx will find it, and it will load automatically when you run the game. You can configure the Visual Studio project to automatically put your .dll in the plugins folder on build through the project properties.

Note that the annotations on classes in the sample project are meaningful; if you do not provide them, your plugin will not work. If in doubt, use the sample project in this repo as a base.

Currently it seems as though [Harmony](https://harmony.pardeike.net/index.html) will be the centerpiece of the modding scene. You can reference the documentation for it [here](https://harmony.pardeike.net/articles/intro.html). Note that Harmony is included with BepInEx; there is no need to download it yourself.

Harmony allows you to inject code just about anywhere in the Monster Train codebase. The best way to find where you want to inject code is by decompiling the Assembly-CSharp.dll in MonsterTrain_Data/Managed and looking through the codebase for the appropriate method. Popular tools for doing this:
- [dnSpy](https://github.com/0xd4d/dnSpy/releases)
- [ILSpy](https://github.com/icsharpcode/ILSpy/releases)
- [Rider](https://www.jetbrains.com/rider/)
- [dotPeek](https://www.jetbrains.com/decompiler/) [Recommended]