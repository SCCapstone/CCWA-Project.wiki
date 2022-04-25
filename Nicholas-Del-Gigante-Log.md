Sept 1, 2021

We met for the first time and got introduced to each other. Established a weekly meeting time of 8:45 pm to 10:30 pm on Wednesday. Together we decided to do a procedural generated 2D video game, by voting on a set decision. I brought up two of the six decisions that we picked from.

Sept 8, 2021

We completed both the user stories and the personas. I contributed primarily to the persona of Reggie Pern and making his story fleshed out and unique from the others. It is important for the game to be accessible to people who haven't played games that way we can usher new players to play our game. Two of the user stories for Reggie Pern were spearheaded by me. At the beginning of the meeting we discussed the challenges we faced making a game and how we can implement code as the primary focus rather than art, design, etc. We came up with many principles, I brought up the idea to of the enemy intelligence and the path making of the procedural generation to make sure each level is able to be complete. 

Sept 15, 2021

We worked on designing the screens. I was unable to make it to the in person meeting due to weather, but I teleconferenced into the meeting. I helped by adding information from playing other rogue-like games previously. I brought up various opinions on how these screens should be laid out.

Sept 22, 2021

Together we had a very productive meeting. We made the screens and designs for the GUI of our game. I worked on the screen for the Tutorial and the Character Selection screen. For the tutorial, I wanted to have the controls displayed in a intuitive way. For instance the movement keys are laid out in the arrow key pattern, and the separate buttons off to the side. We also worked together to decide on a color pallet. We decided on a medieval-esque color pallet. We are continuing to work on the wiki to have the screens on it.

Sept 24, 2021

I finished the wiki pages for both the tutorial and run setup screen. I included pictures along with links to the transition-able screens.

Sept 29, 2021

As a group we brainstormed requirements and produced 86 of them. We each worked equally in coming up with them. After we had our preliminary requirements we organized them into section to better flush out what we missed or repeated. We agreed to give a week so we can add additional requirements that may be thought of outside of our meeting. Next meeting we plan to rate the requirements in order of importance. 

Oct 6, 2021
As a group we had a discussion which I lead involving the requirements and how they rank compared to each other. It was a very efficient discussion. We then added the now ranked requirements to the wiki, making them more in-depth issues to track the enhancements for the proof of concept. Finally, we added issues to cover the technical requirements for the more back end issues. 

<<4 days working on the research milestone>>

Oct 13, 2021

Together we worked on making the architecture wiki document. We discussed how we will divide up the work. I made the UML-like chart for both the Rooms and the overall game diagram that showed the interconnections to each of the other diagrams that were created by the other group members. The diagrams were generalized as it isn't known how each of the variables and classes will interact. This meeting was a longer but very productive meeting. We also had a group discussion where we established what libraries, and other similar services would be required to do our project.

Oct 20, 2021

We gathered to set up the github, we each created a merge conflict, pushed, and pull. I did the paragraph summary portion of the readme helped with other sections. I pushed the little sample game that I made to test the code pushing and the such.

Oct 27, 2021

Together we worked on and finished the Legal, Ethical, Security issues wiki pages. We had a discussion making sure we covered all of our bases on these wiki pages. I personally worked on the Legal issues Wiki page, and had the other group members proof read it. I made sure to cover the Unity terms of service which is at the upmost importance as that is the foundation of our game. 

Nov 3, 2021

We decided on what portion of the proof of concept we each were going to work on. I'm working on enemy AI and path-finding, so I started doing further research into how to apply an A* search to Unity. I plan to continue to research it after the meeting.

Nov 8, 2021

I put a time into learning about applying a grid layout and the A* algorithm in unity. 

Nov 10, 2021
We touched base together and talked about what each of us are working on and made sure each of us were doing what we should be. 

Nov 16, 2021
I've been working on the path finding for enemies, making a grid system and nodes that can easily work for implementation of the A* algorithm to translate to the actual game gui.

Nov 17, 2021
I worked on merging my Pathfinding, Grid, EnemyMovement classes to the branch work. I will work on implementing the FindPath() function to use the list of Vector3. Then use the list to move the enemies.

Nov 24, 2021
I spent a long time trouble shooting and fixing up the bugs and issues of the Pathfinding class.  I have implemented the functionality to move the enemies along the list of vector 3s in the EnemyMovement class.

Dec 1, 2021
We all met at the library to work on integrating our code together, I worked with Jonathan specifically to make sure the room map could be passed into the Pathfinding class to generate the unwalkable areas(walls and such). A lot of little things were worked on to overall make sure our individual work fit together.

Dec 1-3, 2021

We all worked on helping each other with each others bugs, I helped Jonathan with room generation. Jonathan and Ian helped me with the Pathfinding bugs. Created both a working Health kit and Stamina kit functionality where when you pick them up they heal their respective attributes. The Pathfinding when fully debugged from logic errors was a very jittery and got caught a lot so I beefed up the chasing a bit more to actually chase the player gameObject itself instead of the node the object is on. I also helped with a lot of git issues and had some myself. I also changed some of my class names and variable names to not be too confusing as compared to others code, for example I changed my Grid class to PathfindingGrid class so it won't be confused with unity in-built grid or Jonathan's room generation Grid.

Jan 19, 2022
Discussed the requirements for the beta release as well as research ways of testing. We reconvened together and planned for the upcoming semester.

Jan 26, 2022
We met together and worked on testing. Together we brainstormed how to solve and issue we were having with the testing. We also planned out what tasks we would individually work on for the beta release. 

Feb 2, 2022
We touched base together and talked about what each of us will be working on together.

Feb 6-9, 2022
I have been working on the pick ups allowing for keys to be gained from the player then started working on chests and filling them with powerups.

Feb 14-16, 2022
The days prior to our meeting on the 16th I worked on making an ensnared status effect and the Bear trap. During the meeting we worked together to resolve merge conflicts, help each other with errors. I helped miles with git issues, and Ian helped me with audio player not triggering on the Bear Trap. During the meeting I also made it so the player character has invincibility for a short period after receiving damage so the player doesn't immediately after impacting an enemy.  

Feb 20-22, 2022
Made the poisoned status effect as well as the poison spill trap.

Mar 2, 2022
We added and divided up the issues for our next release candidate 1 milestone. I assigned myself with the ranged aspect of the mage and the additions to the loss and success screen.

Mar 9-23, 2022
Worked on creating the projectiles while also working with miles to make sure the mage class can shoot them.

Mar 30, 2022
Was able to make the mage projectile shot and register hit. Me and Miles found a bug where the "wand" of the mage inherited the knife attack class causing a null reference exception.

Apr 1, 2022
Did testing on how to fix the bug of the bird enemies stopping in the middle of the screen after moving toward the center of the screen.

Apr 6, 2022
We got together online today due to the storm. We worked on doing the QA for the other teams project. We came up with a google doc to help divide the issues among us. I added one issue onto their teams github to see the format, we plan to add the issues we see in the upcoming days.

Apr 13, 2022
Got together in person to help each other create the QA issues for their project. I then spent time responding to the comments that were placed by the other team, to better clarify the issues I posted.

Apr 20, 2022
Helped miles with his issues for his, and we worked together with issue #236 as team since he worked on the player and I worked on the enemies.

Apr 25, 2022
Got together to finish off all of the remaining QA milestones and then together we worked on making the final video.