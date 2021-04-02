# MOBA_Manager Design Document

## Overview
This project seeks to emulate games like Football Manager but for MOBAs. Since this is a personal project, we'll tighten the scope to focus just on the actual simulation of the game using intelligent agents. The premise of the game will be to simulate competitive MOBA environments from the perspective of a coach watching a match.

**Premise:** User plays as a coach of a MOBA esports team

**Goals:**
* Create agents capable of functionally playing a competitive game with teammates
* Allow expression of agents' personality traits through decisions
* Allow player to give advice/priorities/etc before game to guide the agents

**Requirements:**
* Base game logic must be entirely separated from AI logic, agents must be able to plug in and play no matter the scenario
*

**Challenges:**
* Perform complex AI decision making in a performant manner
* Create AI systems sophisticated enough to intelligently play a complicated teamwork-oriented game
* Design a MOBA with enough sophistication to be strategically interesting, but not so much that the user will have difficulty understanding

**Strategy:**
* Use Unity DOTS to facilitate efficient code architecture and run complex systems very quickly
* Combine multiple AI architectures to create layered AI systems
* Use utility theory to allow dynamic context evaluation

## Gameplay Loop

## Game Design

The game will be themed around mythical creatures/figures, with a greco-roman concentration but limited direct references.

## Code Systems

### System Enumeration
* MOBA
  * Combat
  * Manager
* AI
  * Towers
  * Minions
  * Agents
* Rendering
  * Map Geometry
  * Agents
  * Projectiles
  * VFX