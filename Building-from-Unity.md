**Building from Unity scene**

1. Ensure all desired changes to scenes have been saved
2. Go to File>Build Settings or press CTRL+Shift+B
3. Ensure that the 'Scenes In Build' area has all the desired scenes for the build in the correct order, otherwise level loader will have issues as it often relies on the scene reference number (visible on the far right of the scene name) to load the correct level at the correct stage
4. Ensure Platform is set to Windows, Mac, Linux
5. Press Build. This will prompt you to select/create a destination folder for the build. **The build will fill this folder with a bunch of loose files, so ensure it is an empty folder**

**Naming Your Build**

To ensure that we can keep track of which build version we are using, it is important to name it something distinguishable. To name the build, simply title the folder that the build resides in with the desired name. So far the naming convention for generic builds has been 'Build v_._' (Current version at time of editing is Build V3.4, for example). If the build you are creating is for a specific event (testing/actual event), it is a good idea to name it accordingly ('Stabo Crabo Playtest Build 1.0 v3.4' for example)

The build will play out of the folder it resides in, and does not depend on any files external to this folder. When exporting, zip up the build folder, ensure it is clearly named and export it to wherever is necessary!