I wanna keep things pretty flexible.  For example, I may add new afflictions as time goes on, but I don't want to have to run through all the spells/actions and update them for being restricted/affected by the new affliction.  So, I was thinking of having different body parts/functions and having each affliction map to one or more affected body parts.  All spells and actions will be restricted not by the affliction but by the body part.  Here are some examples:

Here are some actions and what they are restricted by:
  * **cast lightning at bob** - mouth, voice, right arm, left arm
  * **move** (walk/run...) - right leg, left leg
  * **hit** (with right arm) - right arm
  * **say** - mouth, voice
  * **eat/drink** - mouth

Here are some afflictions and what they affect:
  * **paralysis** - right arm, left arm, right leg, left leg
  * **broken left leg** - left leg
  * **silenced** - voice
  * **webbed** - right leg, left leg

We're gonna try using Enum.

    Class Body(Enum):
      mouth = 1
      voice = 2
      head = 3
      right arm = 4
      ...

