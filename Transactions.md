I was watching an Uncle Bob video, and I think he suggested using transactions.  I don't really know what all that means, but I have some ideas that I think may be helpful/interesting.  I'll give it a shot.

## Example Transactions
I'll try to document some example transactions here.

### Creating/Removing an Entity
```
Action: the game creates gobby34 a goblin
Info: 
{
  "entity": world,
  "reason": "creating_new_entity",
  "action": create_living_entity,
  "input": {
    "name": "gobby",
    "uuid": "gobby34",
  }
}
{
  "entity": gobby34,  <- name must be exact match
  "reason": "creating_new_entity",
  "action": set_race,
  "input": {
    "race": "goblin",
  }
}
{
  "entity": gobby34,
  "reason": "creating_new_entity"
  "action": add_class,
  "input": {
    "class": "skirmisher",
  }
}
```

### Movement
```
Action: bob moves to the north
Info: (bob,             bob, move,   delta_location,              "n")
      (entity affected, src, reason, function that makes changes, delta)

Action: tim bull rushes and pushes bob east
Info: (bob,             tim, bull_rush, delta_location,              "e")
      (entity affected, src, reason,    function that makes changes, delta)

Action: bob teleports to a new spot
~~Info: (bob, bob, teleport, move from (3, 5) to (46, 83))~~
~~* without the (3, 5), I wouldn't be able to calculate bob's location by going backwards~~
* I don't think I'll stick state information in the transaction itself.
* It's a lil weird, but I can calculate where bob was by working front to back.
Info: (bob, bob, teleport, set_location, (46, 83))
```

### Change in HP
```
Action: tim heals bob
Info: (bob,             tim, cure_light_wounds, add_hp,                      5)
      (entity affected, src, reason,            function that makes changes, delta)

Action: tim hits bob
Info: (bob,             tim, hit,    add_hp,                      -8)
      (entity affected, src, reason, function that makes changes, delta)

Action: tim resurrects bob from the dead
~~Info: (bob, tim, resurrection, change hp from -16 to 1)~~
~~* without the starting health, I wouldn't be able to calculate bob's hp by going backwards~~
* See note above
Info: (bob, tim, resurrection, set_hp, 1)
```

### New Feat
```
Action: bob levels up and chooses a new feat
Info: (bob,             bob, level_up, add_feat,                    power_attack)
      (entity affected, src, reason,   function that makes changes, delta)

Action: bob levels up and chooses to remove a feat and choose another one
Info: (bob,             Bob, level_up_feat_switch, remove_feat, tap_dancing)
Info: (bob,             Bob, level_up_feat_switch, add_feat,    cleave)
```

### Bonus Changes
```
Action: tim casts bless on bob and get's +1 att and +1 ac
Info: (bob,             tim, bless,  add_spell_effect,         spell_effect_blessing) *more to let peeps know
Info: (bob,             tim, bless,  add_bonus,                att_bonus21)
Info: (bob,             tim, bless,  add_bonus,                ac_bonus22)
      (entity affected, src, reason, function to make changes, delta_id)

att_bonus21: (attack_bonus, 1)
ac_bonus22:  (ac_bonus, 1)

Action: the time on the blessing expired and wears off bob
Info: (bob,             world, expired_time, remove_spell_effect, spell_effect_blessing)
Info: (bob,             world, expired_time, remove_bonus, att_bonus21)
Info: (bob,             world, expired_time, remove_bonus, ac_bonus22)
```

### Status Changes
```
Action: tim casts chromatic orb at bob, and bob get's blinded
Info: (bob, tim, cast_chromatic_orb, add_spell_effect, spell_effect_chromatic_orb)
Info: (bob, tim, cast_chromatic_orb, add_condition, condition_blind)

Action: bob's blindness wears off a few rounds after tim cast chromatic orb
Info: (bob, world, expired_time, remove_spell_effect, spell_effect_chromatic_orb)
Info: (bob, world, expired_time, remove_condition,    condition_blind)

Action: tim hits bob, and bob dies
Info: (bob,             tim, hit,    add_hp,                   -8)
      (entity affected, src, reason, function to make changes, delta)
Info: (bob, tim, hit, gain_condition, condition_dead)
Info: (tim, world, killed_someone, gain_xp, 20 xp)
```
