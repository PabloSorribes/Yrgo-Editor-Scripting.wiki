# Editor Scripting Tips and Tricks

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

