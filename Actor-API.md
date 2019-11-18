### `Actor:init()`

An internal function to set internal variables for the actor to some default values!

### `actor=Actor:switch(newState)`

Switchs the current animation for the actor. Stops the previous animation and starts the new animation defined by `newState`! See also [`onSwitch`](#Actor.onSwitch)

### `Actor:render(...)`

Renders the Actor or more precisely just the current state/animation for the actor! The varargs are basically [`love.draw`](https://love2d.org/wiki/love.draw) parameters starting from `x`!

### `b_IsActive=Actor:isActive()`

Checks if the current animation of the actor is active or not

### `actor=Actor:stopAnimation()`

Stops the current animation!

### `actor=Actor:startsAnimation()`

Starts the current animation for the actor!

<a name="Actor.addAnimation"></a>

### `actor=Actor:addAnimation(animName,param)`

Adds a new animation `animName` for the actor defined by `param` which could either be a image name (an XML must exist in the same path by the name for that to work), or an [`Animation`](Animation-API#animation-instance) or a table defining a new animation exactly similar to the one expected in [`animx.newAnimation`](Base-API#animx.newAnimation)!

### `exportSuccessful=Actor.exportToXML(filename)`

Exports the actor (all the animations associated with it) to a single XML file! It must be noted that this may result in buggy behaviour if animations are from different sources so use this only when all the animations belong to the same source/atlas!

For the interface `animx.hideWarnings` defines whether or not to show warning if something went wrong (like a filename by the same name already exists, etc)!

<a name="Actor.onSwitch"></a>

### `actor=Actor:onSwitch(fn)`

Defines the handler that should be executed whenever an animation is changed/switched! The handler takes in the actor and the previousState as parameters!

### `animation=Actor:getAnimation(name)`

Returns the given or current animation if given arg is `nil`

<a name="Actor.getCurrentAnimation"></a>

### `animation=Actor:getCurrentAnimation()`

Returns the current animation that's being rendered. It does the exact same job as [`Actor:getAnimation()`](#Actor.getCurrentAnimation) with no arguments!!

### `allAnimations=Actor:getStates()`

Gets a table of all the states (animations basically). The order is undefined!

### `actor=Actor:loopAll()`

Loops all the animations in the actor. See also [animation modes](Base-API#animation-modes)! So you don't have to go through all animations and loop each one individually!

### `name=Actor:getName()`

Returns the name of the current state/animation!

### `width,height=Actor:getDimensions()`

Returns the dimensions of the quad for the current animation! Also see [`Animation:getDimensions()`](Animation-API#Animation.getDimension)

### `width=Actor:getWidth()`

Returns the width of the quad for the current animation! Also see [`Animation:getWidth()`](Animation-API#Animation.getWidth)

### `height=Actor:getHeight()`

Returns the height of the quad for the current animation! Also see [`Animation:getHeight()`](Animation-API#Animation.getHeight)

### `actor=Actor:setStyle(val)`

Sets the style of the image for the current animation!  Also see [`Animation:setStyle()`](Animation-API#Animation.setStyle)

### `actor=Actor:flip(x,y)`

Flips the current animation along given axes (boolean values). Also see [`Animation:flip()`](Animation-API#Animation.flip)

### `actor=Actor:flipX(b)`

Flips the current animation along x-axis if `b` is some truthy value. Also see [`Animation:flipX()`](Animation-API#Animation.flipX)

### `actor=Actor:flipY(b)`

Flips the current animation along y-axis if `b` is some truthy value. Also see [`Animation:flipY()`](Animation-API#Animation.flipY)


## Aliases
----------------------

There are numerous aliases for the above functions which you can use:-

```lua
Actor.getCurrentAnim=Actor.getCurrentAnimation
Actor.getState=Actor.getName
Actor.changeAnim=Actor.switch
Actor.set=Actor.switch
Actor.draw=Actor.render
```
