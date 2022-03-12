# a) Upload platform

## Installation Environment
### Tool


### Device Spec

## Library & api
### Requirement

## Implement
### Logic
### Function & Feature


# b) Application
![capture](https://user-images.githubusercontent.com/68338919/158004917-7eddacc8-13c0-4479-b012-a8e33d668473.png)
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
Visual Studio 2019

Unity 2020.3 (Android Build Support, UWP Build Support, Windows Build Support(IL2CPP))<br>
>**Packages**
 - ASA SDK Core 2.10.2
 - ASA SDK for Android 2.10.2
 - ASA SDK for Windows 2.10.2
 - Mixed Reality OpenXR Plugin 1.0.0
 - MRTK Foundation 2.7.2
 - MRTK Standard Assets 2.7.2
 - AR Foundation 4.1.7
 - ARCore XR Plugin 4.1.7
 - OpenXR Plugin 1.2.8
 - TextMeshPro 3.0.6

# c) Database

# d) Entire Structure
![structure](https://user-images.githubusercontent.com/68338919/158006560-fdaac50e-e59f-4693-856c-c92573a9a276.png)


The contents provider places the 3d models in the desired position.

The models placed are divided into content names and uploaded to the server.
Save through MySQL query according to each table.

Host creates Anchor, a virtual space mark suitable for the real world, and brings up content based on this.
You can experience the same thing as a real object through interactions such as rotation, movement, and enlargement of objects on the host.

By observing the interaction of these hosts, the Client can share the same experience as the host.
