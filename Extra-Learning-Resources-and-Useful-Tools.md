Here's a collection of links to some useful learning material and free tools which you can use and learn from while doing your editor tools, both now and in the future!

## Table of Contents
- [UI Elements](#ui-elements)
- [Misc links with extra learning materials](#misc-links-with-extra-learning-materials)
- [Pablo's Bonus Goodies](#pablos-bonus-goodies)
  - [EditorGUIHelper](#editorguihelper)
  - [GameObjectExtensions](#gameobjectextensions)
  - [StringExtensions](#stringextensions)
  - [HelperMethods](#helpermethods)
  - [Editor Scene Hierarchy Traversal - Scene Traversal API](#editor-scene-hierarchy-traversal---scene-traversal-api)
  - [SerializedPropertyExtensions](#serializedpropertyextensions)
  - [SetRandomRotationForObjects - Editor Window](#setrandomrotationforobjects---editor-window)

---

# UI Elements

- UIElements in Unity 2019.1 - [Quick Rundown of UI Elements](https://youtu.be/GSRVI1HqlF4)
- Customize the Unity Editor with UIElements! - [Short Tutorial / Showcase](https://youtu.be/CZ39btQ0XlE)
- What’s new with UIElements in 2019.1 - [Official Unity Blog post on UIElements](https://blogs.unity3d.com/2019/04/23/whats-new-with-uielements-in-2019-1/)
  *   Contains some code snippets that are handy to have.
- UIElements, a new UI system for the editor - Unite LA - [Live coding session](https://youtu.be/MNNURw0LeoQ)
  *   A talk / live coding session for implementing the same system with IMGUI vs UIElements

---

# Misc links with extra learning materials
**Jonatan Johansson - Unity Editor Utilities**
  *   Some free useful tools made by one of the students from GP20.
  *   Check them out, they're pretty cool!  
  *   [Jonatan Johansson - Unity Editor Utilities](https://github.com/smeas/Unity-Editor-Utilities) 

**Editor Scripting for n00bs**
  *   Video tutorial/talk on how to write your own Gizmos and a bunch of other useful stuff.
  *   Video starts at the Gizmo-stuff: [https://youtu.be/9bHzTDIJX_Q?t=400](https://youtu.be/9bHzTDIJX_Q?t=400)
  *   Entire source code: [http://letscodegames.com/](http://letscodegames.com/)

**How SerializedObject.Update() and SerializedObject.ApplyModifiedProperties() actually work**
  *   Great answer to how serializedObject.Update() and ApplyModifiedProperties() work:
  *   [http://answers.unity.com/answers/1455639/view.html)](http://answers.unity.com/answers/1455639/view.html)


**Menu Item: Menu Index Position / Priority**
  *   Unity Menu Items Priority List - Guide to Extending Unity Editor’s Menus
  *   Gives a great and thorough overview on where the different Built-in Menu Items are, what their index is and how you can add your own Menu Items before/after the built-in ones.
  *   [Extending Unity Editors Menus](https://blog.redbluegames.com/guide-to-extending-unity-editors-menus-b2de47a746db)


**How to Make a Custom Editor Window in Unity**
  *   Text Tutorial by “The Knights of Unity”, for IMGUI.
  *   Has code examples and a unitypackage to download with all the required scripts etc.
  *   [The Knights of Unity - Custom Unity Editor Window](https://blog.theknightsofunity.com/custom-unity-editor-window/)


**How to Add Your Own Tools to Unity’s Editor**
  *   Creating an editor window, and a color picker whose selection we'll use to draw a grid. We'll also be able to create and delete objects, snapped to this grid, and undo such actions.
  *   [How to add your own tools to Unitys editor](https://code.tutsplus.com/tutorials/how-to-add-your-own-tools-to-unitys-editor--active-10047)


**Editor Scripting - Official Unity Tutorial**
  *   Covers the basics of editor scripting, including building custom inspectors, gizmos, and other Editor windows.
  *   [Unity Learn - Editor Scripting](https://learn.unity.com/tutorial/editor-scripting#)


**Creating Basic Editor Tools**
  *   Basics of editor scripting, with a focus on creating tools which improve workflow for programmers, as well as for artists and level designers. We'll create simple tools to optimize the asset import workflow and to help place objects in your scene.
  *   [Unity Learn - Creating Basic Editor Tools](https://learn.unity.com/tutorial/creating-basic-editor-tools#)


**How to Handle Persistent Data for Custom Editor Tools in Unity**
  *   Medium-length blog post on how to save data for your Editor Tools
  *   [How to handle data for custom editor tools in Unity](https://blog.redbluegames.com/how-to-handle-data-for-custom-editor-tools-in-unity-6b85e9e17715)


**Github repo for “How to Handle Persistent Data for Custom Editor Tools in Unity”**
  *   Check out _“AssetDatabaseUtility.cs”_ and _“ScriptableObjectUtility.cs”_ for nifty helper functions when loading assets from Resources.
  *   Also shows how to build an Editor Window for creating new objects based on presets. (Window > Primitive Creator)
  *   [https://github.com/PabloSorribes/unity-custom-tool-example](https://github.com/PabloSorribes/unity-custom-tool-example)
    *   (I forked the original so you guys don’t have to update the project, fix the gitignore, etc.)

---

# Pablo's Bonus Goodies
Here are some free tools which you are free to use in your projects. They contain a lot of helper functions and useful Editor Tools which I've used several times in my projects. Go grab 'em!

- **Pablo's Unity Tools and Helpers (my Main Development Project, fork it if you like)** \
[Git-repo](https://github.com/PabloSorribes/Unity-Tools-and-Helpers)

- **Pablo's Unity Misc Tools** \
[Git-repo](https://github.com/PabloSorribes/com.paalo.unity-misc-tools)

- **Pablo's Unity Audio Tools** \
[Git-repo](https://github.com/PabloSorribes/com.paalo.unity-audio-tools)

- **Folder with all the Goodies mentioned here:** \
[Google Drive Folder](https://drive.google.com/open?id=1edSI_Yh7CMYIZMRiILdDGDaiKnPZqN-6)

## EditorGUIHelper
[Link to script](https://github.com/PabloSorribes/com.paalo.unity-misc-tools/blob/master/Editor/Helpers/PaaloEditorHelper.cs)

Contains helper methods for common (and tedious) operations when writing IMGUI-code.

Most common ones:
*   `CalculateLabelWidth()` - Useful for setting bool-toggles (and other controls) right at the end of the label text.
*   `ResetIndent()` - Useful for when you’ve been messing around with the indentation level. Avoids you having to store the original indentation level somewhere and remember to reassign it.

## GameObjectExtensions
[Link to script](https://github.com/PabloSorribes/com.paalo.unity-misc-tools/blob/master/Runtime/Extensions/GameObjectExtensions.cs)
*   Extensions for getting if a gameObject is a prefab directly and other helpful stuff

## StringExtensions
[Link to script](https://github.com/PabloSorribes/com.paalo.unity-misc-tools/blob/master/Runtime/Extensions/StringExtensions.cs)
*   How to strip a SubString

## HelperMethods
[Link to script](https://github.com/PabloSorribes/Unity-Tools-and-Helpers/blob/master/Assets/Scripts/ExtensionMethods%2C%20Helpers%20%26%20Utilities/Helpers/Runtime/HelperMethods.cs)
*   Class containing methods for doing SmoothStep with different Vector-types, as well as other helpful stuff.

## Editor Scene Hierarchy Traversal - Scene Traversal API
[Link to folder containing the scripts](https://github.com/PabloSorribes/com.paalo.unity-misc-tools/tree/master/Runtime/Scene%20Traversal%20API)

Really helpful functions and sorters for traversing the scene hierarchy. I’ve added some extra sorters for:


*   The GameObject with the most ancestors (ie. the Deepest Child) will be sorted as later in the list.
*   Order objects from top to bottom of the hierarchy view.
*   Do a Sort in a Lambda-expression, ie. you can make custom sorters right in the call, without creating a completely new class for each sort.
*   **Source:** [https://github.com/Real-Serious-Games/Unity-Scene-Traversal-Examples](https://github.com/Real-Serious-Games/Unity-Scene-Traversal-Examples)
*   **Article:** [https://www.what-could-possibly-go-wrong.com/scene-traversal-recipes-for-unity/](https://www.what-could-possibly-go-wrong.com/scene-traversal-recipes-for-unity/)

## SerializedPropertyExtensions
[Link to script](https://github.com/PabloSorribes/Unity-Tools-and-Helpers/blob/master/Assets/Scripts/ExtensionMethods%2C%20Helpers%20%26%20Utilities/SerializedProperty%20Helpers/Editor/SerializedPropertyExtensions.cs)
*   Extension class for SerializedProperties
*   See also: [http://answers.unity3d.com/questions/627090/convert-serializedproperty-to-custom-class.html](http://answers.unity3d.com/questions/627090/convert-serializedproperty-to-custom-class.html)

---

## SetRandomRotationForObjects - Editor Window
Assign Random Rotation for objects with this simple Editor Wndow-script.

It rotates the chosen objects around one or more axises with X-amount of degrees

Uses: Could be used for level design or similar, when you want to make stuff more random and avoid the copy-paste-symptoms.

See code file for reference:

[SetRandomRotationForObjects.cs](https://github.com/PabloSorribes/Yrgo-Editor-Scripting/blob/master/UnityProject/Yrgo-Editor-Scripting-Project/Assets/Lesson/Part_05%20-%20Advanced%20%26%20Misc/SetRandomRotationForObjects/Editor/SetRandomRotationForObjects.cs)

![SetRandomRotationForObjects.gif](https://raw.githubusercontent.com/PabloSorribes/Yrgo-Editor-Scripting/master/UnityProject/Yrgo-Editor-Scripting-Project/Assets/Lesson/Part_05%20-%20Advanced%20%26%20Misc/SetRandomRotationForObjects/Showcase/SetRandomRotationForObjects.gif)

---
