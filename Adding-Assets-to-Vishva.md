You can bring any Babylon file into Vishva.
So, for example you can build a 3D asset in blender, export it as a Babylon file and add it as a Vishva's asset.
Once a Vishva's asset, the object can be pulled into any Vishva's world.

The steps to adding objects to Vishva are simple but manual.
Remember that Vishva does not have any server component. 
Every thing runs inside the browser. 
Unfortunately the browser has restrictions on accessing local files and folders.
As handling assets involves moving files and folders this thus isn't something which can done from within the browser.
and thus has to be done manually.

The system has been kept simple to reduce the manual effort involved.
Lets take an example to show how this is done.
Let say you have a 3d model of a tree in a babylon file called "tree.babylon" and a diffuse texture file called
 "tree_diffuse.jpeg"
Create a small image file 64px by 64px for use as your asset icon.
Create a folder under "webapp/vishva/assets/vegetation" called  "tree" (same name as your babylon file).
Instead of "vegetation" you can any other existing folder under assets or create a new one.
Folder like "vegetation" are just meant for classification.
Add all your files under this new folder called "tree".
Now open and edit the file "webapp/assets.js".
this file describe all the assets which Vishva will make available to the user.
this is how it looks
```
```
















