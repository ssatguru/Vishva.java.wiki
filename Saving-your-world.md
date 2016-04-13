You can save your world anytime by clicking the "save" button in the menu.

In Vishva there are no server component and every thing runs in the browser.
Because the browser does not have access to your local file and folders it cannot save anything to the disk.

Instead it provides a link to download your world file and lets you decide where and how you want to save it.

You would normally right click the link and do a save as.

If you are editing an existing world you might want to save the file over the existing world file.

Couple of things about these world files :)

These world files are just standard Babylon scene file with some additional Vishva specific data in it.
Vishva serializes and stores all your sensors and actuators data in these files.
Fortunately the Babylon engine only uses data it recognizes and ignores the rest.
Vishva when it loads the world, reads all its own data first and then passes the file to the engine to do its thing. 








Lets review how your world files are organized.





