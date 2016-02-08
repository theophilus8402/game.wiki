At many points throughout the game, I will need to be able to quickly determine who's within range.  This will manifest itself in the form of needing to find out to whom to send msgs and when acting upon someone.

Tim tries to **cast lightning at bob**.  I will first need to determine if Tim is close enough to Bob to cast lightning at him.  Then, I will need to determine who is in the vicinity to inform of this action having taken place.

    from math import sqrt
    def distance_between_entities(ent1, ent2):
      # I'll just figure out the difference and return that distance
      x1, y1 = ent1.coord
      x2, y2 = ent2.coord
      distance_squared = (x2 - x1)**2 + (y2 - y1)**2
      return sqrt(distance_squared)

Determining who's nearby is a lil more work.  I've written out a few different ways to do it, but I'm really tired right now. 