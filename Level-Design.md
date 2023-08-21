# Original Concept of Level flow
* Start the level in the ocean
* Move onto the beach, and explore around to find your target
* There are obstacles in your way
* * You cannot physically access the area your target is in
* * Your target is alert, and will push you back if you approach
* * Other NPCs are alert
* * Your target's head is not within stabbing range
* Overcome the obstacles by solving puzzles
* * Puzzles require stabbing certain things
* * Puzzles require moving objects from one place to another
* * Puzzles require stealing objects
* * Puzzles require knocking objects over
* Stab your target
* Return to the ocean

# First Puzzle Layout
![puzzle plan](https://user-images.githubusercontent.com/62137922/229338843-1fd016b6-3b80-42b5-9ed5-7bc049b871f2.png)

# Puzzle Update
* Start with knife already in-hand
* Notice restaurant / cafe, see that it is blocked and that a tie is needed for entry
* * Find sleeping man with tie, steal it to enter
* Notice Child on seesaw, man holding esky nearby
* * Stab man = drop esky = child falls off = seesaw breaks
* Drag seesaw plank to restaurant
* * It is placed as a ramp to the table to reach the target
* No longer need to worry about including the waiter

# Hints for the player
## Philosophy:
The content should point out things that are allowed to be spoiled about the puzzles: What needs doing not a step by step of how to do it.
For example, we can let the player know they need to get on top of the table, rather than stab the target from beneath or the railing, but not tell them exactly how to get there.
In this way, the hints should guide confused players in a way that they don’t feel bad for using the hints.
## Delay:
The delay (small / medium / long etc) is to give a player some time to solve things on their own, without a hint notification appearing.

## Coding
![image](https://github.com/FoodAbuse/stabo-crabo-game/assets/127712819/fdd0301c-8362-473e-a2a1-fc9342417af6)
Use puzzle objects to call the hint manager HintTrigger(index) function, passing the index of the hint you want to trigger.
Do the same for the HintAchieve(index) function.
These functions will update the text in the hint menu, and also the number on the little alert icon.
To add more hints in the game, edit the HintList on the HintManager object like in the image above.



