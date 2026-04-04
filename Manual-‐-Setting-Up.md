## Installation

### From Zip File
1. Extract the folder "CombatSystemSystem" from the Zip file.
2. Drag the extracted folder into your Unity project's "Assets" folder.
3. Create two new Physics Layers named "Hitbox" and "Hurtbox".

## Setting up an Actor
Every unique actor (be it a playable character, NPC, or something more abstract like a trap or breakable box) you want to work with this system will require a bit of setup. Depending on application, they might need some or all of the components set up for them.

For instructions on how to set up each component, go to [Setting Up an Actor](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up-an-Actor)

## Creating a Move
Moves are what this system is built to use. They are a combination of Animation, Hitbox, and Damage data that are passed through the Mono Behaviour components in the scene.

Moves are stored in Movesets, which are just a list of MoveData. Multiple different actors can make use of the same Moveset and MoveData, but they should have the same Animation Avatar or else you may run into problems.

For instructions on how to set up a move, go to [Setting Up a Move](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up-a-Move)