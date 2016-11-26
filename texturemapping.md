# texturemapping<br>

## 1) screen space,texture space and world space:<br>
* screen space is the space, visible on the screen. its bounds are 0 and SCREEN_WIDTH in x direction and 0 and<br>SCREEN_HIGHT in y direction. (0,0) is located in the bottom left of the screen
* texture space describes texels inside the texture bounds in u direction is [0,1] and in v direction [0,1] as well.<br>
u is a equivalent in "x" direction and v the one in y direction in a 2d co-ordinate system.<br>(0,0) is located in the bottom left of the texture<br>
its bounds are the 0 <= x < TEXTURE_WIDTH and 0 <= y < TEXTURE_HIGHT
* wolrd space is the virtual 3d co-ordinate space of all the polygons 