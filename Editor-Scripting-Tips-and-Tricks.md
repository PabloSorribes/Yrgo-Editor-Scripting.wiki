## Editor Scripting Tips and Tricks

- [Editor Scripting Tips and Tricks](#editor-scripting-tips-and-tricks)
- [Create default editor in Editor Window](#create-default-editor-in-editor-window)
- [Tab Buttons](#tab-buttons)
- [Draw Default Properties, but exclude some of them](#draw-default-properties-but-exclude-some-of-them)
- [Draw a Tag or Layer Dropdown](#draw-a-tag-or-layer-dropdown)
- [Auto-setup imported assets](#auto-setup-imported-assets)
- [Get all files in a folder](#get-all-files-in-a-folder)
- [Browse to a Folder](#browse-to-a-folder)

## Create default editor in Editor Window
Create the inspector/editor for an object. 
Can be used to display and modify the object's values from inside an Editor Script
```cs
UnityEditor.Editor.CreateEditor()
```

---

## Tab Buttons
Make tab buttons, to flip between different settings/views.
```cs
GUILayout.BeginHorizontal();
_selectedToolbar = GUILayout.Toolbar(_selectedToolbar, _toolbarStrings);
GUILayout.EndHorizontal();
```
---

## Draw Default Properties, but exclude some of them

[Original Unity Answer](http://answers.unity.com/answers/903590/view.html)

`Editor.DrawPropertiesExcluding(serializedObject, stringArrayOfPropertiesToExclude)`

```cs
 [CustomEditor(typeof(MyClassIDontWantToSeeScriptIn))]
 public class ScriptlessEditor : Editor
 {
     private static readonly string[] _dontIncludeMe = new string[]{"m_Script"};
     
     public override void OnInspectorGUI()
     {
         serializedObject.Update();
 
         DrawPropertiesExcluding(serializedObject, _dontIncludeMe);
 
         serializedObject.ApplyModifiedProperties();
     }
 }
```

---

## Draw a Tag or Layer Dropdown

[TagField](https://docs.unity3d.com/ScriptReference/EditorGUILayout.TagField.html)  
[LayerField](https://docs.unity3d.com/ScriptReference/EditorGUILayout.LayerField.html)

```cs
EditorGUILayout.TagField()
EditorGUILayout.LayerField()
```

```cs
    string tagStr = "";
    int selectedLayer = 0;

    void OnGUI()
    {
        tagStr = EditorGUILayout.TagField("Tag for Objects:", tagStr);
        if (GUILayout.Button("Set Tag!"))
            SetTags();

        selectedLayer = EditorGUILayout.LayerField("Layer for Objects:", selectedLayer);
        if (GUILayout.Button("Set Layer!"))
            SetLayer();
    }

    static void SetTags()
    {
        foreach (GameObject go in Selection.gameObjects)
            go.tag = tagStr;
    }

    static void SetLayer()
    {
        foreach (var go in Selection.gameObjects)
            go.layer = selectedLayer;
    }
```

---

## Auto-setup imported assets
[AssetPostprocessor](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html)
Use it to setup your models/audio clips/animations/prefabs/etc with any special settings that you like.

---

## Get all files in a folder

**How to get all files in a folder:**
```cs
// Function that gets the path of every file in the folder that you're looking for
// Should NOT have a trailing forward slash, else it won't work 
// eg. "TopFolder/SubFolder" = correct, "TopFolder/SubFolder/" = incorrect
private static string[] GetAllFilePathsAtFolder(string filter, string folderPath)
{
    List<string> filePaths = new List<string>();

    // search for a ScriptObject called CatchphraseCategoryData inside the PhraseDataFolder
    var guids = AssetDatabase.FindAssets($"{filter}", new string[] { folderPath });
    foreach (string guid in guids)
    {
        string path = AssetDatabase.GUIDToAssetPath(guid);
        filePaths.Add(path);
    }

    return filePaths.ToArray();
}
```

**Example Implementation:**
```cs
// The folder that you wanna search in. Will probably need to be hardcoded, else it can be set by triggering a 
// "Browse to Folder"-dialog, using EditorUtility.OpenFolderPanel()
public static string CategoriesDataFolderPath => "Assets/TopFolder/SubFolder";

// Example implementation
// Here we search for all assets in a folder, filtered by the categoryName (which in this case was the Asset's name).
// Then we load them with AssetDatabase.LoadAssetAtPath() and return an array of all the found CategoryData ScriptableObject assets.
private static CatchphraseCategoryData[] GetCategoryDatas(string charName)
{
    List<CatchphraseCategoryData> categories = new List<CatchphraseCategoryData>();

    string[] categoryDataFiles = GetAllFilePathsAtFolder(charName, CategoriesDataFolderPath);
    foreach (var file in categoryDataFiles)
    {
        var categoryData = AssetDatabase.LoadAssetAtPath<CatchphraseCategoryData>(file);
        categories.Add(categoryData);
    }

    return categories.ToArray();
}
```

## Browse to a Folder
[EditorUtility.OpenFolderPanel](https://docs.unity3d.com/ScriptReference/EditorUtility.OpenFolderPanel.html)

```cs
string path = EditorUtility.OpenFolderPanel("Load png Textures", "", "");
string[] files = Directory.GetFiles(path);

foreach (string file in files)
    if (file.EndsWith(".png"))
        File.Copy(file, EditorApplication.currentScene);
```

---