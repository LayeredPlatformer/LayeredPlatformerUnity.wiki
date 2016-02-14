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