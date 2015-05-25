Manages all the windows and handles events.

Class documentation updated for v0.5.0-alpha.
#Fields
* `windows` default: {} - all the windows that have been added to the manager

#Functions
* `function drawAll(self)` - draws all visible windows added to the manager
* `function appUpdate(self)` - called every update cycle after events have been handled
* `function startUpdateCycle(self)` - starts the update cycle
* `function setVisibleWindow(self, windowTbl)` - sets the window to be the only visible window
* `function addWindow(self, windowTbl)` - add a window to the manager
* `function closeWindow(self, windowTbl)` - queue a window to be closed
* `function terminate(self)` - called on a terminate event
* `function exit(self)` - clears the terminal and exits the program
* `function cloneComponent(self, obj, [copied])` - clones the component `obj` by deep copy, the `copied` argument is used internally and should not be set by the user
* `function inheritComponent(self, obj, componentTbl)` - clones the component `obj` and overrides it with elements in `componentTbl`