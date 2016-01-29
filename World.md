The world will keep a list of entities, regions, and tiles in the game.  I'm still trying to figure out if I should not generate/have rooms in memory until someone walks onto them.  That would help save some space in memory, but it would be at a cost of cpu cycles.  And, I'm interested in letting the AI change the environment which would not really be feasible without all the rooms existing all the time.

So, what is this world going to look like?  I don't really know.  I kinda want it to be an open world.  I think it would be awesome to have varying levels to allow for height advantages/disadvantages during combat, but I don't know how to do it yet.  And, I really want to get going on the game.  Therefore, I think I'm going to start with just a single level world.  If I want to do multiple levels (i.e. dungeons/caves/towers), I will have the different levels on different "planes".

Here's an example of how the map will probably be displayed to the player:

    .............   Legend:
    ......T.T..T.   T: large tree
    .....t.T..TT.   t: sapling/smaller tree
    .........t.*.   B: Bob, the current player, centered on the map or not????
    ..*...B*t....   *: bush
    .............   H: Hubert, another player or AI
    ......H......   g: goblin
    ..g.g........
    .............

As mentioned earlier, the world is going to be wide open, but it will be segmented or partitioned into smaller regions.  I think the regions will serve more as a logic grouping of land mass than anything else.  I want at least some AI to be able to wander between regions.  Maybe for some simple AI, I'll just have them stay within their originating regions.  But, I'd like to have some AI act as wanderers, marauders, merchants, hunters, and vengeance seekers.  I'd also like for weather to be able to flow freely between the regions.

I want the world to look as one large area with regards to coordinates.  By this I mean I don't want duplicate coordinates between the regions.  I'm going to use python's ChainMap to stitch a bunch of regions (in the form of dictionaries) together.

The regions will be of varying shapes and sizes.  Here's an example of what the regions might look like on the map:

    ............xx   Legend:
    ..........xxxx   .: grasslands
    ........xxxxxo   x: a village
    ..cccccccxxxoo   c: a hilly area
    ccccccddddxooo   o: some other region
    cccdddddddddoo   d: the place down under
    ccdddddddddddd
    dddddddddddddd
    dddddddddddddd