Our game will be made using:
1. C# coded scripts: is the core for both user enabled actions and internal functions

1. NUnit, XUnit, MSTest, Unity Test Framework: used to do unit tests on C# Unity scripts

1. YAML .NET for processing YAML files in C#. This will be used for saving and loading player save files.

1. Unity Scripting API: Used for code interactions with the Unity Game Engine

1. .Unity Free Assets: used for sprites and backgrounds

1. Unity Game Engine: The general development space for the game
     * Text Mesh Pro: built into the Unity Engine, will be for text additions and formatting

Our game’s build and package managers are built into the Unity Engine. Virtual machines will not be used during development as the operating computer’s image won’t be affected. To deliver a binary to testers, we will build the project into an executable through Unity. It will maintain state in memory and in save files.



Who’s doing what <br>
Miles : Characters scripts and  items scripts <br>
Ian: File management, Floor Generation <br>
Lance: Bosses, UI (moving between screens) <br>
Jonathan: Procedural Room Generation <br>
Nick: AI of Basic enemies ( movement patterns, attack moments), Traps detection and creation. <br>

![](https://user-images.githubusercontent.com/59876201/137242503-40eb5d5a-25b0-44b8-8071-fb97a304d5a0.png)
* The image above is the overall game architecture and the hierarchy of management systems that we will be implementing.


![](https://user-images.githubusercontent.com/59876201/137240657-7f884529-ac5d-4021-a887-a9eefae4a9c7.png)
* The image above describes the general structure of the code that will procedurally build the rooms for our game. The A* is a potential algorithm method that we may use.

![](https://user-images.githubusercontent.com/59876201/137240795-70942a45-dc62-49e7-b5b3-810518d8ff51.png)
* The image above describes the general structure of game scenes ([views](https://github.com/SCCapstone/Bootymeat/wiki/Main-Menu)) that will be implemented.

![](https://user-images.githubusercontent.com/59876201/137240808-3d68058c-c5e4-4934-b357-0e8abbcf032e.png)
* The image above describes the general structure of how user save file management will be handled.

![](https://user-images.githubusercontent.com/59876201/137242438-f36fa941-ca34-4aa8-aaff-e13828c73adf.png)
* This screen shows the code methods that will be implemented for characters in our game. It ranges from playing characters, enemies, and bosses. Not all fields are filled in as the specifics of each individual enemy and boss have not been decided yet.





