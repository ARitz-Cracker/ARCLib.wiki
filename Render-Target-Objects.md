# ARCLib's easy render-targets!

Ever wanted to make a cool CCTV system, but didn't want to go through the pain with RTs? Well, ARCLib does that bullshit for you!

First, call `RT_OBJECT ARCLib.CreateRenderTarget(name,w,h,pos,angles,fov)`
* name: The unique name of the RT camera
  * Bug: Don't attempt to create RTs with the same name and differing resolutions, this will end in disaster.
* w: The width of your RT (Number in pixels) Default: 16
* h: The height of your RT (Number in pixels) Default: 16
* pos: The position of your RT (Vector) Default: Vector(0,0,0)
* angles: The direction of your RT (Angles) Default: Angle(0,0,0)
* fov: The field of view of your RT (Number) Default: 75

Next, Use the `RT_OBJECT` However you wish! Here's the functions it uses:
* `RT_OBJECT:Enable()`: Starts updating the RT
* `RT_OBJECT:Disable()`: stops updating the RT. You should call this whenever your RT is not being seen in order to save FPS
* `RT_OBJECT:Destroy() or RT_OBJECT:Remove()`: Deletes the RT 
* `IsValid(RT_OBJECT)`: Checks to see if your `RT_OBJECT` was deleted or not
* `RT_OBJECT:SetPos(pos)`: Sets the camera's position
* `RT_OBJECT:SetAngles(ang)`: Sets the camera's direction
* `RT_OBJECT:SetPosCallback(function() return pos,ang end)`: This allows you to update the RT Camera's position right before it renders. If you want to "parent" an RT Camera to an object, you should move the camera here.
* `RT_OBJECT:SetFunc2D(function() end)`: This basically allows you to create a HUD for your RT Camera. Treat your callback function as a `HUDPaint` hook.
* `RT_OBJECT:SetFunc3D(function() end)`: Sets up a 3D rendering context This gets called after the world is rendered but before the Func2D
* `RT_OBJECT:SetFunc(function() end)`: Overrides the world rendering completely. Feel free to cam.Start2D and cam.Start3D here as you please.
* `ITexture RT_OBJECT:GetTexture()`: Returns the RT's [texture](http://wiki.garrysmod.com/page/Category:ITexture)
* `IMaterial RT_OBJECT:GetMaterial()`: Returns the RT's [material](http://wiki.garrysmod.com/page/Category:IMaterial)
  * If you want to use a function like [Entity:SetSubMaterial](http://wiki.garrysmod.com/page/Entity/SetSubMaterial) that expects a material's name, use the string `"!arclib_rt_"..name` where `name` is the variable you used in `ARCLib.CreateRenderTarget`