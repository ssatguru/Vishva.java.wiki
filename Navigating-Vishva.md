You can start Vishva with an empty world or an existing world.

To start up with an empty world you will use "world=empty" query parm.
Example
```
http://localhost:8080/index.html?world=empty
```

In an empty world, you get a avatar, a flat terrain, sky and sun. You can then commence to flesh out that world.

The zip file which you downloaded contains a demo world. You can start that by specifying "world=demo" but you do not have to because the "webapp/config.js" specifies this "demo" as the default world. So just specifying "index.html" will start that up
```
http://localhost:8080/index.html
```

### moving and looking around
You move around in the world using your avatar. You use the standard "wasd" or arrow keys to move your avatar

| key              | to           |
| ---------------  | ------------ |
| w or left arrow  | turn left    |
| d or right arrow | turn right   |
| w or up arrow    | move forward |
| s or down arrow  | move back    |
| q                | strafe left  |
| e                | strafe right |

While moving you can use your mouse to turn your avatar. To do that press left mouse button and drag mouse left or right to turn your avatar left or right.

While moving or stationary press left mouse button and drag mouse up down, to look up down.

While stationary pressing left mouse button  and dragging it left right will rotate the camera around your avatar

At any time use your mouse middle scroll wheel to zoom towards or away from your avatar.

If you zoom too close to your avatar, your avatar will disappear and you will enter first person view.

Zoom out to go back into third person view.




