![EXcavator Logo](https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/EXcavatorLogo.png "EXcavator Logo")

# The Machinery

## Rules

<img align="right" src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/event_tiles.png" alt="Event Tiles" width="115" height="230">
<img align="right" src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/Mock-UpGamePlay.png" alt="Playing Excavator" width="142" height="227">

- The player will have a hand of 4 path cards
- By dragging and dropping, the player can create a path from the entrance to the exit
- A legal placement is when each tile as at least one connected path to the entrance
- The player cannot rotate tiles, they must be played in the given orientation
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
- The location of the entrance will be somewhere in the top two rows of the grid
- The location of the exit will be in the bottom two rows of the grid
- The number of red and green event tiles will be between 1 to 3 for each color
- The four cards in the player's hand will be generated from 11 possible tile combinations (each having an equal chance to be drawn)

#### Mining Equipment

- The player's default equipment is a 'Wooden Trowel' with a durability of 1
- The durability is a stat that is hidden from the player
- Moving onto a green event tile, the player has a chance of collecting new mining equipment
- The new equipment will always have a durability of +1 more than their current item
- Each equipment type will have 3 states -> Wooden Trowel (1) -> Bronze Trowel (2) -> Steel Trowel (3)
- The equipment will then progress to the next type -> Wooden Shovel (4) -> Bronze Shovel (5) etc.
- On collection, the player will receive a message: "You have found a Bronze Trowel! It feels more durable than your Wooden Trowel!"

#### Stamina

- The player has a stamina bar of 100sp (stamina points) that decreases by 1sp each time the player moves from tile to tile
- Stamina can be replenished by x amount by collecting bread
- Stamina can be reduced by encountering enemies or traps
- A trap will reduce the player's stamina by y amount
- An enemy will reduce stamina by 2y-equipmentDurability
- The replenishment and deduction amounts are dependent on the game level: higher levels will increase deductions and somewhat increase replenishments

## Software Design

<img src="https://github.com/CRochelmeyer/catacomb-escape/blob/master/WikiImages/uml_class_diagram.png" alt="UML Diagram">