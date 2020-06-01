Step 1: Install Unity 2018.4

Step 2: Import your assets into Unity by right clicking the asset Folder and pressing Import, alternatively if you know how to make prefabs you can add them to the asset Folder

Step 3: Select an Asset and go to the bottom right of the screen, there should be two dropdowns, edit the first to have the name of whatever you want your assetBundle to be named

Step 4: Create a Unity Script with the following in it:
```
public class AssetBundler : MonoBehaviour
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/AssetBundles";
        if (!Directory.Exists(assetBundleDirectory))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }
        BuildPipeline.BuildAssetBundles(assetBundleDirectory,
                                        BuildAssetBundleOptions.None,
                                        BuildTarget.StandaloneWindows);
    }
}
```

Step 5: if you are ready to bundle, go to the Asset Drop down at the top of the screen and click the option that says "Build AssetBundles"

Step 6: Navigate to where your Unity Project Assets are stored which is typically at C:\Users\YOURNAME\UNITYPROJECTNAME\Assets\AssetBundles

Step 7: Take out the File with the name of your assetBundle, it should have the name of your assetBundle and should not be a Meta File

Step 8: Move that AssetBundle into your plugins folder, Check out other guides on how to use AssetBundles in Projects