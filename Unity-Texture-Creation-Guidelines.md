**Guide For Creating Temporary/Specific Case Materials in Unity**

***
**_Materials With Texture_**

IMPORTANT - Textures destined for materials should be moved into the following path in the unity project: _Assets>Materials>SourceImages_ 
This can be achieved by clicking and dragging the image file into the open folder within the unity project

1. Open Unity Project
2. Navigate to _Assets>Materials>TexturedMaterials_ in the Unity Project
3. Right Click in the folder (in the project window, in a blank space near all of the other materials) and mouse over _Create>_, revealing a dropdown box. Within this box, select _Material_
4. Name your material something that appropriately describes its intended texture (such as _Ice Cream Texture_, or _Umbrella Texture_)
5. Click on your newly created material to open in the Inspector (Right hand side of screen by default)
6. In the Inspector tab, click on the Shader dropdown box at the top of the list (set to _Universal Render Pipeline/Lit_ by default in this instance)
7. From the dropdown box, select _Unlit_. This will open another set of options, select _Texture_
8. In the Inspector tab, click on the texture box to the right of _Base (RGB)_ and set it to your desired texture 
9. Assign your material to the desired model!

**_Materials With Flat Colour_**

1. Open Unity Project
2. Navigate to _Assets>Materials>FlatColours_ in the Unity Project
3. Right Click in the folder (in the project window, in a blank space near all of the other materials) and mouse over _Create>_, revealing a dropdown box. Within this box, select _Material_
4. Name your material something that appropriately describes its intended colour (such as _Dark Brown_, or _Cream White_)
5. Click on your newly created material to open in the Inspector (Right hand side of screen by default)
6. In the Inspector tab, click on the Shader dropdown box at the top of the list (set to _Universal Render Pipeline/Lit_ by default in this instance)
7. From the dropdown box, select _Unlit_. This will open another set of options, select _Color_
8. In the Inspector tab, click on the colour picker to the right of _Main Color_ and set it to your desired colour
9. Assign your material to the desired model!
