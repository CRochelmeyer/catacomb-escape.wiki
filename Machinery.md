![EXcavator Logo](https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/EXcavatorLogo.png "EXcavator Logo")

# The Machinery

## Rules

<img align="right" src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/event_tiles.png" alt="Event Tiles" width="115" height="230">
<img align="right" src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/Mock-UpGamePlay.png" alt="Playing Excavator" width="142" height="227">

- The player will have a hand of 4 path cards
- By dragging and dropping, the player can create a path from the entrance to the exit
- Tiles can be placed anywhere on the board that is unoccupied by another tile
- The placement of a tile costs 2 stamina
- The player cannot rotate tiles, they must be played in the given orientation
- Once placed, tiles cannot be moved!
- Once a player has played all four cards, they get a new hand of 4
- At any time, the player can click on a tile they have already placed to move to that tile
- The player will only move if there is a connected path to that clicked tile
- Each move from tile to tile deducts one stamina due to hunger
- Moving onto a grid square with a green event will yield new mining equipment or food to replenish stamina
- Move onto a red event and the player will encounter an enemy or a trap and will lose stamina

## Mechanics

#### Randomization

<img align="right" src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/all_tiles.png" alt="All Movement Tiles" width="256" height="192">

- Each level, in terms of the entrance, exit and event tile placements will be randomly generated
- The location of the entrance will be somewhere in the top row of the grid
- The location of the exit will be in the bottom row of the grid
- The number of red and green event tiles will be between 1 to 3 for each color
- The four cards in the player's hand will be generated from 11 possible tile combinations (each having an equal chance to be drawn)

#### Mining Equipment

- The player's default equipment is a 'Bronze Trowel' with a durability of 1
- The durability is a stat that is hidden from the player
- Moving onto a green event tile, the player has a chance of collecting new mining equipment
- The new equipment will always have a durability of +1 more than their current item
- Each equipment type will have 3 states -> Bronze Trowel (1) -> Iron Trowel (2) -> Steel Trowel (3)
- The equipment will then progress to the next type -> Bronze Shovel (4) -> Iron Shovel (5) etc.
- On collection, the player will receive a message: "You have found a Iron Trowel! It feels more durable than your Bronze Trowel!"

#### Stamina

- The player has a stamina bar of 100sp (stamina points) that decreases by 1sp each time the player moves from tile to tile
- Stamina can be replenished by x amount by collecting bread
- Stamina can be reduced by encountering enemies or traps
- A trap will reduce the player's stamina by y amount
- An enemy will reduce stamina by 2y-equipmentDurability
- The replenishment and deduction amounts are dependent on the game level: higher levels will increase deductions and somewhat increase replenishments

## Software Design

<img src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/ExcModel.png" alt="UML Diagram">

Software Design Documentation
The figure provided is the domain model of our typical game level, showing the key objects within the level. We are using Unity to develop out game thus all of these objects would be accompanied with scripts to allow them to function as intended and play their role in the game. This documentation will focus on our approach to this game in terms of software and how it operates to deliver the designed game experience.

We decided to use a 2D array of a custom class Tile as our core game logic or brain and all actions would be reflected on this 2D array which will then be displayed and drawn/updated in game to represent the 2D array visually for the player.
The Tile class is a key feature in our design, it should provide necessary details for all the core aspects of the game such as movement validation methods, variables storing information of the tile itself such as entry’s, activity, occupied, ID, sprite name and board location. This will allow us to make use of the 2D array effectively for the core aspects of the game as well as providing necessary information to draw and update the game board.
The Tile class would be further expanded by having child classes for Event or special tiles.

A core aspect that is not shown in the model is the script that allows us to locate where the user wants to place tiles and determine which 2D array Tile slot it falls into, to have the array updated and then having the board updated as well. This will be the link between the game logic 2D array Tile board and the displayed board itself and a means for cross communication. This link is handled by the Draggable script, Panels script and GameLogic script.

Aspects that make use of the link between the 2d Array tile board would be the Player object to identify its located area on both the 2d array tile board and the board itself to draw and update its location. Player’s hand which are tile objects that the player drags into the board itself which is then updated on both 2d array tile board and the board itself.

That is our software approach to the game, having the visualisation of the game object and the game logic itself separated and using a link/communication between these 2 entities to operate our game.
