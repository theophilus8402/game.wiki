This is where I'm going to ponder how to send msgs.

**Things to think about:**
* intended recipient is blind/deaf and cannot properly receive the msg
* recipient is too far away
* having to send msgs to: the actor, second party entity(ies), third party entity(ies)
* all the different types of msgs that can be sent (i.e. things people say, movement, combat, visual info)
* recipient doesn't understand the language
* recipient isn't close enough to hear everything or is stupid or drunk so only gets parg of the msg

So, here's what I'm thinking.  I want the control module to call a function (or a few different ones?) to send a msg.  The msg will be crafted in such a way that it only needs to be "sent" by the control function once.  The view function will handle formatting/modifying the msg so that it can be sent out to all the appropriate entities.

###### Example:
Bob sends the command: **"say to Tim What do you want to do today?"**

The control function can send to the view function a dictionary with the following:

    {
      msg: "{actor} said to {dst_ent}, 'What do you want to do today?'",
      actor: bob_entity,
      dst_ent: tim_entity,
      third_ents: [dog, jerry, horse],
      failed_requirements: [
        ([Body.ears], "{actor} said something to {dst_ent}, but you couldn't hear anything because you are deaf."),
        ([Body.ears, Body.eyes], None)
      ],
      msg_type: MsgType.auditory,
      language: Language.common,
    }
