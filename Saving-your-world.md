You can save your world anytime by clicking the "save" button in the menu.

In Vishva there are no server component and every thing runs in the browser.
Because the browser does not have access to your local file and folders it cannot save anything to the disk.

Instead it provides a link to download your world file and lets you decide where and how you want to save them.

You would normally right click the link and do a save as.

If you are editing an existing world you might want to save the file over the existing world file.

Couple of things about these world files :)

These world files are just standard Babylon scene file with some additional Vishva specific data in them.
Vishva serializes and stores all your sensors and actuators data in these files.
Fortunately the Babylon engine only uses data it recognizes and ignores the rest.
Vishva when it loads the world, reads all its own data first and then passes the file to the engine for it to do its own thing. 

Secondly Vishva modifies the texture path information in the file. Normally Babylon expects all the textures for a scene to be available in the same folder as your babylon scene file. Now in Vishva we add assets into the scene from different asset folders. All the asset textures are loaded from these asset folders. This means that when we save the the scene we would have to copy all the textures from various assets folder to the scene folder. Cumbersome ! and leads to duplication of textures.  To avoid this before saving your scene, Vishva modifies the texture path information so that they point to your assets folder ! This makes it convenient but adds some limitations on how your world files are organized.

so now lets review how your world files are organized.





