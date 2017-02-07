#Enums

There are a variety of enums that are important to the game's functionality.

##`GameMode`

The `GameMode` enum represents the current state of play. It has three possible values:

####`SETUP`
The player(s) are still to place their ships before the game begins.

####`PLAYER_PLAY`
The current client's turn to play.

####`OPPONENT_PLAY`
The opponent's turn to play. When in this state, the `playerMove` function will not allow the player to interact with their grid in order to prevent turn skipping.


##`GameMode`

The `GameMode` enum represents the current type of opponent in the game. It has 2 possible values:

####`AI`
The player is playing against the computer opponent.

####`PVP`
The player is playing against another player (not yet implemented).


##`TileState`

The `TileState` enum represents the current state of a tile on the grid. It has 4 possible values:

####`EMPTY`
This is the default state of each tile. It means there is nothing occupying the tile. Any shots fired at this tile will result in a `MISS`

####`HIT`
This state represents a tile that previously had a state of `SHIP`, meaning the tile is occupied by part of a ship. The `HIT` state means a shot was fired at an occupied tile.

####`MISS`
This state represents a tile that previously had a state of `EMPTY`, meaning there was nothing occupying the tile. The `MISS` state means a shot was fired at an unoccupied tile.

####`SHIP`
This state represents a tile that is occupied by part of a ship. When a shot is fired at this tile, its state will change to `HIT`