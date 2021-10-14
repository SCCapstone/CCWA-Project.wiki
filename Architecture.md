Our game will be made using:
1. C# coded scripts: is the core for both user enabled actions and internal functions
2. NUnit, XUnit, MSTest, Unity Test Framework: used to do unit tests on C# Unity scripts
3.YAML .NET for processing YAML files in C#. This will be used for saving and loading player save files.
4.Unity Scripting API: Used for code interactions with the Unity Game Engine
5.Unity Free Assets: used for sprites and backgrounds
6.Unity Game Engine: The general development space for the game
     * Text Mesh Pro: built into the Unity Engine, will be for text additions and formatting

Our game’s build and package managers are built into the Unity Engine. Virtual machines will not be used during development as the operating computer’s image won’t be affected. To deliver a binary to testers, we will build the project into an executable through Unity. It will maintain state in memory and in save files.



Who’s doing what
Miles : Characters scripts and  items scripts 
Ian: File management, Floor Generation
Lance: Bosses, UI (moving between screens)
Jonny: Procedural Room Gen
Nick: AI of Basic enemies ( movement patterns, attack moments), Traps detection and creation

