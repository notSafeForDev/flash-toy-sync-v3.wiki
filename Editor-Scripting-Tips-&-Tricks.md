### Scenes with few elements to attach trackers to

This is mostly for AS2 animations, as they tent to have less valid elements to attach trackers to. This is due to limitations with Actionscript 2.0 and the way some animations are made.

You just need at least one element that moves along with the action, which could really be any body part. So you can attach the stim marker to the element that moves, and then without attaching either the base or tip trackers to anything, place those trackers next to the stim marker in such a way that the penetration depth matches the action.

---

### Scenes with no elements to attach trackers to

For scenes where you have multiple identical thrusts in a row, it can speed up the process by recording only the frames where the characters are in the starting pose first. As you shouldn't have to adjust the position of the trackers. Then You just do the same for the other identical poses.