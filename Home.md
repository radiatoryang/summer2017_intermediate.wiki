- class Slack https://summer2017nyugamedev.slack.com/

### GIT COLLABORATION PROCESS
how to share and sync your files across your group

1. Commit your current work on [your local branch] (or, GitKraken will auto-stash it for you, you can always grab your files later)
2. Right-click on your remote ("origin" or "github") in the left sidebar, select `"Fetch"`... this will update your main view so you can see if there's recent updates
3. Right-click on `[REMOTE]/master`, select `"Merge [REMOTE]/master into [your local branch]"` -- **BE CAREFUL, DO NOT SELECT "Merge [your branch] into master", THAT'S THE WRONG WAY AROUND**
4. Merge Conflicts may appear! Click on the merge conflicts and resolve them... you usually need to pick between the version in [your branch] or the version on [remote/master]. ** DO NOT CLICK "RESOLVE CONFLICTS" UNLESS YOU'RE GETTING GITKRAKEN ERROR MESSAGES FOR A SPECIFIC FILE **
5. Make sure the merge-commit is finished (click `Commit and Merge` at the bottom when you're done)
6. Now, if GitKraken made an auto-stash, you can right-click on the stash and select `Pop Stash` to retrieve your files from before, and merge them back into your branch... there may be new merge conflicts here too, so resolve them like in steps 4+5... after you resolve them, commit your files
7. Push [your branch]
8. Create a new Pull Request on GitHub.com, it should have a green checkmark that says "OK to merge automatically"
9. Ask a group member to review your PR. NEVER APPROVE YOUR OWN PR!!!

<!-- (commented out for second half of semester)
### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire build subfolder that Unity produces (NOT THE PROJECT FOLDER! the build subfolder should have an index.html file in it)..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public" and the copy the URL in your browser's address bar)
-->

***
HOMEWORK GOES BELOW HERE
***

## FINAL PROJECT DELIVERABLE due August 14 (Monday) at 11:59 PM EST
- this is a "STUDY"!... it's OK if it's incomplete, it's OK if you didn't fully finish, it's OK if it has bugs or if the game breaks!! you hopefully learned a lot from it
- try to have a functional "core" working, at least! you don't need fancy menus or end screens
### ONE PER GROUP: an itch.io page
- 3 screenshots
- 1 paragraph description about what this project was / what you all generally learned from it
- Windows and OSX builds
### EACH STUDENT: DM me a post-mortem over Slack...
- Paragraph 0: give an example of a C# code task, a 3D asset task, and a Unity tuning task that you did
- Paragraph 1: what went "right"?
- Paragraph 2: what went "wrong"?
- Paragraph 3: how does this affect your approach to game development?

***
**Doom 1:** https://spltsecnd.itch.io/robert-yangs-doom-1-simulator / https://github.com/tromlui/LesbianDoom

**SORTAHOT:** https://beckett-m.itch.io/sortahot / https://github.com/beckettm/superhot-clone


# WEEK 5B HOMEWORK, due AUG 8

### prepare for another in-class playtest on Tuesday
- integrate your systems to make a rough (but functioning!) prototype! all your core systems should be present and functional somehow! it's OK if there are bugs, it's OK if it's gray boxes and no full level... but the core game should be prototyped!!
- we will playtest in-class on Tuesday

# WEEK 5A HOMEWORK, due AUG 3

### prepare for in-class playtest on Thursday
- integrate your systems to make a rough (but functioning!) prototype! all your core systems should be present and functional somehow! it's OK if there are bugs, it's OK if it's gray boxes and no full level... but the core game should be prototyped!!
- we will playtest in-class on Thursday

***
***

# WEEK 4B HOMEWORK, due AUG 1

### devlog 04B: read "What Do Prototypes Prototype" https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-04B:-what-do-prototypes-prototype%3F

### we started final projects! complete your assigned task(s) by Tuesday
- on Tuesday, we will talk about branching / merging your work
- until then, don't push your work to GitHub yet
- IMPORTANT: WORK IN SEPARATE SCENES!!! (e.g. "MainScene_Robert" or "ControlsTest_Omar" etc)
- have progress ready to show to your group on Tuesday

***
***
   
# WEEK 4A HOMEWORK, due JULY 27

### devlog 04A: https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-04A:-polycount-report

### lab 04A: maze generator tech demo https://github.com/radiatoryang/summer2017_intermediate/wiki/LAB-04A:-proc-gen,-vlambeer-style

***
add links to itch.io players and github repos below
***
Sarah: https://octopi-with-hats.itch.io/vlambeer-style-procedural-generation?secret=97M41poUbIeroou2t6sF0GWWcHI x https://github.com/tromlui/proceduralGit.git     

Liam: https://spltsecnd.itch.io/generatormeister / https://github.com/liamjkelly/Procedural-Generation-Maze

Akash: https://ar3451.itch.io/procedural-level-generation
https://github.com/ar3451/Procedural-generation

Detmarson: https://detmarsontsao.itch.io/hw4?secret=Y4mY4AC0IHEADD7MFBU0QK0gPrA
https://github.com/Reapeth/HW4

Audie: https://chortletortle.itch.io/robert-yang-made-me-generate-this x 
https://github.com/chortletortle/robert-yang-made-me-do-this-generator

Jeremy:https://itch.io/game/edit/162132#published
https://github.com/je1067/ProceduralGen_test

**Beckett:** https://beckett-m.itch.io/island-generator / https://github.com/beckettm/island-generator

Omar https://omardir.itch.io/simply-cool-dungeon-generator?secret=VbrHEqQc6Ct2fJbvNHbQ2ZCUk
https://github.com/Tonic720/Level_Generator

Anthony: https://ak6894.itch.io/generator-hw-incomplete 
 https://github.com/ak4794/generator-hw

Jack: https://lankleg.itch.io/procgen
https://github.com/jackwax/Week05Pathmaker

# WEEK 3B HOMEWORK, due July 25

## TURN IN YOUR MIDTERM PROJECT
- I've created a "game jam" to coordinate our midterm projects, you must "join" the jam and add your project https://itch.io/jam/nyu-summer2017-midterm
- your midterm game: must have at least 3 Maya models in it, must be playable, and must have an ending
- your midterm game page must consist of: (a) webGL player, (b) a "cover image" screenshot, (c) 2 paragraphs of text... first paragraph is a short game description, and why you chose that game concept... second paragraph is about what was fun / not fun, or easy / hard to do in Unity, and reflecting on your work process

***
turn in your project via the Itch.io jam https://itch.io/jam/nyu-summer2017-midterm
***

# WEEK 3A HOMEWORK, due July 20

## INSTALL: Substance Painter
- free version for students... it may take a day for them to validate your status? do this ASAP https://www.allegorithmic.com/buy/education
- it's pretty intensive for most laptops, don't get your hopes TOO high

## DEVLOG 3A: prototyping your midterm project
- https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-03A:-plan-your-midterm-project
- do this BEFORE starting work in Unity

## DEVELOP: a simple "toy" prototype for your midterm
- make a simple test level that shows all the main systems of your game
- player movement should be done
- core mechanic should be functional
- gameplay object should be functional (enemy? powerup? collectible?)
- build out to webGL, link to your GitHub repo too

***
add links to your early WebGL prototype + your github repo
***
Detmarson: https://detmarsontsao.itch.io/midterm-prototype?secret=Su4Q2992dRVMcyEMIxzkgtjmug
https://github.com/Reapeth/InterGameDev-Midterm-Prototype

Audie: https://chortletortle.itch.io/belly-rubbing-prototype
https://github.com/chortletortle/belly-rubbing

Jeremy: https://je1067.itch.io/summer2017-midterm-demo
https://github.com/je1067/MidtermDemo

Liam: https://spltsecnd.itch.io/midterm-project-dodge-the-fangirls 
https://github.com/liamjkelly/Midterm-Project

Sarah: https://tromlui.itch.io/conversations-on-the-spectrum?secret=8QUmZviNzR5PZfkAgJyTCRvXQQ0 x https://github.com/tromlui/NYUMidterm

Akash: https://github.com/ar3451/SaveTheGameboy
https://ar3451.itch.io/savethegameboy

Omar: https://github.com/Tonic720/Midterm_2017
https://omardir.itch.io/midterm-2017?secret=bNFgVVY3L1fbmrT46FmNapU6E2U

Anthony: https://ak6894.itch.io/midterm-work-in-progress?secret=BirXl5Bt15XYRWX9CFP5hyVgWUk
https://github.com/ak4794/Midterm-WIP

Raj: https://rajbasu.itch.io/midtermproj

Beckett: https://beckett-m.itch.io/midterm-prototype / https://github.com/beckettm/midterm-project


# MIDTERM PROJECT, DUE JULY 25 (TUESDAY)
- individually, make a short small AUTOBIOGRAPHICAL game inspired by some memory / moment of your life
- character-based game (move a character around in a world) with 1 core mechanic (you decide)
- in Maya: 
    - make 1+ "character assets" (a person? a dog?)
	- make 1+ "environment assets" (a house? a tree?)
	- make 1+ "gameplay objects" (a car? a collectible? a powerup?)
- no terrain tool please + code most of it yourself, don't use Unity Standard Assets
- regularly update your GitHub repo throughout development
- export out to WebGL
- past examples: https://technical.ly/brooklyn/2017/03/16/play-17-student-games-robert-yang-nyu-game-center/



***

# WEEK 2B HOMEWORK, due July 18

## DEVLOG 02B: read 10PRINT ch. 25 "Ports" and respond https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-02B:-10PRINT-ch.-25

## develop: a Rube Goldberg machine
- 7+ phases (i.e. 7 dominos = 1 phase)
- model at least 5 things in Maya, and use Mesh Colliders on them (e.g. model a funnel, or a pipe, or a curved ramp, etc)
- include school-appropriate background music (but OK GO music is banned)
- no default Unity colors (no white cubes plz)
- write some code to let the player start it by pressing SPACE (e.g. press space to open a door, that lets a ball drop down...)
- have some kind of "finale" / "finish" using physics triggers to detect when something falls into place, e.g. ball falls into a basket and makes the text "THE END" appear... [video tutorial on triggers](https://unity3d.com/learn/tutorials/topics/physics/colliders-triggers)
- re: the camera, choose an implementation:
     - (simple) use 1 static unmoving camera that's zoomed out all the way, and can see everything happen, no code
     - (moderate) use a sequence of cameras, and use code to enable / disable cameras based on the Time.time or triggers
     - (complex) choreograph camera(s) to move / rotate at certain times based on Time.time or triggers
- an example: https://rahuljoshi.itch.io/rube-goldberg?secret=vU4FXNUHOUihZR0fQQm5tJMGc

***
add links to your WebGL player + GitHub repo below!
***
Detmarson: https://detmarsontsao.itch.io/hw3?secret=buXKiVH2MPuS2ORxHF4sc954h1w
https://github.com/Reapeth/HW3
            
Sarah: https://tromlui.itch.io/nyu3-rube-goldberg-roller-coaster?secret=zUeOEZKIWIhWUU4Mr6tUWSLs0k x https://github.com/tromlui/RubeGoldbergRollerCoaster

Liam: https://spltsecnd.itch.io/rude-goldberg-machine / https://github.com/liamjkelly/Rude-Goldberg-Machine

Beckett: https://beckett-m.itch.io/wake-him-up / https://github.com/beckettm/wake-him-up

Jeremy: https://je1067.itch.io/physics-based-rube-goldberg-machine 
https://github.com/je1067/Rube_Goldberg_Machine_2017

Omar: https://omardir.itch.io/rube-goldberg?secret=4oYBfPjypmRASw4aubAC3MSMk
https://github.com/Tonic720/Rube_Goldberg

Audie: https://chortletortle.itch.io/a-rube-goldberg-machine
https://github.com/chortletortle/student-debt-rube-goldberg

Anthony: https://ak6894.itch.io/all-star-rg-machine?secret=oNt35CoYRMHa4SSE1OdHeyx9fA
https://github.com/ak4794/rube-goddberg-hw

Raj: https://rajbasu.itch.io/rubegoldberg

Jack: https://lankleg.itch.io/rubegoldbergmachine
https://github.com/jackwax/homeworkweek3rubegoldbergmachine

          

            
           

          
***
***

# WEEK 2A HOMEWORK, due July 13

## devlog 02A: read 10PRINT ch. 10 "Introduction" https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-02A:-10PRINT-ch.-10

## complete the vector math handout (it doesn't count for a grade) but we'll go over it on thursday

## follow the GitKraken GitHub guide to upload your project to GitHub https://github.com/radiatoryang/summer2017_intermediate/wiki/GUIDE:-intro-to-GitKraken-&-GitHub-&-Unity

## develop: a 2-3 minute "treasure hunt" game
- short game about exploring a space, finding landmarks / clues, culminating in a "treasure"
- camera perspective can be 2.5D "top down" / or a "third person" mode, up to you? also, you can write camera code, OR you can just parent the camera to your player object, it's up to you

1. take 1-2 minutes to briefly sketch the entire game world... a little bit of planning will save you a lot of time
2. prototype the world in the Unity editor... roughly place landmarks / obstacles / game objects, for now just use colored cubes
3. code, test, and integrate the following systems:
    - a simple character controller that lets us move around using WASD / ArrowKeys
    - a hint system that measures the distance / player position, and offers appropriate on-screen text clues, for example:
         <pre>if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { uiText.text = "go West until the palm tree!"; }
         else if ( player.position.z < -30f ) { uiText.text = "you went too far south!"; }</pre>
    - a treasure script that lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure
4. when you are done prototyping with cubes/spheres, do an "art pass" and model these assets in Maya + integrate in-game
    - player model (could be a pirate ship? a person hunting for treasure? a UFO looking for cows to abduct?)
    - 4+ unique landmark models (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself in Maya)
    - the treasure object
- NOTE: when you replace art assets in-game, just parent the Maya models to your prototype objects, and turn off the placeholders... e.g. if you had a capsule character controller, drag your new Maya character onto the player object, then turn off the capsule's mesh renderer... there, done! do NOT remake the entire object from scratch!
- example from last semester: https://livicole.itch.io/treasurehunt

***
UPLOAD A WEBGL PLAYER ONTO ITCH.IO *AND* LINK TO YOUR PROJECT'S GITHUB REPO
***
Jeremy: https://je1067.itch.io/treasure-exercise / https://github.com/je1067/IntDev_Summer17_Treasure

Liam: https://spltsecnd.itch.io/treasure-hunt-lost-penguin / https://github.com/liamjkelly/Treasure-Hunt-Game

Omar: https://omardir.itch.io/snowman-treasure-hunt?secret=Nxm7bSjxmgrOrQsjPgbQqN8 https://github.com/Tonic720/Treasure_Hunt_Demo
  
Detmarson: https://detmarsontsao.itch.io/hw2?secret=yR0XKJCEWjOlqbOuLJ2aeuKZeg
https://github.com/Reapeth/InterGameDev

Audie: https://chortletortle.itch.io/cat-nap x https://github.com/chortletortle/interdevassignment2

Sarah: https://tromlui.itch.io/nyu-homework-2-fumblebee x 
https://github.com/tromlui/FumbleBee

David: https://rat-haus.itch.io/homework2?secret=Th8jjewX9AFEeZ5O422WjPJt5U

Beckett: https://beckett-m.itch.io/birthday-surprise | https://github.com/beckettm/birthday-surprise

https://ak6894.itch.io/hide-and-seek-treasure-hw?secret=5PVf2jppRl3ov8sz1VF7oOUtk

Jack: https://lankleg.itch.io/treasure
https://github.com/jackwax/homeworkweek2treasuregame

***

# WEEK 1 HOMEWORK, due July 11
### download and install Maya 2017 (free student edition) (https://www.autodesk.com/education/free-software/maya) and GitKraken (free personal edition) (https://www.gitkraken.com/) before class on Tuesday
### complete Intro to Code handouts 2, 3, 4, 5 ... we will go over this next week in-class, but it is NOT for a grade, just make sure you complete it to the best of your ability, so we can both gauge your comfort level with code
### devlog 01: "the door problem", read and write a short response https://github.com/radiatoryang/summer2017_intermediate/wiki/DEVLOG-01:-The-Door-Problem
### re-create an NYC landmark OR your favorite place in the city
- place at least ~150 objects (cubes, cylinders, spheres, etc.) OR spend at least 2-3 hours on building the scene (hint: remember to use Ctrl+D / Cmd+D to Duplicate objects!)
- add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
- make a custom skybox [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- add custom music (school-appropriate) [video tutorial HERE](https://www.youtube.com/watch?v=OvM5kW8PdGo)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- add a text label (what is this place?) using 3D Text / "Text Mesh"
- static camera ONLY! no player controllers or input allowed!
- build out to WebGL

***
UPLOAD A WEBGL PLAYER ONTO ITCH.IO AND LINK TO IT BELOW!
***

example of posting a link: write your name, then paste an itch.io URL: 

- (EXAMPLE) Robert: https://radiatoryang.itch.io/apollo2

- Jeremy: https://je1067.itch.io/apartment-exercise

- Liam: https://spltsecnd.itch.io/times-square

- Audie: https://chortletortle.itch.io/washington-mews

- Beckett: https://beckett-m.itch.io/nyc-location

- David: https://rat-haus.itch.io/homework-711?secret=QI16rCNDIHfDi1MK3AzphsbWP6A

- Anthony: https://ak6894.itch.io/shake-shack

- Omar: https://omardir.itch.io/nyc-landmark

- Akash: https://ar3451.itch.io/empirestate

- Detmarson: https://detmarsontsao.itch.io/hw1?secret=CfVlvXQBSuWdNkFaYSJxt4wpw

- Raj: https://rajbasu.itch.io/igdhw1rb

- Sarah: https://tromlui.itch.io/nyu-homework-1-primitives-location

- Jack: https://lankleg.itch.io/tomsrestaurant-homework-week1