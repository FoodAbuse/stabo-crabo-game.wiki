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
Hopefully this method continues to work.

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
* 24 frames per second
* Handles on ankles and wrists have an IK/FK switch if needed - this has some known bugs with the right foot of NPCs that I (Gwyn) will attempt to fix in v2 of the human rig. For now, when it comes to the right foot specifically, you may have to select the foot bone specifically and keyframe that in place to avoid useless spinning.
![](https://images.squidge.org/images/2023/05/01/Screenshot-2023-05-01-194520060e6079e90373a5.png)
* Feet have an extra joint for toes, hands do not have fingers. Use hand motions to simulate grabbing.
* The crab model only has IK legs as they generally move too fast to be seen. When animating movement, be sure to slow the legs down from what is realistic in order to properly read.
* Move the collarbone joints in conjunction with the shoulders to avoid overly deforming the model. Likewise, you may have to rotate both upper and lower arms depending on the pose.