# Design Document

Layered Platform Unity Project

## Document Scope
This Design Document provides design guidance for the the full project (both Minimum Viable Product and a Semester Milestone goal). The engineering team will use the guidance in this document to produce a product that meets the standards described in the Requirements Document for this project.
<br><br>
Each design section is referenced by its corresponding requirement number.  This document uses Version 2 of the Requirements Document.

##Screens

This game will have several distinct screens. Each of these screens has a distinct UI, though the design (fonts, etc) should be consistent between screens.
<br><br>
The behavior of this game can be represented as a state machine, with several screens representing these distinct states. The game will be in one state at a time, and transitions between these states are governed by a set of finite behaviors. The possible path through the use of this app is as follows:
<br><br>
(Add image here)
<br><br>

The screens above are now described in detail, along with mock-up designs created using stock images.

#### (Requirement 3.1.1) In-game screen 

(Add image here)

<br><br>

This is the screen that will show during actual gameplay. The player will be able to see the immediate surroundings of the character. The camera will automatically follow the character as he navigates the level. This screen will provide the player with the following controls:

1. Transparent joystick at the bottom left for character movement. The player will be able to move their thumb on this joystick, and by so doing control the direction in which the character moves on the screen, as well as their speed. Moving the joystick at an upward angle should cause the character to jump, and the character should stop moving as soon as the player removes their thumb from the joystick.
1. Character abilities will display on the bottom right. These abilities will gray out when on “cooldown” and not available for use. Coloration should return to these abilities when they are ready to be used again. New gears will be added when new abilities are learned.
1. The top left of the screen should contain health information, displayed as gears. Empty gears can be used to show health that is not currently available. This health should flash when the character is damaged, showing that the health total has decreased.
1. A pause button at the top right of the screen, which when used transitions the game into the “paused screen” state.
1. These controls are all overlaid on top of the “game world,” remaining constant in their position and relation to each other as the character moves.
1. This screen will have a “right/left handed mode”, which switches the position of the joystick and player abilities but maintains everything else.

#### (Requirement 3.1.2) Start screen

(Add image here)
<br><br>
This screen is displayed as the game opens, and greets players each time they return to the app. It contains a few different menu options, each of which transitions the user to a different screen, depending on the option selected. These menu buttons should be located at the bottom of the screen, and be sized large enough that they display well even on low-resolution screens. The remained of the screen can contain an image, perhaps a large image of the main character. The menu options required are:

1. New Game: When used, this button immediately creates a new, empty save-state, then transitions the user to the in-game-screen to begin gameplay.
1. Load Game: When used, this button presents the user with a list of previous save-states created during gameplay. Touching any one of them loads that state and transitions into the in-game-screen to begin gameplay.
1. Settings: When used, this button transitions the player to a settings window in order to alter the game’s settings.

#### (Requirement 3.1.3) Pause screen

(Add image here)

This screen appears whenever the game is paused. When activated, all actions, time, and gameplay is suspended, removing all the interface items of the in-game-screen. This screen applies a simple blurring effect to the game in progress, allowing players to see their progress while simultaneously focusing on the menu options available to them in this screen. Game music and sounds will suspend while the game is paused. The options available to a player on the paused screen are:

1. Resume: Exits the pause screen and returns to the in-game-screen at exactly the point the player was in when gameplay was suspended.
1. Settings: Transitions into the settings screen without ending suspended gameplay. In this way, the player can alter game settings while playing. When they are done changing their settings, the player will return to this screen instead of the main menu.
1. Save and Quit: When used, this option saves the current save state, then ends gameplay and returns the player to the main menu. Unlike the settings screen, a player who uses this button must re-load the game, they cannot resume play immediately from the transitioned screen.

#### (Requirement 3.1.4) Story screen

(Add image here)

The story screen is a narrative device for the game, allowing narration, dialogue, and other text to play. When this screen opens, a blur effect is applied to the current gameplay window, similar to the effect that appears during the pause screen. Like the pause screen, game progression is suspended until the user exits this screen. This screen must contain the following items:

1. Two places for images, one on each side. These show portraits for the character you’re talking to, and your own character.
1. An auto scrolling text area in the center.  Pressing the text area causes the scroll speed to increase, but does not skip it. 
1. A “skip” button below the text area. This causes the user to leave the story screen and return to the in-game screen immediately.

Once the text has scrolled off the screen or the user presses the “skip” button, the game transitions back into the in-game-screen and in-game time resumes.

#### (Requirement 3.1.5) Ending credits screen

(Add image here)

This screen displays once gameplay is complete. In addition to scrolling text containing the game creators and contributors, an image displays in the background, and music plays over the scrolling text. Tapping the screen twice skips the credits. Either when the credits are skipped or they finish scrolling, the game transitions to the main menu.

## Player Attributes