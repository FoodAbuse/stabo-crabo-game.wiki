# Game Tools
## Puzzle Tool
There is a puzzle prefab in the Unity project that can be used to manage cause and effect with minimal coding input.
* Drag the prefab into the scene
* Select from it's drop down menues what input you would like it to look for, and what output you would like it to produce
   * Inputs include looking for an object, object tag, or held object
   * Outputs include creating objects, setting NPC destinations, and starting animations
   * It can also be used to destroy objects
* You can drag different objects in to determine things such as which object it is looking for or creating. The variable names should be self explanitory
* FYI The Call Method output will call the inputted function name on the gameobject that is put into the TargetPoint variable.

## How to make a level
There are complicated nuances involved with setting up navmesh etc when creating a new level, but to create a simple level with puzzles and targets do the following:
1. Place NPC targets in the final locations and make sure they are children of the NPC-Targets object.
1. Place Puzzle objects and set their parameters to manage your puzzles.
1. The game manager should handle the rest
This is simplified a lot, but without explaining a lot about how nav mesh etc works this is what I can explain.
The game manager will keep track of level phases and target kills. And the puzzle objects will manage them selves.

# How the game works
## Player controls
Currently the player is controlled by applying movement to its rigidbody. This uses the unity physics system.
The movement affects which animations play - not the other way around.
If the player is sprinting, the crab will rotate to use whichever side was closest facing the direction of movement.

## Grabbing
The player has a child collider that is near the left claw. This collider runs the colliderCollection script, which keeps track of all objects within its bounds that match a tag requirement.
When the player left clicks, the first object in that collection will be made a child of the claw, which causes it to move with the crab.
When left click is released, the object returns to having its previous parent.

## Stabbing
Stabbing works the same as grabbing, with a different colliderCollection on the right claw.
When the palyer right clicks, the knife-claw will move towards the target, and will activate their 'Stabbed()' function.
Currently NPCs are the only thing with that function, and it kills them if they have the 'killable' tag.

## Eliminating Targets
To keep track of targets, the game looks at all objects underneath the 'NPC - Targets' Empty Object.
So to add more targets, make sure they are a child of that object.
When the scene is loaded, all of the children are added to a list. They are removed when they are killed. When the removal script is called, it checks if the list is now empty, and if it is it will trigger the next phase of the level. (The escape to the water phase)