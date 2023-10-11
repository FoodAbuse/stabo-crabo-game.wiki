# Setting up post-processing in a new scene

1. Drag in the PostProcessingEffects prefab into the scene hierarchy [Assets > Prefabs] (if there is already a post processing object in the scene because the scene was a duplication of another scene, just rename the already existing post processing object)


2. Right click on the PostProcessingEffects object in the hierarchy, select [Prefab > Unpack Completely] to set this object as a unique instance for this scene

3. Click on the Global Volume object parented under the PostProcessingEffects object, then in the inspector (usually on the right of the screen), locate 'Profile' 


4. Click on 'New' in the profile settings, then click on the new profile you made to locate it in the project assets. Once located, rename to something appropriate. This will act as your post processing settings for the scene, and if you were to drag this file into the 'Profile' section of any other scene it would apply the effects you create from here on into that scene

      ![image](https://github.com/FoodAbuse/stabo-crabo-game/assets/106326154/a221fe24-a18a-4232-9d1c-977bca9b34e6)


5. Click on the Main Camera in the scene hierarchy. If it doesn't already have a component called 'Post-Process Layer' in the inspector, we will need to add one. To do this, click 'Add Component' and search for Post-Process Layer. 


6. In the trigger settings for the Post-Process Layer, click 'This', set the Anti-Aliasing to Temporal Anti-aliasing (TAA) and set the Layer to all layers except for 'Nothing', 'Everything' and 'Default'


7. We are now ready to begin modifying our post processing effects. These are best observed through the 'Game' view tab as it will show what the player will actually be seeing. To begin modifying, select the Global Volume object again (parented under the PostProcessingEffects object) and click 'Add Override'. These overrides are what directly control post processing, so it is worth reading over the documentation on unity's website to see what each override does in detail. (link - https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@13.1/manual/EffectList.html)



 
