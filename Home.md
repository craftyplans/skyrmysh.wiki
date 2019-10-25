# Use Cases

## Game Master - Sky Combat Aid

As a Game Master, I want a way to get all the players to pick their cards during combat at the same time.
I want to give them a fixed amount of time to pick their cards through a mobile interface.
When time is up, their cards are fixed, and are sent back to me so I can resolve the turn.

## Gamer - Single Player Experience

As a Gamer, I want to be able to play a single-player adventure, building a Sky character while defeating adversaries in combat. The adventure should have some story to it.

## 

# Architecture

## Data Standards/File Formats/APIs

For interaction between different Sky clients and services, as well as persistence of data and export for tabletop gaming experiences, there need to be standard data/file formats for data transfer.

These could be validated subsets of JSON or YAML.

### Character Sheet

A Character Sheet represents a single character.

Fields:
 - Name
 - Core stats (STR, AGL, MND, SOL)
 - Level
 - Derived stats: HP, SP
 - ...

### 

###

###

## Software

### Skyrmysh

- Sky combat GUI
- Single player game experience
- AI agents
- Narrative text for setting up encounters
- Flavor text for actions

### Sky Tabletop 

[Eric's idea]

Combat sessions with multiple players and GM.
Synced simultaneous card drawing turns.
All on mobile.

Special screen for GM to manage NPCs.

### Sky-Engine

https://github.com/panicky-robot/sky-engine

- Store character sheets
- Authenticate to access
- Manages campaigns
- Manages combat sessions