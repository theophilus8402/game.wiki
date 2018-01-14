I was watching an Uncle Bob video, and I think he suggested using transactions.  I don't really know what all that means, but I have some ideas that I think may be helpful/interesting.  I'll give it a shot.

## Example Transactions
I'll try to document some example transactions here.

### Movement
Action: bob moves to the north
Info: (bob,             bob, move,   "n")
      (entity affected, src, reason, delta)

Action: tim bull rushes and pushes bob east
Info: (bob,             tim, bull_rush, "e")
      (entity affected, src, reason,    delta)

Action: bob teleports to a new spot
Info: (bob, bob, teleport, move from (3, 5) to (46, 83))
* without the (3, 5), I wouldn't be able to calculate bob's location by going backwards

### Change in HP
Action: tim heals bob
Info: (bob,             tim, cure_light_wounds, 5)
      (entity affected, src,  reason,           delta)

Action: tim hits bob
Info: (bob,             tim, hit,    -8)
      (entity affected, src, reason, delta)

Action: tim resurrects bob from the dead
Info: (bob, tim, resurrection, change hp from -16 to 1)
* without the starting health, I wouldn't be able to calculate bob's hp by going backwards

### New Feat
Action: bob levels up and chooses a new feat
Info: (bob,             bob, level_up, power_attack)
      (entity affected, src, reason,   delta)

Action: bob levels up and chooses to remove a feat and choose another one
Info: (bob,             Bob, level_up_feat_switch, -tap_dancing)
Info: (bob,             Bob, level_up_feat_switch, cleave)


### Bonus Changes
Action: tim casts bless on bob and get's +1 att and +1 ac
Info: (bob,             tim, bless,  spell_effect_blessing) *more to let peeps know
Info: (bob,             tim, bless,  att_bonus21)
Info: (bob,             tim, bless,  ac_bonus22)
      (entity affected, src, reason, delta_id)

att_bonus21: (attack_bonus, 1)
ac_bonus22:  (ac_bonus, 1)

Action: the time on the blessing expired and wears off bob
Info: (bob,             world, expired_time, -spell_effect_blessing)
Info: (bob,             world, expired_time, -att_bonus21)
Info: (bob,             world, expired_time, -ac_bonus22)
