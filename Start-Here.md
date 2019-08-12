Helloooo,
The entry point of this project is run.js


## bubble objects
### public methods
`void subscribe(void)`

attach eventlisteners

`void unsubscribe(void)`

detach eventlisteners

`void show(node)`

show the bubble and add the bubble to the given parameter (`node`)

`hide()`

hides the bubble and removes itself from it's parent

`remove()`

removes the bubble

calls the given constructor function to remove the bubble and it's data (not just the node)

`void save(void)`

calls the given constructor function to save the current data the bubble is holding

`void diveIn(void)`

tells the bubble to act as a _parent_:
the parent calls the given `diveIn` constructor function and starts an animation to morph into a top header

`void diveOut(void)`

morphs back into a bubble out of a header

`void move(x : int, y : int)`

moves the bubble to the given x and y coordinates