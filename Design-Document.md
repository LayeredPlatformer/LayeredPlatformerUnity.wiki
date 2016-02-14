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
