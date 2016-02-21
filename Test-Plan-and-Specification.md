Layered Platformer Unity project

## 1 Introduction
An overview of the test specifications is provided in this section.

Each section references a requirement number. This document references [Version 2 of the Requirements Document](Requirements-Document-(Version-2)).
### 1.1 Objectives

* 1.1.1 Assure game mechanics function properly
 * We will test to assure that game logic is working properly, such as game state, animations, and object interaction.
* 1.1.2 Test game play
 * Game play will be tested and evaluated to assure a quality user experience.

## 2 Test Plan

### 2.1 Components to be tested

* 2.1.1 Screens - 3.1
 * Gameplay screen
 * Start screen
 * Pause screen
 * Story screens
 * Credits screen
* 2.1.2 Gameplay
 * 2.1.2.1 Player abilities and movement - 3.2, 3.4
    * Basic movement
    * Jump
    * Basic attacks
    * Health and damage
    * Shadow trail
    * ShadowBlink
    * Layer jump
 * 2.1.2.2 Layer system - 3.3
    * Layer visibility
    * Layer translucency
    * Layer consistency
    * Layer transitions
    * Background changes
    * Music changes
 * 2.1.2.3 Enemies - 3.5
    * Movement
    * Attacks
    * Health and damage
 * 2.1.2.4 Object behaviors - 3.6
   * Platform collisions
    * Pitfall reactions
    * Camera movement
 * 2.1.2.5 Levels - 3.6
   * Able to get from start to finish
    * Difficulty
    * Transitions into and out of levels

### 2.2 Testing Strategy

* 2.2.1 Unit testing
 * As assets are developed, test their behavior using Unity's 'play' function.
* 2.2.2 Integration testing
 * During and after level building, play to test that gaps that are meant to be cross-able can actually be crossed, and that players can move through the level without becoming helplessly stuck
 * After primary level building, play to test for appropriate difficulty 
* 2.2.3 Validation testing
 * Combined components will be tested as a whole to make sure that the whole gameplay experience is enjoyable and meets our goals for it

## 3 Test Specification

### 3.1 Testing Procedure 

#### Unit tests
* 3.1.1 Screens
 * 3.1.1.1 - Game screen
   * Will be tested as it is constructed to see if components are in place and functioning properly. As much as possible, one set of components should be tested before another is added.
    * Includes testing of pause feature and other buttons.
    * For mobile versions of game, includes the control stick feature.
 * 3.1.1.2 - Start screen
   * Test that all menu buttons behave properly.
    * Not much unit testing for this, most of its features are integration level, as buttons all navigate to other screens.
 * 3.1.1.3 - Pause screen
   * Test buttons for proper behavior
    * Test settings menu behavior
 * 3.1.1.4 - Story screen
   * The scroll and skip actions will both be tested, as well as the default printing of text.
 * 3.1.1.5 - Credits screen
   * Test for scroll and skip behavior.
    * Test exit behavior after either a skip or reaching the end of the text.   
* 3.1.2 - Assets
 * 3.1.2.1 - Player
   * 3.1.2.1.1 - Movement
     * Test for proper horizontal movement, including speed and momentum, when changes to the player asset are made by using the play button.
    * 3.1.2.1.2 - Jump
      * Test for proper vertical movement, including jump height and jump and fall speed, when changes to the player asset are made by using the play button.
    * 3.1.2.1.3 - Attacks
      * Test both the short range (left click/tap) and long range (right click/swipe) attacks by using play feature after relevant changes are made to the player or to the weapons.
    * 3.1.2.1.4 - Health and damage
      * Using the play feature and the console, test that the damage animations and health monitoring behave as expected at different intervals.
 * 3.2.2 - Layers
   * 3.2.2.1 - Layer translucence
     * Examine both in the development window views and the play function to make sure that visibility behaves properly
    * 3.2.2.2 - Layer jump
      * Test for proper layer switching behavior while using the Play feature.
 * 3.2.3 - Shadow
   * 3.2.3.1 - Shadow trail
     * Tested along with movement above. Ensure proper behavior, including correct follow time.
    * 3.2.3.2 - ShadowBlink
      * Using play feature, test ShadowBlink behavior in multiple situations, including during jumps and falls.
 * 3.2.4 - Enemies
   * Enemies will be tested in much the same way as the Player; see movement, attacks, and health and damage in Player section above. This applies to both basic enemies and bosses.
 * 3.2.5 - Other assets
   * 3.2.5.1 - Terrain
     * Platform prefabs shall be tested both by examination and with the play feature to ensure that collision boundaries and other behaviors are as desired.
      * Fatal open spaces such as pits shall be tested for proper death triggers using the play feature.
    * 3.2.5.2 - Background
      * Tested along with layer behaviors above.
    * 3.2.5.3 - Music
      * Level music behavior will be tested along with layer behavior in the play feature.
       * Menu and other music will be tested along with the respective screens or events.

#### Integration and level testing
* 3.3 - Screens
 * Screens will be tested for proper transitioning between them, as each of them has at least one button that triggers a transition to another screen.
 * Main screen will be tested in conjunction with the Player to make sure that all Player instructions function as intended, that health monitoring is properly synchronized, and that the camera behaves as desired.
* 3.4 - Level tests
 * Levels will be tested in pieces and in their entirety to test for proper Player and Enemy behavior and interaction, proper terrain behavior, layer transitions, and overall playability. 

#### Validation testing
* 3.5 - The entire program will be tested, following various paths, including quitting immediately, quitting mid-level, and consecutive sessions, including playing again after quitting a level, playing after a game over, and playing after successful completion of the level.