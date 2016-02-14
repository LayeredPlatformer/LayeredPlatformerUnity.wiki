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
