# Game Tools
## Puzzle Tool
This is a prefab that can be placed in the unity scene to create cause and effect scenarios. For consistency, place it under the '_Game' parent unless there is a mechanical reason for it to be a child of something specific.
Control the scenario by picking one trigger parameter, and then creating output events.
All of the input triggers require the puzzle object to have a collider component.

![image](https://github.com/FoodAbuse/stabo-crabo-game/assets/127712819/2e63ea97-f060-47ae-8e89-5191abd8dee5)

### Red: The trigger.
* **On Start** will trigger as soon as the puzzle object is created. - use it for things that should occur as soon as the level is loaded.
* **Object Tag** will trigger when an object with a tag matching the 'look for tag' value enters the collider.
* **Held Object** will trigger when any object from the 'look for objects' list enters the collider while being held by the player.
* **Not Held Object** will trigger if the object is specifically not held by the player. (can be held by NPCs)
* **Any object** will trigger if any of the 'look for objects' objects enter the collider.
* **All objects** will store an object if it matches the 'look for objects' list when it enters. Then it will check if all the objects are now stored, and if they are all there, it will trigger. If an object leaves the collider, it will no longer be stored.

### Blue: The outputs.
Outputs function as events, similar to the button 'on click' event in the UI systems.
The options are broad, including any public functions in our scripts that have 0 or 1 parameters as their input.
In this screenshot, the 'Set Behvaiour' function is called with an input of 200 to change the NPC doorman's behaviour to 'Roaming'.
The 'Set Zone' function is also called to change his destination area to be a new collider.

### Green: Destroy Objects.
This is simply a list of objects that will be destroyed after the outputs are executed.
It is recommended to include the puzzle object in its own destroy list, so that it removes iteself and cannot trigger additional times.

### Yellow: Collider
This is just the collider that will be used in determining input triggers. In other puzzle objects, capsule colliders have been used. There should be no difference, just make sure the collider is a trigger.

## How to make a level
Set up navmesh in order to control NPC movements, but to create a simple level with puzzles and targets do the following:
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
When the player right clicks, the knife-claw will move towards the target, and will activate their 'Stabbed()' function.
Currently NPCs are the only thing with that function, and it kills them if they have the 'killable' tag.

## Eliminating Targets
To keep track of targets, the game looks at all objects underneath the 'NPC - Targets' Empty Object.
So to add more targets, make sure they are a child of that object.
When the scene is loaded, all of the children are added to a list. They are removed when they are killed. When the removal script is called, it checks if the list is now empty, and if it is it will trigger the next phase of the level. (The escape to the water phase)

## NPCs