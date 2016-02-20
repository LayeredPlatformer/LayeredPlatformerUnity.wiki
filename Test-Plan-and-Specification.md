# Test Specifications

## Introduction
An overview of the test specifications is provided in this section. Numbering reflects the relationships to requirements document. 
#### Objectives

* Assure game mechanics function properly
 * We will test to assure that game logic is working properly, such as game state, animations, and object interaction.
* Test game play
 * Game play will be tested and evaluated to assure a quality user experience.

## Test Plan

#### Components to be tested

* Screens - 3.1
 * Gameplay screen
 * Start screen
 * Pause screen
 * Story screens
 * Credits screen
* Gameplay
 * Player abilities and movement - 3.2, 3.4
  * Basic movement
  * Jump
  * Basic attacks
  * Health and damage
  * Shadow trail
  * ShadowBlink
  * Layer jump
 * Layer system - 3.3
  * Layer visibility
  * Layer translucency
  * Layer consistency
  * Layer transitions
  * Background changes
  * Music changes
 * Enemies - 3.10
  * Movement
  * Attacks
  * Health and damage
 * Object behaviors - 3.9
  * Platform collisions
  * Pitfall reactions
  * Camera movement
 * Levels - 3.6
  * Able to get from start to finish
  * Difficulty
  * Transitions into and out of levels

#### Testing Strategy

* Unit testing
 * As assets are developed, test their behavior using Unity's 'play' function.
* Integration testing
 * During and after level building, play to test that gaps that are meant to be cross-able can actually be crossed, and that players can move through the level without becoming helplessly stuck
 * After primary level building, play to test for appropriate difficulty 
* Validation testing
 * Combined components will be tested as a whole to make sure that the whole gameplay experience is enjoyable and meets our goals for it

## Test Procedure

#### Testing Procedure 