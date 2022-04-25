## 24 - 25 Apr
* Wrote many tests for the Floor Generator
* Organized script for final demo video

## 17 - 23 Apr
* Fixed total time tracking and saving issue
* Helped set up Github Pages website

## 10 - 16 Apr
* Labeled remaining incoming QA Issues
* Discussed timeline for getting remaining milestones done in a timely manner

## 3 - 9 Apr
* Got QA group's project running on my computer
* Did a little bit of testing and created 2 issues with bugs I found

## 27 Mar - 2 Apr
* Implemented unlocking achievements, showing a popup to the player once unlocked.
* Fixed the saving of achievements, number of runs and wins, and fastest time.
* Added ability to see achievements from the pause screen.
* Added current room layout to minimap
* Fixed Pathfinding
* Added Release for RC1

## 20 - 26 Mar
* Made minimap follow the camera
* Confirmed that winning a run is recorded in the save file.
* Added quit game button to the pause menu

## 13 - 19 Mar
* Met to discuss any progress/difficulties.

## 6 - 12 Mar
* Did nothing during Spring Break

## 27 Feb - 5 Mar
* Cleaned outstanding non-milestone issues that were completed
* Helped decide on RC1 Milestone Issues

## 20 - 26 Feb
* Added run retry functionality
  * If in easy mode with speedrun mode turned off, it will retry with the same seed
  * Otherwise it will start a new run with the same player class.
* Added custom seed selection functionality
* Moved on-death code from PlayerRogue class to parent Character class 
* Fixed minimap after door fix
* Uploaded tag and binaries for Beta Release

## 13 - 19 Feb
* Fixed bug where file was not saved after losing a run
* Added minimap to the gameplay screen

## 6 - 12 Feb
* Fixed the load game causes blank world bug.
* Added floor number tracker on pause screen.

## 30 Jan - 6 Feb
* Established order to work on Beta Milestone Issues and timing for working on multi-assignee issues

## 23 - 29 Jan
* Updated Testing section of Readme
* Learned how to run tests from the command line
* Made a Unit Test for the Room Generator
* Assigned Beta Milestone issues to each person
* Followed test making tutorial
* Set up Unity project for tests
* Reconfigured packages for assembly definitions

## 16 - 22 Jan
* Discussed what to implement for Beta Release Milestone
* Started learning how to do Unit and Behavioral tests in Unity

## 9 - 15 Jan
* Set up meeting time for this semester and looked over milestones for the semester

## 28 Nov - 4 Dec
* December 3rd we got a large amount of work done. Everybody came together to work on what was left.
  * I connected the Main Menu to the File Select screen, making sure the File Manager is accessible from every scene
  * I made sure that variables can be loaded from the save files
  * I fixed an issue with the pathfinding not being able to properly get the current room from the floor generator
  * I added a function to generate a new floor based on the current seed and a given floor number
  * I enabled the floor generator to generate a different random floor each time for a more unique player experience
  * After a good amount of time, I was able to find the issue with the pathfinding that caused enemies to get stuck in the middle of a room
  * I enabled file to be saved after a floor is complete
  * I got variables from the save file to load a mid-progress run
* Modified scenes to ensure the UI displays correctly
* Got a sword attack sound effect https://freesound.org/people/lmbubec/sounds/118792/
* Implemented the sound effect when the player attacks
* Made a boss
  * Boss' name displays when on screen and goes away when it dies
* Implemented the File Select screen
  * Files now show their values on the file select screen
  * Files can now be deleted on the file select screen
  * Files can now be loaded on the file select screen
* Implemented the Floor Generator
  * Using the floor layout, the exit locations needed for each room (north,south,east,west) are now generated
  * Using the exit locations, floor layout, and RoomGenerator, an array of rooms is generated based on the needs of the floor
  * The floor can currently be rendered 1 room at a time (but it is confirmed to generate the whole floor for the given seed)

## 21 - 27 Nov
* Implemented Floor class
* Implemented a floor layout generator 
  * Given a number of rooms and a seed, the method returns an integer map with a layout of the floor with room positions

## 14 - 20 Nov
* Created Floor and Floor Generation Scripts
* Created File Select screen layout as in the design page

## 7 - 13 Nov
* I made a global constants file (Constants.cs) to be referenced by any other script to consolidate code for constants across the project
* I made the file manager create a saves directory and default save files upon game start if they don't already exist
* I added input validation for the FileData constructor and FileManager methods
* I generalized some of the file manager code in case we change the number of save files
* I added documentation comments to the FileManager class and added comments about the return values of non-void functions

## 31 Oct - 6 Nov
* I added the YamlDotNet library to the Unity project
* I tested the YamlDotNet library to ensure we can save and load files
* I created the FileManager script
  * I created blank functions and classes with the names and parameters specified in the architecture page
  * I added detailed comments for each class and function
  * I made constructors for the PlayerState, GameState, and FileData classes (changed from structs to classes)
  * I made input validation for PlayerState and GameState
  * I implemented the ConvertToYAML and LoadFromYAML methods of FileData for saving and loading
  * I implemented a basic save and load function in FileManager (need to test edge cases before I can say it is complete)

## 24 - 30 Oct
* We met and discussed possible ethical, legal, and security concerns of our application
* I created the wiki pages for Ethical Issues, Legal Issues, Security Issues

## 17 - 23 Oct
* We set up the readme and base project
* I committed a change and pushed it
* I resolved a merge conflict and pushed it to main
* I fixed the location of the game files to work properly with the gitignore

## 10 - 16 Oct
* We met and discussed the libraries/frameworks used in the project
* I made the UML diagram for the File Manager
* I committed to coding the file management and floor generation features
* I proofread the architecture wiki page and made appropriate changes

## 3 - 9 Oct
* Research Milestone
  * I learned how to use colliders to modify the player character
  * I learned how to make and use Prefabs
  * I learned how to make proper wall colliders
  * I made doors that take you from room to room, moving the camera
  * I made an enemy that moves back and forth (bouncing off walls) and restarts the player at the beginning if touched
  * I created a locked door
  * I created a key that can be used to unlock the locked door
  * I made a main menu and win screen with buttons that load other scenes and quit the game
  * I fixed the rooms for the correct camera size
* Requirements Milestone
  * We ordered the list of 95 requirements
  * I moved the requirements into the GitHub Wiki page
  * I created a large handful of the Requirements issues

## 27 Sept - 2 Oct
* I helped brainstorm requirements at the meeting. Leading to a total of 86
* I accepted the Github assignment to create the [repo](https://github.com/SCCapstone/research-milestone-ianm24) for the Research Milestone
  * I learned how to import assets from Unity Asset Store
  * I created a player with a movement script

## 20 - 24 Sept
* I set up the GitHub Wiki with all the Design pages and links
* I made the designs for the Main Menu and Achievements screens in balsamiq and the Github Wiki
* I proofread the design pages and made minor changes to make them uniform with other design pages

## 12 - 18 Sept
* I drew the sketches for the following screens:
  * Main Menu
  * Settings
  * New Run Setup
* I updated the Project Description page with a list of Technologies
* We discussed some finer aspects of the game while creating the screens
  * Max 3 Save Files
  * 3 Character Types
    * Warrior
    * Mage
    * Ranger
  * Health is Heart-based (individual units rather than a bar)
  * An energy bar will be used for class-based special moves

## 5 - 11 Sept
* I suggested we flesh out the technical aspects of the project so that we have all can work on a significant portion of the code.
* I fixed the milestones page, adding the Form Teams and Source Control milestone and fixed the due date of the Proof of Concept Milestone
* I uploaded the images for the personas and made the page for User Stories and Reggie Pern
* I did some proofreading and editing on persona pages to ensure a uniform format


## 29 Aug - 4 Sept
* I set up the group chat for our team in Discord.
* I organized the time and place for the group meeting.
* I suggested us making a game in Unity as our project which ended up being chosen among other ideas.
* I set up the milestones and wiki pages for Team Organization and Project Description