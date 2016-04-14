Your world is loaded by the "index.html" file located under the root "webapp" folder.

You specify the name of the world using http query parm called "world".

Lets say you have a world called "myWorld". 

To load it you would specify "/index.html?world=myWorld"

Example

```
http://localhost:8080/index.html?world=myWorld
```

But how do you relate "myWorld" to a babylon scene file.

This is where another configuration file called "worlds.js" enters into the picture.

This file is located under the root "webapp" folder and  looks like below
```
var worlds={
		"demo":{
			"worldFolder":"demos",
			"sceneFolder":"demo1",
			"sceneFile":"demo",
			"editEnabled":"true"
		}
};
```

This is the "worlds.js" file that you get when you download Vishva.

As you will recollect from "saving your world" section all the worlds are located under 

"vishva/worlds" folder.

So this config file just says there is a world called "demo" which is located at 

vishva/worlds/demos/demo1/demo.js"

To add your world just add it in this file
```
var worlds={
		"demo":{
			"worldFolder":"demos",
			"sceneFolder":"demo1",
			"sceneFile":"demo",
			"editEnabled":"true"
		},
 "myWorld:{
			"worldFolder":"italy",
			"sceneFolder":"rome",
			"sceneFile":"colosseum",
			"editEnabled":"true"
		}
};
```
Thus "myWorld" is  "vishva/worlds/italy/rome/colosseum.js".





