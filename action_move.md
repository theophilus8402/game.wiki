#### Example: 
    n, ne, e, se, s, sw, w, nw

#### What you see:

    You moved to the north.
    You can't do that!  You're dead!
    You can't do that, silly!  You're paralyzed!
    Ha!  There's no north to which you can move!
    As you move to the north, you bump into a wall.  Doh!
    You slowly force your way through the bushes to move to the north.

#### What other people see:
(they will see successful moves and ones where the entity bumps into something)

    Bob moves to the north.
    As Bob moves to the north, he belatedly discovers the existence
      of a wall blocking his passage...
NOTE: it might be spammy if we display every time someone bumps into something

#### Functions Needed:
* check the entities health status (dead, paralyzed...)
  * model.entity.afflictions.check_health - done
* check the existence of a tile
* get the tile
  * model.world.get_tile
* look for entities or other things that might block/impair movement
* actually moving the entity
  * model.world.move
  * removing an entity from a tile
    * model.tile.add_entity
  * adding an entity to a tile
    * model.tile.remove_entity
* displaying the msgs
  * figuring out who's nearby to see the action
  * checking if they saw the action
  * sending the msg