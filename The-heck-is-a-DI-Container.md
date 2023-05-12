# WTF is a DI Container and how Laravel and Symfony does all this magic

A container is nothing more than a map of depedencies. In a practial way, it's a class that stores knowledge about the objects and dependencies of the project, resolving each one of them by the time they've been called. 

When we call laravels Route and create a route, passing in the closure argument the object Request, this object will be resolved without us needing to create a new instance of it every single time. 