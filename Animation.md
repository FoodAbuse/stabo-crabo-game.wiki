# Exporting Animations from Maya as FBX
This is the process that I (Zac) used to successfully get the NPC animations into Unity after the previous attempts were unsuccessful.
1. select the human_base geometry and execute: 'Edit > Delete by Type > Non Deformer History'
* * For models with multiple mesh objects, you probably need to select the root and then: 'Select > Hierarchy' beforehand
1. Select the CTRLS root, and the human_base geometry and: 'Select > Hierarchy'
1. Shift LMB to over all the keyframes involved in the animation to select them
1. Go 'File > Export Selection'
1. 1. Export as FBX
1. 1. Make sure animation is ticked
1. 1. tick 'bake animation', and enter the appropriate range of frames.
Hopefully this method continues to work.

* Importing Animations into Unity from FBX
1. Use an animated FBX as the base geometry for the model
1. 1. I don't like this in principal, but using an fbx from a Maya scene with 0 animation led to unsuccess
1. Drag the fbx into the scene / prefab to be your base.
1. CTRL + D on the animation sub-file from that fbx, which clones it in the project folder.
1. Rename that animation as appropriate, and drag it onto the scene object of the FBX.
1. 1. this will automatically create an animation controller, (which you can rename) and add the dragged animation to it.
1. For more animations, import their FBXs, then duplicate the animation subfile, and drag it in to the aninmator window.
1. To clean up, you can now delete all the extra FBXs that the successive animations came from. They are no longer needed.
1. 1. Don't delete the FBX file you are using as you base.