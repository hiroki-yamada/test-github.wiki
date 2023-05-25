
# System Requirements [#SystemRequirements]

The SIGVerse system requires Unity 3D on Windows. The developer team has confirmed the system feasibility based on Windows 10 64 bit version.

It is strongly recommended satisfying the [Unity System Requirements](https://unity3d.com/unity/system-requirements).

**Unity Editor**  
![Unity Editor](./images/UnityEditor.png)

# Environment Setup
## Installation of Unity 3D

1. Open [Unity Hub download page](https://unity3d.com/get-unity/download).
1. Click [Download Unity Hub] to download and install the Unity Hub.
1. Open [Unity download page](https://unity3d.com/get-unity/download/archive).
1. Click [Unity 2021.x]->[Unity 2021.3.3f1]->[Unity Hub] to install Unity using Unity Hub.   
(There is no need to add modules on the add module window)
1. Click the human icon at the top right of Unity Hub and click [Sign in].
1. Create a Unity account and sign in.


## Download of SIGVerse Unity Project

1. Open [SIGVerse GitHub page](https://github.com/SIGVerse/unity_project).
1. Download the zip with [Code]->[Download ZIP] and unzip it.   
However, if the file path is too long, you may not be able to unzip or run the Unity scene.   
Please unzip it to a short directory such as "C:\SIGVerse".
1. Change the folder name from "sigverse_unity_project-master" to "sigverse_unity_project".


## Opening the Unity Project

1. Click [Projects]-[ADD] in Unity Hub.
1. Select the downloaded Unity project ([sigverse_unity_project]->[SIGVerseProject]) and click the [Select Folder] button.
1. Click [SIGVerseProject] in the project list.



# Example Scenes without ROS
## Execution of Unity Scene [#open_scene]

Please execute the following steps for the Unity example scene.

1. Open the SIGVerse project in Unity.
1. Double-click [Assets/SIGVerse/ExampleScenes/xxxxx/yyyyy(.unity)] on the [Project] tab to open the target scene.
1. Click the play button at the top center of the Unity to play the scene.

## Example Scenes

- [[Control of a human avatar by keyboard|ControlOfAHumanAvatarByKeyboard]]
- [[Record and Play Character Movement (Save to Text file)|RecordAndPlayCharacterMovements_Text]]
- [[Record and Play Character Movement (Save to MySQL)|RecordAndPlayCharacterMovements_MySQL]]


# Example Scenes with ROS

Execution of examples using ROS is explained on [[here>Tutorial using ROS for ver.3]].
