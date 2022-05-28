# a) Upload platform

1. **Add 3D model button** - Button to add 3d model to content to be produced
2. **Sample 3D model list** - List of default models provided by the app for functional testing
3. **Saved Object List Button** - List of models loaded into the content
4. **Loading panel** - It takes a long time to load the model, a loading panel to make the user to wait
5. **Object Editor** - The selected object may be edited. Currently, size, position, and rotation can be edited through a scroll bar.
6. **Contents save** - Add name to new contents, and upload to server to share

## Development Environment
### Tool
Visual Studio 2019<br>
Unity 2020.3 (Android Build Support, UWP Build Support, Windows Build Support(IL2CPP))<br>
>**Packages**
> - TextMeshPro 3.0.4

### Library & api
1. Running time 3D obj-model importer (ver2.02, 2019.02.05) - [Runtime OBJ Importer (unity asset store)](https://assetstore.unity.com/packages/tools/modeling/runtime-obj-importer-49547?locale=ko-KR)
> Fast, simple to use, works in the editor and at runtime.<br>
> This asset is the one for you if you're looking into importing OBJ models!<br>
> This importer not only supports importing the OBJ mesh, it also supports:<br>
> - Ability to load OBJ file from stream <br>
> - mtl file loading, and texture loading (dds, crn, jpg, jpeg, png, tga [24/32 bit + rle], bmp) <br>
> - Triangle, Quad, and Ngon import <br>
> - Fast loading times <br>
> - Works in both the editor, and runtime* *see readme for runtime requirements<br>
2. Unity MySql Dynamic Link Library <br>
> To use MySql query in Unity <br>
> Dll file applied to the project so that Unity can use Mysql query to get selected data from AWS <br>


# b) Application

1. **How to Use** - The information on the program and how to use it are written.
2. **Loaded Object List** - A list of currently retrieved objects is displayed. You can select the corresponding object by touching the name.
3. **Object Loading Space** - The imported objects are displayed here.
4. **Saved Object List** - A list of objects stored in the server. The object may be imported from the server by touching the name.
5. **Object Editor** - The selected object may be edited. Currently, size, position, and rotation can be edited through a scroll bar.
6. **Saved Object List Button** - Open the object list panel(4) and load objects list from the server.
7. **Loaded Object List Button** - Displays a list of objects(2) in the current space.
8. **UI Pin** - Hold the UI in place.

## Development Environment
### Tools
Visual Studio 2019<br>
Unity 2020.3 (Android Build Support, UWP Build Support, Windows Build Support(IL2CPP))<br>
>**Packages**
 - ASA SDK Core 2.10.2
 - ASA SDK for Android 2.10.2
 - ASA SDK for Windows 2.10.2

SDKs for using Azure Spatial Anchor
<br><br>
 - OpenXR Plugin 1.2.8

OpenXR is native engine developed by Khronos that aims to simplify AR/VR development by allowing developers to seamlessly target a wide range of AR/VR devices.
<br><br>

 - Mixed Reality OpenXR Plugin 1.0.0

For using OpenXR in HoloLens.
<br><br>

 - MRTK Foundation 2.7.2
 - MRTK Standard Assets 2.7.2

Mixed Reality Tool Kit - [Official Document](https://docs.microsoft.com/ko-kr/windows/mixed-reality/mrtk-unity/?view=mrtkunity-2021-05)
<br><br>

 - AR Foundation 4.1.7
 - ARCore XR Plugin 4.1.7

AR Foundation allows you to work with augmented reality platforms in a multi-platform way within Unity. This package presents an interface for Unity developers to use, but doesn't implement any AR features itself. ARCore XR Plugin is additional package for Android.
<br><br>

 - TextMeshPro 3.0.6

TextMeshPro provides Improved Control over text formatting and layout with features like character, word, line and paragraph spacing, kerning, justified text, Links, over 30 Rich Text Tags available, support for Multi Font & Sprites, Custom Styles and more.
<br><br>

### Library & api
1. **Running time 3D obj-model importer** - [Runtime OBJ Importer (unity asset store)](https://assetstore.unity.com/packages/tools/modeling/runtime-obj-importer-49547?locale=ko-KR)

### Device Spec
Azure Spatial Anchors enables developers to build apps on HoloLens, on iOS devices with ARKit support, and on Android devices with ARCore support.

# c) Database
AWS EC2 <br>
> instance<br>
> - public IPv4 address: 3.34.191.6<br>
> Accessed through My Sql query statement.<br>

About schema<br>
![image](https://user-images.githubusercontent.com/69634389/159871287-9cc3bae1-7133-4c38-b5f0-a79c7eeb63cf.png)<br>
model_obj_database: Stores the link where the 3d file (.obj) is saved and the model name.<br>
  > This is a table that stores model information under a name that can be easily recognized by users.<br>

anchor_model_database: Creates a modelID value to distinguish between the information of the 3D file and the duplicate 3D file in the anchor ID, which is a unique value of the content.<br>
  > This is a table to classify the same model in one content.<br>
  > Create a unique ID for the model in the content upload platform<br>

model_status: Matches xyz coordinates with rotation and scale values to ID, which is the unique value of each object model, and stores it.<br>
  > To calculate the relative coordinates of the model that change according to the actual world location coordinates of other devices, store the relative coordinates of the model's host<br>


# d) Entire Structure
![structure](https://user-images.githubusercontent.com/68338919/158006693-65d81c4c-ec64-4f5c-ba78-56da3b123606.png)

The contents provider places the 3d models in the desired position.

The models placed are divided into content names and uploaded to the server.
Save through MySQL query according to each table.

Host creates Anchor, a virtual space mark suitable for the real world, and brings up content based on this.
You can experience the same thing as a real object through interactions such as rotation, movement, and enlargement of objects on the host.

By observing the interaction of these hosts, the Client can share the same experience as the host.
