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
  * **webbed** - right arm, left arm, right leg, left leg

We're gonna try using Enum.

    @enum.unique
    Class Body(Enum):
      none = 0
      mouth = 1
      voice = 2
      head = 3
      right_arm = 4
      ...

    @enum.unique
    Class Afflictions(Enum):
      paralysis = 1
      broken_left_leg = 2
      silenced = 3
      webbed = 4
      ...

    afflictions_map = {
      Afflictions.paralysis : {Body.right_arm, Body.left_arm, Body.right_leg,
        Body.left_leg, Body.head, Body.torso},
      Afflictions.broken_left_leg : {Body.left_leg},
      Afflictions.silenced : {Body.voice},
      Afflictions.webbed : {Body.right_leg, Body.left_leg},
      Afflictions.dead : {Body.mouth, Body.voice, Body.head, Body.right_arm,
        Body.left_arm, Body.right_leg, Body.left_leg, Body.torso},
      Afflictions.stupid : {Body.head},
      Afflictions.lost_balance : {Body.right_arm, Body.left_arm, Body.right_leg,
        Body.left_leg},
    }

    def check_health(entity, {body_part, body_part2}):
      status = None
      for affliction in entity.status_effects:
        affected_parts = afflictions_map.get(affliction)
        if affected_parts and affected_parts.intersection(body_parts):
          status = affliction
          break
      return status

**NOTE: We're going to change entity.afflictions to entity.status_effects.  This way we can keep track of both good and bad effects in the same place.**

    def action_cast_spell(caster, target):
      requirements = {Body.voice, Body.left_arm, Body.right_arm}
      status = check_health(caster, requirements)
      if status:
        display_affliction(caster, status)
