# Editor Scripting Tips and Tricks

A collection of Code Snippets and quick tips on how you can draw and perform different Editor-related things.

---

- [Editor Scripting Tips and Tricks](#editor-scripting-tips-and-tricks)
- [How to Draw stuff](#how-to-draw-stuff)
  - [Create default editor in Editor Window](#create-default-editor-in-editor-window)
  - [Add space between elements of you GUI](#add-space-between-elements-of-you-gui)
  - [Vertical and Horizontal Control Groups (make stuff auto-align vertically vs horizontally)](#vertical-and-horizontal-control-groups-make-stuff-auto-align-vertically-vs-horizontally)
  - [Layout tips: Format your inspector’s text and styles](#layout-tips-format-your-inspectors-text-and-styles)
  - [Layout tips: Make labels easily using GUIContent](#layout-tips-make-labels-easily-using-guicontent)
  - [Draw a clickable Button](#draw-a-clickable-button)
  - [Draw Toolbar Tab Buttons](#draw-toolbar-tab-buttons)
  - [Draw a selection grid](#draw-a-selection-grid)
  - [Draw a ScrollView (add scroll bars)](#draw-a-scrollview-add-scroll-bars)
  - [Draw a collapsible Inspector Titlebar](#draw-a-collapsible-inspector-titlebar)
  - [Draw Default Properties, but exclude some of them](#draw-default-properties-but-exclude-some-of-them)
  - [Draw a Tag or Layer Dropdown](#draw-a-tag-or-layer-dropdown)
  - [Draw an image](#draw-an-image)
- [Checking for changes manually](#checking-for-changes-manually)
  - [Check for changes in the Inspector - BeginChangeCheck() & EndChangeCheck()](#check-for-changes-in-the-inspector---beginchangecheck--endchangecheck)
- [Undo](#undo)
  - [Recording changes to an object (eg. before changing values on a Transform-component or similar)](#recording-changes-to-an-object-eg-before-changing-values-on-a-transform-component-or-similar)
  - [Manually Perform an Undo or Redo through code](#manually-perform-an-undo-or-redo-through-code)
  - [Creating / Instantiating a Prefab *with* Undo](#creating--instantiating-a-prefab-with-undo)
  - [Deleting an object from the Scene Hierarchy *with* Undo](#deleting-an-object-from-the-scene-hierarchy-with-undo)
  - [Add a Component *with* Undo](#add-a-component-with-undo)
  - [Change a Transform's parent *with* Undo](#change-a-transforms-parent-with-undo)
  - [Undo Single Object Instantiation](#undo-single-object-instantiation)
  - [Saving and recalling an Undo-state](#saving-and-recalling-an-undo-state)
  - [EditorUtility.SetDirty](#editorutilitysetdirty)
- [Asset Management and File/Folder Traversal](#asset-management-and-filefolder-traversal)
  - [AssetDatabase - Load an asset](#assetdatabase---load-an-asset)
  - [AssetDatabase - Find files and handle Paths](#assetdatabase---find-files-and-handle-paths)
  - [Get all files in a folder](#get-all-files-in-a-folder)
  - [Get the AssetPreview-image](#get-the-assetpreview-image)
  - [Auto-setup imported assets](#auto-setup-imported-assets)
- [Editor Window - Tips and Tricks](#editor-window---tips-and-tricks)
  - [Editor Window Links](#editor-window-links)
  - [Ensure that your window gets repainted / updated even when not hovering over it](#ensure-that-your-window-gets-repainted--updated-even-when-not-hovering-over-it)
- [Gizmos](#gizmos)
- [Input and getting Events (Keyboard Shortcuts)](#input-and-getting-events-keyboard-shortcuts)
  - [Capture Keyboard Input in Editor Windows (ie. make shortcuts)](#capture-keyboard-input-in-editor-windows-ie-make-shortcuts)
  - [Translate Screen Mouse Coords to World Coords](#translate-screen-mouse-coords-to-world-coords)
- [Saving settings persistently for Editor Scripts](#saving-settings-persistently-for-editor-scripts)
- [Misc Editor Scripting Tips](#misc-editor-scripting-tips)
  - [Selection - How to set and get the Selected Objects](#selection---how-to-set-and-get-the-selected-objects)
  - [EditorUtility.DisplayDialog()](#editorutilitydisplaydialog)
  - [Draw default inspector, but draw some of the elements by yourself](#draw-default-inspector-but-draw-some-of-the-elements-by-yourself)
  - [Serialized Classes: Use custom classes as variables in other classes](#serialized-classes-use-custom-classes-as-variables-in-other-classes)
  - [“typeof()” and “nameof()”](#typeof-and-nameof)
    - [typeof()](#typeof)
    - [nameof()](#nameof)

# How to Draw stuff

## Create default editor in Editor Window
Create the inspector/editor for an object. 
Can be used to display and modify the object's values from inside an Editor Script
```C#
// targetObject could be a ScriptableObject that you've loaded into your Editor Window, or a reference to a gameObject with a MonoBehaviour on, etc. 
Editor myEditorInstance = UnityEditor.Editor.CreateEditor(targetObject);

// This is how you draw the inspector in your UI.
myEditorInstance.OnInspectorGUI();
```

---

## Add space between elements of you GUI

Useful for spacing out different elements and make your GUI easier to use.

```C#
// Creates a space of 20 pixels, either vertically or horizontally depending on if you're in a Vertical / Horizontal Control Group. 
GUILayout.Space(20f);

// Creates a space of 5f pixels.
EditorGUILayout.Space();

// Creates a space of 20 pixels, either vertically or horizontally depending on if you're in a Vertical / Horizontal Control Group. 
// Seems to work the same as GUILayout.Space(float pixels)
EditorGUILayout.Space(20f);

// Expand = true → seems to make the space be at least as big as as what you've sent in (in this case 20f), but if there's space left, it will expand to fill out that with space.
// Expand = true is the default, ie. `EditorGUILayout.Space();` and `EditorGUILayout.Space(float pixels);` are internally setting it to true. 
// It's pretty unclear what the difference is between expand true/false since there's no documentation on this overload method. So just try it out, if you like lol.
EditorGUILayout.Space(20f, expand: true);
EditorGUILayout.Space(20f, expand: false);
```

---

## Vertical and Horizontal Control Groups (make stuff auto-align vertically vs horizontally)
Use this to group your elements together and make them auto-layout either vertically or horizontally.

Vertical:
- [GUILayout.VerticalScope](https://docs.unity3d.com/ScriptReference/GUILayout.VerticalScope.html)
- [GUILayout.BeginVertical](https://docs.unity3d.com/ScriptReference/GUILayout.BeginVertical.html)
- [GUILayout.EndVertical](https://docs.unity3d.com/ScriptReference/GUILayout.EndVertical.html)

Horizontal
- [GUILayout.HorizontalScope](https://docs.unity3d.com/ScriptReference/GUILayout.HorizontalScope.html)
- [GUILayout.BeginHorizontal](https://docs.unity3d.com/ScriptReference/GUILayout.BeginHorizontal.html)
- [GUILayout.EndHorizontal](https://docs.unity3d.com/ScriptReference/GUILayout.EndHorizontal.html)

**Vertical Example:**
```C#
void OnGUI()
{
    // Method 01:
    // Starts a vertical group
    GUILayout.BeginVertical(GUI.skin.box);

    GUILayout.Button("I'm the top button");
    GUILayout.Button("I'm the bottom button");

    GUILayout.EndVertical();


    // Method 02:
    // Starts a vertical group
    using (var verticalScope = new VerticalScope(GUI.skin.box))
    {
        GUILayout.Button("I'm the top button");
        GUILayout.Button("I'm the bottom button");
    }
    // The group is now ended
}
```

**Horizontal Example:**
```C#
void OnGUI()
{
    // Method 01:
    // Starts a Horizontal group
    GUILayout.BeginHorizontal(GUI.skin.box);

    GUILayout.Button("I'm the left button");
    GUILayout.Button("I'm the right button");

    GUILayout.EndHorizontal();


    // Method 02:
    // Starts a Horizontal group
    using (var horizontalScope = new HorizontalScope(GUI.skin.box))
    {
        GUILayout.Button("I'm the left button");
        GUILayout.Button("I'm the right button");
    }
    // The group is now ended
}


```

---

## Layout tips: Format your inspector’s text and styles

Check the “EditorStyles”-class. It is usually used together with the functions that create controls (labels, text, etc) in the GUILayout and EditorGUILayout-classes. Eg:

```C#
//Makes a label text with a **bold **font
GUILayout.Label(“My Bold Label”, EditorStyles.boldLabel);
```

---

## Layout tips: Make labels easily using GUIContent

```C#
public string myString;

private void OnGUI()
{
    //Create the label text with a tooltip.
    GUIContent myStringLabel = new GUIContent(text:"My String: ", tooltip:"What's your string all about?");

    //Create a text field, supply it with the label you created and insert the value it is supposed to write out and apply to the string-variable
    myString = EditorGUILayout.TextField(myStringLabel, myString);
}
```

---

## Draw a clickable Button

```C#
if (GUILayout.Button("My button text"))
{
   //OnClickedButton-code runs here.
}
```

---

## Draw Toolbar Tab Buttons

Make tab buttons, to flip between different settings/views.

![EditorGUILayout Toolbar()_Showcase](https://user-images.githubusercontent.com/10932943/117572788-c8010f00-b0d4-11eb-8f83-e1db44eed525.gif)

```C#
int selectedToolbarIndex = 0;
string[] toolbarStrings = { "Option 0", "Option 1", "Option 2" };

private void OnGUI()
{
    GUILayout.BeginHorizontal();
    selectedToolbarIndex = GUILayout.Toolbar(selectedToolbarIndex, toolbarStrings);
    GUILayout.EndHorizontal();

    switch (selectedToolbarIndex)
    {
        case 0:
            EditorGUILayout.TextField($"This is {toolbarStrings[selectedToolbarIndex]}");
            break;
        case 1:
            EditorGUILayout.TextField($"This is {toolbarStrings[selectedToolbarIndex]}");
            EditorGUILayout.IntField(new GUIContent("This is my sick int: "), 9001);
            break;
        case 2:
            EditorGUILayout.TextField($"This is {toolbarStrings[selectedToolbarIndex]}");
            EditorGUILayout.FloatField(new GUIContent("This is my sick float: "), 42f);
            EditorGUILayout.Toggle(new GUIContent("And here's a bool too: "), false);
            break;
        default:
            break;
    }
}
```
---

## Draw a selection grid

![GUILayout SelectionGrid()_Showcase](https://user-images.githubusercontent.com/10932943/117573437-1368ec80-b0d8-11eb-9286-15abefa85033.gif)

```C#
int selectedGridIndex = 0;
int elementsOnAxisX = 2;
string[] gridStrings = {
    "Option 0",
    "Option 1",
    "Option 2",
    "Option 3",
    "Option 4",
    "Option 5",
    "Option 6",
    "Option 7",
};

public void OnGUI()
{
    GUILayout.BeginVertical(GUI.skin.box);

    // 'elementsOnAxisX' defines how many grid elements we will fit horizontally before starting a new "line" of grid elements
    selectedGridIndex = GUILayout.SelectionGrid(selectedGridIndex, gridStrings, elementsOnAxisX);
    if (GUILayout.Button("Debug selected index"))
    {
        Debug.Log($"You chose {gridStrings[selectedGridIndex]}");
    }

    GUILayout.EndVertical();
}
```
---

## Draw a ScrollView (add scroll bars)
![GUILayout ScrollViewScope()_Showcase](https://user-images.githubusercontent.com/10932943/117574303-ca676700-b0dc-11eb-848b-e14a0e1b6a9c.gif)

See:
- [GUILayout.ScrollViewScope()](https://docs.unity3d.com/ScriptReference/GUILayout.ScrollViewScope.html)
- [BeginScrollView](https://docs.unity3d.com/ScriptReference/GUILayout.BeginScrollView.html)  
- [EndScrollView](https://docs.unity3d.com/ScriptReference/GUILayout.EndScrollView.html)

```C#
public void OnGUI()
{
    GUILayout.BeginVertical(GUI.skin.box);

    // This will automatically manage creating vertical and horizontal scrollbars for you, as well as calling  
    using (var scrollViewScope = new GUILayout.ScrollViewScope(scrollPosition, GUILayout.Width(100f), GUILayout.Height(100f)))
    {
        scrollPosition = scrollViewScope.scrollPosition;

        GUILayout.Label(longString);

        if (GUILayout.Button("Clear"))
            longString = "";
    }
    
    GUILayout.EndVertical();

    if (GUILayout.Button("Add More Text"))
        longString += "\nHere is another line";
}
```
---

## Draw a collapsible Inspector Titlebar 
![InspectorTitlebar Image from Unity](https://docs.unity3d.com/StaticFiles/ScriptRefImages/InspectorTitlebarUsage.png)

Draw a Titlebar like the ones that exist for all components (Transform, custom scripts, etc)
- Documentation: [EditorGUILayout.InspectorTitlebar](https://docs.unity3d.com/ScriptReference/EditorGUILayout.InspectorTitlebar.html)

**Example:**

![EditorGUILayout InspectorTitlebar()_Showcase](https://user-images.githubusercontent.com/10932943/118256933-5814cf00-b4ae-11eb-95c8-adf2a62cf0e2.gif)

```C#
private SerializedObject windowSerializedObject = null;
private SerializedProperty gameObjectProp = null;

[SerializeField]
private GameObject gameObjectField = null;

private void OnEnable()
{
    windowSerializedObject = new SerializedObject(this);
    gameObjectProp = windowSerializedObject.FindProperty(nameof(gameObjectField));
}

// Have a persistent bool variable to keep track of the expanded state of the Inspector Titlebar
bool foldState = true;
OnGUI()
{
    // Always run serializedObject.Update() at the start of a GUI update 
    windowSerializedObject.Update();

    // Draw the GameObject Field
    EditorGUILayout.PropertyField(gameObjectProp);
    
    // Quick Fix - we won't draw anything at all if there isn't anything selected. 
    // You'll probably want to do something more sophisticated here tho.
    if (gameObjectField == null)
    {
        // Ensure that the Window will update even when we early-out here.
        windowSerializedObject.ApplyModifiedProperties();
        return;
    }

    // Draw an Inspector Titlebar with the style for Transforms.
    foldState = EditorGUILayout.InspectorTitlebar(foldState, gameObjectField.transform);

    // These controls will only show if the user has expanded the InspectorTitlebar (by clicking on it).
    if (foldState)
    {
        EditorGUILayout.Toggle("Bool Toggle: ", false);
        EditorGUILayout.TextField("StringField: ", "HardCoded String");

        if (GUILayout.Button("Some Button"))
        {
            Debug.Log("Button did stuff!");
        }
    }

    // Allows undo on the editor window's properties. 
    windowSerializedObject.ApplyModifiedProperties();
}

```

---

## Draw Default Properties, but exclude some of them

[Original Unity Answer](http://answers.unity.com/answers/903590/view.html)

Function to use:  
```C#
Editor.DrawPropertiesExcluding(serializedObject, stringArrayOfPropertiesToExclude)
```

Example:
```C#
[CustomEditor(typeof(MyClassIDontWantToSeeScriptIn))]
public class ScriptlessEditor : Editor
{
    // This will draw an editor normally, but without the default Script-field at the top of the component/scriptable object-asset.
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

```C#
EditorGUILayout.TagField()
EditorGUILayout.LayerField()
```

**Showcase:**  
![EditorGUILayout TagField()_LayerField()_Showcase](https://user-images.githubusercontent.com/10932943/117572962-b1a78300-b0d5-11eb-928e-fd07bca2e534.gif)

```C#
string tagStr = "";
int selectedLayer = 0;

void OnGUI()
{
    tagStr = EditorGUILayout.TagField("Tag for Objects:", tagStr);
    if (GUILayout.Button("Set Tag!"))
        SetTags(tagStr);

    GUILayout.Space(20f);

    selectedLayer = EditorGUILayout.LayerField("Layer for Objects:", selectedLayer);
    if (GUILayout.Button("Set Layer!"))
        SetLayer(selectedLayer);
}

static void SetTags(string tagStr)
{
    foreach (GameObject go in Selection.gameObjects)
        go.tag = tagStr;
}

static void SetLayer(int selectedLayer)
{
    foreach (var go in Selection.gameObjects)
        go.layer = selectedLayer;
}
```

---

## Draw an image

The image you want to draw needs to be a Texture2D-asset, ie. it should be set to "Sprite (2D and UI).
![image](https://user-images.githubusercontent.com/10932943/164872767-ad0d44c7-0f54-4bb0-b11a-3834cb874555.png)


This is the easiest way to draw an image. It auto-layouts, but you'll have less control.

```C#
private void OnGUI()
{
    GUILayout.Box(myTexture2D);
}
```

If you want more control over size etc, you'll have to work with [GUI.DrawTexture](https://docs.unity3d.com/ScriptReference/GUI.DrawTexture.html).

```C#
private void OnGUI()
{
    // Get the image
    Texture2D sourceImage = (Texture2D)AssetDatabase.LoadMainAssetAtPath("Assets/Textures/YourTexture.png");

    // Create a Rect which starts at the top left of the window and is 600x150 pixels big.
    Rect imageRect = new Rect(0f,0f, 600f, 150f);

    // Draw the image
    GUI.DrawTexture(imageRect, sourceImage, ScaleMode.StretchToFill);
}
```

---

# Checking for changes manually

## Check for changes in the Inspector - BeginChangeCheck() & EndChangeCheck()

`BeginChangeCheck()` is a useful way to see if an inspector variable was changed between `BeginChangeCheck()` and `EndChangeCheck()`. Avoids you having to store each value manually and sums up if any of the variables between the two Check-statements has changed.


```C#
//Start checking for changes on the following values,
//until it encounters an EndChangeCheck()
EditorGUI.BeginChangeCheck();
var myText = GUILayout.TextField(“myTextField”, GUILayout.Width(120));
var myPos = GUILayout.Vector3Field(“myVectorField”, Vector3.zero);

// If a variable was modified, EndChangeCheck() returns true, so we can do necessary behaviour, like storing the changes.
if (EditorGUI.EndChangeCheck())
{
	//Store state of object with Undo.RecordObject()
	//Modify values of your variables, etc
}
```

---

# Undo
## Recording changes to an object (eg. before changing values on a Transform-component or similar)

Function to use:
```C#
UnityEditor.Undo.RecordObject(objectOrComponent, "Undo-operation name");
```

Example:
```C#
// Here we record the values of each transform that we're looping through before changing them. 
// That way we can Undo the changes, and the changes also get recorded into the scene (so we can save them).
foreach (Transform trans in Selection.transforms)
{
    Undo.RecordObject(trans, $"Changing position of '{trans.name}'");
    trans.position = new Vector3(100, 100, 100);
}
```

## Manually Perform an Undo or Redo through code
```C#
Undo.PerformUndo();
Undo.PerformRedo();
```

## Creating / Instantiating a Prefab *with* Undo
```C#
// This will instantiate a Prefab-instance and parent it to "transform".
// Using this method you'll keep the connection to the Prefab-asset,
// ie. changes to the Prefab-asset will propagate to this instance.
GameObject myPrefabInstance = (GameObject)PrefabUtility.InstantiatePrefab(myPrefabAsset, parentTransform);
UnityEditor.Undo.RegisterCreatedObjectUndo(myPrefabInstance, "Instantiated a Prefab-instance");

// This will instantiate a clone of the prefab, 
// ie. it will lose the connection to the Prefab-asset
// and no changes will propagate.
GameObject instantiatedObject = Instantiate(sourcePrefab, transform);
UnityEditor.Undo.RegisterCreatedObjectUndo(instantiatedObject, "Created obj clone");
```

## Deleting an object from the Scene Hierarchy *with* Undo
```C#
UnityEditor.Undo.DestroyObjectImmediate(gameObject);
```

## Add a Component *with* Undo
```C#
// Same as gameObject.AddComponent<TestScript>(), except you need to do it through the Undo-class.
Undo.AddComponent<TestScript>(targetGameObject);
```

## Change a Transform's parent *with* Undo
```C#
Undo.SetTransformParent(transformToChange, newParentTransform, worldPositionStays: true, "Changed transform parent - Keeping same WorldPosition");
Undo.SetTransformParent(transformToChange, newParentTransform, worldPositionStays: false, "Changed transform parent - New WorldPosition based on newParentTransform's position");
```

## Undo Single Object Instantiation

Use `Undo.IncrementCurrentGroup()` when you want to manually separate several undos into separate undo steps.

```C#
Undo.IncrementCurrentGroup();
obj = (GameObject)EditorUtility.InstantiatePrefab(prefab);
Undo.RegisterCreatedObjectUndo(obj, "Create " + obj.name);
```

## Saving and recalling an Undo-state

```C#
int lastUndoGroupIndex;

// Save the Undo-state like this (ie. before doing a bunch of changes)
lastUndoGroupIndex = Undo.GetCurrentGroup()

// Revert all Undo-operations back to the Undo-state that you saved before like this
Undo.RevertAllDownToGroup(lastUndoGroupIndex)
```

## EditorUtility.SetDirty
> **Basically obsolete**

Use `SerializedObject.FindProperty`, `SerializedObject.Update`, `EditorGUILayout.PropertyField`, and `SerializedObject.ApplyModifiedProperties` when using a custom editor to modify serialized properties on a component or an asset.

The only remaining use (which is used rarely) happens if a non-scene object is modified with other means and with no added undo entry. Use of this approach is unlikely.

Unity uses the dirty flag internally to find changed assets that must be saved to disk.

---

# Asset Management and File/Folder Traversal

Check these classes, they're really useful for loading data in different ways:
*   [Resources](https://docs.unity3d.com/ScriptReference/Resources.html)
*   [AssetDatabase](https://docs.unity3d.com/ScriptReference/AssetDatabase.html)
*   [FileUtil](https://docs.unity3d.com/ScriptReference/FileUtil.html)

---

## AssetDatabase - Load an asset

```C#
// Loading the main asset
Object myAsset = AssetDatabase.LoadMainAssetAtPath("Assets/Textures/YourTexture.png");

// Load a specific type of asset
Texture2D myAsset = AssetDatabase.LoadAssetAtPath<Texture2D>("Assets/Textures/YourTexture.png");
```

---

## AssetDatabase - Find files and handle Paths

```C#
// Find all assets with a certain name or of a certain type, inside the folderPath 
string[] guids = AssetDatabase.FindAssets($"{filter}", new string[] { folderPath });

// Convert an Asset's internal GUID to its path
string path = AssetDatabase.GUIDToAssetPath(guid);
```

---

## Get all files in a folder

**How to get all files in a folder:**
```C#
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
```C#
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

---

## Get the AssetPreview-image
Get a `Texture2D` of the Preview Image that Unity automatically renders in the Project Window, which you then can use to display in other places or Editors.

```C#
// How to load and get teh previewImage
Object myAsset = AssetDatabase.LoadMainAssetAtPath("Assets/Textures/YourTexture.png");
Texture2D previewImage = AssetPreview.GetAssetPreview(asset: myAsset);

// Add it to a GUIContent, for other controls
GUIContent myGUIContentWithImage = new GUIContent(image: previewImage);

## Browse to a Folder
[EditorUtility.OpenFolderPanel](https://docs.unity3d.com/ScriptReference/EditorUtility.OpenFolderPanel.html)

```C#
string path = EditorUtility.OpenFolderPanel("Load png Textures", "", "");
string[] files = Directory.GetFiles(path);

foreach (string file in files)
    if (file.EndsWith(".png"))
        File.Copy(file, EditorApplication.currentScene);
```

---

## Auto-setup imported assets
[AssetPostprocessor](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html)
Use it to setup your models/audio clips/animations/prefabs/etc with any special settings that you like.

**Example:**

```C#
using System.Linq;
using UnityEditor;
using UnityEngine;

public class AudioImportPostprocessor : AssetPostprocessor
{
    private static readonly string mainAudioFolderPath = "Assets/Game/Audio/Source";

    private static readonly string[] excludedFolderPaths =
    {
        $"{mainAudioFolderPath}/Ambience",
        $"{mainAudioFolderPath}/DebugSounds",
        $"{mainAudioFolderPath}/Music",
        $"{mainAudioFolderPath}/SplashScreen",
    };


    /// <summary>
    /// This function will be called on every AudioClip asset that is imported/reimported into the project, that isn't in one of the excludedFolderPaths.
    /// Drawback is that you'll not be able to manually set the settings of an audio clip that isn't inside an Excluded Folder - all settings will revert to whatever you set inside here.
    ///
    /// Don't rename this method, it seems like Unity is using Reflection for this to work.
    /// </summary>
    void OnPreprocessAudio()
    {
        // Cast the provided "assetImporter" to an AudioImporter
        AudioImporter audioImporter = (AudioImporter)assetImporter;

        //Check if the asset is in any of the excluded folders. If so, don't do anything with it.
        if (excludedFolderPaths.Any(p => audioImporter.assetPath.Contains(p)))
        {
            Debug.Log($"Asset at path '{audioImporter.assetPath}' is in an 'Excluded Folder'. Will not apply special default settings to it.");
            return;
        }

        // Set the settings that all of your audio files in these folders should have. 
        audioImporter.loadInBackground = true;
        audioImporter.preloadAudioData = false;

        // How to set the sample settings for an imported audio clip.
        AudioImporterSampleSettings sampleSettings = audioImporter.defaultSampleSettings;
        sampleSettings.loadType = AudioClipLoadType.DecompressOnLoad;
        audioImporter.defaultSampleSettings = sampleSettings;
    }
}
```
---
# Editor Window - Tips and Tricks
## Editor Window Links
- [EditorWindow Script Reference](https://docs.unity3d.com/ScriptReference/EditorWindow.html)

## Ensure that your window gets repainted / updated even when not hovering over it
Editor Windows will not update / repaint their layout until you're hovering with the mouse over them (cause then `OnGUI()` is called).
But sometimes you'll want the window to update directly when you hit Undo/Redo or do something else that's "outside" of your editor window.

That's when you can use the built-in function [`OnInspectorUpdate()`](https://docs.unity3d.com/ScriptReference/EditorWindow.OnInspectorUpdate.html), which acts more like a "normal" `Update()` (but is called 10 times / second) to manually repaint your Editor Window using [`EditorWindow.Repaint()`](https://docs.unity3d.com/ScriptReference/EditorWindow.Repaint.html). If you're building a CustomInspector, then you'd use [`Editor.Repaint()`](https://docs.unity3d.com/ScriptReference/Editor.Repaint.html) instead.

Apparently this method is called less times than OnGUI or Update(), according to a comment in the example code in the [documentation page](https://docs.unity3d.com/ScriptReference/EditorWindow.OnInspectorUpdate.html). Not sure how true that is tho, since I haven't read it anywhere else.

```C#
private void OnInspectorUpdate()
{
    // Where "this" is an EditorWindow or a CustomEditor.
    this.Repaint();
}
```

---

# Gizmos

Draw your own help text and color your triggers for easier use of the Editor when doing Level Design.
[DrawColliderGizmo script + test scene](https://drive.google.com/open?id=1QgT4FoUCQWHgTDwMln3ZiSwAxy51SVgn )

```C#
private void DrawBoxColliderGizmo(Color gizmoBoxColor)
{
    //Get a reference to the Box Collider
    //which we'll use as a base for drawing the gizmo-box.
    var boxCollider = GetComponent<BoxCollider>();

    //Save the color in a temporary variable to not overwrite changes in the inspector.
    var color = gizmoBoxColor;

    // This makes it so that all Gizmo-drawing "originates" from `this.transform`,
    // So Vector3.zero (for position) will be at `this.transform.position`.
    // It also ensures that the gizmo will follow the rotation and position of the object.
    Gizmos.matrix = this.transform.localToWorldMatrix;

    //Draws the edges of the BoxCollider
    Gizmos.color = color;
    Gizmos.DrawWireCube(Vector3.zero, boxCollider.size);

    //Draws the sides/insides of the BoxCollider, with a tint to the original color.
    color.a = 0.3f;
    Gizmos.color = color;
    Gizmos.DrawCube(Vector3.zero, boxCollider.size);
}

private void OnDrawGizmos()
{
    DrawBoxColliderGizmo(Color.red);
}

private void OnDrawGizmosSelected()
{
    DrawBoxColliderGizmo(Color.yellow);
}
```

---

# Input and getting Events (Keyboard Shortcuts)

## Capture Keyboard Input in Editor Windows (ie. make shortcuts)

Run the code for input checks in the `OnGUI()`-function, else it will fail.

```C#
private void HandleKeyboardInput()
{
	//If we press escape while the Window is focused, we Close it.
	if (Event.current.type == EventType.KeyDown && Event.current.keyCode == KeyCode.Escape)
	{
		Debug.Log("ESC!");
		this.Close();
	}
}

private void OnGUI()
{
    HandleKeyboardInput();
}
```

---

## Translate Screen Mouse Coords to World Coords
```C#
Event e = Event.current;
Ray r = Camera.current.ScreenPointToRay(new Vector3(e.mousePosition.x, -e.mousePosition.y + Camera.current.pixelHeight));
Vector3 mousePos = r.origin;
```
Source (“Step 11”): \
[Tutsplus](https://code.tutsplus.com/tutorials/how-to-add-your-own-tools-to-unitys-editor--active-10047)

---

# Saving settings persistently for Editor Scripts

```C#
//EditorPrefs is the same as PlayerPrefs but it only works in the editor
//This way you can store variables persistantly even if you close the editor
//Set a custom float
EditorPrefs.SetFloat( "MyStoredValue", 1f);

//Get current float value
EditorPrefs.GetFloat( "MyStoredValue");

//Get current float value.
//Define what default float value to return if the key is not in the storage.
EditorPrefs.GetFloat( "MyStoredValue", 0f);
```

**New in 2019:**
**SettingsProvider**
Seems to be a replacement for EditorPrefs and PlayerPrefs. If you like, do more research on that over here:

- [Unity Manual - SettingsProvider](https://docs.unity3d.com/ScriptReference/SettingsProvider.html)

---

# Misc Editor Scripting Tips

Some more tips on how to do Editor Scripting things.

---

## Selection - How to set and get the Selected Objects

```C#
//The selected gameObjects:
var selectedObjects = Selection.gameObjects;

//The top-roots of the selection (excluding prefabs)
var selectedTopLevelObjects = Selection.transforms;

//The actual selection (ie. you can set your own selection if you want to)
var myCustomSelectionArray = [someArray];
var actualUserSelection = Selection.objects;

//Set the selection to your custom selection.
Selection.objects = myCustomSelectionArray;
```

---

## EditorUtility.DisplayDialog()

Make a simple popup-check for asking the user if they really want to do a specific task (eg. “Do you really want to remove this item?”)

```C#
//Make a Popup dialogue which you can use to display important info to your user.
EditorUtility.DisplayDialog(title: "No objects selected!",
    message: "You have to select some objects to be able to change their state!",
    ok: "Ok, I'll select some objects :)");
return;
```

---

## Draw default inspector, but draw some of the elements by yourself

Use the tag “HideInInspector” above your field:

```C#
public class MyBehaviour : Monobehaviour
{
    public int myNormallyDrawnVariable;

    [HideInInspector]
    public int myCustomDrawnVariable;
}
```

---

## Serialized Classes: Use custom classes as variables in other classes

Create a class and add the `[System.Serializeable]`-tag to it. This will make unity draw it in your inspectors.

```C#
[System.Serializeable]
public class MyClass
{
	public string myString;
	public int myInt
}
```

---

## “typeof()” and “nameof()”

### typeof()

Used when casting etc. In this context it is mostly used for defining the Monobehaviour that a Custom Editor is supposed to look at.

### nameof()

Use variable's and classe's name for your property strings → if you update (ie. rename) the variabelname, the UI will update automatically and you avoid errors. Good while developing and debugging a plugin.

---