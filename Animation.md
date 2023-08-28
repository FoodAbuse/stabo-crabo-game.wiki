# Exporting Animations from Maya as FBX
This is the process that I (Zac) used to successfully get the NPC animations into Unity after the previous attempts were unsuccessful.
1. select the human_base geometry and execute: 'Edit > Delete by Type > Non Deformer History'
   * For models with multiple mesh objects, you probably need to select the root and then: 'Select > Hierarchy' beforehand
1. Select the CTRLS root, and the human_base geometry and: 'Select > Hierarchy'
1. Shift LMB to over all the keyframes involved in the animation to select them
1. Go 'File > Export Selection'
   * Export as FBX
   * Make sure animation is ticked
   * tick 'bake animation', and enter the appropriate range of frames.
   * make sure these options are checked:
      * ![image](https://github.com/FoodAbuse/stabo-crabo-game/assets/127712819/8755c631-fe01-4037-823f-373f9bddb8a4)
* This works without having to import references.
It also works regardless of whether you use the old model reference or the unwrapped reference.

# Importing Animations into Unity from FBX
1. Use an animated FBX as the base geometry for the model
   * I don't like this in principal, but using an fbx from a Maya scene with 0 animation led to unsuccess
1. Drag the fbx into the scene / prefab to be your base.
1. CTRL + D on the animation sub-file from that fbx, which clones it in the project folder.
1. Rename that animation as appropriate, and drag it onto the scene object of the FBX.
   * this will automatically create an animation controller, (which you can rename) and add the dragged animation to it.
1. For more animations, import their FBXs, then duplicate the animation subfile, and drag it in to the aninmator window.
1. To clean up, you can now delete all the extra FBXs that the successive animations came from. They are no longer needed.
   * Don't delete the FBX file you are using as you base.

# Animation Standards
* 24 frames per second.
* title npc animations as such: "npc[Body][Animation]"
* The crab model only has IK legs as they generally move too fast to be seen. When animating movement, be sure to slow the legs down from what is realistic in order to properly read.
![anim ctr](https://github.com/FoodAbuse/stabo-crabo-game/assets/62137922/bfd80de9-08ef-4404-be02-3b821a2c843a)
* IK/FK ctrls are placed near each limb, and one for the spine as well, which should be avoided in general animation.
* The neck ctrl is the circle behind the head.
* The hand ctrls are the curve around each hand, which will have finger and thumb curling.
* When creating new NPCs, do NOT edit the rig or model from the animation. Instead, reference the geometry from a separate file, which should be placed in the "refs" folder inside the animation folder: if you need to edit the geometry, edit it in the ref, and right-click to update the ref in all relevant animations.
* To import ref, File->References->Create reference. 