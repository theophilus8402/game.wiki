Welcome to the game wiki!

I should try to document stuff about the game.  So... here it goes!

[General](General_idea) idea of the game

[Transactions](Transactions)

[Future](Future) ideas I'd like to implement

[Artificial Intelligence](Artificial Intelligence)

[TODO](TODO)

[Completed](Completed)

Structure of the game:
* [Model](Model) - This is where I have the back-end structures of the game.
  * [World](World) - Contains tiles/regions/entities
  * [Tile](Tile) - Tile structure (what ever can go into the tile)
  * [Entity](Tile) - I have a feeling this is going to be big...
    * [Nearby](Nearby) - Who's nearby (determining things like who sees a msg or if they are in range to hit
    * [Status Msgs](Afflictions)
* [Control](Control) - The brains of the operation
  * [Actions](Actions) - stuff different entities can do
* [View](View) - Displaying stuff and things.
  * [Sending Msgs](Sending Msgs)