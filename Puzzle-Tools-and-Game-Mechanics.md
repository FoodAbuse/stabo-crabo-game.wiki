# Game Tools
## Puzzle Tool
This is a prefab that can be placed in the unity scene to create cause and effect scenarios. For consistency, place it under the '_Game' parent unless there is a mechanical reason for it to be a child of something specific.
Control the scenario by picking one trigger parameter, and then creating output events.
All of the input triggers require the puzzle object to have a collider component.

![image](https://github.com/FoodAbuse/stabo-crabo-game/assets/127712819/76e846a5-9798-4432-ae92-7562002bc68f)

### Red: The trigger.
* **On Start** will trigger as soon as the puzzle object is created. - use it for things that should occur as soon as the level is loaded.
* **Object Tag** will trigger when an object with a tag matching the 'look for tag' value enters the collider.
* **Held Object** will trigger when any object from the 'look for objects' list enters the collider while being held by the player.
* **Not Held Object** will trigger if the object is specifically not held by the player. (can be held by NPCs)
* **Any object** will trigger if any of the 'look for objects' objects enter the collider.
* **All objects** will store an object if it matches the 'look for objects' list when it enters. Then it will check if all the objects are now stored, and if they are all there, it will trigger. If an object leaves the collider, it will no longer be stored.
* **Timed** will trigger on a timed interval, using the 'timer base' and 'timer variance' parameters. Variance of 0 will trigger on exactly the base time.
* **On Stab** is a bit different. Put the puzzle controller script on an interactable object. The Outcome() will trigger when that object is stabbed. This is repeatable when stabbed multiple times, so be careful. This is used on the NPC target to 'achieve' certain hints. The NPC dies so 'canbestabbed' turns off which prevents the repeated activations.

### Blue: The outputs.
Outputs function as events, similar to the button 'on click' event in the UI systems.
The options are broad, including any public functions in our scripts that have 0 or 1 parameters as their input.
In this screenshot, the 'Set Behvaiour' function is called with an input of 200 to change the NPC doorman's behaviour to 'Roaming'.
The 'Set Zone' function is also called to change his destination area to be a new collider.

### Green: Destroy Objects.
This is simply a list of objects that will be destroyed after the outputs are executed.
It is recommended to include the puzzle object in its own destroy list, so that it removes iteself and cannot trigger additional times.
### Destroy Trigger
If this is selected, whatever object triggered the event by entering the collider will also be destroyed. (used for the plank that becomes the ramp)

### Purple: Spawn Props.
Anything in this list will be instantiated at this game object's position and rotation.
Important to put PREFABS into these slots.

There is now a 'spawn velocity' parameter, (not shown in the current image) that will give the spawned items force in the z+ direction of the puzzle object's transform.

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

## Interactables / Objects
Any object that the player or an NPC will interact with should have the 'Interactable script'. This includes NPCs.
This script manages being stabbed, grabbed, targeted, etc.

### Preferred position
Objects that are a significant distance away from their 'preferred position' are elgible targets for NPCs to go over to and grab, and then return to the preferred pos.
Preferred pos is automatically set as the starting position of an object when it is created. (in Start()).
The ability to change the preferred pos with a puzlle controller is not implemented yet, but if the need arises, it will not be difficult to create that as a public function.

### Bubble reference
Objects should be given a 'bubble reference' script.
This stores the sprite that an NPC will have above their head when they are chasing that particular object.

# NPCs
NPCs have a 'behaviour' which is manually set, and can be changed with puzzle controllers.
They also have 'states', which are not as much something that determines what they do, but more a description of what they are currently doing that aids the code. Most of the time, NPCs should start in the 'standing' state, unless they are starting in the 'idle' behaviour, in which case 'sitting' and 'lying' are also fine.

## Triggers
### Field of Vision
NPCs have a Field of Vision Script that checks every 0.2 seconds (this can be changed if needed later in development). If an object form the 'Target ref' list is within vision, and they have unobstructed line of sight, they can 'see' that object.
During most behaviours, if an NPC sees a target object that is either out of its 'preferred position', or is being held by the player, they will move to a 'chasing' state, and try to regain control of that object.

The 'Target Mask' is what layers the NPC scans for their targets (saves processing).
The 'Obstruction Mask' is obujects that block line of sight (in most cases stick to 'structures' and 'tress').

### Stabbing
NPCs are triggered with their 'Stabbed' function when stabbed by the player.
Currently, this causes them to enter a 'hurt' animation, or die if they are 'killable'.
After the hurt animation finishes, if the NPC's 'FleeTime' is above 0, they will run from the player for that duration.
This causes issues with any NPC that has their navmesh agent disablled, so make sure to set Flee Time to 0 on those NPCs, or disable 'can be stabbed'.

## Behaviours
To assign behaviours using the 'set behaviour' function, refer to the index numbers, not the behaviour name.
Idle = 100, Romaing = 200, Sleeping = 300, Defending = 400, Guarding = 500, Dead = 900
### Idle
The NPC will take no action without provocation. They will stand by default, but can be made to sit or lie down. They will make idle animations, react to the crab and being stabbed etc, but until their behaviour is changed they will stay in the same spot.
They will move if they see a target (out of position object etc) that is eligible for chasing. So be cautious about putting targets on an NPC that is sitting or lying, as currently we have not implemented the ability for NPCs to transition between those states.

An idle NPC can be made to flee. Once they are 'standing' they will return to their 'preferred position' (where they were spanwed) by using a nav mesh destination.

### Roaming
Roaming NPCs will move around their allowed zone, seeting random navmesh destinations within their 'destination bounds'.
Eventually I would like to add the ability for them to randomly sit or lie down for a bit between roams.
They will leave their zone to retrieve stolen or misplaced items.

### Sleeping
Sleeping has not been implemented yet.
I plan for it to be the same as idle lying down, but simply without the target detection (because their eyes are closed).
We could create a 'zzzz' particle or bubble to show the difference to the player.

### Defending
NPCs that are defending will roam around their allowed zone, but will not sit or lie. They will have the player as an FOV target, and will attempt to push them out of their allowed zone when seen.
They will leave their zone to retrieve stolen or misplaced items.

When pushing the player, they player will be shoved outwards from the center of the defended collider. So be careful not to place defence zones in such a way that an NPC might push the player into a corner and trap them there, causing a soft-lock.

### Guarding
There is an important difference between defending and guarding.
Defenders will roam their zone, and push the crab out if they see him.
Guards will stand still and pre-emptively block the crab from entering, pushing the crab if they get too close.
If they see the player, they will remain at the edge of the zone to block the player from entering. If the player is in their zone, they will resort to defender behaviour.
They will leave their zone to retrieve stolen or misplaced items, and then if they see the player, they will try to rush back to their zone to block entry.

### Dead
This has not been fully fleshed out in code, but being dead should just mean that none of the other code really does anything anymore, and in the future we might add in that the crab can now grab the corpse.
We could also add that NPCs behave a certain way when they see another NOPC that is dead.

## States
Like mentioned above, generally, behaviours dictate states, and we don't set them manually.

* **Standing, Sitting, Lying** are all states of idle animation.
* **Walking** means the NPC is moving to a navmesh destination
* **Chasing** should have a different animation to walking, and is continually setting a navmesh destination at the location of a FOV target
* **Fleeing** the NPC is running away from something, they will set their desitnation away from it for a duration
* **Ragdoll** is here as a state in case we decide to implement the ability for NPCs to ragdoll, and then get back up without being dead
* **Pickup** Means the NPC is currently picking something up - it does not trigger the animation, but prevents other triggers being called while they are in the middle of this action
* **Returning object** - the NPC is walking, carrying an object to its preferred position
* **Putdown** - is not implemented as currently the NPC just drops the object. If in future we want them to palce it more delciately, we will need to use this.
* **Attacking** When the NPC attacks the player, they apply a force in a direction outwards from the center of the defended area, irrespective of where the NPC is standing relative to the player. In future this should also include a kicking animation of some kind.

