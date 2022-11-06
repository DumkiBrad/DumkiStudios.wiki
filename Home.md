# Game Design Document


# Introduction
This document specifies a design for the gameplay of a game with the project code name "Project C4". It is based on elements discussed in various meetings held regarding 'Bomberman' style games. 

## Scope
This document is intended to be read by programmers, artists and producers involved in the design, implementation and testing of Project C4.

# References
# Target System
# Development System
## Software

# Specification
## Concept
The aim of Project C4 is to produce a fun, addictive and fast paced bomber themed game which uses a novel graphics method. 

## Story
### Setting
There are two options for game setting. It will be set in a persistent world with cycling maps in campaign format. Alternatively, there will be random map themes. 

## Game Structure
The map will generally stay the same, incorporating breakable and non-breakable environments. 
## Players
The game will be playable by multiple players across a network or by one player on a standalone PC. Peer-to-peer servers will be available(?) to facilitate multiplayer. 

## Action
Players will be able to run in linear fashion around the map. The player is able to drop bombs to destroy the environment and other players. 

## Objective
The objective of the game is to be the last player standing.
 
## Graphics
### Landscape
The landscape will be viewed from directly above, with perspective. Different scenes are possible, e.g. urban, countryside, seaside, fantasy, underground, etc. The landscape will be built from 64x64x64 pixel blocks, which are drawn with a texture map for each visible face. 

The screen will scroll left/right/up/down as the player's character moves so that it is kept approximately centred. 

The screen will zoom to different levels automatically depending on the action. For example, it will zoom out as there are larger explosions. 

# Gameplay
## World
The playing world will be relatively small - a single screen. There is destructible and non-destructible environment. 

## Landscape
Landscape is fairly fixed, however destructible elements can be removed. 

## Control
## Physics

# Front End
## Intro
## Menus

# Development Tools
## Editor

# Team

# Timeline



