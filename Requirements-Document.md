# Requirements Document:   Layered Platform Unity Project

Requirements Document Version **1.1**

## 1 Project Overview

The Layered Platformer project’s purpose is to create a mobile game using the Unity3D game development tool.
<br><br>
The game will be developed as a 2D platformer game with an additional depth aspect. This game will be released to the Android and Apple mobile app markets.<br>

## 2 Requirements Document Scope

This Requirements Document outlines the Functional Requirements for the Minimum Viable Product and a Semester Milestone goal.<br>

## 3 Minimum Viable Product

#### 3.1 Summary

In order for the product to be released to the market, it needs to be a complete game. This means that there needs to be a specific beginning and end to the game. There will be a normal game interface, which includes a start screen and a pause screen. There needs to be user controls, which correctly control the movement, attacks, and special abilities of the character.
<br><br>
The game needs to include at least one attack and one special ability. This special ability will be the ability to switch between the different layers. The game needs to be able to pause. There will be dialogue telling the story that the game develops. There needs to be functionality to be able to skip different dialogue screens.<br>

#### 3.1 Story components
* 3.1.1 Game beginning
 * This explains the initial plot as described in requirement 3.6
* 3.1.2 Game ending
 * This explains the conclusion of the story as described in requirement 3.6

#### 3.2 Special screens
* 3.2.1 Start screen
 * This screen allows the user to start and exit a game
* 3.2.2 Pause screen
 * This screen appears when a user pauses the game and allows the user to resume or exit the game.
* 3.2.3 Story screen
 * This screen serves as a mechanism to move along the plot of the story.  This will primarily show dialogue and allow the user to skip it entirely.

#### 3.3 Player abilities
* 3.3.1 Left/right movement
 * This movement will be comparable to left/right movement abilities in standard 2D platformers
* 3.3.2 Jump
 * The player can jump when grounded.
* 3.3.3 Basic attack
 * The player can basic attack targetable objects to damage them.
* 3.3.4 Layer cycle
 * The player can cycle through time layers in a single direction, linearly.

#### 3.4 Shadow
* 3.4.1 Shadow trail
 * The player has a time shadow of himself trail behind him.
* 3.4.2 Shadow blink
 * The player can teleport to the layer and position of his shadow.

#### 3.5 Introduction/Tutorial Level

There will be an introduction to the game which teaches the player how to play. It will provide an overview for the different controls in the game.<br>

#### 3.6 Plot Summary

The game tells the story of a group of people who are Watchers, beings whose purpose it is to protect the sanctity of time. The main character of the game is an apprentice to the Master Watcher. This apprentice sees something wrong on the planet Earth and begins to explore further.
<br><br>
This exploration reveals that one of the Watchers has taken it upon himself to alter the original timeline, changing things wherever he goes. The main character follows the Watcher’s clockwork minions into the past (where he will then proceed to fight against them in search of the Watcher responsible for the alterations in the timeline), ultimately coming across the Watcher of Charity. The main character then fights with the watcher.
<br><br>
As the main character wins the fight, he decides to either spare or kill the former ally, at which point the events that Watcher altered revert back to normal.
<br><br>
#### 3.7 Ending Credits

At the end of the game, the ending credits are shown. Afterwards, the start screen loads and the user can choose to play a new game.<br>

#### 3.8 Cross-Platform

This game will be released to both the Android and the iOS markets. This will allow a variety of users to download and enjoy playing the game.<br>

## 4 Semester Milestone

#### 4.1 New levels

* 4.1.1 There will be 8 total levels
* 4.1.2 There will be an "End boss" to beat on each new level.
* 4.1.3 Each end boss will be a Watcher, as described in requirement 4.2
* 4.1.4 Each level will be thematically related to its Watcher.  The specifics of these thematic details are beyond the scope of this document.

#### 4.2 List of new Watchers (Inspired by the 7 Virtues)

(Note: Charity is covered in the Minimum Viable Product)

* 4.2.1 Temperance Watcher
* 4.2.2 Chastity Watcher
* 4.2.3 Diligence Watcher
* 4.2.4 Patience Watcher
* 4.2.5 Kindness Watcher
* 4.2.6 Humility Watcher
* 4.2.7 The Master Watcher


