Requirements Document Version **2**

# Requirements Document: Layered Platform Unity Project

## 1 Project Overview

The Layered Platformer project’s purpose is to create a mobile game using the Unity3D game development tool.
<br><br>
The game will be developed as a 2D platformer game with an additional "layered" depth aspect. This game will be released to the Android and Apple mobile app markets.<br>

## 2 Requirements Document Scope

This Requirements Document outlines the Functional Requirements for the Minimum Viable Product and a Semester Milestone goal.<br>

## 3 Minimum Viable Product

#### 3.1 Special screens
* 3.1.1 Start screen
 * This screen allows the user to start and exit a game
* 3.1.2 Pause screen
 * This screen appears when a user pauses the game and allows the user to resume or exit the game.
* 3.1.3 Story screen
 * This screen serves as a mechanism to move along the plot of the story.  This will primarily show dialogue and allow the user to skip it entirely.
* 3.1.4 Ending credits screen
 * At the end of the game, ending credits are shown. The start screen will then load.

#### 3.2 Player abilities
* 3.2.1 Left/right movement
 * This movement will be comparable to left/right movement abilities in standard 2D platformers
* 3.2.2 Jump
 * The player can jump when grounded.
* 3.2.3 Basic attack
 * The player can attack enemies with a basic short range and a basic long range attack.  These attacks will both be untargeted attacks that damage enemies within a certain radius.

#### 3.3 Time Layers
* 3.3.1 There are three layers
 * While the level may not always show all three layers, there will not be more than three or less than one layer at any time.
* 3.3.2 Each layer represents a time period
 * These time periods are Ice Age, Industrial, and Apocalyptic.  The details of these time periods are beyond the scope of this document.
* 3.3.3 Layers are translucent
 * Future time period layers are visible as low opacity overlays over the current layer
* 3.3.4 LayerJump
 * The player can cycle through time layers using the "LayerJump" ability.

#### 3.4 Shadow
* 3.4.1 Shadow trail
 * The player has a time shadow that trails behind his or her onscreen character.
* 3.4.2 ShadowBlink
 * The player can teleport to the layer and position of the shadow using the "ShadowBlink" ability.

#### 3.5 Introduction Level
* 3.5.1 Plot introduction
 * This level will introduce major characters and the basic premise of the game's plot (as described in 3.7)
* 3.5.2 Control tutorial
 * This level will teach the player how to use the controls and how to meet basic objectives, such as pushing buttons.

#### 3.6 Full Level
* 3.6.1 Minor enemies
 * This level will contain many minor enemies for the player to defeat
* 3.6.2 Puzzles
 * This level will have a few puzzles for players to solve using the main player abilities.

#### 3.7 Plot Summary

This game tells the story of a group of Watchers (beings that protect the sanctity of time.) The playable character and protagonist is an apprentice to the Master Watcher. This apprentice sees something wrong with the timeline on the planet Earth and decides to investigate.
<br><br>
This investigation reveals that the Watcher named Charity has altered the original timeline for selfish reasons. The apprentice follows the rogue Watcher’s clockwork minions into the past, defeats them, and encounters Charity herself. The apprentice defeats Charity and restores the timeline to its correct state.
<br><br>

#### 3.8 Cross-Platform

* 3.8.1 Android
 * This game will run on Google's Android platform and be released on the Google Play store.
* 3.8.1 iOS
 * This game will run on Apple's iOS platform and will be released on the Apple App Store.


## 4 Semester Milestone

#### 4.1 New levels

* 4.1.1 Number of levels
 * There will be 8 total levels
* 4.1.2 Final level objective
 * There will be an "End boss" to beat on each new level. This will be a Watcher, as described in requirement 4.2.
* 4.1.4 Level theme
 * Each level will be thematically related to its Watcher.  The specifics of these thematic details are beyond the scope of this document.

#### 4.2 List of new Watchers (Inspired by the 7 Virtues)

(Note: Charity is covered in the Minimum Viable Product)

* 4.2.1 Temperance Watcher
* 4.2.2 Chastity Watcher
* 4.2.3 Diligence Watcher
* 4.2.4 Patience Watcher
* 4.2.5 Kindness Watcher
* 4.2.6 Humility Watcher
* 4.2.7 The Master Watcher



